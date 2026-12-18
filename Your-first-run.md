# Your first run

This walks through one run in the Evidence Console, start to finish. It uses a case file that ships with the project's repository.

## Before you start

- Install the programs: [[Installing]].
- You need an internet connection. The run asks public databases for what they hold on the gene and on each drug.
- Nothing else is required. No data files, no account, no model.

## 1. Open the app and choose a workspace

Start **Evidence Console**. The first time, it asks **"Where is the data?"**

A **workspace** is any folder on your computer. The app keeps everything for your runs inside it:

| Inside the workspace | What it holds |
|---|---|
| `.dr-cache/` | Every answer a database gave, saved with its date |
| `.dr-console/` | Your run history, the cases you typed in, your literature surveys |
| `cases/` (optional) | Case files you want offered in the wizard |

If you have a copy of the project's repository, choose that folder: its `cases/` folder already holds two cases. Otherwise choose any empty folder and type a case in at the next step.

## 2. Start a run

Press **+ New run**. A wizard takes you through six steps. You can go back at any step.

### Workspace

Confirms the folder and shows what this computer can do (for example, whether a model is signed in for reading papers).

### Case: "Which case?"

Pick a case file from the list, or fill in **New case**. A case is the disease, the gene, the variant, how the variant damages the gene, and the tissues affected. [[Case files]] explains each field.

Patient details are masked on screen until you choose to show them.

### Evidence: "What evidence goes in?"

Each optional input needs an explicit choice. Nothing is switched on or off silently. For a first run, the simplest choices are:

| Setting | First-run choice | What it is |
|---|---|---|
| **Hand-entered measurements** | Use them | A few measurements the team entered by hand from its own documents. They are real and cited, but for the two built-in cases they are the answer. Choosing **Blind test: hide them** shows what the tool finds on its own |
| **Optional inputs** (paralog screen, protein structures, EMA register, L1000 files) | Not used | Extra data files. See [[Data files]] |
| **Your own compound measurements** | None | Your own lab table. See [[Data files]] |
| **Paper reading by a model** | Off | A model reads the papers the run retrieves |
| **Literature survey** | Off | A survey of papers on the gene. See [[Literature survey]] |

### Review

Shows everything the run will use, in one place. Read it. This is what gets recorded with the run, so anyone can later see exactly what it was given.

### Run

Press the button to start. The screen shows progress and counts the requests made.

**How long it takes:**

- **First run of a case:** several minutes. One of the built-in cases took about 7 minutes on an empty cache.
- **Same case again the same day:** seconds, because the saved answers are reused.
- **Same case on a later day:** minutes again. The databases may have changed, so the tool asks again.
- **With a literature survey or paper reading:** much longer. A model is asked about each piece of each paper.

If a database is briefly unreachable, the tool retries on its own. If it gives up, the run says which request failed.

### Results

When the run finishes, the results open. [[Reading the results]] explains every part.

## 3. What you should see

For a new case, expect **no drug reported**, with a clear statement of why. That is the most common and the correct outcome: the tool needs four separate pieces of evidence before it reports a drug, and for most rare diseases the public data does not hold all four.

**That includes the two built-in cases.** They used to report one drug each, but only because the team's own hand-entered measurement was sitting inside the program. No run reads those any more, so both cases now report no drug and say what is missing. The honest reading of that change: the one drug each was never something the tool had found.

## 4. Afterwards

Every run is kept in the run history. Open any run to:

- **Inspect** it again, exactly as it was.
- **Compare with…** another run, to see what differs. The comparison tells you whether it is a fair one (same day's data, same inputs).
- **Run again with these inputs**, which refills the wizard.
- **Export…** the drugs considered to a CSV file. The app first tells you what the file would reveal about the case.

## The same thing from a terminal

```
dr layer3 run cases/cdkl5_n1.yaml
```

See [[Command line]].
