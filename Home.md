# drug_repurposing

This tool takes one confirmed rare-disease case (the gene, the variant and the clinical picture) and looks for **already-approved drugs** that might help, each backed by evidence. When it finds none, it says exactly why and what experiment would change the answer.

It is an internal research tool. Nothing it produces is medical advice, and nothing reaches a patient or family except through their clinician.

There are two programs:

- **Evidence Console** (`dr-console`): a desktop app. Most people should start here.
- **`dr`**: the command-line tool, for scripting, the benchmark and everything the app does not cover.

## Start here

| If you want to | Read |
|---|---|
| Get the programs onto your computer | [[Installing]] |
| Run a case for the first time | [[Your first run]] |
| Understand what a result means | [[Reading the results]] |
| See how the tool reaches an answer, with diagrams | [[How it works]] |
| Describe a new case | [[Case files]] |
| Give a run your own data | [[Data files]] |
| See what papers say about a gene | [[Literature survey]] |
| Work from a terminal | [[Command line]] |
| Fix something that looks wrong | [[Troubleshooting and FAQ]] |
| Look up a term | [[Glossary]] |

## What to expect, in five lines

1. **Most runs report no drug.** That is the tool working, not failing. It reports a drug only when four separate pieces of evidence are all in hand.
2. **A first run takes minutes.** It asks about a dozen public databases. A repeat on the same day takes seconds.
3. **Every result shows its evidence.** Each drug lists what supports it, what is missing, and where each fact came from.
4. **A drug it reports is a lead to check, not a recommendation.** A clinician decides.
5. **It only ever reports approved drugs.** Research compounds are listed apart and never reported as a result.
