# Data files

A run works with no data files at all. Each file you add switches on one more check or score. This page says what each is, how to add it, and how to structure a table of your own.

## Where data lives

| Place | What it is | Do you manage it? |
|---|---|---|
| **Workspace folder** | The folder you chose on first launch | You choose it |
| `.dr-cache/` inside it | Saved answers from public databases, filed by source and date | No. Leave it alone; deleting it only makes the next run slow |
| `.dr-console/` inside it | Run history, typed-in cases, literature surveys | No |
| `cases/` inside it | Case files offered in the wizard | Yes, optional |
| **Your data files** | Anywhere on your computer | Yes |

Your data files **stay where they are**. The tool does not copy them. It remembers each file by a fingerprint of its contents, so:

- renaming or moving a file is fine (you may be asked to point at its new place);
- if a file's contents change, the tool notices and tells you, and a recorded run still says exactly which contents it used.

## Adding a file

In the Evidence Console, open **Data** and add the file. The tool looks inside it and works out what it is; the file's name does not matter. From a terminal:

```
dr data inspect <file>     # say what the file is, without adding it
dr data add <file>         # add it
dr data list               # what the library holds
```

Once added, a file can be chosen at the wizard's Evidence step, or given to a command-line run with `--source <id>`.

## The files the tool knows

| File | What it adds to a run | Where it comes from |
|---|---|---|
| **Paralog screen** | One of the seven scores for related genes: whether lab screens show the two genes covering for each other | A published double-knockout screen (Flister 2024, or Dede 2020), as a table |
| **Protein structures folder** | Another of the seven scores: how alike the two proteins' shapes are. Needs Foldseek installed | Any empty folder. The tool downloads the structures into it |
| **EMA medicines report** | Whether a drug is approved in the EU. Without it, a drug with no US label is "not resolved", which is not the same as "not approved" | The European Medicines Agency's medicines report, an Excel file |
| **L1000 cell-line table** and **L1000 gene table** | Lets gene-expression evidence from tumour cell lines be considered for the tissue check | The L1000 dataset's public description files |
| **Compound measurement file** | Your own measurements, already in the tool's own layout | Written by hand; see below |
| **A table in your own layout** | Your own measurements, read through a mapping | Your lab's spreadsheet; see below |

A file in the wrong role is refused, and so is a file whose contents no longer match what a recorded run names.

## Your own measurements

If your lab has measured how compounds change genes, the tool can use it. This is the only kind of evidence that can fill **slot 2** (how much a drug moves the target) for a new case.

### What the table must hold

One row per measurement. A CSV, TSV or Excel file. At minimum these columns, under any names:

| Column | Holds |
|---|---|
| Compound | The compound's name |
| Gene | The gene measured, as a symbol (`CDKL2`) or an NCBI gene number (`8999`) |
| Effect | **A fold change, or a log2 fold change.** Nothing else |

Optional column: an adjusted p-value.

**The effect must be a fold change.** A z-score, a rank, an enrichment score or a p-value is not an amount, and the tool will not accept one as an effect. If your table only has those, it cannot fill slot 2.

Example:

```
cmpd_name,gene,fold,padj
CompoundA,GENE1,2.1,0.01
CompoundB,GENE1,0.9,0.60
```

### What you must state about the experiment

A table rarely says how the experiment was done, and the tool will not guess. When you add a table you state, once for the whole file:

| You state | Why |
|---|---|
| **What was measured**: RNA (`transcript`), `protein`, both, or enzyme `activity` | "2-fold" means different things for each. If you leave it unspecified, the rows are kept but cannot fill slot 2 |
| **The cell model**, in words | Shown with every result that rests on the table |
| **The tissue(s)** the cells represent | Needed for the tissue check |
| **Dose** and **time point**, if one applies to the whole file | Reported with the result |
| **How to cite it** | Shown as the source |

This description is called a **mapping**. It is a small file the tool writes for you.

### Adding the table

**In the console:** open **Data**, add the table, and the app shows you each column and what it seems to hold. Choose the compound, gene and effect columns, fill in the statements above, and press the check. The app shows what it read **and every row it could not read, with the reason**. Fix and re-check until you are satisfied, then add it.

If a model is signed in, the app can **propose** the mapping. It is shown the column names and about 20 rows, or names and types only if the file may hold patient information. Its proposal is a draft for you to complete and check. It never writes a value.

**From a terminal:**

```
dr data inspect my_table.csv                           # what each column holds
dr data propose my_table.csv                           # what a model would be shown; sends nothing
dr data check my_table.csv --mapping my_mapping.yaml   # read it, list every unread row
dr data add my_table.csv --mapping my_mapping.yaml     # add it
```

A mapping file looks like this:

```yaml
compound: cmpd_name
gene: gene
gene_naming: symbol
effect: fold
effect_unit: fold_change
padj: padj
measurand: transcript
cell_model: Example neurons
tissues:
  - brain
dose: "10 uM"
citation: Example screen, unpublished
as_of: 2026-11-22T00:00:00Z
proposed_by:
  by: person
```

### On trial

A newly added table is marked **on trial**, and every run that uses it is marked too, so a result resting on a new table is never mistaken for one resting on settled data. When you are satisfied the table is being read correctly, accept it (**Data** screen, or `dr data accept`).

You can also add a file as **held**: listed in the library, used by nothing.

### What can go wrong

| What you see | Meaning |
|---|---|
| Rows listed as unread | The reason is given beside each row, for example a cell the tool could not read as a number |
| A compound's rows are read but it is never reported | The name did not resolve to an approved drug. Only approved drugs are reported |
| Rows read, but slot 2 stays unfilled | "What was measured" was left unspecified, or the gene in the table is not one of the case's targets |
| "The contents differ" | The file changed since it was added. Add the new version as a new entry |
