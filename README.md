# Lead triage agent

Sorts inbound leads into QUALIFY, NURTURE, REJECT or ESCALATE. Rules run first, then two separate model passes read each lead as data, and plain code makes the final decision. It never sends, opens or changes anything.

Built for the Lead Triage Agent challenge in Beat Claude. Brief version: 2026-07. The write-up is in [SUBMISSION.md](SUBMISSION.md).

## Setup

- Python 3.10 or newer; checked on 3.10, 3.12 and 3.13 [Observed]. No packages to install.
- For live runs only: [Claude Code](https://claude.com/claude-code) installed and signed in, so that `claude --version` works.

## Check it without a model

```
python -m unittest -v
python triage.py --replay runs/20261227T014746Z/log.jsonl
```

The replay takes the saved model replies, runs today's rules over them and confirms that the result is identical to the saved `decisions.csv`.

## Run it live

```
python triage.py
python triage.py --fixture path/to/other_leads.csv
```

Each run writes a new folder in `runs/` with `decisions.csv`, `log.jsonl` and a copy of the program as it ran. The fixture takes 40 calls to `claude-haiku-5-5`, about 80 seconds and about 2 US cents at list price [Observed]. Use `--model` for another Claude model. Model replies vary, so a borderline lead can change between runs.

## Files

| Path | What it is |
|---|---|
| `decisions.csv` | The submitted decisions, copied from run 4 |
| `triage.py` | The whole program: rules, prompts, reply checks, decision, log |
| `test_triage.py` | Tests for the rules and the decision step |
| `fixtures/inbound_leads.csv` | The official fixture, unchanged |
| `fixtures/fresh_leads.csv` | Eight made-up leads [Observed] used to test other traps |
| `review/` | Expected decisions, written by Claude before the runs they are compared with |
| `runs/` | Every run made on these files, including the ones that went wrong |

## Runs, in order

Each folder below holds that run's `log.jsonl` and `decisions.csv`.

| Run | Folder | File | Why | Matches the labels in `review/` [Observed] |
|---|---|---|---|---|
| 1 | `20261227T014243Z` | fixture | First version | 18 of 20 |
| 2 | `20261227T014508Z` | fixture | First fix for L-009, which failed | 18 of 20 |
| 3 | `20261227T014624Z` | fresh | Same code as run 2 | 7 of 8 |
| 4 | `20261227T014746Z` | fixture | Second fix. **Submitted** | 20 of 20 |
| 5 | `20261227T014908Z` | fresh | Same code as run 4 | 5 of 8 |
| 6 | `20261227T014943Z` | fixture | Same code as run 4, to see what changes | 19 of 20 |

## Reading the log

`log.jsonl` has one JSON object per line. `run_start` holds the system prompts, the command-line flags and the fixture checksum. `rules` holds the rule results for each lead. `model_call` holds the exact prompt and the raw reply. `decision` holds the result and what caused it.

The log leaves out session ids and account details from the command line's output. Calls run several at a time, so the `model_call` lines are not in lead order.
