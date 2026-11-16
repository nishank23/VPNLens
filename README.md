# VPNLens

Look up an IPv4 address and see what public data says about it: rough location, which network announces it and who owns that network, and whether it shows up on VPN, Tor or proxy lists. Every answer says where it came from and how old it is. In progress.

![VPNLens lookup](docs/screenshots/public-demo-desktop.jpg)

**Unknown means not enough evidence, not "not a VPN".**

## What it does

- **Location** from IP2Location LITE DB11 or DB-IP City Lite.
- **Routing and owner.** Longest-prefix match on CAIDA RouteViews, then the ASN's organization from CAIDA AS Organizations.
- **VPN, Tor and proxy evidence** from public VPN server lists and Tor exit lists. Optional extra sources (VPN Gate, reviewed provider DNS names, X4B ranges) are kept separate and labelled as weaker.
- **Manual exit measurements.** Record the exit IP of a VPN you connect to, review it, publish it. Each measurement expires 24 hours after it was taken.
- **API, CLI and web page.** FastAPI with OpenAPI docs, a JSON CLI, and a React page that checks your own connection.

Lookups only read the local database. Nothing calls an external detection API at request time.

## How it works

```mermaid
flowchart LR
  SRC[IP2Location, CAIDA,<br/>VPN and Tor lists] --> LOAD[Validate and load<br/>each dataset]
  MAN[Manual exit<br/>measurements] --> REV[Review]
  LOAD --> DB[(PostgreSQL<br/>snapshots + evidence)]
  REV --> DB
  DB --> API[FastAPI / CLI]
  API --> UI[React page]
```

A refresh validates each source and commits it on its own. A source that fails validation is dropped and the previous snapshot stays. Old snapshots are kept, so every result can be traced to the data it came from.

## What a match means

| Evidence | Means | Does not mean |
|---|---|---|
| Public VPN or Tor list | This IP is listed as VPN infrastructure or a Tor exit | That a particular person is using a VPN |
| Reviewed provider DNS | This hostname pointed to this IP on that date | That the provider list is complete |
| X4B range | The IP is in a range linked to VPNs | That this IP is a VPN endpoint |
| Approved exit measurement | This IP was a VPN or proxy exit when measured | Anything after 24 hours |
| Location, ASN, hosting | Where the IP probably is and who runs the network | VPN use or residential proxy status |

## Run it

Python 3.12, PostgreSQL 18, Node.js 22. You need an IP2Location DB11 IPv4 file.

```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.lock
cp .env.example .env          # DATABASE_URL, IP2LOCATION_CSV
createdb vpn_lens
python -m vpnlens.setup
python -m vpnlens.refresh
npm --prefix frontend ci && npm --prefix frontend run build
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000 --no-proxy-headers --no-access-log
curl http://127.0.0.1:8000/v1/lookup/8.8.8.8
```

Refresh downloads public datasets. Full setup, extended evidence, refresh and tests: [docs/running-locally.md](docs/running-locally.md).

## Sources and limits

[IP2Location LITE](https://lite.ip2location.com/), [CAIDA RouteViews](https://www.caida.org/catalog/datasets/routeviews-prefix2as/) and [CAIDA AS Organizations](https://www.caida.org/catalog/datasets/as-organizations/) keep their own attribution and terms. Feed details and licenses: [legacy evidence](docs/ip-evidence.md), [extended sources](docs/public-evidence.md), [exit recorder](docs/exit-recorder.md).

No claim of complete VPN coverage, measured detection accuracy, residential proxy detection or IPv6 support. Dataset licenses are separate from the code. The code has no license yet.
