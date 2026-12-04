# CAIN-42 service — tee-verifier

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

TEE Verifier -- check hardware attestation evidence from YOUR enclaves and confidential VMs before you trust them.

**Status:** prototype service · **tests:** 2 test files, `======================== 16 passed, 6 warnings in 1.73s ========================` on this host.

## API

| Method | Path |
|---|---|
| POST | `/v1/nitro/verify` |
| POST | `/v1/sev-snp/verify` |
| GET | `/v1/trust-anchors` |
| GET | `/v1/verifications/{verification_id}` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `======================== 16 passed, 6 warnings in 1.73s ========================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e323-surface-attestation-2026-11-25` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e330-live-state-attestation-2026-11-25` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
