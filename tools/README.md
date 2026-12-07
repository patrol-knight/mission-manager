# Tools

Developer tools, not part of the deployed app.

| Tool | What it does |
|---|---|
| `check.sh` | Runs the same checks as CI, so a PR that passes here passes there |
| `export_openapi.py` | Prints the backend's OpenAPI schema; `check.sh gen-api` turns it into `frontend/src/api/schema.ts` |
| `analyzer/` | Turns a devtools run in `data/runs/<run>` into `results/summary.csv` and figures: `python -m tools.analyzer data/runs/<run>` |
| `fetch.sh` | Copies runs from the lab machine: `tools/fetch.sh user@lab-machine [run]` (`REMOTE_DIR`, default `patrol/mission-manager`) |

The devtools page (`http://<host>:5050/dev` › **Network**) shows the link between Mission Manager and each device live, and **Record** saves it to `data/runs/<YYYYMMDD_HHMMSS>/record.jsonl` until stopped. `fetch.sh` copies runs from the lab machine, and `analyzer` turns one into `results/summary.csv` and the figures below:


<p align="center">
  <img src="../assets/images/netperf-coverage.png" alt="Husky ping RTT along the patrol route" width="38%">
  &nbsp;
  <img src="../assets/images/netperf-traffic.png" alt="Backend traffic and data received from each device over the run" width="57%">
</p>

These figures come from a 15-minute run at the demo site with the Husky patrolling and both towers connected. On the left, each dot is one ping to the Husky, placed where the robot was and colored by round-trip time. The link stays under 100 ms almost everywhere on the route, with a few isolated spikes rather than a dead zone. On the right, the backend's incoming traffic sits around 100 kbps of device states and rises to about 500 kbps whenever iot-02 streams skeleton frames, briefly reaching about 900 kbps when it sends more. The one sharp peak of 1.3 Mbps lasts a single second.

| Device | Online | Ping RTT p50 / p95 / p99 | Ping loss | Command RTT p50 / p95 | Clock offset | Data mean / peak |
|---|---|---|---|---|---|---|
| husky | 100 % | 4.2 / 123 / 476 ms | 0 % | 5.3 / 57 ms (30 commands) | −0.55 ± 2.1 ms | 16 / 62 kbps |
| iot-01 | 100 % | 3.9 / 47 / 115 ms | 0 % | – | −0.01 ± 2.1 ms | 32 / 260 kbps |
| iot-02 | 100 % | 3.8 / 52 / 115 ms | 0 % | 5.0 / 58 ms (18 commands) | −0.31 ± 2.0 ms | 293 / 1132 kbps |

No device disconnected and no ping was lost during the run. The median round trip is about 4 ms for all three devices. The Husky's tail is longer because it is the only one moving: its p99 of 476 ms comes from the short spikes visible on the route map. Commands such as goals and camera requests are answered in about 5 ms at the median. All clock offsets stay within 1 ms of Mission Manager's clock (±2 ms measurement uncertainty), so NTP from the Mission Manager machine keeps the devices in sync. iot-02 sends the most data because it streamed skeleton frames to the anomaly detector. Over the whole run, the backend received 412 kbps on average (peak 1.29 Mbps), sent 54 kbps and pushed 33 kbps to the browser. The metrics themselves are defined in [backend/core/devtools/README.md](../backend/core/devtools/README.md).

## Checks

```bash
tools/check.sh                   # backend, frontend and contract
tools/check.sh all               # those plus docker
tools/check.sh backend frontend  # only the named checks
tools/check.sh gen-api           # regenerate frontend/src/api/schema.ts
```

| Check | Runs | Needs |
|---|---|---|
| `backend` | ruff, pytest | `pip install --group dev` in `backend/` (pip >= 25.1) |
| `frontend` | eslint, vitest, type-check + build | `npm ci` in `frontend/` |
| `contract` | `frontend/src/api/schema.ts` matches the backend's API | both of the above |
| `docker` | builds the images, starts the stack and checks each service answers | Docker, ports 8000 and 5050 free |

Python comes from `$PYTHON`, else `backend/.venv`, else `python3`.

## Notes

- **backend**: the tests run the real app on a temporary copy of `backend/storage/`, with a fake
  robot, anomaly source and straight-line map, so no Zenoh or devices are needed. The lanelet2 map
  tests are skipped when lanelet2 isn't installed.
- **contract**: the frontend's wire types come from `schema.ts`, generated from the backend's OpenAPI
  schema. After changing a backend model or route, run `gen-api` and commit the result. WebSocket-only
  messages (camera signals, `autonomy.aborted`, `anomaly.expired`) aren't in the schema and are typed
  by hand.
- **docker** runs as its own compose project (`mission-manager-smoke`), so your usual stack's
  containers and volumes are untouched.

## CI

`.github/workflows/ci.yml` runs one job per check on pull requests into `main` (not drafts), on
merges into `main`, and on demand from the Actions tab. Pushes to `feat/*` branches don't trigger it.
