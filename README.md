# icloud-calendar-mcp

An [MCP](https://modelcontextprotocol.io) server that lets an AI assistant read, add, change and
delete events in your iCloud (Apple) Calendar. It talks to iCloud over CalDAV, so it runs anywhere
(Linux, containers, macOS) without EventKit or AppleScript.

- Tools: `list_calendars`, `list_events`, `get_event`, `create_event`, `update_event`, `delete_event`
- Transports: stdio (default) and SSE with a required bearer token
- Optional read-only mode
- Configuration through environment variables only; secrets are never logged

## Create an app-specific password

The server signs in with your Apple ID and an app-specific password, never your Apple ID password.

1. Sign in at [account.apple.com](https://account.apple.com).
2. Open **Sign-In and Security** → **App-Specific Passwords**.
3. Create one named e.g. `calendar-mcp` and copy it.

Revoke it from the same page at any time.

## Install

### Docker

```sh
docker run --rm -i \
  -e ICLOUD_APPLE_ID=<apple-id> \
  -e ICLOUD_APP_PASSWORD=<app-specific-password> \
  ghcr.io/hrsather/icloud-calendar-mcp:latest
```

Images are published for `linux/amd64` and `linux/arm64`, tagged `X.Y.Z`, `X.Y` and `latest`. Pin
an exact version in production.

### From source

```sh
uvx --from git+https://github.com/hrsather/icloud-calendar-mcp icloud-calendar-mcp
```

or

```sh
git clone https://github.com/hrsather/icloud-calendar-mcp
cd icloud-calendar-mcp
uv sync
uv run icloud-calendar-mcp
```

## Configuration

| Variable | Required | Description |
| --- | --- | --- |
| `ICLOUD_APPLE_ID` | yes | Apple ID email |
| `ICLOUD_APP_PASSWORD` | yes | App-specific password |
| `MCP_BEARER_TOKEN` | sse only | Token clients must send as `Authorization: Bearer <token>` |
| `ICLOUD_MCP_READ_ONLY` | no | `true` hides `create_event`, `update_event` and `delete_event` |
| `ICLOUD_MCP_TIMEZONE` / `TZ` | no | IANA timezone applied to times without an offset (default `UTC`), e.g. `Europe/London` |
| `ICLOUD_CALDAV_URL` | no | CalDAV endpoint (default `https://caldav.icloud.com`); use https, since credentials are sent to it |

Each of `ICLOUD_APPLE_ID`, `ICLOUD_APP_PASSWORD` and `MCP_BEARER_TOKEN` also accepts a `_FILE`
variant (for example `ICLOUD_APP_PASSWORD_FILE=/run/secrets/app_password`) for container secrets.

Command line: `--transport stdio|sse` (default `stdio`), `--host` (default `127.0.0.1`), `--port`
(default `8080`), `--version`.

## Client configuration

### Claude Desktop

```json
{
  "mcpServers": {
    "icloud-calendar": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/hrsather/icloud-calendar-mcp", "icloud-calendar-mcp"],
      "env": {
        "ICLOUD_APPLE_ID": "<apple-id>",
        "ICLOUD_APP_PASSWORD": "<app-specific-password>"
      }
    }
  }
}
```

### Claude Code

```sh
claude mcp add icloud-calendar \
  -e ICLOUD_APPLE_ID=<apple-id> \
  -e ICLOUD_APP_PASSWORD=<app-specific-password> \
  -- uvx --from git+https://github.com/hrsather/icloud-calendar-mcp icloud-calendar-mcp
```

### Any MCP client over SSE

Run the server where the client can reach it:

```sh
docker run -p 8080:8080 \
  -e ICLOUD_APPLE_ID=<apple-id> \
  -e ICLOUD_APP_PASSWORD=<app-specific-password> \
  -e MCP_BEARER_TOKEN="$(openssl rand -hex 32)" \
  ghcr.io/hrsather/icloud-calendar-mcp:latest --transport sse --host 0.0.0.0
```

Point the client at `http://<host>:8080/sse` with the header `Authorization: Bearer <token>`.
The server speaks plain HTTP; put it behind TLS or keep it on a private network.

## Tools

| Tool | Description |
| --- | --- |
| `list_calendars` | Calendars that can hold events, with `id` and `name` |
| `list_events(start, end, calendar?)` | Events in a range. `start`/`end` are ISO 8601 (a date-only `end` is inclusive); omit `calendar` (name or id) to search all. Recurring events are expanded into occurrences |
| `get_event(uid, calendar?)` | One event by UID. For a recurring event, the series and its `rrule` |
| `create_event(calendar, summary, start, end?, location?, description?, rrule?)` | Create an event. A date-only `start` creates an all-day event; `end` defaults to +1 hour (or +1 day); `rrule` is e.g. `FREQ=WEEKLY;COUNT=4` |
| `update_event(uid, calendar?, summary?, start?, end?, location?, description?)` | Change fields; omitted fields are untouched, `""` clears location or description. Changing only `start` keeps the duration |
| `delete_event(uid, calendar?)` | Delete an event |

Events are identified by UID. Updating or deleting a recurring event acts on the **whole series**.
Times without an offset use the configured timezone, and times are returned in that timezone.
Errors are returned as plain strings (for example `event not found: 'abc'`).

## Security notes

- The app-specific password grants access to your calendars (and, to Apple, other iCloud
  services that accept app passwords). Keep it in an environment variable or a secret store.
- The SSE transport refuses to start without `MCP_BEARER_TOKEN` and does not terminate TLS.
- Use `ICLOUD_MCP_READ_ONLY=true` if the assistant should only read.
- Secrets are never logged. The container runs as a non-root user.

## Known limits

- Only calendars that support events are exposed; Reminders and other collections are ignored.
- Shared and subscribed calendars may be read-only or behave differently on iCloud's side; CalDAV
  errors are passed through as short messages.
- iCloud may rate-limit heavy use.
- Other CalDAV providers may work but are untested and unsupported.

## Development

```sh
uv sync
uv run pytest
uv run ruff check
uv run ruff format --check
uv run mypy
```

The tests do not contact iCloud. To smoke-test the container (stdio `initialize`, and SSE
returning 401 without a token and 200 with one):

```sh
docker build -t icloud-calendar-mcp:dev .
scripts/smoke.sh icloud-calendar-mcp:dev
```

The server exits if `ICLOUD_APPLE_ID` or `ICLOUD_APP_PASSWORD` is unset, but it does not contact
iCloud until a tool is called, so dummy values are enough to check that it starts and answers MCP
`initialize`.

## Deployment

Deployed in the `hrsather/homelab` repo at `apps/calendar-mcp` (`deployment.yaml`, `service.yaml`,
`kustomization.yaml`). It runs one replica of `ghcr.io/hrsather/icloud-calendar-mcp` pinned to a
release tag, with `--transport sse --host 0.0.0.0` on port 8080 behind a ClusterIP service.
`ICLOUD_APPLE_ID`, `ICLOUD_APP_PASSWORD` and `MCP_BEARER_TOKEN` come from a Kubernetes secret;
`ICLOUD_MCP_TIMEZONE` is set in the manifest. To upgrade, bump `version` in `pyproject.toml` and merge,
push a matching `vX.Y.Z` tag (see below), then bump the image tag in homelab.

## Automations

None scheduled outside GitHub. Scheduled GitHub jobs:

- **CodeQL** (`.github/workflows/codeql.yml`): weekly, Mondays 04:17 UTC; also on pull requests
  and pushes to `main`.
- **Scorecard** (`.github/workflows/scorecard.yml`): weekly, Mondays 05:41 UTC; also on pushes to
  `main`.
- **Dependabot** (`.github/dependabot.yml`): weekly update checks.

On events:

- **CI** (`.github/workflows/ci.yml`): on pull requests and pushes to `main`, runs ruff check, ruff
  format check, mypy and pytest, then builds the image and runs `scripts/smoke.sh`.
- **Release** (`.github/workflows/release.yml`): on `vX.Y.Z` tags, checks the tag matches
  `pyproject.toml`, reruns ruff check, mypy, pytest and the smoke test, pushes a multi-arch image to
  `ghcr.io/hrsather/icloud-calendar-mcp` with an attestation, and creates a GitHub Release.

## License

MIT, see [LICENSE](LICENSE).
