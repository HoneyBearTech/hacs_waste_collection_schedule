# Plan: port the Hastings and Karlsruhe fixes to release/3.0.0

**What Sean asked for:** "yes, port both fixes to 3.0"

This plan stays on the fork and is never sent to the original project. The maintainer asked on upstream #8238 and #8239 for the same fixes on `release/3.0.0`.

## What we found
- **Hastings, NZ (#8235):** 3.0 still shows every rubbish and recycling date on a Monday. The bug is in the shared Hastings calendar code (`service/HastingsCollectionCalendar.py`, line 101). Checked live today: all three test addresses give Monday-only dates.
- **Hastings, the "200 Heretaunga Street East" address:** the council's search also finds "1200 Heretaunga Street East", so 3.0 stops with "address is ambiguous". The suggestions it offers don't work when typed back in, so people at that address have no way to set it up. Our 2.x fix picks the exact match; 3.0 needs the same.
- **Karlsruhe, DE (#8222):** 3.0 still asks for the old per-year calendar page (`akal_2026.php`), which no longer answers. All five test addresses fail live today; the new address (`akal.php`) works.
- 3.0 tests each source against saved copies of the council's answers ("recordings") instead of the live site. Karlsruhe's recordings point at the old address, so they must be recorded again. A counter in `tests/test_offline_fixtures.py` must then go down by exactly the number of new, fully pinned recordings.

## What we'll change
Both changes start from the original project's latest `release/3.0.0` and become two separate pull requests there, one per council, as the project's guidelines ask.

1. **Hastings weekday.** In `service/HastingsCollectionCalendar.py`, turn the day name the council sends ("THURSDAY") into the right weekday with the project's own day-name helper (`recurrence.weekday`), and show a clear error for a day name it doesn't know.
   *Checked by:* a live run of the Hastings test addresses showing the council's real days (not all Mondays), and a look at the dates the saved recordings now give.
2. **Hastings exact address.** In the same file, when the search returns several addresses, keep the one that matches what the user typed exactly. If there isn't exactly one, show the existing "ambiguous address" error. In `source/hastingsdc_govt_nz.py`, move "200 Heretaunga Street East" from the error tests (`ERROR_TEST_CASES`, which then goes away) to the normal tests (`TEST_CASES`), delete its error recording (`_error_ambiguous_heretaunga_address.json`) and record a normal one.
   *Checked by:* that address returns dates live and from its new recording; the other three addresses unchanged.
3. **Small tests for the shared Hastings code.** Add a few tests to `tests/test_source_components.py` (where the project keeps such tests for shared code), using made-up council answers instead of the live site: the right weekday comes out, the exact address is picked, a truly ambiguous address still gives the "ambiguous" error, and an unknown day name gives a clear error. No separate per-source test file.
   *Checked by:* the new tests pass, and the weekday test fails on today's code.
4. **Karlsruhe address.** In `source/karlsruhe_de.py`, use the new `akal.php` address and try only the two council servers (no more year loop), removing the code that only the year loop used. Update the explanation at the top of the file (its `DESCRIPTION` stays the same). Record all five test addresses again with the project's recording tool, confirm all five recordings were written (the tool skips an address that returns no dates), and lower `UNPINNED_INTERACTIONS` in `tests/test_offline_fixtures.py` to the value the test reports (expected 2084 to 2079). `FALLBACK_BUDGET` stays as it is.
   *Checked by:* all five addresses return dates live and from the new recordings.
5. **Whole-project checks** on the branch, as the project's CI runs them: the offline recordings test (full run, so the counters are checked), the other tests (`pytest -m "not live"`), format and lint (`ruff`, `pre-commit` on the changed files), the generated-files check, and the package build and import smoke test. No generated files (README, sources.json, doc pages) and no CHANGELOG edits.
6. **Getting it upstream (after your final approval):** I bring the fork's `release/3.0.0` branch in line with the original project's `release/3.0.0`, then put each fix on its own clean branch from it. Steps 1-3 go on the Hastings branch, step 4 on the Karlsruhe branch. I run the step 5 checks again on **each** branch before pushing. You get one pre-filled link per fix that opens a pull request **into `release/3.0.0`** from your account, using the project's pull request template. Each description says it ports #8238 or #8239. You then reply on #8238 and #8239 with the new links.

To make this plan's PR readable, the fork gets a copy of the original project's `release/3.0.0` branch (an exact mirror, nothing of ours on it), and this PR targets it.

## Who's on it
Researcher (done), Engineer, QA, Security Officer, Auditor; an independent plan review before this PR and a plain-English check before the final report.

## Risks
- Council websites change: the recordings capture today's answers, and Karlsruhe publishes only a few weeks ahead at the moment.
- If another change lands on `release/3.0.0` before ours, the recording counter may need adjusting again (a one-line change).
- If Karlsruhe returns no dates for an address on the day we record, that recording is missing and the project's tests fail; we would tell you rather than drop the address.
- The maintainer may still prefer different wording or structure; we'll follow their review.

## Out of scope
- Other Hastings sources (the UK ones are unrelated) and the Wanneroo, AWIDO fixes (already in 3.0).
- Better suggestions for genuinely ambiguous Hastings addresses (an older problem, separate from this port).
- Anything on `master`: #8238 and #8239 stay as they are.

This PR is never merged; close it once the two upstream pull requests are open.
