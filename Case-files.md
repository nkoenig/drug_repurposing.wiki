# Case files

A **case** describes one patient's diagnosis in the form the tool reads. You can type one into the Evidence Console's **New case** form, or write it as a small text file.

> **Privacy.** A case file can identify a patient. Keep real case files out of shared folders, chat and email unless the case itself may be shared there. Recorded runs store the whole case; the console masks patient fields on screen, and warns you what an export would reveal.

## The file

A case file is YAML: one `name: value` per line. Here is a complete example. It is a **representative** case built from public records, not a real patient.

```yaml
case_id: bench_cyp27a1_0008948
disease_name: "Cerebrotendinous xanthomatosis"
disease_id: MONDO:0008948
gene_symbol: CYP27A1
variant_hgvs: "NM_000784.4(CYP27A1):c.1184+1G>A"
consequence: canonical_splice_loss
zygosity: homozygous
target_tissues:
  - Brain_Cortex
  - Brain_Frontal_Cortex_BA9
  - Brain_Hippocampus
phenotypes_hpo:
  - HP:0001250 # Seizure
  - HP:0001251 # Ataxia
  - HP:0001257 # Spasticity
current_medications_rxnorm: []
```

Save it with a `.yaml` ending. Put it in a `cases/` folder inside your workspace and the console offers it at the Case step.

## The fields

| Field | Required | What to put |
|---|---|---|
| `case_id` | yes | A short name for this case, your choice. It appears in the run history and in export file names, so do not put a patient's name in it |
| `disease_name` | yes | The disease, in words |
| `disease_id` | no | Its identifier, for example `MONDO:0008948` |
| `gene_symbol` | yes | The gene that carries the variant, by its official symbol, for example `CYP27A1` |
| `variant_hgvs` | no | The variant in HGVS notation, in quotes |
| `consequence` | yes | What the variant does to the gene. One of the six values below |
| `zygosity` | yes | `heterozygous`, `homozygous`, `compound_heterozygous` or `hemizygous` |
| `sex` | no | `female` or `male`. It matters for a gene on the X chromosome |
| `target_tissues` | strongly advised | The tissues the disease affects, by GTEx name. See below |
| `phenotypes_hpo` | strongly advised | The patient's features as HPO identifiers, for example `HP:0001250` for seizure |
| `current_medications_rxnorm` | no | Current medicines, as RxNorm identifiers |
| `age_at_onset` | no | As the clinician stated it. Stored with the case; not yet used in scoring |
| `prior_treatments` | no | Treatments already tried, by name. Stored with the case; not yet used in scoring |

### `consequence`: what the variant does

This decides whether raising a related gene could help at all, so choose carefully.

| Value | Meaning |
|---|---|
| `nonsense_or_frameshift_with_nmd` | An early stop (nonsense or frameshift), so the faulty message is destroyed and no protein is made |
| `deletion_no_transcript` | A deletion large enough that no message is made at all |
| `canonical_splice_loss` | A splice-site variant that abolishes the gene's function |
| `hypomorphic_missense` | A changed protein that still works partly |
| `dominant_negative` | A faulty protein that interferes with the healthy copy or its relatives |
| `gain_of_function` | The gene is overactive |

For `dominant_negative` and `gain_of_function`, raising a related gene is the wrong direction or could do harm, and the tool will say it has no suitable target. That is a correct result.

### `target_tissues`: where the disease acts

Use GTEx tissue names. Common ones:

| For | Use |
|---|---|
| Brain | `Brain_Cortex`, `Brain_Frontal_Cortex_BA9`, `Brain_Hippocampus`, `Brain_Cerebellum` |
| Skeletal muscle | `Muscle_Skeletal` |
| Heart | `Heart_Left_Ventricle`, `Heart_Atrial_Appendage` |
| Nerve | `Nerve_Tibial` |
| Liver | `Liver` |

Two things depend on this field:

- **Slot 3 (tissue).** With no tissue named, no drug can pass the tissue check, so nothing can be reported.
- **Slot 4 (safety).** The tool works out which label warnings matter from the features and tissues you give. With neither, it cannot run the safety check and says so, and it never treats an unrun check as a pass.

### `phenotypes_hpo`: the patient's features

List the features that matter most, as HPO identifiers. The text after `#` is a note for people; the tool reads only the identifier.

The safety check currently recognises seven groups of features: seizures, muscle disease, malignant hyperthermia, parkinsonism, clotting, heart-muscle disease and heart-rhythm problems. A case whose features fall outside these will have a narrower safety check, and the results say so.

## Common mistakes

| What happens | Likely cause |
|---|---|
| The file is refused as soon as you pick it | A required field is missing, or `consequence` or `zygosity` is not spelled exactly as above |
| "No target" on a gene you expected to work | `consequence` is `gain_of_function` or `dominant_negative`, or the gene has no close relatives |
| Every drug fails the tissue slot | `target_tissues` is empty, or not a GTEx name |
| The gene is not found | An old gene symbol. The tool follows renamed symbols, but check the current official symbol at genenames.org |

## Checking a case without running everything

From a terminal, the first layer alone is quick and shows whether the case is read as you intend:

```
dr layer1 run my_case.yaml
```
