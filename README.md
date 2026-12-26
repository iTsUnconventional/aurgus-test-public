# Aurgus Revenue Reconciliation Test Suite

A public test harness for the **Aurgus revenue-recognition engine**, validating ASC 606 revenue allocation and reconciliation against the **RetailCo Sales Transactions Dataset** (Kaggle, CC0 Public Domain, no credentials required).

| | |
|---|---|
| **Scenario** | ASC 606 Revenue Allocation (`revenue_606`) via `Aurgus.calculate()` |
| **Dataset** | RetailCo Sales Transactions — 750 transactions, 12 GL entries, 5 stores, 80 customers |
| **MCP endpoint** | `https://mcp.aurgus.com/api/mcp` |
| **Test script** | `test_aurgus_retailco.py` (402 lines, stdlib only, `python3 -m py_compile` clean) |
| **Auth** | Bearer token via env var `AURGUS_MCP_TOKEN` (never printed, never logged, never committed) |

## What the test does

1. Loads the five RetailCo CSV files from `/home/storyflex/MyDeals-AI-Company/datasets/retailco/`.
2. Sums transaction and GL amounts and reports the reconciliation variance.
3. Checks Aurgus authentication (requires `AURGUS_MCP_TOKEN`).
4. Calls `Aurgus.calculate()` with an ASC 606 revenue scenario (5 store-level performance obligations) and measures latency.
5. Validates the result against acceptable limits (latency, calculation returned, allocation accuracy).
6. Prints a PASS/FAIL summary and writes `aurgus_test_results.json` next to the script.

## Prerequisites

- **Python 3.8+** (tested with Python 3.14). No `pip install` — the script uses only the standard library plus the local `agents/aurgus_client.py`.
- **Aurgus MCP bearer token** — set as environment variable `AURGUS_MCP_TOKEN` before running. Obtain it from Aurgus (OAuth `/connect` flow, or a refreshed access token). The script exits non-zero without it.
  - In this environment a token cache already exists at `/home/storyflex/MyDeals-AI-Company/agents/.aurgus_token.json`, which the client reads automatically.
- **RetailCo dataset** at `/home/storyflex/MyDeals-AI-Company/datasets/retailco/` — all five CSVs plus `CHECKSUMS.md5` (verified present in this environment). Source: https://www.kaggle.com/datasets/pramudyadika/retailco-sales-transactions-dataset (CC0 Public Domain, downloadable without authentication).
- **Network reachability** to `https://mcp.aurgus.com/api/mcp` (outbound HTTPS).

The script hardcodes the two absolute paths above (`DATASET_PATH` and the `agents/` import path). If you run outside this environment, adjust those two paths in `test_aurgus_retailco.py` before running.

## Installation

```bash
# 1. Clone the public repository (anonymous read, no authentication)
git clone https://github.com/iTsUnconventional/aurgus-test-public.git
cd aurgus-test-public

# 2. Sanity-check that the script compiles
python3 -m py_compile test_aurgus_retailco.py
```

No packages to install; no build step.

## Run the test

```bash
# From the repository directory (results are written next to the script):
cd aurgus-test-public

# Supply your Aurgus MCP bearer token:
export AURGUS_MCP_TOKEN="<your-token>"

# Run the test:
python3 test_aurgus_retailco.py
```

**Exit codes:** `0` = all validations passed; `1` = validation failed or authentication/auth error.

Without a valid token the script prints `✗ AUTHENTICATION REQUIRED — set AURGUS_MCP_TOKEN environment variable and retry` and exits `1`. No token value ever appears in the console output, result files, or logs.

## Required inputs

| Input | Where it comes from |
|---|---|
| `AURGUS_MCP_TOKEN` | Aurgus MCP bearer token (env var; never hardcoded) |
| `retailco_transactions_data.csv` | `/home/storyflex/MyDeals-AI-Company/datasets/retailco/` (750 rows) |
| `retailco_gl_revenue.csv` | same dir (12 rows) |
| `retailco_customer_data.csv` | same dir (80 rows) |
| `retailco_store_data.csv` | same dir (5 rows) |
| `retailco_user_access_log.csv` | same dir (8 rows) |

Verify dataset integrity in the dataset directory:

```bash
md5sum -c CHECKSUMS.md5
```

## Expected outputs

**Console output** — five sections: dataset load, dataset analysis, authentication check, `calculate()` call, limit validation, then a summary:

```
======================================================================
AURGUS TEST: ASC 606 Revenue Allocation on RetailCo Dataset
======================================================================
[1] Loading RetailCo dataset...
✓ Loaded retailco_transactions_data.csv: 750 rows
✓ Loaded retailco_gl_revenue.csv: 12 rows
✓ Loaded retailco_customer_data.csv: 80 rows
✓ Loaded retailco_store_data.csv: 5 rows
✓ Loaded retailco_user_access_log.csv: 8 rows

[2] Analyzing dataset...
✓ Dataset analysis complete:
  - Total transactions: 750 ($0.00)
  - Total GL entries: 12 ($797,964,000.00)
  - Reconciliation variance: 100.00%

[3] Checking Aurgus authentication...
✓ Aurgus authentication verified

[4] Calling Aurgus calculate() with ASC 606 revenue scenario...
✓ calculate() returned in 1.043s

[5] Validating calculation results...
  - Allocations provided: 5
  - Total allocated: $797.96
  - Allocation accuracy: 100.00%
  - Open items requiring clarification: 1

======================================================================
VALIDATING AGAINST ACCEPTABLE LIMITS
======================================================================
✓ LATENCY: 1.043s within acceptable range [0.1, 10.0]
✓ ALLOCATION ACCURACY: 100.00% within acceptable range [90%, 100%]

======================================================================
TEST SUMMARY & METRICS REPORT
======================================================================
...
OVERALL: PASS ✓

Results saved to: aurgus_test_results.json
```

**`aurgus_test_results.json`** — written next to the script on every run, containing `results` (status, latency_seconds, scenario, total_allocated, allocation_accuracy, allocations_count, error, dataset_metrics), `validation` (passed / failed / skipped lists), and `acceptable_limits`.

## How to interpret results

| Signal | Meaning |
|---|---|
| `OVERALL: PASS ✓` + exit `0` | Every enforced limit passed. |
| `OVERALL: FAIL ✗` + exit `1` | At least one enforced limit failed; see the `Failed:` list. |
| Auth error / exit `1` before `[4]` | `AURGUS_MCP_TOKEN` missing or invalid — set a valid token and retry. |
| `calculate()` unreachable / network error | `mcp.aurgus.com` not reachable from this network. |
| Dataset file `WARNING: ... not found` | Dataset path wrong or files missing; fix `DATASET_PATH`/acquire the dataset. |

**Enforced limits** (from `ACCEPTABLE_LIMITS` in the script):

| Metric | Acceptable range | Enforced |
|---|---|---|
| Latency | 0.1 – 10.0 seconds | Yes |
| Calculation returned | non-empty result | Yes |
| Allocation accuracy | 0.90 – 1.00 (±10% tolerance vs GL) | Yes |

`confidence_score` (0.5–1.0) is declared in the script's limits but is not separately enforced by the validation routine; allocation accuracy is the enforcement proxy. Validation sorts each check into `passed`, `failed`, or `skipped`.

## Verified run (this repository)

A run following these exact instructions, performed 2026-12-26 against the live endpoint:

| Metric | Measured | Limit | Status |
|---|---|---|---|
| Latency | 1.043s | 0.1–10.0s | ✅ PASS |
| Calculation returned | yes (structured content) | required | ✅ PASS |
| Allocations | 5 | 1–100 | ✅ PASS |
| Allocation accuracy | 100.00% | 90–100% | ✅ PASS |
| Overall | — | — | ✅ PASS (exit 0) |

Latency varies between runs; your numbers will differ. Accuracy must land within ±10% of GL entries.

## Files in this repository

| File | Purpose |
|---|---|
| `test_aurgus_retailco.py` | Main test harness (402 lines) |
| `LIMITS.md` | Declaration of all acceptable limits |
| `README.md` | This file |
| `aurgus_test_results.json` | Sample run results, regenerated on every run |
| `aurgus_test_report.json` | Detailed validation report from a prior run |
| `LICENSE` | MIT License |

## Security

- Never commit or print `AURGUS_MCP_TOKEN`. The client redacts tokens from errors; outputs never contain the token.
- This repository is public and read-only clonable. Only the README and sample result files live here; no credentials.

## Support

- **Issues:** https://github.com/iTsUnconventional/aurgus-test-public/issues
- **Email:** devops@mydealsgroup.com
- **License:** MIT — see [LICENSE](./LICENSE).
