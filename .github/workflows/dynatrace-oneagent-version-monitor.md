---
name: Dynatrace OneAgent Version Monitor
description: Detect the latest Dynatrace OneAgent version hourly and propose an approved target-version change for the inventory.
intent: Keep the approved OneAgent target version current for the repository's inventoried Dynatrace hosts.
on:
  schedule: 0 * * * *
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[oneagent-update] "'

permissions:
  contents: read
  pull-requests: read

checkout:
  fetch-depth: 1

tools:
  bash: ["cat", "jq"]
  edit: true
  github:
    mode: gh-proxy
    toolsets: [pull_requests, repos]

steps:
  - name: Fetch latest OneAgent version metadata
    env:
      DYNATRACE_ENVIRONMENT_URL: ${{ vars.DYNATRACE_ENVIRONMENT_URL }}
      DYNATRACE_LATEST_VERSION_PATH: ${{ vars.DYNATRACE_LATEST_VERSION_PATH }}
      DYNATRACE_VERSION_JSON_QUERY: ${{ vars.DYNATRACE_VERSION_JSON_QUERY }}
      DYNATRACE_API_TOKEN: ${{ secrets.DYNATRACE_API_TOKEN }}
    run: |
      set -euo pipefail
      mkdir -p /tmp/gh-aw/agent
      inventory="dynatrace/hosts.yml"
      output="/tmp/gh-aw/agent/dynatrace-release.json"

      incomplete() {
        jq -n --arg reason "$1" '{status: "incomplete", reason: $reason}' > "$output"
      }

      if [[ ! -f "$inventory" ]]; then
        incomplete "Required inventory file dynatrace/hosts.yml is missing."
        exit 0
      fi
      if [[ -z "${DYNATRACE_ENVIRONMENT_URL:-}" || -z "${DYNATRACE_LATEST_VERSION_PATH:-}" || -z "${DYNATRACE_VERSION_JSON_QUERY:-}" || -z "${DYNATRACE_API_TOKEN:-}" ]]; then
        incomplete "Configure the Dynatrace environment URL, documented latest-version API path and JSON query, and DYNATRACE_API_TOKEN secret."
        exit 0
      fi
      dynatrace_host="${DYNATRACE_ENVIRONMENT_URL#https://}"
      dynatrace_host="${dynatrace_host%/}"
      if [[ "$DYNATRACE_ENVIRONMENT_URL" != https://* || ! "$dynatrace_host" =~ ^[A-Za-z0-9.-]+$ ]]; then
        incomplete "Use an HTTPS Dynatrace SaaS hostname without a port or path."
        exit 0
      fi
      case "$dynatrace_host" in
        ?*.live.dynatrace.com|?*.apps.dynatrace.com) ;;
        *)
          incomplete "The environment URL must use a Dynatrace SaaS hostname ending in .live.dynatrace.com or .apps.dynatrace.com."
          exit 0
          ;;
      esac
      if [[ ! "$DYNATRACE_API_TOKEN" =~ ^[A-Za-z0-9._-]+$ ]]; then
        incomplete "The Dynatrace API token has an unexpected format."
        exit 0
      fi
      if [[ "$DYNATRACE_LATEST_VERSION_PATH" != /* || "$DYNATRACE_LATEST_VERSION_PATH" == *".."* ]]; then
        incomplete "The Dynatrace API path must be absolute and contain no traversal segments."
        exit 0
      fi

      response="/tmp/gh-aw/agent/dynatrace-response.json"
      token="$DYNATRACE_API_TOKEN"
      unset DYNATRACE_API_TOKEN
      if ! printf 'header = "Authorization: Api-Token %s"\n' "$token" |
        curl --config - --fail --silent --show-error \
          --header "Accept: application/json" \
          "${DYNATRACE_ENVIRONMENT_URL%/}${DYNATRACE_LATEST_VERSION_PATH}" \
          --output "$response"; then
        unset token
        incomplete "Dynatrace latest-version API request failed; no version was proposed."
        exit 0
      fi
      unset token

      if ! jq -er "$DYNATRACE_VERSION_JSON_QUERY | strings" "$response" > /tmp/gh-aw/agent/latest-version.txt; then
        incomplete "The Dynatrace response did not contain a version at the configured JSON query."
        exit 0
      fi
      version="$(cat /tmp/gh-aw/agent/latest-version.txt)"
      if [[ ! "$version" =~ ^[0-9A-Za-z._+-]+$ ]]; then
        incomplete "The extracted Dynatrace version has an unexpected format."
        exit 0
      fi
      inventory_sha256="$(sha256sum "$inventory" | cut -d ' ' -f 1)"
      jq -n \
        --arg version "$version" \
        --arg inventory_sha256 "$inventory_sha256" \
        '{status: "ok", latest_version: $version, inventory_sha256: $inventory_sha256}' \
        > "$output"

network:
  allowed: []

safe-outputs:
  create-pull-request:
    title-prefix: "[oneagent-update] "
    draft: true
    max: 1
    allowed-files:
      - "dynatrace/oneagent-target.yml"
    protected-files: allowed
---

# Dynatrace OneAgent Version Monitor

## Purpose and boundaries

Run hourly, or on `workflow_dispatch`, to check the latest OneAgent version available in the configured Dynatrace SaaS environment. This workflow only proposes a target-version change in a draft pull request. It must not update hosts or call any Dynatrace mutation endpoint.

The separate deployment workflow is responsible for updates. It must run only after either:

- an operator manually dispatches it; or
- an operator merges the reviewed target-version pull request.

Both deployment paths must use a protected GitHub Environment with required reviewers. The deployment workflow must re-read `dynatrace/hosts.yml`, reject an inventory hash that differs from the approved `inventory_sha256`, and update only the enabled host IDs in that inventory. Do not treat this monitor's `workflow_dispatch` as approval to deploy.

## Required repository configuration

- `dynatrace/hosts.yml`: the complete host inventory. Use this schema:

  ```yaml
  hosts:
    - id: "<Dynatrace host ID>"
      enabled: true
  ```

- `dynatrace/oneagent-target.yml`: the currently approved target, containing `oneagent_version` and `inventory_sha256`.
- Actions variable `DYNATRACE_ENVIRONMENT_URL`: the HTTPS base URL for the SaaS environment.
- Actions variable `DYNATRACE_LATEST_VERSION_PATH`: the latest-version read-only API path, verified against the Dynatrace API documentation for the tenant.
- Actions variable `DYNATRACE_VERSION_JSON_QUERY`: a `jq` expression that extracts the latest version string from that API's response.
- Actions secret `DYNATRACE_API_TOKEN`: a least-privilege token with only the permissions required to read OneAgent version metadata.

Do not put credentials in the inventory, target file, PR, logs, or generated artifacts. The API URL and response schema are deliberately configuration-driven; do not guess an endpoint or JSON field.

## Review procedure

1. Read `/tmp/gh-aw/agent/dynatrace-release.json`. If its status is `incomplete`, call `report_incomplete` with the supplied reason and stop.
2. Read and validate `dynatrace/hosts.yml` and `dynatrace/oneagent-target.yml`. Stop as incomplete if either file is malformed, the inventory has no enabled hosts, or host IDs are duplicated or missing.
3. Use only the fetched `latest_version`. Never infer a version from a hostname, repository content, release text, or an API error.
4. If the latest version equals the approved target, call `noop` with a brief reason.
5. If the API response does not establish that the candidate is newer than the approved target, call `report_incomplete`; do not propose a downgrade or guess version ordering.
6. If the candidate is demonstrably newer, update only `dynatrace/oneagent-target.yml` with the candidate version and the fetched inventory hash. Create one draft PR titled with the configured `[oneagent-update] ` prefix. Explain that merging it requests a deployment but does not bypass the protected-environment approval.
7. If evidence or configuration is unavailable, report incomplete. Do not create a PR from partial data.

Use the configured safe output for the draft PR. Never use shell commands, GitHub APIs, or direct tools to write to GitHub or Dynatrace. The scheduled job must not initiate an update.
