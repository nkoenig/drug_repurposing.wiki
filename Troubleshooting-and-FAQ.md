# Troubleshooting and FAQ

## About results

**The run reported no drug. Did it fail?**
No. That is the most common result. The tool reports a drug only with four pieces of evidence, and for most rare diseases the public data lacks at least one. The Summary tab says which, and the Proposed experiment tab says what measurement would change it.

**Why does it say "all withheld"?**
Drugs were found, and each is missing at least one piece of evidence. The usual gaps are that nobody has published by how much the drug moves the gene, or that the evidence is from the wrong tissue. Read the slot counts for approved drugs.

**A drug I expected is missing.**
Check, in order:
1. The Candidates tab with the filter cleared: is it withheld, with a reason?
2. Its status: only approved drugs are reported. A drug approved only outside the US needs the EMA medicines report added ([[Data files]]).
3. The Literature tab, if you made a survey: it only covers the papers actually read.
4. Whether it rests on unpublished data. The tool can only use what is published or what you give it as your own measurements.

**A drug appears in the Summary but not under Literature (or the other way round).**
They are two separate routes. The Summary and Candidates tabs come from the search through related genes. The Literature tab lists only what the model found in the papers it read. A drug can be on one and not the other.

**The same case gave a different result today.**
The public databases changed, or one was unreachable. Compare the two runs: the Compare screen says whether they used the same day's saved answers and the same inputs. Only then is a difference caused by something you changed.

**Why is a score shown as a range?**
A related gene is scored on up to seven measures. When some cannot be measured, the true score lies somewhere in a range. A ranking is only a finding when the ranges do not overlap.

**Can I act on a reported drug?**
Not on the tool's word. It is a lead that passed four checks. The decision is a clinician's.

## About running

**The first run is slow.**
Expected: several minutes, while it asks each database. The same case again that day takes seconds.

**A run that reads papers takes very long.**
Each piece of each paper is one question to the model, and the model runs on this computer. Lower **Papers fetched**. Pieces already read are not asked again, so a second run is faster. The very first run also downloads the model, about 17 GB.

**The wizard will not let me continue past Evidence.**
Something needs an explicit choice. Every optional input must be set one way or the other. Reading papers needs no sign-in: the console always reads with the open model on this computer.

**"A request failed" or a source was unavailable.**
The tool retries on its own. If it still fails, the run says which request. Run again later; a failed answer is never saved, so the retry asks afresh.

**Windows says "Windows protected your PC".**
The programs are not code-signed. Choose **More info**, then **Run anyway**.

**Linux: "GLIBC_2.39 not found".**
Your system is older than the programs need. Use Ubuntu 24.04 or newer, or build from source.

**`dr` is not found after installing.**
On Linux, `~/.local/bin` is not on your `PATH`. On Windows the install folder is never put on `PATH`; the install script prints the full path.

## About data and privacy

**Where is my data kept?**
Everything stays on your computer, in the workspace folder you chose. See [[Data files]].

**What leaves my computer?**
- Questions to public databases, about genes, drugs, diseases and papers.
- If you use a model to read papers: each piece of each paper goes to that model through your own signed-in account.
- If you ask a model to propose a table mapping: the table's column names and about 20 rows go to it, or names and types only if you say the file may hold patient information. The app shows you what would be sent before you send it.

**Can I share a run?**
A recorded run holds the whole case. Check before sharing: the console warns before an export, and `dr store disclosure` reports what a store file holds.

**I moved or renamed a data file.**
Fine. The tool knows files by their contents. Point it at the new location when asked.

**I edited a data file.**
The tool notices the contents changed. Add the new version as a new entry; old runs still say which version they used.

**Can I delete `.dr-cache`?**
Yes. It only costs time. Do not delete `.dr-console` unless you mean to lose your run history.

## Getting help

Note the version (`dr --version`, or the console's window title), the case's `case_id` (not patient details), and what the run reported, then ask the team.
