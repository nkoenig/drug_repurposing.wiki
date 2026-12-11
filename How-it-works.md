# How it works

Two pictures: what the system is made of, and the steps one case goes through.

The short version: the tool first decides **which gene to act on**, then looks for **approved drugs that measurably move that gene**, then **tries hard to knock each drug down**. Only a drug that survives with all four pieces of evidence is reported.

## What it is made of

```mermaid
flowchart TB
    subgraph PEOPLE["What you use"]
        CONSOLE["Evidence Console<br/>desktop app"]
        CLI["dr<br/>command line"]
    end

    subgraph INPUTS["What you give it"]
        CASE[/"Case file<br/>gene, variant, tissues, features"/]
        LIB[/"Your data files<br/>screens, approvals, your own measurements"/]
    end

    ENGINE["Run engine<br/>one shared path for both programs"]

    subgraph PIPE["The pipeline"]
        direction LR
        L1["Layer 1<br/>Which gene to act on"]
        L2["Layer 2<br/>Which drugs move it"]
        L3["Layer 3<br/>Check each drug hard"]
        L1 --> L2 --> L3
    end

    SURVEY["Literature survey<br/>optional, a separate route"]
    MODEL["AI model<br/>reads papers only.<br/>Never scores or ranks"]

    subgraph WORLD["Public sources"]
        direction LR
        GENES["Genes and relatives<br/>HGNC, Ensembl, UniProt, AlphaFold"]
        TISSUE["Tissue activity<br/>GTEx"]
        PAPERS["Papers<br/>PubTator, Europe PMC, PMC"]
        EXPR["Drug effects on genes<br/>L1000"]
        TARGETS["Pathways and drugs<br/>Open Targets"]
        LABELS["Drug labels and approvals<br/>openFDA, EMA"]
    end

    CACHE[("Cache<br/>every answer saved with its date")]
    STORE[("Run history<br/>every report, searchable")]
    REPORT[/"Report<br/>drugs reported, drugs withheld and why,<br/>the experiment that would change the answer"/]

    CONSOLE --> ENGINE
    CLI --> ENGINE
    CASE --> ENGINE
    LIB --> ENGINE
    ENGINE --> PIPE
    ENGINE --> SURVEY
    SURVEY <--> MODEL
    PIPE <--> CACHE
    SURVEY <--> CACHE
    CACHE <--> WORLD
    PIPE --> REPORT
    SURVEY --> REPORT
    REPORT --> STORE
```

The parts, in plain words:

| Part | What it does |
|---|---|
| **Evidence Console** and **`dr`** | Two ways in. Both go through the same run engine, so they cannot give different answers for the same inputs |
| **Case file** and **data files** | What you supply. See [[Case files]] and [[Data files]] |
| **Layer 1, 2, 3** | The three stages, described below |
| **Literature survey** | An optional second route that reads the papers on the gene. See [[Literature survey]] |
| **AI model** | Reads papers and proposes what they say. Every reading is checked against the paper. It never produces a score or a rank; fixed rules do that |
| **Public sources** | The databases the tool asks. It never invents a fact: every fact in a report traces to one of these, or to a file you gave it |
| **Cache** | Every answer is saved with the date it was asked, so a run can be repeated and checked months later |
| **Run history** | Every report, kept so you can search by paper, gene or drug |

## The steps one case goes through

```mermaid
flowchart TD
    START(["A case: gene, variant, tissues, features"])

    subgraph S1["Layer 1 - Which gene to act on"]
        GATE{"Could raising a related gene<br/>help with this kind of variant?"}
        FIND["Find the gene's close relatives"]
        SCORE["Score each relative on 7 measures.<br/>The score is a range, not one number"]
        CEIL["Check that raising it is safe"]
        ANY{"Any relative<br/>good enough?"}
        GATE -- yes --> FIND --> SCORE --> CEIL --> ANY
    end

    subgraph S2["Layer 2 - Which drugs move that gene"]
        direction LR
        EL["From papers"]
        ES["From measured<br/>gene-activity data"]
        EP["From the gene's<br/>pathway"]
        EK["From knowledge graphs<br/>hint only, never proof"]
    end
    FOUND{"Any compound<br/>found?"}

    subgraph S3["Layer 3 - Check each drug hard"]
        APPROVED{"Is it an<br/>approved drug?"}
        subgraph SLOTS["The four pieces of evidence"]
            direction LR
            SL1["1 Target<br/>why this gene"]
            SL2["2 Effect<br/>how much the drug<br/>moves it, with a source"]
            SL3["3 Tissue<br/>in the tissue<br/>the disease affects"]
            SL4["4 Safety<br/>label does not warn<br/>against this condition"]
        end
        COUNTER["Look for evidence against it"]
        ALL{"All four filled,<br/>and none failed?"}
        APPROVED -- yes --> SLOTS --> COUNTER --> ALL
    end

    NOTARGET(["Result: no target<br/>with the reason"])
    NOCOMPOUND(["Result: no compound"])
    NOTDRUG(["Listed, never reported"])
    WITHHELD(["Withheld<br/>names the missing piece"])
    EMIT(["Reported<br/>with all four pieces and their sources"])
    SCREEN(["Proposed experiment<br/>what to measure to fill the gap"])

    START --> GATE
    GATE -- no --> NOTARGET
    ANY -- no --> NOTARGET
    ANY -- yes --> S2
    S2 --> FOUND
    FOUND -- no --> NOCOMPOUND
    FOUND -- yes --> APPROVED
    APPROVED -- no --> NOTDRUG
    ALL -- yes --> EMIT
    ALL -- no --> WITHHELD
    WITHHELD --> SCREEN
```

### Layer 1: which gene to act on

1. **The variant gate.** Raising a related gene only makes sense when the patient's variant removes or weakens the gene. If the variant makes the gene overactive, or makes a faulty protein that interferes, the run stops here and says so.
2. **Find the relatives.** The gene's **paralogs**: related genes in the same genome that may be able to do part of its job.
3. **Score each one on seven measures:** how alike the sequences are, how alike the protein shapes are, whether they act on the same things, whether they are active in the same tissues, whether losing either causes similar effects, whether papers report one covering for the other, and whether lab screens show it.
4. **The score is a range.** A measure that could not be scored widens the range. An order between two genes counts as a finding only when their ranges do not overlap.
5. **The ceiling check.** Is raising this gene itself safe?

### Layer 2: which drugs move that gene

Four separate searches run for each target gene.

| Search | Where it looks | What it can supply |
|---|---|---|
| **Papers** | Published relations between compounds and the gene | A drug, a direction, and sometimes an amount |
| **Measured gene activity** | Lab screens and the L1000 dataset | A direction; an amount only from a direct screen |
| **Pathway** | Drugs acting on the gene's neighbours | A drug to consider |
| **Knowledge graphs** | Large prediction databases | A hint only. Never accepted as evidence of an effect |

### Layer 3: check each drug hard

Every compound from Layer 2 is treated as wrong until shown otherwise.

- **Is it a drug?** Anything that is not an approved drug is listed and can never be reported.
- **Slot 1, target.** Carried from Layer 1.
- **Slot 2, effect.** A measured amount, what was measured (RNA, protein or activity), and a source. A direction with no amount does not count.
- **Slot 3, tissue.** The evidence must come from the tissue the disease affects.
- **Slot 4, safety.** The drug's label is read for warnings about the patient's own condition. A check that could not be run is never counted as a pass.
- **Counter-evidence.** Papers that report the opposite are looked for, and can fail a slot.

A drug with all four filled is **reported**. Anything less is **withheld**, naming the missing piece. Three out of four does not lower a score; it blocks the drug.

### What comes out

| Result | Meaning |
|---|---|
| **Reported drug** | All four pieces of evidence, each with its source |
| **Withheld drug** | Considered, with the missing or failed piece named |
| **No target / no compound** | Where the search stopped, and why |
| **Proposed experiment** | The lab measurement that would fill the gap |

## The second route: literature survey

Optional, and kept apart from everything above.

```mermaid
flowchart LR
    G(["The disease gene"]) --> LIST["List every paper<br/>that names it"]
    LIST --> FETCH["Fetch the open-access ones:<br/>text, tables, figures"]
    FETCH --> READ["AI model reads<br/>each piece"]
    READ --> CHECK{"Is the finding<br/>really in the piece?"}
    CHECK -- no --> DROP(["Dropped"])
    CHECK -- yes --> GROUP["Group findings<br/>by drug"]
    GROUP --> RULE{"Enough papers agree,<br/>right disease model, right tissue,<br/>label safe, approved drug?"}
    RULE -- yes --> RES(["Reported on this route"])
    RULE -- no --> LEAD(["Lead, saying what it is short of"])
```

It reports a drug only when you have set how many papers must agree. Its readings come from an AI model whose accuracy on this task has not been measured, so treat every result here as a pointer to a paper. See [[Literature survey]].

## The rules the whole design rests on

- **Four pieces of evidence or nothing.** A missing piece blocks a drug; it does not lower a score.
- **Nothing is invented.** Every fact has a source that was actually retrieved.
- **A guess never becomes a fact.** How directly something is known travels with it into the report.
- **Fixed rules score; the AI model only reads.**
- **Only approved drugs are reported.**
- **"No drug found" is a result,** and it comes with the reason.
