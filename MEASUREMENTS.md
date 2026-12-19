# win-back-reactivator — measurements (2026-11-12)

Re-verified 2026-11-17: Klaviyo benchmarks (July 2026 compilation)
stand; no newer benchmark published. Tests 46/46 green.

## Tests

- Suite: `tests/test_win_back_reactivator.py`, 46 tests.
- Result: **46/46 OK, 4 consecutive runs**, about 0.66s per run.
- Every expected value is hand-computed from the sample CSVs. Nothing is
  copied from the script's own output.

## Fix round (what hand-computation caught)

The first full run was 46/46 green, because three expectations were fixed
by hand BEFORE the run (the script was right each time):

1. **Average order value is spend-weighted, not the average of
   per-customer averages.** The first draft computed the average of each
   customer's own average (clinic 343, cleaning 200, trades 770). The
   correct definition is total spend / total orders across contacted
   customers: clinic 9050/28 = 323, cleaning 4940/24 = 206, trades
   11650/21 = 555. The tests now assert the weighted values, and
   `everyone_back_once` follows from them (2584, 1236, 3330). The
   per-customer average would have overstated the trades figure by 39%.
2. **The trades follow-up is Helen Marsh, not Mark Lane.** Mark Lane moved
   away, so he is DO NOT CONTACT, not a follow-up.
3. **The cleaning win-back order has a tie.** Tom Harris and Omar Farouk
   both score 64. The sort is stable, so Tom (earlier in the file) comes
   first. The test asserts that order explicitly.

No real script bug was found during the build. The script contains no em
or en dashes (checked=0).

## Demo results (hand-verified)

### Dental clinic: `samples/clinic-customers.csv` (16 customers)

- WIN BACK NOW 6, FOLLOW UP 2, WAIT 1, RECOVERY 1, ACTIVE 3, LET GO 2,
  DO NOT CONTACT 1.
- Contacting 8 customers. Average order value 323, so if every one came
  back once: 2584. Expected return: 3% -> 0 people, 5% -> 0, 10% -> 1
  person, 323 (Klaviyo range, scenarios only).
- Chase first: Noah Kim, check-up, 134 days ago, score 84. Follow up:
  Peter Cole, then Emma Wilson (oldest contact first). Recovery: Iris
  Chen (bad experience, no win-back offer).
- Full plan: `samples/sample_output.md`.

### Cleaning company: `samples/cleaning-customers.csv` (12 customers)

- WIN BACK NOW 5, FOLLOW UP 1, WAIT 0, RECOVERY 1, ACTIVE 3, LET GO 1,
  DO NOT CONTACT 1.
- Contacting 6 customers. Average order value 206, everyone back once:
  1236. Expected return at 10%: 1 person, 206.
- Chase first: Anna Kowalski, regular clean, 195 days ago, score 73.

### Plumbing trade: `samples/trades-customers.csv` (12 customers)

- WIN BACK NOW 5, FOLLOW UP 1, WAIT 0, RECOVERY 1, ACTIVE 3, LET GO 1,
  DO NOT CONTACT 1.
- Contacting 6 customers. Average order value 555, everyone back once:
  3330. Expected return at 10%: 1 person, 555.
- Chase first: Robert King, boiler repair, 120 days ago, score 79.
- Full plan: `samples/sample_output_trades.md`.

## Files (20)

CHANGELOG.md, LICENSE, README.md, SKILL.md, skill.yaml,
config/fixtures.json, config/winback-windows.json,
docs/compliance.md, docs/evidence.md, docs/winback-guide.md,
research-notes.md, review-notes.md, MEASUREMENTS.md,
samples/cleaning-customers.csv, samples/clinic-customers.csv,
samples/trades-customers.csv, samples/sample_output.md,
samples/sample_output_trades.md,
scripts/win_back_reactivator.py (640 lines),
tests/test_win_back_reactivator.py (479 lines, 46 tests).

## Integrity

- `scripts/win_back_reactivator.py` sha256:
  `c0b0f017897dca3de0f7d4e02797ace12a9e6edaa632a9fde9c7d9f2bee31a83`
- Standard library only. No network code: the test suite asserts the script
  source contains no socket, urllib, requests or http.client use.
- The CLI writes nothing to disk unless `--out` or `--tracking` is given
  (asserted by a test that runs it in an empty directory and checks the
  directory is still empty).
- `--tracking` refuses the input file (asserted by a test). The input CSV
  is read-only by design.
- Touch 1 never contains an offer (asserted by a test that passes
  `--offer` and checks every WIN BACK NOW draft). The offer appears only
  on follow-up drafts.

## Honest limits (also in the README)

- The skill picks who to chase and drafts the message. It does not send
  anything.
- `left_reason` is whatever the business recorded; with no reason data,
  every customer is treated as "drifted".
- The expected-return table is a scenario calculation from the business's
  own lapsed value. It is not a forecast of what this campaign will earn.
- No live CRM, email or SMS connection in v0.1.0.
- The Klaviyo 3-12% range was verified through a secondary
  (conversion.studio citing Klaviyo), not the primary Klaviyo page. The
  citation says so.
