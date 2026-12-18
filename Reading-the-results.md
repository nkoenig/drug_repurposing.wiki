# Reading the results

A finished run opens on its results. There are seven tabs. This page explains each, and what the words mean.

## The idea behind every result

The tool reports a drug only when **four pieces of evidence** are all in hand. Each is called a **slot**.

| Slot | The question it answers |
|---|---|
| **1. Target** | Why act on this gene? Usually: it is a close relative (a **paralog**) of the broken gene and may be able to cover for it |
| **2. Effect** | Does this drug measurably raise that gene's activity, by how much, and where is that written down? |
| **3. Tissue** | Does that happen in the tissue the disease affects, and can the drug get there? |
| **4. Safety** | Does the drug's own label warn against the very condition being treated? |

A drug with all four is **emitted**: reported as a result. A drug missing any one is **withheld**: listed, with the missing piece named. Three out of four is not "nearly there"; it is withheld.

## The four lists

Nothing is hidden. Alongside the slots, a run sorts **every** record it looked
at into exactly one of four lists, and labels each with how far to trust it:

| List | What it means | What to do with it |
|---|---|---|
| **reachable** | The evidence is there, and the drug's peak blood level reaches the amount that worked in the experiment | A candidate for further validation |
| **delivery gap** | The evidence is there and the dose does not reach | Dose, formulation, or another drug on the same pathway |
| **unresolved** | Something is missing, and the record names the measurement that would settle it | Get that measurement |
| **rejected** | Ruled out — not an approved drug, a failed safety check, or a measurement pointing the wrong way | Nothing, unless new data appears |

A compound that is not an approved drug still appears, saying so, rather than
vanishing from the report. The counts are of **records**, not of distinct
drugs: one drug reached through two genes is two records.

**Reachable is about the blood, not the tissue.** The blood level is read off
the drug's own FDA label by a model and checked against the label's own text.
It does not show that the drug gets into the brain or the muscle, and the
reading itself is unscored, so every such record is marked
`BLOOD_LEVEL_ONLY`.

**The Evidence Console never looks a blood level up**, so a run started from
the console has an empty **reachable** list however good its evidence is. Those
records sit in **unresolved** instead. Only `dr` on the command line asks, and
`--no-exposure` turns that off. Do not read an empty reachable list from the
console as a statement about the drugs.

Each slot shows one of three states:

- **Filled**: the evidence is there.
- **Unfilled**: nothing was found for it.
- **Failed**: something was found, and it counts against the drug. For example, the label carries a warning about seizures and the disease causes seizures.

## Summary tab

The verdict, and why. One of:

- **Candidates emitted.** At least one drug has all four slots.
- **No target.** No related gene qualified. This is a statement about the disease gene.
- **No compound.** A target was found, but no drug was found that acts on it.
- **All withheld.** Drugs were considered and every one is missing at least one slot. The summary counts which slots were missing, so you can see what kind of evidence is short.

"All withheld" is the most common verdict. Read the slot counts beside it: they say whether the gap is "nobody has measured the effect" (slot 2), "not shown in the right tissue" (slot 3), or a safety warning (slot 4).

The counts are given twice: over everything considered, and over **approved drugs only**. Use the approved-drugs count when asking what evidence is missing, because most things considered are research compounds that could never be reported anyway.

## Candidates tab

Every drug and compound the run considered. For each:

- Its name and **regulatory status** (approved in the US, approved elsewhere, over-the-counter, not resolved to a known drug, and so on). Only an approved drug can be emitted.
- The gene it acts on.
- Four slot markers, showing filled, unfilled or failed.
- For an emitted drug: the evidence behind each slot, with its source (a paper's PubMed number, a database and the date it was asked).
- For a withheld drug: what blocked it, and any safety flags.

Use the filter box to find a drug by name, and the checkbox to hide anything that is not an approved drug.

## Literature tab

Only filled in when the run made a literature survey. It is a **separate route**: drugs a paper reports improving a model of the disease itself, whatever gene they act on. These are never mixed into the Candidates tab.

- **Survey**: how many papers matched, were fetched and were read, and the rule in force for how many papers must agree.
- **Emitted on the disease-model route**: drugs that met the rule and the other checks.
- **Leads that are approved drugs**: approved drugs a paper mentions that fell short, each saying what it is short of.
- **Leads that are not approved drugs**: shown for reading, never reported as a result.

Under each drug, every paper has its own bullet: the title, a link to the paper, and what was found in it.

**Treat these as pointers to papers, not as findings.** The readings were made by an AI model whose accuracy on this task has not been measured. Open the paper before relying on any of it. See [[Literature survey]].

## Layer 1 tab

How the related genes ranked. Each is scored on up to seven measures of how well it could stand in for the broken gene.

- Each gene's score is shown as a **range**, not a single number. The range is wide when some measures could not be scored.
- **Top rank** says whether first place is actually decided. If two ranges overlap, the order between them is not a finding, and the tab says so.

## Proposed experiment tab

When no drug can be reported, this is the most useful output. It describes the lab experiment that would settle the question:

- which cells to use and what to measure,
- which approved drugs are worth putting in it, and what each is missing,
- which slots a result could fill.

A drug listed here has **not** been cleared as suitable. The safety check asks one narrow question (does the label warn about this condition?) and does not judge whether a drug's own risks are proportionate. That judgement is the clinician's.

## Inputs tab

Exactly what the run was given: the case, each optional input, the data files by their contents, and the date of the saved answers it used.

## Raw report tab

The full report as recorded, for checking or for copying elsewhere.

## Before you quote a result

- **Say the version.** Every run is a blind test now, but runs recorded before that may have used the team's own hand-entered measurements; the history marks those **HAND-ENTERED ANSWERS HELD**, and they are a different claim from a run made today.
- **Say the date.** Database contents change. Two runs are comparable only if they used the same day's saved answers; the Compare screen checks this for you.
- **A drug reported here is a lead.** It has passed four checks. It has not been tested in the patient.
- **No drug reported is a result too.** It says what is missing, which is what tells a lab what to measure.
