# Xbox Live protocol

[![CI](https://github.com/KlugesBuch1/xbox-live-protocol/actions/workflows/ci.yml/badge.svg)](https://github.com/KlugesBuch1/xbox-live-protocol/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/xbl.svg)](https://crates.io/crates/xbl)

The HTTP API the Xbox app on Windows uses. All routes were captured from the app.

Unofficial. Not affiliated with Microsoft.

## Repo content

| Path | What is there |
| --- | --- |
| `endpoints.yaml` | 76 routes with host, path, auth and contract version |
| `docs/` | One page per area |
| `crates/xbl` | Rust client for the endpoints |
| `tools/probe.py` | Tokenless request check for the read routes |
| `examples/` | Trimmed response bodies with fake ids |

Start with [conventions](docs/conventions.md), then pick an area:
[auth](docs/auth.md), [signing](docs/signing.md), [profile](docs/profile.md),
[social](docs/social.md), [titles](docs/titles.md),
[achievements](docs/achievements.md), [stats](docs/stats.md),
[presence](docs/presence.md), [messaging](docs/messaging.md),
[media](docs/media.md), [store](docs/store.md),
[cloud gaming](docs/cloud-gaming.md), [telemetry](docs/telemetry.md) or the
[endpoint index](docs/endpoint-index.md).

## The index

Each entry looks like this:

```yaml
- id: title-history
  method: GET
  host: titlehub.xboxlive.com
  path: /users/xuid({xuid})/titles/titleHistory/decoration/Achievement
  auth: xbl3.0
  contract: "2"
  class: read
  status: 401
```

`status` is what the route returned in the capture. `probe_status` is what it returned without an `Authorization` header, where I measured it separately. So a people route with `status: 200` and `probe_status: 401` works with a token.

`contract` is the `X-Xbl-Contract-Version` header. `class` is `read`, `write`, `auth` or `websocket`.

## Auth

Sign-in ends with two headers:

```http
Authorization: XBL3.0 x={uhs};{token}
X-Xbl-Contract-Version: 2
```

The app exchanges a Microsoft token through `device.auth.xboxlive.com/device/authenticate` and `sisu.xboxlive.com/authorize`. Older clients use `xsts.auth.xboxlive.com`. Both signed requests need a proof-of-possession signature. [auth.md](docs/auth.md) has the bodies and the error cases, and [signing.md](docs/signing.md) has the signature layout.

## Ids

Paths use `{xuid}`, `{title_id}`, `{product_id}`, `{scid}`, `{pfn}` and `{gamertag}`. These are different things and easy to get mixed up. [conventions.md](docs/conventions.md) defines each one. Every id in the docs and examples is fake.

## Probe

`tools/probe.py` sends a tokenless request to every read route and prints the expected and actual status. It skips the write and websocket routes (and `dbox.tools`, which is a third-party index).

Note: mismatch ≠ failure

```powershell
python -m pip install pyyaml
python tools/probe.py
```

## Keep in mind

Routes can disappear, and a response shape can change (even within the same contract version). Run the probe before you trust a route, and keep the `X-Xbl-Contract-Version` value from the entry. Observed headers are not automatically required for a route to work.

Last check: 2026-11-05
