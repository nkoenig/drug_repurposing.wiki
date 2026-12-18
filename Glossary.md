# Glossary

**Abstention.** A run that reports no drug. A valid result: it comes with the reason and the experiment that would change it.

**Approved drug.** A drug a regulator has approved (the FDA, or with the EMA report added, the EU). The only kind of compound the tool reports as a result.

**Blind test.** A run that does not use the team's own hand-entered measurements, so that what it reports is what it found for itself. **Every run is a blind test**; there is no option to include them, and a run says so when it starts.

**Cache.** Saved answers from public databases, filed by source and date. Makes repeat runs fast and old runs checkable.

**Candidate.** A drug paired with the gene it acts on, with its four slots of evidence.

**Case.** One patient's diagnosis in the form the tool reads: disease, gene, variant, tissues and features. See [[Case files]].

**Cache date.** The day a run's saved answers were collected. Two runs are comparable only on the same cache date.

**Composite score.** A related gene's overall score across seven measures, shown as a range.

**Data library.** Your list of data files, each known by a fingerprint of its contents. See [[Data files]].

**Disease-model route.** The second way a drug can be reported: papers report it improving a model of the disease itself. Kept apart from the main route. See [[Literature survey]].

**Emitted.** Reported as a result: all four slots are filled. Still printed, and what the benchmark and the recorded history read.

**Fold change.** How many times higher or lower something became. 2 means doubled. The only kind of number accepted as a drug's effect.

**GTEx.** A public atlas of which genes are active in which human tissues. Case files name tissues in its spelling.

**Hand-entered measurements.** Three numbers the team typed in from its own documents: one row from its own screen and two readings of papers. They were the answer for the two built-in cases, which is why **no run reads them any more** — they ship as a record of what the project measured, nothing else. A measurement you want a run to use goes in a file you name.

**HPO.** The Human Phenotype Ontology: standard identifiers for clinical features, such as `HP:0001250` for seizure.

**L1000.** A large public dataset of how drugs change gene activity in cultured cells.

**Layer 1, 2, 3.** The three stages of a run: choose the gene to act on, find drugs that move it, then check each drug hard.

**Lead.** A drug worth a look that fell short of being a result. It says what it is short of.

**Mapping.** Your description of a table of your own: which column is which, and how the experiment was done.

**Measurand.** What an experiment measured: RNA, protein or enzyme activity.

**Model (AI).** The AI that reads papers. By default an open model running on your own computer, with no account; `--reader` can send the reading to a signed-in Claude Code or Codex account instead. It proposes readings; the tool checks them; it never scores or ranks.

**Model (of a disease).** Cells or animals that carry the disease, used in a lab.

**On trial.** A newly added table of your own. Runs using it are marked until you accept it.

**Outcome lists.** The four lists a run sorts every record into — **reachable**, **delivery gap**, **unresolved**, **rejected** — each record labelled with how far to trust it. Nothing is hidden from them: a compound that is not an approved drug appears saying so.

**Paralog.** A related gene in the same genome that may be able to do part of a broken gene's job. The main route looks for a drug that raises one.

**Proposed experiment.** The lab screen that would fill the missing evidence.

**Provenance.** Where a fact came from, and how directly: a paper, a database, a calculation, or an inference.

**Reachable.** The best of the four lists: the evidence is there and the drug's peak blood level, read off its own label, is at least the amount that worked in the experiment. It says nothing about whether the drug gets into the tissue.

**Regulatory status.** Whether a compound is an approved drug, over-the-counter, approved elsewhere, or not resolved to a known drug.

**Slot.** One of the four pieces of evidence a drug needs: target, effect, tissue, safety. See [[Reading the results]].

**Survey.** A list of the papers on a gene with what each reports. See [[Literature survey]].

**Target.** The gene a drug should act on. Usually a paralog of the disease gene.

**Withheld.** Considered and not reported, because at least one slot is unfilled or failed.

**Workspace.** The folder that holds your cache, run history and cases.
