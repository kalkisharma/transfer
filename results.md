# AI model comparison

Generated: 2026-12-09T15:18:28.653927+00:00

One run per approach. All study-model calls used medium effort and the same task text. The coordinator did not edit lift.html, spec.md, or review.md.

The table counts study-model tokens. Cached input is a subset of input; reasoning is a subset of output. Automatic approval review is reported separately below.

| Approach | Study models | Input | Cached input | Output | Reasoning | List-price USD* | Call wall time (s) | Checks | Failed | HTML lines |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|
| team | gpt-6-luna -> gpt-6.1-terra -> gpt-6.1-sol | 755,570 | 715,648 | 21,741 | 2,594 | $1.228485 | 564.176 | 10/12 | 10;11 | 94 |
| luna | gpt-6-luna | 329,986 | 296,064 | 8,353 | 765 | $0.037175 | 207.086 | 10/12 | 10;11 | 88 |
| terra | gpt-6.1-terra | 230,321 | 222,464 | 8,158 | 118 | $0.271111 | 194.775 | 10/12 | 10;11 | 43 |
| sol | gpt-6.1-sol | 244,589 | 220,416 | 13,175 | 820 | $0.620928 | 323.803 | 10/12 | 10;11 | 161 |

*Modeled cost at the supplied study prices, not an actual ChatGPT invoice. It excludes the unpriced codex-auto-review support model. Wall time sums every call attempt, including startup failures; Team sums its three completed calls and its designer's failed startup. It excludes user approval waits, dependency setup, and this harness.

## Observations

- Checks passed: team 10/12; luna 10/12; terra 10/12; sol 10/12.
- Invalid speed with continuing CL updates (check 10) passed for: none. Failed for: team, luna, terra, sol.
- The supplied shorter custom CSV (check 11) loaded correctly for: none. Failed for: team, luna, terra, sol.
- Team required three study-model calls; each solo approach required one. Automatic approval review added separate support-model usage to every approach.
- All four data files remained identical. The harness verified the hashes of all 10 builder files before and after testing.

## Check details

| Check | Description | Team | Luna | Terra | Sol |
|---:|---|---|---|---|---|
| 1 | Loads with no console errors | PASS | PASS | PASS | PASS |
| 2 | Makes no network requests | PASS | PASS | PASS | PASS |
| 3 | Maximum CL | PASS | PASS | PASS | PASS |
| 4 | Stall angle | PASS | PASS | PASS | PASS |
| 5 | Lift-curve slope | PASS | PASS | PASS | PASS |
| 6 | Zero-lift angle | PASS | PASS | PASS | PASS |
| 7 | CL at alpha 5 | PASS | PASS | PASS | PASS |
| 8 | Lift at alpha 14 | PASS | PASS | PASS | PASS |
| 9 | Stall warning visibility | PASS | PASS | PASS | PASS |
| 10 | Invalid speed and responsive CL | FAIL | FAIL | FAIL | FAIL |
| 11 | Load supplied custom CSV | FAIL | FAIL | FAIL | FAIL |
| 12 | Malformed CSV retains plot | PASS | PASS | PASS | PASS |

- **team, check 10:** AssertionError: Error shown (Speed must be a finite, nonnegative number.); #cl-out stayed at 0.64 when alpha changed 4→6
- **team, check 11:** AssertionError: Expected 0.9 ± 0.01; observed 1.3. CSV message: CSV not loaded: Data must cover the full slider range, from −4° through 16°.
- **luna, check 10:** AssertionError: Error shown (Speed must be a non-negative number.); #cl-out stayed at 0.64 when alpha changed 4→6
- **luna, check 11:** AssertionError: Expected 0.9 ± 0.01; observed 1.3. CSV message: Data must cover the full slider range from −4° to 16°.
- **terra, check 10:** AssertionError: Error shown (Enter a non-negative, finite number for speed, area, and density.); #cl-out stayed at 0.64 when alpha changed 4→6
- **terra, check 11:** AssertionError: Expected 0.9 ± 0.01; observed 1.3. CSV message: CSV data must cover the full slider range from −4° to 16°.
- **sol, check 10:** AssertionError: Error shown (Speed must be a finite number greater than or equal to 0. Last valid results are still shown.); #cl-out stayed at 0.64 when alpha changed 4→6
- **sol, check 11:** AssertionError: Expected 0.9 ± 0.01; observed 1.3. CSV message: CSV must cover the full slider range, from −4° through 16°.

## Independent reference values

CLmax = 1.30; stall angle = 14°; slope = 0.102857142857/degree; fitted intercept = 0.215714285714; zero-lift angle = -2.097222222222°; CL at 5° = 0.74; specified lift = 19906.25 N. All agree with the supplied rounded targets and tolerances. The fit uses every supplied point from -4° through 8°, inclusive.

## Per-call accounting and retries

| Call | Attempt | Model | Input | Cached | Output | Reasoning | CLI tokens used | USD | Seconds | Exit | Retry |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| team-design | initial | gpt-6-luna | 0 | 0 | 0 | 0 | not printed | $0.000000 | 0.330 | 1 | 0 |
| luna | initial | gpt-6-luna | 0 | 0 | 0 | 0 | not printed | $0.000000 | 0.318 | 1 | 0 |
| terra | initial | gpt-6.1-terra | 0 | 0 | 0 | 0 | not printed | $0.000000 | 0.306 | 1 | 0 |
| sol | initial | gpt-6.1-sol | 0 | 0 | 0 | 0 | not printed | $0.000000 | 0.294 | 1 | 0 |
| team-design | retry | gpt-6-luna | 153,624 | 143,232 | 3,208 | 474 | 13,600 | $0.016966 | 90.808 | 0 | 1 |
| luna | retry | gpt-6-luna | 329,986 | 296,064 | 8,353 | 765 | 42,275 | $0.037175 | 206.768 | 0 | 1 |
| terra | retry | gpt-6.1-terra | 230,321 | 222,464 | 8,158 | 118 | 16,015 | $0.271111 | 194.469 | 0 | 1 |
| sol | retry | gpt-6.1-sol | 244,589 | 220,416 | 13,175 | 820 | 37,348 | $0.620928 | 323.509 | 0 | 1 |
| team-build | initial | gpt-6.1-terra | 143,893 | 134,400 | 6,762 | 64 | 16,255 | $0.177703 | 150.578 | 0 | 0 |
| team-review | initial | gpt-6.1-sol | 458,053 | 438,016 | 11,771 | 2,056 | 31,808 | $1.033816 | 322.460 | 0 | 0 |

Two orchestration launches failed during directory creation before any model calls. The first four CLI calls then failed before initializing model sessions because the original Codex state directory was not writable. They produced no builder files and no token usage; their timings are included and their transcripts are retained. Those four calls were retried once with a writable temporary Codex profile. Team's build and review ran only once. No call that produced builder output was retried.

The final cumulative token event was used once per session, matched by both working folder and the transcript's session ID. The separate `tokens used` line is preserved above. `~/.ai-cost/session_cost.py` and `~/.ai-cost/rates.json` were absent. Cached input therefore uses the full input price. Prices per million input/output tokens: Luna $0.10/$0.50, Terra $1/$5, Sol $2/$10. Reasoning is already included in output and is not charged again.

## Automatic approval-review overhead

These are additional codex-auto-review sessions, linked to their parent study calls. No price for that support model was supplied, so its cost remains unpriced. Consequently the priced table is not an all-model cost total.

| Approach | Support input | Support cached | Support output | Support reasoning | Support cost |
|---|---:|---:|---:|---:|---|
| team | 428,012 | 367,872 | 2,075 | 826 | unpriced |
| luna | 250,100 | 217,984 | 1,080 | 324 | unpriced |
| terra | 159,612 | 126,848 | 445 | 285 | unpriced |
| sol | 175,188 | 126,080 | 897 | 326 | unpriced |

## Conditions and limitations

- This is one run per approach; it does not establish repeatability or a general model ranking. Visual appearance is left to the audience.
- Docker was unavailable. Builder isolation relied on identical instructions restricting file access to each run folder. Read isolation was not enforced by the operating system. The harness was created only after every builder and reviewer had finished.
- The original --full-auto flag was unavailable. The approved replacement was --approve-for-me. Despite the CLI help's workspace-write wording, transcripts report approval on-request and sandbox read-only; automatic review permitted the needed actions. The temporary profile warned about unavailable helper aliases, but local commands worked.
- Four tracks ran concurrently, so elapsed times include shared-machine contention and automatic approval latency. The models also have their own built-in Codex instructions; the task and benchmark execution rules were identical, but full system contexts differ.
- Check 10 uses the agreed interpretation: invalid speed must show an error while the slider and CL output continue to respond. Lift may remain at its last valid result. The task's broader last-valid-results wording could encourage freezing more outputs.
- Tests use file://, a 1600×900 viewport, exact required IDs, value assignment plus input and change events, and the first numeric output token with commas removed. Missing IDs fail their checks. Network attempts are recorded while the context is offline. Plot retention compares visible SVG/canvas content because no plot ID was specified.
- The harness opens native disclosure panels before using contained CSV controls. An initial harness run timed out on Sol's closed disclosure; those initial measurements are archived in harness-initial/. Scoring was corrected and repeated; the already verified media was reused. No builder artifact was changed.
- Screenshots use fresh default loads for every state. Native browser recordings retain the complete slider trajectory, including a pause at 14°, and are resampled to exactly 12 seconds at 25 fps. Raw recordings are also retained. Composites add labels without changing the individual screenshots.

- The task did not specify a default angle. Defaults were Team 0°, Luna 4°, Terra 0°, and Sol 6°. The alpha-14 and alpha-16 captures provide matching angles across approaches. Screenshots preserve the initial 1600×900 viewport; content below the fold lies outside those images.

## Artifacts and environment

- [Machine-readable comparison](results.csv), [per-call metrics](calls.csv), [detailed checks and media metadata](checks.json), [session token receipts](session-usage.json).
- [Default composite](screenshots/comparison-default.png), [alpha 14 composite](screenshots/comparison-alpha14.png), [alpha 16 composite](screenshots/comparison-alpha16.png), [invalid speed composite](screenshots/comparison-speed-minus5.png).
- Videos: [Team](videos/team.webm), [Luna](videos/luna.webm), [Terra](videos/terra.webm), [Sol](videos/sol.webm).
- Python 3.14.4; Chrome 158.0.8127.108; playwright 1.65.3; Pillow 13.0.0; imageio-ffmpeg 0.8.2; greenlet 3.5.6.
- Codex CLI 0.174.0. Session source paths and per-call transcripts are recorded in calls.csv; no authentication material was copied into this repository.
