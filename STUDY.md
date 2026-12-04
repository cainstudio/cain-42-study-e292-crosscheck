# e292-crosscheck-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000247 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:32:25Z |
| Merkle root | `41617810025001fba7615dedb8511fa23562951ed657c78731fdc692d426a718` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CROSSCHECK_SUPPORTED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e292-crosscheck-2026-11-25/`.

## Contents

- `E292_FINAL_REPORT.md`
- `E292_LIMITATIONS.md`
- `E292_MANIFEST.json`
- `E292_NEXT_PLAN.md`
- `E292_PREREGISTRATION.json`
- `E292_PREREGISTRATION_FREEZE.json`
- `E292_RESULTS.json`
- `E292_REVIEWER_INVITATION.md`
- `E292_REVIEWER_REGISTRY.json`
- `E292_ROWS.json`
- `E292_RUN_REPORT.json`
- `E292_SALT_REVEALED.json`
- `E292_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e292_offline.py`
