# Dataset metadata conventions

These rules cover JSON metadata under `pipeline/tracks/`. The term tables reflect the current files as of 2026-10-05. They describe current assignments; they are not an independent validation of every ontology mapping. Blank placeholder terms are omitted from the tables.

The sections below identify preferred ontology sources for participant phenotypes, covariates, and data categories and list the terms and CURIEs currently used in the metadata. This list is not necessarily kept up to date.

## Genome liftover

Curators should add `"is_lifted": true` under `file_properties` when the dataset has been lifted to a different reference genome build.

## Study diagnosis

Each string in `study_diagnosis.phenotype` must exactly match an existing `term` under `participant_phenotypes` in the same file, including capitalization and spelling.

## Disease

Prefer MONDO for disease terms. If not available, mappings from HP or DOID acceptable.  Alternatively, curate single or custom terms in the NIAGADS ontology as needed.

| Term | CURIE |
| --- | --- |
| Alzheimer disease | `MONDO:0004975` |
| dementia | `MONDO:0001627` |
| mild cognitive impairment | `DOID:0080832` |
| progressive supranuclear palsy | `MONDO:0019037` |
| Parkinson disease | `MONDO:0005180` |
| Lewy body dementia | `MONDO:0007488` |
| frontotemporal dementia | `MONDO:0017276` |
| Vascular dementia | `MONDO:0004648` |

## Neuropathology

Prefer MONDO or the Human Phenotype Ontology (`HP`) for neuropathology terms. If not available, mappings from DOID or SYMP.  Alternatively, curate single or custom terms in the NIAGADS ontology as needed.

| Term | CURIE |
| --- | --- |
| amyloid-beta plaques | `NIAGADS:0000070` |
| LATE-NC | `UMLS:C5772801` |
| Braak Stages | `NIAGADS:0000025` |
| CERAD score | `NIAGADS:0000026` |
| Lewy body | `HP:0100315` |
| hippocampal sclerosis of aging | `MONDO:0005544` |
| cerebral amyloid angiopathy | `MONDO:0005620` |
| atherosclerosis | `MONDO:0005311` |
| Arteriolosclerosis | `MONDO:0006658` |
| vascular brain injury | `MONDO:0005621` |
| neurofibrillary tangles | `HP:0002185` |
| neuritic plaques | `HP:0100256` |

## Ethnicity

Use the NCI Thesaurus (`NCIT`) for ethnicity terms.

| Term | CURIE |
| --- | --- |
| Hispanic or Latino | `NCIT:C17459` |
| Not Hispanic or Latino | `NCIT:C41222` |

## Race

Use the NCI Thesaurus (`NCIT`) for race terms.

| Term | CURIE |
| --- | --- |
| American Indian or Alaska Native | `NCIT:C41259` |
| Asian | `NCIT:C41260` |
| Black or African American | `NCIT:C16352` |
| Native Hawaiian or Other Pacific Islander | `NCIT:C41219` |
| White | `NCIT:C48325` |
| Other race | `NCIT:C104495` |

## Population

Use the Human Ancestry Ontology (`HANCESTRO`) for population and ancestry terms.

| Term | CURIE |
| --- | --- |
| African American | `HANCESTRO:0568` |
| East Asian | `HANCESTRO:0849` |
| European ancestry | `HANCESTRO:0005` |
| Hispanic or Latin | `HANCESTRO:0612` |
| Japanese | `HANCESTRO:0019` |
| Korean | `HANCESTRO:0022` |
| Latin or Admixed American ancestry | `HANCESTRO:0014` |

## Covariates

Prefer the NCI Thesaurus (`NCIT`) for age, sex, and gender covariates; more obscure covariates are defined as custom terms in the NIAGADS ontology.

| Term | CURIE |
| --- | --- |
| Age | `NCIT:C25150` |
| APOEε4 carrier status or allele number | `NIAGADS:0000061` |
| Gender | `NCIT:C17357` |
| Principal component analysis | `EDAM:operation_3960` |
| sequencing center | `NIAGADS:0000068` |
| Sex | `NCIT:C28421` |
| technical variables | `NIAGADS:0000069` |

## Data category

Use curated NIAGADS (`NIAGADS`) terms for data categories.

| Term | CURIE |
| --- | --- |
| aggregate variant association test summary statistics | `NIAGADS:0000072` |
| GWAS summary statistics | `NIAGADS:0000010` |
| single-variant association test summary statistics | `NIAGADS:0000067` |

## Gender

Use the NCI Thesaurus (`NCIT`) for participant gender terms.

| Term | CURIE |
| --- | --- |
| Female | `NCIT:C16576` |
| Male | `NCIT:C20197` |

## Clinical status

Prefer the Human Phenotype Ontology (`HP`) or Symptom Ontology (`SYMP`) for clinical status terms. Use curated NIAGADS (`NIAGADS`) terms where needed.

| Term | CURIE |
| --- | --- |
| Aggressive behavior | `HP:0000718` |
| Agitation | `HP:0000713` |
| Anxiety | `HP:0000739` |
| Apathy | `HP:0000741` |
| Delusion | `HP:0000746` |
| Depression | `HP:0000716` |
| Disinhibition | `HP:0000734` |
| Dysphoria | `HP:0033838` |
| Emotional lability | `HP:0000712` |
| Hallucinations | `HP:0000738` |
| Indifference to social norms | `HP:5200124` |
| Irritability | `HP:0000737` |
| nighttime behavioral disturbance | `NIAGADS:0000071` |
| Psychosis | `HP:0000709` |

## Derived phenotype

Use curated NIAGADS (`NIAGADS`) terms for derived phenotypes.

| Term | CURIE |
| --- | --- |
| combined resilience to Alzheimer’s disease neuropathology | `NIAGADS:0000065` |
| residual cognitive resilience to Alzheimer’s disease neuropathology | `NIAGADS:0000002` |

## Genotype

Use curated NIAGADS (`NIAGADS`) terms for genotype annotations.

| Term | CURIE |
| --- | --- |
| APOE ε4 carrier | `NIAGADS:0000059` |
| APOE ε4 non-carrier | `NIAGADS:0000060` |
