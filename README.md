# Aurilith: 128 Bit Cryptographic Merkle Tax and Benford Invoice Verifier

Author: **NAHIAN AKHTAR** · Systems Design, Protocol, ML and Applied AI Engineer (New York, USA) · [subvenyx.com](https://subvenyx.com/)

Python 3.12 invoice reconciliation, 2026 federal reporting scenarios, Benford first digit anomaly review, and SHA 256 Merkle inclusion proofs with zero external runtime dependencies under the Apache License, Version 2.0.

## Federal Payment Categories

| Category | 2026 Threshold | Form |
| --- | --- | --- |
| services | $2,000 | 1099 NEC |
| legal (attorney service fees) | $2,000 | 1099 NEC, box 1a |
| `attorney_gross_proceeds` | $600 | 1099 MISC, box 10 |
| royalties | $10 | 1099 MISC, box 2 |

Attorney service fees and attorney gross proceeds retain the exception to the corporate exemption and must be identified separately. Vendors with mixed payment categories, entity types, or states are routed to human review rather than classified from the final invoice alone.

Primary source verified November 27, 2026: [IRS Instructions for Forms 1099 MISC and 1099 NEC](https://www.irs.gov/instructions/i1099mec).

## Engineering Guarantees

* Exact scaled integer currency arithmetic in micro dollars (`1 USD = 1,000,000` units) with explicit decimal rounding.
* Binary SHA 256 Merkle inclusion proofs over canonical invoice records so single record audits verify in logarithmic hops.
* First digit Benford conformity and split invoice threshold checks surfaced as review signals for human sign off.
* State reporting remains opt in via `state_600_states` scenario modeling so operators confirm state, tax year, and filing rules independently.
* Includes HTTP and MCP endpoints, webhook fixtures, Dockerfile, and GitHub Action workflow.

## Local Verification

```bash
ruff check .
mypy --strict src
pytest -q
PYTHONPATH=src python3 -m tax_verifier.server --host 127.0.0.1 --port 8094
```

## License

Apache License, Version 2.0. Copyright (c) 2026 Nahian Akhtar, Subvenyx Systems International.
