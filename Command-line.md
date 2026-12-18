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

This runs all three stages and sorts **every** record it considered into one of four lists, each record labelled with how far to trust it:

| List | What it means | What to do with it |
|---|---|---|
| **reachable** | The evidence is there, and the drug's peak blood level reaches the amount that worked | A candidate for further validation |
| **delivery gap** | The evidence is there and the dose does not reach | Dose, formulation, or another drug on the same pathway |
| **unresolved** | Something is missing, and the record names the measurement that would settle it | Get that measurement |
| **rejected** | Ruled out — not an approved drug, a failed safety check, or a measurement pointing the wrong way | Nothing, unless new data appears |

Nothing is hidden from these lists. A record that is not an approved drug, or whose safety check failed, appears with that said on it rather than being dropped. The older **emitted** and **withheld** lists are still printed underneath and are what the benchmark and the recorded history read.

To stop earlier:

```
dr layer1 run my_case.yaml     # only: which related genes qualify, and how they rank
dr layer2 run my_case.yaml     # also: which compounds act on them
```

## Options that change what a run uses

These go **before** the command and work with any command.

Most of what used to need switching on is now on by default. The options that
turn something **off** are named `--no-…`, and a run always prints on its error
stream which of them applied.

| Option | What it does |
|---|---|
| `--source <id>` | Use a file from your data library. See [[Data files]] |
| `--screens <file>` | Use a file of direct compound-on-gene measurements |
| `--redundancy <file>` | Use your own paralog screen table instead of the built-in one |
| `--ema <file>` | Use a saved EU medicines report instead of downloading one |
| `--store <file>` | Record this run so it can be searched later |
| `--reader <name>` | Read papers with another model instead of the built-in one |
| `--transfer-threshold <n>` | Allow tumour-line evidence for tissue context, above this weight |
| `--cache <folder>` | Keep saved answers somewhere else |
| `--format json` or `--format csv` | Machine-readable output instead of a table |

| Turning something off | What you lose |
|---|---|
| `--no-literature` | Papers are not read at all, so no drug can get an amount from one |
| `--no-exposure` | No blood level is looked up, so no record can be **reachable** |
| `--no-ema` | EU approvals are not checked, so a drug approved only outside the US stays unresolved |
| `--no-redundancy` | One of the seven scores for related genes goes unscored, and every score is a wider range |

Comparing protein shapes is built in and always runs — there is no option for
it and nothing to install. It can still go unscored for a protein that has no
predicted structure to download: RYR1 is one, and the run says so rather than
scoring it as a poor match.

**Every run is a blind test now.** The team's own hand-entered measurements —
the screen row and the two paper readings this project typed in by hand — are
shipped as a record of what it measured and **no run reads them**. There is no
option to include them. A run says so on its error stream. If you have a
measurement you want a run to use, put it in a file and name it with
`--screens`, or add it to your data library.

Example:

```
dr --redundancy data/benchmark/flister2024/h1299_paralog_gi.tsv \
   --store evidence.sqlite \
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
