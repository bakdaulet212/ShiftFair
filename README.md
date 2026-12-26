# ShiftFair

**Web submission.** Open [ShiftFair_Demo.ipynb](ShiftFair_Demo.ipynb) in Google Colab
and select **Runtime → Run all** to run the Python examples, automated tests
and paired evaluation without installing software. Alternatively use the commands below.

The GitHub tag `pa2` marks this delivery snapshot. The browser upload creates its
own commit. The seven preparation commits in the report and task board belong
to the included [Git bundle](history/ShiftFair.bundle). To inspect them, run
`git clone history/ShiftFair.bundle preparation` followed by
`git -C preparation log --oneline pa2`. The bundled tag points to `bc3de32`.
The web copy adds this guide, the history bundle and a self-contained notebook.
The planner, tests, inputs and original measurements are unchanged.

One local command schedules a week of volunteer duties. Python 3.10+,
standard library only. Run from the repository root. On Windows substitute
`py -3` for `python`. On Linux use `python3` if necessary.

## Reproduce the design review

```sh
python -m unittest discover -v
python check_results.py
python shiftfair.py examples/monday.json --baseline
python shiftfair.py examples/monday.json
python shiftfair.py examples/full.json --out out-first
python shiftfair.py examples/short.json
python evaluate.py out-review
```

Run separately. SHORT intentionally returns 1, so a shell set to stop on
errors would stop at the baseline. COMPLETE returns 0. Invalid input or an
existing export folder returns 2. Use fresh output names for subsequent runs.
The evaluation exits 0 when its gates pass. It can take several seconds.
The full example needs no packages, network, API keys or user records.

## A two-position example

```json
{
  "cap": 1,
  "demand": [[1,1],[0,0],[0,0],[0,0],[0,0],[0,0],[0,0]],
  "availability": {"V01":"B------","V02":"M------"}
}
```

Monday first. V01 can work either block. V02 can work only the morning.
Greedy spends V01 on the morning and misses the afternoon. The default gives:

```text
COMPLETE  filled=2/2  gaps=0  Q=2
Loads: V01=1  V02=1
Mon M  V02
Mon A  V01
```

M = morning, A = afternoon, B = either, - = unavailable. Each block lasts
two hours. One daily duty maximum. The weekly cap is shared by all volunteers.
The eight-person example fills all 38 positions. At seven people, three
positions stay open. A SHORT report is a planning aid. Review the gaps before
sharing. CSV and JSON examples are under evidence/full and evidence/short.
Keep data synthetic. The CLI does not provide access control or encryption.

## Evidence map

* [SRS and tests](docs/srs.md), [task board](docs/board.md), [schedule](docs/plan.md)
  and [risk register](docs/risks.md)
* [View descriptions](docs/architecture.md), [SVG sources and PNG exports](diagrams),
  [ADR-01](docs/adr/001-flow.md), [ADR-02](docs/adr/002-local.md)
* [Protocol](docs/protocol.md), [tests](tests/test_planner.py),
  [test log](evidence/tests.txt), [measured summary](evidence/run/summary.json),
  [360 measurements](evidence/run/observations.csv), [60 cases](evidence/run/inputs.json)
* [Supervisor record](docs/supervisor-feedback.md) and [AI log](docs/ai-log.md)

The student identified in the report is the sole project owner. No human pilot or external review is claimed.
