# Hypothesis ledger

How to investigate a bug, a bisect or a firmware question without going in circles: form one guess, test it once, write down what happened, then decide.

Adapted from the [hypothesis-debugging skill](https://github.com/ioma8/hypothesis-debugging) by ioma8 (MIT, (c) ioma8). Shortened and reworded for this repo; the ledger columns are changed.

## The loop

1. **Read to understand.** Read the code, logs, tests and config to learn what should happen and what does happen. You are not hunting for the bug yet. If you spot a suspect, keep it for step 2.
2. **Form ONE hypothesis.** One specific guess about why the two differ. It must be testable ("the loader rewrites the UUID bytes", not "the firmware is odd") and supported by something you have seen.
3. **Record it.** Add a row to the ledger before testing: the hypothesis and the test, conclusion `pending`.
4. **Run ONE surgical test.** One probe, one log line, one boot, one change. If a test touches two hypotheses you cannot tell which one the result belongs to.
5. **Record the result.** Fill in the conclusion and the evidence link.
6. **Decide.** Root cause proved? Stop and report it. Otherwise go back to step 1 with what you just learned.

Do not change code before step 3. Do not skip the ledger because a test is quick.

## Ledgers

A ledger is a CSV file at `docs/agents/ledgers/<investigation>.csv`, one per investigation. Columns:

```
id,hypothesis,test,conclusion,evidence,machine_firmware,date
```

| Column | What goes in it |
| --- | --- |
| `id` | `H1`, `H2`, ... never reused |
| `hypothesis` | the guess, one sentence |
| `test` | the one test, and once run, what it showed (quote numbers exactly) |
| `conclusion` | `pending`, `proved`, `disproved` or `need-more-info` |
| `evidence` | a link: issue comment URL, lab job id or commit sha. Required for anything but `pending` rows that have no result yet |
| `machine_firmware` | the machine and firmware the result holds for, e.g. `J514S cd05 14.7 stub` |
| `date` | `YYYY-MM-DD` of the result |

Conclusions:

- `proved`: the evidence confirms it.
- `disproved`: the evidence rules it out.
- `need-more-info`: the test was inconclusive; say in `test` what is missing.
- `pending`: not tested yet, or tested and no result is posted.

**Disproved rows stay.** They stop the next person repeating the test, and a ruled-out idea is progress. When a result changes, add a new row that points at the old one; do not edit history away.

Use proper CSV quoting (double any `"` inside a quoted cell). Keep a result to the machine and firmware it was measured on; do not widen it.

## Common mistakes

- Testing two things in one boot.
- A vague hypothesis that no single test can settle.
- Writing the row after the test, from memory.
- Dropping disproved rows.
- Calling an observation ("I see the odd line at foo.rs:33") a hypothesis. Still say why it happens, and test that.

## License notice

The loop above is adapted from ioma8/hypothesis-debugging, used under the MIT license:

```
MIT License

Copyright (c) 2026 Jakub Kolcar (GitHub: ioma8)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
