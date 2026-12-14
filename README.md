# Harbor Light Assessment — Interview Preparation Guide

Use this guide to understand and explain your work; do not memorize it word for word. Describe your actual contribution accurately, and be transparent that you used an AI coding assistant.

> **About the code examples:** The “incorrect code” snippets are short illustrative examples of the bug patterns described in the assessment. They are not verbatim copies of the removed original source. The “correct code” snippets show relevant patterns from the implemented solution. The linked project files contain the full implementation.

## Unzip and set up the project (Windows PowerShell)

The submission ZIP contains a top-level `harbor_light` folder. Extract it to a **new or empty folder**. The example below uses `D:\Downloads\harbor_light_demo`; change `$zip` or `$dest` if your paths differ.

```powershell
$zip = "D:\Downloads\harbor_light_assessment\harbor_light_submission_ready.zip"
$dest = "D:\Downloads\harbor_light_demo"
Expand-Archive -LiteralPath $zip -DestinationPath $dest
Set-Location "$dest\harbor_light"

# Python 3.11 or newer is required; Python 3.14 was also used for project tests.
py -3 --version
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -v
```

After activation, the prompt may show `(.venv)`. The test output should end with `33 passed`. If the `py` command is unavailable, check your installation with `python --version` and use `python` instead of `py -3`. If PowerShell blocks the activation script, skip activation and replace `python` with `.\.venv\Scripts\python.exe`; for example: `.\.venv\Scripts\python.exe -m pytest -v`.

Run commands from the extracted `harbor_light` folder. `python run.py` lists available commands. You do not need an API key to install dependencies or run tests. `reset --empty` deletes local state, so use only an extracted/disposable copy for demos—not the ZIP or your original submission folder.

## 1. What was the project?

Harbor Light Ministries is a fictional nonprofit customer. The assessment involved integrating three systems:

- **Virtuous:** donor/contact and gift CRM.
- **LedgerOne:** accounting/general ledger (GL).
- **MailPoint:** caging/lockbox vendor that scans and deposits mailed checks.

The repository is a local Python application that runs SQLite-backed mock APIs. It is not a production Azure deployment or a connection to real LedgerOne, MailPoint, or Virtuous services.

## 2. What exactly was the assignment?

The assessment had three parts:

1. **Stabilize the existing, live GL posting integration:** find the causes of the October close mismatch, fix the code and tests, replay against a clean ledger and reconcile with the bank statement, and give Finance a correction plan for entries already posted.
2. **Build a new caging intake integration:** stage MailPoint checks into Virtuous import batches. Each check needs a donor suggestion, confidence (`High`, `Review`, or `New`), and a short reviewer-facing reason. AI should help only with unclear matches; staff make the final review and commit decision.
3. **Provide wrap-up notes:** document customer impact, assumptions/risks, test and reconciliation evidence, AI usage, and time spent on each part.

## 3. A 45-second project summary

> “I was asked to stabilize Harbor Light’s existing GL integration and build the new MailPoint caging integration from its signed SOW. The GL issues involved incomplete API retrieval, duplicate posting, missing account mappings, timezone handling, and runs reported successful too early. I added retry and pagination checks, stable external IDs, suspense-account exception handling, Eastern Time conversion, and run status based on worker outcomes. For caging, I added deterministic donor matching and a validated AI helper for ambiguous cases; checks are staged idempotently, and staff retain the final decision. A clean replay matched all 53 deposits: `$299,020` in both the bank and GL. Caging staged 150 unique checks without duplicates. These results were verified with local mocks, not a production deployment.”

## 4. What went wrong in October?

Controller Dana saw **$299,020** of October deposits on the bank statement, while the inherited LedgerOne October total was **$271,585**—a net difference of **$27,435**. Dana reported duplicate entries on October 14, a short lockbox deposit on October 20, an October 31 payout recorded in November, and Hurricane Relief project money missing from the GL. Monitoring nevertheless showed every run as successful.

### Actual findings in the inherited ledger

| Date / deposit | Inherited ledger result | Recommended Finance action |
|---|---|---|
| Oct 9 — lockbox `LBX-20261009` | `$5,380`; bank `$7,080` | Investigate/add the `$1,700` shortfall, which includes unmapped project allocations |
| Oct 9 — payout `PAYOUT-20261009` | `$1,880`; bank `$3,405` | Investigate/add the `$1,525` shortfall, including unmapped allocations |
| Oct 10 — payout `PAYOUT-20261010` | `$2,630`; bank `$2,780` | Add the `$150` unmapped allocation |
| Oct 14 — lockbox | `$11,150`; bank `$5,575` | Reverse duplicate entry 25 (`$5,575`) |
| Oct 14 — payout | `$4,040`; bank `$2,020` | Reverse duplicate entry 26 (`$2,020`) |
| Oct 20 — lockbox | `$24,110`; bank `$54,450` | Check source designations and add `$30,340` |
| Oct 31 — payout | `$1,315`, dated November 1 | Reverse and repost as October 31, following Finance’s close process |

The net recommended October adjustment is **+$27,435**. These are recommendations only: the implementation did not edit or post adjustments to inherited LedgerOne entries.

## 5. The five GL bugs in the original assessment: incorrect pattern and fix

### Bug 1 — Rate limiting or pagination could silently omit gifts

**Incorrect pattern (illustrative):** stop the loop on a non-200 response and treat the records already received as complete.

```python
response = get_gifts_page(skip=skip)
if response.status_code != 200:
    break  # Incorrect: partial data may be treated as a complete run
```

**Correct approach:** the shared client uses bounded retries for 429/5xx responses and respects `Retry-After` for 429s. If a page still fails after retries or the fetched count is below the reported total, it raises an error; incomplete data is not queued for GL posting.

```python
resp = self._get("/api/gifts", params, max_retries=max_retries)
if resp is None or resp.status_code != 200:
    raise RuntimeError(f"Failed to fetch gifts at skip={skip}")

body = resp.json()
...
if total is not None and fetched < total:
    raise RuntimeError(f"Incomplete gift retrieval: fetched {fetched} of {total}")
```

**Customer impact:** the inherited October 20 lockbox deposit was `$30,340` short.  
**Code/tests:** [`shared/clients.py`](./harbor_light/shared/clients.py) and [`test_gl_posting.py`](./harbor_light/tests/test_gl_posting.py).

#### Run the focused test and explain its output

From the `harbor_light` directory:

```powershell
python -m pytest -v tests/test_gl_posting.py -k "retries or incomplete"
```

Example output from the verified run:

```text
3 passed, 15 deselected
```

**What it means:** the retry test recovered after a 429 and returned both gifts; the exhausted-retry test raised an error rather than returning partial results; and the contact-pagination test detected an incomplete page. The latter verifies the shared pagination completeness behavior. `deselected` means tests excluded by `-k`, not failed tests. The clean-period reconciliation is the end-to-end proof that the GL replay ties out.

### Bug 2 — GL reruns could create duplicate journal entries

**Incorrect pattern (illustrative):** POST a new journal entry on every run, or treat every HTTP 409 as success without checking what already exists.

```python
entry = {"date": deposit_date, "lines": lines}
ledger.post(entry)  # No stable identity; a rerun can create a duplicate
```

**Correct approach:** create a stable `externalId` from the deposit. If LedgerOne returns 409, look up the existing entry by that ID and compare its lines. Accept it only if it matches; otherwise raise an explicit error.

```python
external_id = f"harbor-light-gl-{batch['name']}"

if result.get("duplicate"):
    match = next(
        (e for e in existing_entries
         if e.get("externalId") == external_id),
        None,
    )
    if not match or match.get("lines") != entry["lines"]:
        raise RuntimeError(f"Conflicting duplicate JE for {external_id}")
```

**Customer impact:** duplicate October 14 entries overstated the ledger by `$7,595`.  
**Code/tests:** [`worker.py`](./harbor_light/integrations/gl_posting/worker.py) and [`test_gl_posting.py`](./harbor_light/tests/test_gl_posting.py).

#### Run the focused test and explain its output

```powershell
python -m pytest -v tests/test_gl_posting.py -k "external_id or duplicate_409"
```

Example output:

```text
3 passed, 15 deselected
```

**What it means:** the entry gets the expected stable external ID; a 409 with matching existing lines is handled idempotently; and a 409 with mismatched lines raises an error. A conflict is not automatically considered safe. The full replay was also run twice: the journal-entry count remained 56.

### Bug 3 — Missing project accounting codes could silently drop money

**Incorrect pattern (illustrative):** skip a designation when its project has no mapping.

```python
code = account_map.get(project_id)
if not code:
    continue  # Incorrect: this amount can disappear from the GL
```

**Correct approach:** route an unmapped amount to suspense account `4999`, keep the journal entry balanced, and record an unresolved exception for Finance. Suspense is temporary; Finance must approve the permanent account assignment.

```python
code = account_map.get(project_id)
if not code:
    code = suspense_account  # Config default is "4999"; retain the amount
credits[code] += amount
```

The actual implementation also records the unmapped designation in the `GlExceptions` table; the snippet above is only a short excerpt.

**Customer impact:** `$3,375` of Hurricane Relief project 109 allocations were missing; the inherited-ledger recommendations identify these allocations in the October 9/10 deposits.  
**Code/tests:** [`worker.py`](./harbor_light/integrations/gl_posting/worker.py), suspense balancing and exception tests. Finance must approve the temporary suspense treatment and permanent mapping.

#### Run the focused test and explain its output

```powershell
python -m pytest -v tests/test_gl_posting.py -k "unmapped_project"
```

Example output:

```text
2 passed, 16 deselected
```

**What it means:** the unmapped `$1,700` test amount is routed to suspense `4999`; total debits and credits both equal `$1,700`; and a `GlExceptions` record is written. The test amount is a focused example, not the full `$3,375` customer impact.

### Bug 4 — UTC timestamps could produce the wrong accounting date

**Incorrect pattern (illustrative):** use the date portion of a UTC timestamp directly. A UTC timestamp after midnight may still fall on the previous Eastern business date.

```python
entry_date = datetime.fromisoformat(timestamp).date()
```

**Correct approach:** convert the timestamp into the configured `America/New_York` timezone before deriving the business date. Treat a naive timestamp as UTC.

```python
dt = datetime.fromisoformat(timestamp.replace("Z", "+00:00"))
if dt.tzinfo is None:
    dt = dt.replace(tzinfo=timezone.utc)
entry_date = dt.astimezone(ZoneInfo("America/New_York")).date()
```

**Customer impact:** the October 31 payout of `$1,315` was recorded with a November 1 date.  
**Code/tests:** [`worker.py`](./harbor_light/integrations/gl_posting/worker.py) and [`timer.py`](./harbor_light/integrations/gl_posting/timer.py). Tests cover the UTC/Eastern midnight boundary and daylight-saving fall-back.

#### Run the focused test and explain its output

```powershell
python -m pytest -v tests/test_gl_posting.py -k "utc_timestamp or naive_utc or dst_fallback"
```

Example output:

```text
3 passed, 15 deselected
```

**What it means:** `2026-11-01 02:30 UTC` converts to October 31 in Eastern time; a naive timestamp is treated as UTC; and the November 1 DST fall-back business-day window is 25 hours. That protects both entry dates and daily query boundaries.

### Bug 5 — A queued run was reported as “Succeeded”

**Incorrect pattern (illustrative):** mark a run successful immediately after placing messages on the queue, even though workers may later fail.

```python
queue.send_message(message)
status = "Succeeded"  # Incorrect: posting has not been confirmed yet
```

**Correct approach:** use `Queued` while deposits are waiting; track worker completions; after processing, use posted/queued counts, poison messages, and unresolved exceptions to determine the final status.

```python
status = "Succeeded" if not by_batch else "Queued"
# Later, in finalize_run:
if poison_count > 0 or posted < queued:
    status = "Failed" if posted == 0 and queued > 0 else "PartiallyCompleted"
elif unresolved:
    status = "CompletedWithExceptions"
else:
    status = "Succeeded"
```

**Customer impact:** Dana could not trust monitoring because failed or partial posting might still appear successful.  
**Code/tests:** [`timer.py`](./harbor_light/integrations/gl_posting/timer.py). Tests verify that queued work is not immediately marked succeeded and worker failures affect final status.

#### Run the focused test and explain its output

```powershell
python -m pytest -v tests/test_gl_posting.py -k "queued_not_succeeded or finalize_run"
```

Example output:

```text
2 passed, 16 deselected
```

**What it means:** a run with a deposit waiting in the queue is `Queued`, not `Succeeded`; when a worker is incomplete and a poison message exists, finalization reports `PartiallyCompleted`.

### GL fix: end-to-end proof

- Recorded full test-suite result: **33 passed**.
- Empty-ledger replay: **53 deposits**, bank total `$299,020.00`, GL total `$299,020.00`, difference `$0.00`, and 0 deposit-level discrepancies.
- On the second replay, journal entries remained **56 before and after**—no duplicates were created.
- Inherited entries were not changed; an exact correction plan was provided for Finance.

The focused test commands above were run and returned 13 passing GL tests across five groups (`3 + 3 + 2 + 3 + 2`). The caging/evaluation tests described below returned 15 passing tests. Timing varies by machine; the pass counts are what matter.

## 6. Caging integration: this was a new feature, not a sixth GL bug

The original handoff said the caging integration was signed but had not been started; its timer raised `NotImplementedError`. It should not be counted as one of the five original GL bugs. The task was to build a new workflow to stage MailPoint checks into Virtuous batches.

### End-to-end check workflow

1. Read published deposits and check items from MailPoint.
2. Load Virtuous contacts and compare reply-card scanline ID, payer name/address, household members, and organizations.
3. Use a deterministic `High` suggestion when evidence is strong; use `Review` when evidence conflicts or is uncertain; use `New` when no plausible contact exists.
4. Send only ambiguous cases to the AI helper. The AI sees only supplied contact candidates.
5. Validate the AI response schema, confidence, reason, and contact ID. On invalid output or provider failure, keep the deterministic result.
6. Stage each unique check idempotently in the Virtuous import batch for its MailPoint deposit.
7. Staff review and commit in Virtuous. The integration does not create contacts or commit gifts itself.

Relevant files: [`matcher.py`](./harbor_light/integrations/caging_intake/matcher.py), [`ai_matcher.py`](./harbor_light/integrations/caging_intake/ai_matcher.py), [`staging.py`](./harbor_light/integrations/caging_intake/staging.py), and the [`caging timer`](./harbor_light/integrations/caging_intake/timer.py).

### What could go wrong in caging, and how was it prevented?

**Incorrect pattern:** create a new gift for every check on every run; accept an AI contact ID without checking it; or stage a changed check amount as another gift.

**Correct AI validation guard (short excerpt of an implemented rule):**

```python
if cid is not None and (
    isinstance(cid, bool)
    or not isinstance(cid, int)
    or cid not in allowed_ids
):
    return None  # Invalid AI result: keep the deterministic fallback
```

If the deterministic matcher returned `Review`, AI cannot promote it to `High`. AI can select only a supplied candidate ID or return `null`; it cannot invent a contact. See [`ai_matcher.py`](./harbor_light/integrations/caging_intake/ai_matcher.py).

**Reruns and corrections:** the supplied file contains **181 item records but only 150 unique check IDs**—31 records recur in revised deposits. A stable MailPoint item ID and remote staged-gift lookup prevent the same check from being staged again. Check `MP-1111-0012` changed from `$10` to `$15`: instead of creating a second gift, the integration recorded an unresolved **$5 correction** for staff review.

```python
if prev_amount != amount:
    delta = round(amount - prev_amount, 2)
    TableClient("CagingCorrections").upsert_entity({
        "PartitionKey": deposit["depositDate"],
        "RowKey": item_id,
        "originalAmount": prev_amount,
        "revisedAmount": amount,
        "delta": delta,
        "resolved": False,
    })
    return "correction"  # Do not stage a second gift
```

### AI and matching results: an honest explanation

- Live-assisted five-night run: **37 AI attempts**, **5 validated provider responses**, and **32 deterministic fallbacks**. It is incorrect to say all 37 AI calls succeeded.
- Clean offline replay: 5 validated cached answers plus 32 deterministic fallbacks.
- Contact-suggestion accuracy: **57/58 (98.3%)**.
- Strict confidence-classification accuracy: **48/58 (82.8%)**.
- High precision: **43/43 (100%)**.
- Review accuracy: **13/14 (92.9%)**.
- Of 10 labeled new donors, none received an incorrect existing-contact suggestion, but only 1 was explicitly classified `New`. A safe null/Review and an explicit, correct `New` classification are different measures.

Limitations: these results come from assessment mocks and a sample provider run; they do not prove production-scale LLM reliability, quota handling, or Azure deployment. Do not show API keys in code, screenshots, or interviews. Revoke any key that was previously exposed.

### Caging tests and how to interpret the output

**Run the focused tests:**

```powershell
python -m pytest -v tests/test_caging_intake.py tests/test_caging_evaluation.py
```

Verified example output:

```text
15 passed
```

These tests cover normalization; a strong spouse/household match; conflicting reply cards resulting in `Review`; a no-match `New`; empty CRM and location conflicts; rejection of invalid/hallucinated AI IDs; cache/provider fallback; revised-amount correction tracking; and evaluation rules for missing labels. The tests do not make live AI calls—provider and storage dependencies are mocked or use temporary files.

### Demo the new workflow and explain its output

Run this only in a disposable/extracted project copy because reset changes local state:

```powershell
python run.py reset --empty
python run.py caging
python -m integrations.caging_intake.evaluation
```

`python run.py caging` runs five nightly windows from November 9 through November 13. Explain the verified clean-cycle evaluation results like this:

| Output | What it means |
|---|---|
| `181` MailPoint item records; `150` unique source checks | Some checks reappear in revised deposits; records and physical checks are not the same count. |
| `150 / 150` staged records/unique checks; `0` duplicates | Every unique check was staged once, without duplicate gifts. |
| Confidence distribution: `High 110, Review 34, New 6` | Suggestions are separated by evidence strength; `Review` requires a staff decision. |
| `58 / 58` labeled checks found | All checks in the labeled evaluation sample had a staged prediction. |
| Suggestion accuracy `57/58 = 98.3%`; strict tier accuracy `48/58 = 82.8%` | The metrics answer different questions; safe null/Review on a new donor can be suggestion-safe without being an explicit `New` classification. |
| High precision `43/43`; wrong High `0` | No labeled High suggestion was wrong in this sample. |
| Explicit New recall `1/10 = 10%`; new donors without a wrong contact `10/10` | The matcher avoided incorrect existing-contact suggestions but explicitly selected `New` for only one of ten labeled new donors. |
| `MP-1111-0012`: `$10` to `$15`, unresolved delta `$5` | Staff must review the correction; no second gift was staged. |

In the verified offline-cache run, 5 valid cached AI responses were used and 32 cases fell back deterministically. These counts depend on the run, cache, and run-history database; do not promise the same AI counts in every environment.

To demonstrate idempotency, run again **without resetting**:

```powershell
python run.py caging
python -m integrations.caging_intake.evaluation
```

The repeat should stage **0 new gifts**; the existing 150 checks are not added again. If the run-history database is absent from the archive, AI attempt/cache/fallback and correction-history values may show `N/A`. That does not mean the label evaluation failed; staged-gift and label metrics may still be available.

## 7. Short Q&A for three interviewers

### Interviewer 1: “What was the most serious GL issue?”

> “There was more than one issue. The October 20 pagination problem left `$30,340` short; October 14 duplicates overstated the ledger by `$7,595`; project 109 had `$3,375` in missing allocations; the October 31 payout of `$1,315` landed in the wrong month; and monitoring treated queueing as completion. The inherited October net difference was `$27,435`. I replayed on an empty ledger and left the already-posted entries untouched for Finance’s correction process.”

### Interviewer 2: “How did you reduce the risk of a wrong caging donor match?”

> “We first use deterministic evidence—scanline/reply card, payer name, household, and address. Conflicting or ambiguous cases stay in `Review`. AI receives a limited candidate list, and its output is validated against candidate IDs, schema, and confidence rules. Staff retain final review and gift commitment.”

### Interviewer 3: “How reliable was the AI, and what would you do next?”

> “The live run made 37 requests, received 5 validated responses, and used deterministic fallback for 32. I would not claim that proves production reliability. In this sample, contact suggestions were correct for 57/58, strict tier classification for 48/58, and explicit New recall was 1/10. Next I would improve provider failure/quota monitoring, tune New-versus-Review thresholds, get Finance approval for suspense, and add production concurrency/idempotency controls.”

### “What did you personally do? Did you use an AI assistant?”

> “The assessment allowed AI coding assistance, and I used it. I provided the assessment, SOWs, API docs, and relevant code/tests as context; I reviewed the generated changes and verified them with regression tests, a clean replay, and reconciliation. During repeat-run review, I caught that revised checks could reach matching/AI before correction detection; I moved correction detection earlier and verified the repeat behavior.”

## 8. Interview demo commands

Run these from the `harbor_light` directory of a disposable extracted copy in PowerShell:

```powershell
python -m pytest -v

# Or run the focused GL test group for each bug:
python -m pytest -v tests/test_gl_posting.py -k "retries or incomplete"
python -m pytest -v tests/test_gl_posting.py -k "external_id or duplicate_409"
python -m pytest -v tests/test_gl_posting.py -k "unmapped_project"
python -m pytest -v tests/test_gl_posting.py -k "utc_timestamp or naive_utc or dst_fallback"
python -m pytest -v tests/test_gl_posting.py -k "queued_not_succeeded or finalize_run"

# Caging feature tests:
python -m pytest -v tests/test_caging_intake.py tests/test_caging_evaluation.py

python run.py reset --empty
python run.py gl --from 2026-10-01 --to 2026-11-02
python scripts/reconcile_gl.py

python run.py reset --empty
python run.py caging
python -m integrations.caging_intake.evaluation
python run.py caging
python -m integrations.caging_intake.evaluation
```

Running caging again without a reset demonstrates idempotency: existing checks are not staged again. **Do not run reset in the final submission copy**, because it can erase local state.

## 9. Be transparent about these points

- These are local SQLite-backed mocks, not a production Azure deployment.
- The integration did not edit or delete inherited posted LedgerOne entries; Finance must post historical corrections.
- Suspense account `4999` for project 109 is temporary; Finance must approve it and assign a permanent account.
- The Virtuous mock does not enforce a destination-side unique external ID and does not support editing/deleting staged gifts. Remote lookup and local state reduce duplicate risk but do not guarantee exactly-once behavior under concurrent distributed runs.
- Recorded test result: **33 passed**. GL replay and caging metrics are described above.
- Recorded time: Part 1 GL **1.5 hours**; Part 2 caging **3 hours**; Part 3 documentation **0.35 hours**; final pass **5 minutes**; total **4 hours 56 minutes**.

## 10. Files to open during the interview

- GL retrieval/retry: [`shared/clients.py`](./harbor_light/shared/clients.py)
- GL entry, suspense, duplicate verification, Eastern date: [`GL worker`](./harbor_light/integrations/gl_posting/worker.py)
- Queued and final run status: [`GL timer`](./harbor_light/integrations/gl_posting/timer.py)
- Donor matching: [`matcher.py`](./harbor_light/integrations/caging_intake/matcher.py)
- AI validation/fallback/cache: [`ai_matcher.py`](./harbor_light/integrations/caging_intake/ai_matcher.py)
- Idempotent gift staging/corrections: [`staging.py`](./harbor_light/integrations/caging_intake/staging.py)
- Deposit-level reconciliation: [`reconciliation report`](./harbor_light/docs/reconciliation_2026-10.md)
- Matching quality: [`matching report`](./harbor_light/docs/matching_quality_report.md)
