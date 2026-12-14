# NORPREG clinical data model
Written 2026-12-07. English translation of [../clinical_datamodel.md](../clinical_datamodel.md); the Norwegian version is authoritative.

The purpose of this document is to give a concise, human-readable schema of the clinical, generic data model.

Output in the repository:
1. JSON schema for LLM extraction: [clinical_journal_llm_schema.json](../clinical_journal_llm_schema.json)
2. Markdown tables per section (keeping the division into admission/work-up, treatment summary and follow-up)

Sources in the repository:
- [clinical_datamodel.md](../clinical_datamodel.md)
- [Terminologies/REDCap RT data dictionary.csv](../Terminologies/REDCap%20RT%20data%20dictionary.csv)
- [Terminologies/ICD10.csv](../Terminologies/ICD10.csv)
- [Terminologies/meddra_v5.csv](../Terminologies/meddra_v5.csv)
- [Terminologies/ncsp_2025.csv](../Terminologies/ncsp_2025.csv)
- [Terminologies/regionskoder_2025.csv](../Terminologies/regionskoder_2025.csv)

Translation notes:
- Value sets are translated for readability; the stored values in the registry are the Norwegian terms in [../clinical_datamodel.md](../clinical_datamodel.md). Codes (ICD-10, TNM, NCSP, MedDRA/CTCAE) are not translated.
- ICD-10 and NCSP examples are given with English code texts.
- See also [rt_datamodel.md](rt_datamodel.md) and [npr_datamodel.md](npr_datamodel.md).

## Admission and work-up
| Category | Parameter name | Example | Value set | Type |
|---|---|---|---|---|
| Demographics | National identity number |  | Norwegian national identity number / D-number | string |
| Demographics | Municipality number (also in NPR) | 1201 | Region codes | coded_value |
| Demographics | Date of birth (also in NPR) |  | ISO date | date |
| Demographics | Registration date (report date) |  | ISO date | date |
| Demographics | Radiotherapy centre (health trust) | Haukeland University Hospital | Health trust name | string |
| Vital signs | Body weight [kg] | 78 | Numeric | number |
| Vital signs | Height [cm] | 180 | Numeric | number |
| Social | Highest completed level of education |  | No education; Primary/lower secondary school; Upper secondary school; University/college < 4 years; University/college >= 4 years; Unknown | enum |
| Social | Employment status |  | Employed; Not employed; Retired (old-age pension); In education/student; Unknown | enum |
| Social | Marital status |  | Unmarried; Married/registered partner; Widow/widower/surviving partner; Divorced; Separated; Unknown | enum |
| Social | Living arrangement |  | Not in a relationship; Cohabiting/living with partner; In a relationship, not living together; Unknown | enum |
| Social | Responsible for children under 18 years |  | Yes; No | enum |
| Social | Responsible for own children/others over 18 years |  | Yes; No | enum |
| Substance use | Smoking status |  | Never user; Current user; Former user | enum |
| Substance use | Smoking, total pack-years |  | Numeric | number |
| Substance use | Smokeless tobacco status |  | Never user; Current user; Former user | enum |
| Substance use | Alcohol status |  | Never user; Current user; Former user | enum |
| Substance use | Alcohol, typical consumption, units per week |  | Numeric | number |
| Primary diagnosis | Cancer patient pathway (tumour group) |  | Childhood cancer; Bone marrow and blood cancer; Breast cancer; Gynaecological cancer; Brain tumour; Head and neck cancer; Skin cancer; Cancer of the endocrine glands; Cancer of the digestive system; Cancer of the male genital organs; Cancer of the kidney and urinary tract; Lung cancer; Lymphoma; Neuroendocrine cancer; Sarcoma; Cancer of unknown primary/other cancer; Ear cancer | enum |
| Primary diagnosis | Problem/diagnosis name |  | ICD-10 | coded_value |
| Primary diagnosis | Anatomical location | Shoulder | Free text | string |
| Primary diagnosis | Anatomical location, laterality | Right | Free text | string |
| Primary diagnosis | Date/time of clinical confirmation |  | ISO date/time | datetime |
| Primary diagnosis | Basis of diagnosis (and TNM) |  | Clinical; Histological; Pathological; Radiological; Other diagnostics | enum |
| Primary diagnosis | Multifocal tumour |  | Yes; No | enum |
| Primary diagnosis | Multiple primary tumours |  | Yes; No | enum |
| Primary diagnosis | Morphological diagnosis |  | Free text | string |
| Staging of solid tumours | Clinical TNM: Primary tumour (T) |  | cTx; cT0; cTis; cT1; cT1mic; cT1a; cT1b; cT1c; cT2; cT2a; cT2b; cT3; cT4; cT4a; cT4b; cT4c; cT4d | enum |
| Staging of solid tumours | Clinical TNM: Regional lymph nodes (N) |  | cNx; cN0; cN1; cN2; cN2a; cN2b; cN3; cN3a; cN3b | enum |
| Staging of solid tumours | Clinical TNM: Distant metastasis (M) |  | cM0; cM1; cM1a; cM1b | enum |
| Staging of solid tumours | Clinical recurrence (r) |  | Yes; No | enum |
| Staging of solid tumours | Pathological TNM: Primary tumour (T) |  | pTx; pT0; pTis; pT1; pT1mic; pT1a; pT1b; pT1c; pT2; pT2a; pT2b; pT3; pT4; pT4a; pT4b; pT4c; pT4d | enum |
| Staging of solid tumours | Pathological TNM: Regional lymph nodes (N) |  | pNx; pN0; pN1; pN2; pN2a; pN2b; pN3; pN3a; pN3b | enum |
| Staging of solid tumours | Pathological TNM: Distant metastasis (M) |  | pM0; pM1; pM1a; pM1b | enum |
| Staging of solid tumours | Pathological recurrence (r) |  | Yes; No | enum |
| Staging of solid tumours | TNM version | AJCC v8 | Text | string |
| Staging | Other tumour staging classification: type |  | FIGO stage; FNCLCC soft tissue; WHO bone; Modified NIH criteria; Other | enum |
| Staging | Other tumour staging classification: grade | 3 | Numeric/text | string |
| Metastases | Regional lymph node metastasis |  | Yes; No | enum |
| Metastases | Method of detection, regional lymph node metastases |  | Biopsy; Other; Imaging; Cytology; Sentinel node removal; Resection; Unknown | enum |
| Metastases | Anatomical location of lymph node metastasis | Pelvis | Free text | string |
| Metastases | Laterality |  | Right; Left; Bilateral; Midline; Unknown | enum |
| Metastases | Distant metastases |  | Yes; No | enum |
| Metastases | Method of detection, distant metastases |  | Biopsy; Other; Imaging; Cytology; Sentinel node removal; Resection; Unknown | enum |
| Metastases | Anatomical location of distant metastasis | Liver | Free text | string |
| Metastases | Laterality |  | Right; Left; Bilateral; Midline; Unknown | enum |
| Imaging | Modality |  | X-ray; MRI; CT; PET; Ultrasound; Bone scintigraphy | enum |
| Imaging | Protocol/examination name | MRI whole spine | Free text | string |
| Imaging | Examination date |  | ISO date | date |
| Relevant current comorbidity | Condition group | Cardiovascular disease | ICD-10 chapter | coded_value |
| Relevant current comorbidity | Condition | I25.3 Aneurysm of heart | ICD-10 | coded_value |
| Previous cancer and cancer treatment | Has the patient had cancer previously | Yes | Yes; No; Uncertain | enum |
| Previous cancer and cancer treatment | Previous cancer diagnosis | C76.3 Malignant neoplasm of pelvis | ICD-10 | coded_value |
| Previous cancer and cancer treatment | Date confirmed |  | ISO date | date |
| Previous cancer and cancer treatment | Has the patient received previous cancer treatment | Yes | Yes; No; Uncertain | enum |
| Previous cancer and cancer treatment | Procedure name | WEOA00 External beam radiotherapy, high energy (MV) | NCSP (NKPK) | coded_value |
| Previous cancer and cancer treatment | Treatment start |  | ISO date | date |
| Previous cancer and cancer treatment | Treatment end |  | ISO date | date |
| Biomarkers | Requisition number |  | Free text | string |
| Biomarkers | Sample date |  | ISO date | date |
| Biomarkers | Specimen name/ID | 1-HØ; 2-HØ | Free text | string |
| Biomarkers | Sampling method | Surgical biopsy of breast | Free text | string |
| Biomarkers | Specimen type | Tissue | Cells; tissue; cerebrospinal fluid sample | enum |
| Biomarkers | Test name | P16; DNA-BRCA2 | Free text | string |
| Biomarkers | Test result | Positive | Free text | string |
| Biomarkers | Measurement type | Depth | Free text | string |
| Biomarkers | Measurement value | 2 mm | Free text | string |
| Performance status | ECOG score |  | 0-5 | integer |
| Performance status | CFS score (Clinical Frailty Scale) |  | 1-9 | integer |
| Baseline (CTCAE) | CTCAE v5 term | Xerostomia | MedDRA | coded_value |
| Baseline (CTCAE) | CTCAE v5 grade |  | 0-5 | integer |
| Clinical trials | Name of clinical trial | PROGLIO | Local/national trial list | string |


## Treatment summary
| Category | Parameter name | Example | Value set | Type |
|---|---|---|---|---|
| Treatment summary | Treatment intent at MDT (multidisciplinary team meeting) |  | Curative; Non-curative (life-prolonging); Non-curative (symptom relief); Non-curative (local control) | enum |
| Treatment summary | Treatment sequence (relative to surgery) |  | Neoadjuvant; Concomitant; Adjuvant; Neoadjuvant + concomitant; Neoadjuvant + adjuvant; Concomitant + adjuvant; Neoadjuvant + concomitant + adjuvant | enum |
| Radiotherapy | Type of radiotherapy |  | Photon; Electron; Proton; Carbon ion; Brachytherapy; Radionuclide therapy | enum |
| Radiotherapy | Date of first fraction |  | ISO date | date |
| Radiotherapy | Date of last fraction |  | ISO date | date |
| Radiotherapy | Summary of dose and fractionation | VMAT/SIB 32 fx, 6 fx/wk 68/60/50 Gy | Free text | string |
| Radiotherapy | Is the current treatment a re-irradiation |  | Re-irradiation type 1; Re-irradiation type 2; Repeat organ irradiation (same organ, no cumulative risk); Repeat irradiation (different organ); No | enum |
| Radiotherapy | Has a comparative proton plan been made |  | Yes; No | enum |
| Surgery | Procedure code | CKD45 Endocryosurgery of retina | NCSP | coded_value |
| Surgery | Surgery performed for |  | Primary tumour; Local recurrence of primary tumour; Metastasis; Complications; Other | enum |
| Surgery | Date of surgery |  | ISO date | date |
| Systemic anticancer therapy | Name of drug/active substance/regimen | Capromab pendetide | Free text | string |
| Systemic anticancer therapy | Treatment category/type of systemic therapy |  | Chemotherapy; Immunotherapy; Hormonal therapy; Targeted therapy (small molecules) | enum |
| Systemic anticancer therapy | Total amount in the period (amount/unit) | 48 µl | Amount + unit | string |
| Systemic anticancer therapy | Start date |  | ISO date | date |
| Systemic anticancer therapy | End date |  | ISO date | date |



## Follow-up
| Part | Category | Parameter name | Value set | Type |
|---|---|---|---|---|
| Common to all reports | Administrative personal data | Report source (may be other than the radiotherapy centre) | Free text | string |
| Common to all reports | Administrative personal data | Registration date (report sent) | ISO date | date |
| Common to all reports | Administrative personal data | Unique form identifier | UUID/local ID | string |
| Common to all reports | Administrative personal data | User identifier of the sender | Local user ID | string |
| Common to all reports | Demographics | National identity number | Norwegian national identity number / D-number | string |
| Common to all reports | Demographics | Municipality number (also in NPR) | Region codes | coded_value |
| Common to all reports | Demographics | Date of birth (also in NPR) | ISO date | date |
| Follow-up report | Vital signs | Body weight [kg] | Numeric | number |
| Follow-up report | Vital signs | Date of weight/height | ISO date | date |
| Follow-up report | Vital signs | Height [cm] | Numeric | number |
| Follow-up report | Disease status/Tumour event/Disease course | Disease status | Not applicable; No evidence of disease; Regression; Stable disease; Progression; Local recurrence; Locoregional recurrence; Biochemical recurrence | enum |
| Follow-up report | Disease status/Tumour event/Disease course | Distant metastasis | Yes; No | enum |
| Follow-up report | Disease status/Tumour event/Disease course | Other | Yes; No | enum |
| Follow-up report | Disease status/Tumour event/Disease course | Other/free text | Free text | string |
| Follow-up report | Disease status/Tumour event/Disease course | Basis for disease status | Clinical examination; Imaging; Pathology/Histology; Biochemistry; Other | multi_enum |
| Follow-up report | Disease status/Tumour event/Disease course | Method of identification/free text | Free text | string |
| Follow-up report | Disease status/Tumour event/Disease course | Date of detection | ISO date | date |
| Follow-up report | Performance status | ECOG score | 0-5 | integer |
| Follow-up report | Performance status | CFS score (Clinical Frailty Scale) | 1-9 | integer |
| Follow-up report | Performance status | CTCAE v5 term | MedDRA | coded_value |
| Follow-up report | Performance status | CTCAE v5 grade | 0-5 | integer |
| Follow-up report | Relevant biomarkers (not first priority) | Semi-structured biomarker text | Free text (first version) | string |
| Follow-up report | Clinical trials (not first priority) | Name of clinical trial | Local value set list (temporary) | string |
