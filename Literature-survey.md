# Literature survey

A literature survey lists the papers on a gene and shows what each one reports, piece by piece. It answers a different question from a normal run:

- **A normal run** asks: which approved drug raises a gene that could stand in for the broken one?
- **A survey** asks: what do the papers on this gene say was tried, and what happened?

A survey is for **reading**. It points you at papers. It does not decide anything on its own.

## What it does

1. **Lists the papers.** It asks Europe PMC for every paper that names the gene, by every name the gene has carried. You can add the disease name. This step uses no model and is quick.
2. **Fetches the open-access ones.** For a paper whose full text is free to read, it fetches the text, each table, each figure with its legend, and supplementary spreadsheets. A paper that is not open access is listed, with only what the search returned.
3. **A model reads each piece.** A signed-in AI model (Claude Code) is shown one piece at a time and asked what was tested, in what system, and what happened.
4. **The tool checks each finding against the piece.** A finding from text is kept only if its quote is really in the text. A finding from a table is kept only if the cell is really in the table, and the number shown is taken from the table itself, never from the model. A finding read off a figure image alone is kept but labelled as checked against nothing.

## Using it in the console

### On its own: the Literature screen

Open **Literature**, type a gene (and optionally a disease), and list the papers. You get an overview table of papers. Open one to see its page: the text, tables, figure images, what was found in each, and any files that could not be read, with the reason.

You can ask the model to read a single piece from a paper's page. What it is sent is that piece: the text, the table, or the figure image with its legend.

### Inside a run

At the wizard's Evidence step, turn on **Literature survey** and set:

| Setting | What it means | How to set it |
|---|---|---|
| **Papers fetched** | How many papers to fetch and read. Every fetched paper is read | Start small (5 to 20). Each paper has many pieces and each piece is one question to the model, so this is what decides how long the run takes |
| **Model that reads them** | The signed-in model that does the reading | Sign in on the **Models** screen first. The wizard will not let you continue without one |
| **Papers that must report an improvement** | How many separate papers must report a drug helping before the run reports that drug as a result | There is no default. Left at **0, nothing is reported as a result**; drugs are listed as leads only. At 1, a single paper is enough |

The run's **Literature** tab then shows what was found. See [[Reading the results]].

## How a drug becomes a result on this route

A drug mentioned in the papers is reported as a result only when all of these hold:

- enough papers report it improving a model of the disease (the number you set),
- the system in those papers really was a model of this disease,
- the tissue matches,
- the drug's label does not warn against the condition,
- it is an approved drug.

Otherwise it is listed as a **lead**, saying which of these it is short of.

These results are kept **apart** from the normal run's candidates. Any count of "drugs reported" should say which route it came from.

## How far to trust it

**The model's accuracy at reading papers this way has not been measured.** Every result on this route says so. In practice:

- **Open the paper.** Every finding links to its paper and names the piece it came from. Read it before relying on it.
- **With the number set to 1, one misread paper can put a drug in the results.** A higher number is safer and reports less.
- **"Improved" in a model is not "improved" in a patient.** Cells and mice are not people.
- **Papers not read say nothing.** If a survey fetched 20 of 800 papers, the other 780 were not examined. A drug missing from the survey is not a drug the literature rules out.
- **A paper the model could not get through is listed**, with the reason. It is never silently skipped.
- **Expect noise in the leads.** The model lists everything a paper tested, including salts, buffers and lab reagents. Those appear under leads that are not approved drugs.

## From a terminal

```
dr literature search CDKL5 --disease "CDKL5 deficiency disorder"   # list the papers
dr literature fetch cdkl5 --paper 33888873                         # fetch one paper's pieces
dr literature show cdkl5 33888873                                  # show a paper
dr literature compounds cdkl5                                      # everything named, by compound
```

Inside a run, reading the literature is **on by default**:

```
dr layer3 run my_case.yaml                                         # reads papers
dr --literature-fetch 5 --literature-min-papers 2 layer3 run my_case.yaml
dr --no-literature layer3 run my_case.yaml                         # does not
```

## What it costs

Each piece of each paper is one question. A paper commonly has ten or more
pieces, so 20 papers can mean several hundred questions and a long run. Pieces
already read are remembered and not asked again.

By default the questions go to an open model running **on your own computer**,
so they cost nothing and need no account; the first run downloads the model
once, about 17 GB. With `--reader` you can send them to your own signed-in
Claude Code or Codex account instead, which is faster on a machine with no
graphics card and is billed to that account.
