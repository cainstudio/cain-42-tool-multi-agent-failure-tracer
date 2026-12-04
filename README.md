# CAIN-42 service — multi-agent-failure-tracer

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Multi-Agent Failure Tracer.

**Status:** prototype service · **tests:** 1 test files, `============================= 15 passed in 20.78s ==============================` on this host.

## API

| Method | Path |
|---|---|
| POST | `/v1/trace/attribute` |
| GET | `/health` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================= 15 passed in 20.78s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e389-correlated-failures-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `rca-rsi-failure-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `real-memory-multi-agent-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
