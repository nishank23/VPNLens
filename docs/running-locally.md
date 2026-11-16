# Running VPNLens locally

Full setup, refresh and verification steps. The overview is in the [README](../README.md).

## Run locally

Tested toolchain: Python 3.12, PostgreSQL 18, Node.js 22.23.3+, React, TypeScript, Vite.
For a new installation, create a local environment and database:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock
cp .env.example .env
createdb vpn_lens
```

Set `DATABASE_URL` in local `.env`. Preserve existing configuration on an existing
installation. Obtain an authorized IP2Location DB11 IPv4 CSV/ZIP and configure
`IP2LOCATION_CSV`, or follow the [monthly download setup](monthly-ip2location.md).
Keep credentials and datasets out of Git. Then initialize, refresh, and build:

```bash
python -m vpnlens.setup
python -m vpnlens.refresh
npm --prefix frontend ci
npm --prefix frontend run build
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000 --no-proxy-headers --no-access-log
```

Refresh may download public datasets; it requires network access. Initialization
preserves existing rows and rejects incompatible schemas. The API requires loaded
core datasets for readiness. Open the [local interface](http://127.0.0.1:8000) or
[interactive API docs](http://127.0.0.1:8000/docs). Example:

```bash
curl http://127.0.0.1:8000/v1/lookup/8.8.8.8
curl http://127.0.0.1:8000/v1/access-decision/8.8.8.8
```

The response retains the requested IP, selected snapshot provenance, tied routing
results, nested `asn_owners`, and `security`. `/v1/sources` reports loaded source
records and freshness; `/health/ready` reports availability.
See [frontend setup](frontend-verification.md#run-the-interface) for dev mode.

The page checks `GET /v1/connection` and fills the search field with the detected
IPv4. On localhost, automatic detection uses ipify when the backend only sees
loopback. **About** lets you disable this fallback. Manual search remains available.
The new decision routes return `{lookup, decision}` and never call an external
detector. The demo allows unknown connections while preserving uncertainty;
fresh qualifying evidence can recommend restricting playback. See
[connection flow, policy and proxy trust](public-demo.md) before hosting.
[Implementation verification and screenshots](public-demo-verification.md) record local results and limits.

To investigate a missed VPN match, select **Compare VPN**, toggle
the VPN, then select **Recheck**. The page compares the observed IPv4, routing,
location, and evidence. The baseline stays in the open tab.

Extended evidence defaults to `VPNLENS_EXTENDED_EVIDENCE=false`. Its explicit
additive migration is `python -m vpnlens.setup --extended-evidence`; review the
[activation and publication procedure](public-evidence.md#opt-in-local-lookup-and-publication)
before enabling it. Setting the flag back to `false` and restarting restores
legacy reads while retaining extended tables and history.

## Refresh and verification

```mermaid
flowchart LR
    RUN["Refresh under one session lock"] --> CORE["Core datasets: validate + commit independently"]
    RUN --> LEGACY["Validate + atomic legacy evidence commit"]
    LEGACY --> CANDIDATE["Extended candidate + archived sources"]
    CANDIDATE --> VALID["Offline revalidation"]
    VALID --> TX["Atomic extended registry + snapshot pointers"]
    VALID -->|"failure"| KEEP["Retain previous extended data"]
    LEGACY -->|"later extended failure"| PRESERVE["Already committed legacy data preserved"]
```

A failed source invalidates its batch; source groups do not share a cross-dataset
transaction. Historical snapshots remain available. The recorder never changes a
VPN client, browser, or network configuration; connection changes are manual.

```bash
python scripts/run_tests.py
npm --prefix frontend test
npm --prefix frontend run format:check
npm --prefix frontend run build
```

The backend runner uses disposable PostgreSQL or an explicitly configured test
database. Fixture tests, live source associations, and actual VPN measurements
are separate evidence. Current results and limits: [backend verification](backend-v1-verification.md),
[extended evidence verification](evidence-v2-verification.md).
