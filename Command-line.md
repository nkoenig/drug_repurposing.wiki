# Command line

`dr` does everything the Evidence Console does, plus the benchmark. This page covers everyday use. `dr --help` and `dr <command> --help` describe every option.

## Where to run it

`dr` reads and writes relative to the folder you run it from:

- the cache defaults to `./.dr-cache`,
- case files are paths you give it.

So run it from one consistent folder (your workspace is a good choice), or pass `--cache <folder>`.

## Running a case

```
dr layer3 run my_case.yaml
```

This runs all three stages and prints two lists: drugs **emitted** (all four pieces of evidence) and drugs **withheld** (each with what is missing). To stop earlier:

```
dr layer1 run my_case.yaml     # only: which related genes qualify, and how they rank
dr layer2 run my_case.yaml     # also: which compounds act on them
```

## Options that change what a run uses

These go **before** the command and work with any command.

| Option | What it does |
|---|---|
| `--source <id>` | Use a file from your data library. See [[Data files]] |
| `--structures <folder>` | Score how alike proteins' shapes are. Needs Foldseek |
| `--redundancy <file>` | Use a paralog screen table |
| `--ema <file>` | Check EU approvals as well as US |
| `--no-curated` | A blind test: hide the team's hand-entered measurements |
| `--store <file>` | Record this run so it can be searched later |
| `--survey` (with `--reader`, `--survey-fetch`, `--survey-min-papers`) | Survey the literature inside the run. See [[Literature survey]] |
| `--cache <folder>` | Keep saved answers somewhere else |
| `--format json` or `--format csv` | Machine-readable output instead of a table |

A result you plan to quote should be run with `--structures` and a paralog screen. Without them two of the seven scores for related genes go unscored, and every score is a wider range than it needs to be.

Example:

```
dr --structures data/structures \
   --redundancy data/benchmark/flister2024/h1299_paralog_gi.tsv \
   --ema data/ema/ema_medicines.xlsx \
   layer3 run my_case.yaml
```

## Saving output

```
dr --format json layer3 run my_case.yaml > result.json
dr --format csv  layer3 run my_case.yaml > result.csv
```

Progress and notes go to the error stream, so a redirected file holds only the result.

## Recording and searching runs

```
dr --store evidence.sqlite layer3 run my_case.yaml     # record the run
dr --store evidence.sqlite store runs                  # list recorded runs
dr --store evidence.sqlite store compound metformin    # every candidate naming a compound
dr --store evidence.sqlite store gene ADSS2            # ... a gene, under any name it has had
dr --store evidence.sqlite store pmid 36058289         # ... resting on a paper
dr --store evidence.sqlite store disclosure            # what the file holds about patients
```

A search never creates a store. A mistyped path is an error, not "nothing recorded".

**Run `store disclosure` before sharing a store file.** It holds every recorded case in full.

## Other useful commands

```
dr layer3 direction Clozapine --disease "CDKL5 epilepsy" --target CDKL5   # one drug's label against one condition
dr data list                                                              # your data library
dr literature search CDKL5                                                # papers on a gene
dr rank weights                                                           # the weights behind every score
```

## The saved answers (the cache)

Every answer from a public database is saved under `<cache>/<source>/<date>/`. Same day: reused. Later day: asked again, because the source may have changed.

This is why:

- a second run the same day is fast,
- two runs are comparable only if they used the same day's answers,
- a run from months ago can still be audited: the answers it saw are on disk.

Do not edit files in the cache. Deleting it is safe and only costs time.
