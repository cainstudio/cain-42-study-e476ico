# e476-ico-intelligence-compounding-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Intelligence compounding: what the line could and could not show.

| | |
|---|---|
| OMEGA seal | OMEGA-000000902 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T11:46:24Z |
| Merkle root | `a8ed6e2d716e4e187d0da44146116c303cf4de4d54010b5a59ba9039b159ffc5` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 8 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e476-ico-intelligence-compounding-2026-11-29/`.

## Contents

- `ICO_ENGINE_FREEZE.json`
- `ICO_MEMORY.json`
- `ICO_PREREGISTRATION.json`
- `ICO_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_ico_offline.py`
