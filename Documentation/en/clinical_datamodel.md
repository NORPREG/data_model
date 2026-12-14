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
- In the *LLM description* column, synonyms and text examples are kept in Norwegian (with an English gloss where helpful), since they must match Norwegian clinical notes.
- See also [rt_datamodel.md](rt_datamodel.md) and [npr_datamodel.md](npr_datamodel.md).

## General rules for LLM extraction
The *LLM description* column is the source of the `description` fields in [clinical_journal_llm_schema.json](../clinical_journal_llm_schema.json) and is a draft for the Pydantic model [EPJ.py](../../model/Datamodel/EPJ.py). Each category starts with a separate row (category name in bold) describing the context: synonyms/cues, common confusions and patterns. The parameter rows below hold the field descriptions.

- Fill in only fields supported by the text; otherwise `null`. Do not guess.
- Include verbatim text excerpts as evidence where the schema allows it.
- Dates are normalised to ISO format (`YYYY-MM-DD`). Incomplete dates («våren 2019», spring 2019) are given as precisely as possible and flagged as uncertain.
- Negations («ingen tegn til» no sign of, «ikke røyker» non-smoker, «avkreftet» ruled out) must be interpreted, not ignored.
- Clinical notes use many abbreviations; see synonyms per category.

## Admission and work-up
| Category | Parameter name | Example | Value set | Type | LLM description |
|---|---|---|---|---|---|
| **Demographics** |  |  |  |  | **Context:** Administrative personal data on the patient and the treating radiotherapy centre. Taken primarily from structured sources (NPR/EHR), rarely from free text.<br>**Synonyms:** fnr, fødselsnr., personnummer, D-nummer, f. (født, born), bosted, hjemkommune (municipality of residence), HF, sykehus, avdeling, henvist fra (referred from).<br>**Do not confuse with:** The referring hospital (may differ from the radiotherapy centre). Dates of diagnosis or referral (not the registration date). |
| Demographics | National identity number |  | Norwegian national identity number / D-number | string | 11-digit national identity number or D-number. |
| Demographics | Municipality number (also in NPR) | 1201 | Norwegian municipality numbers | coded_value | 4-digit municipality number (Statistics Norway) of the patient's municipality of residence. |
| Demographics | Date of birth (also in NPR) |  | ISO date | date | The patient's date of birth. |
| Demographics | Registration date (report date) |  | ISO date | date | The date the report/form was created, not the date of diagnosis or treatment. |
| Demographics | Radiotherapy centre (health trust) | Haukeland University Hospital | Health trust name | string | The health trust delivering the radiotherapy. |
| **Vital signs** |  |  |  |  | **Context:** Body weight and height measured at diagnosis or at start of treatment.<br>**Synonyms:** vekt, kroppsvekt, kg, høyde, cm, BMI, «veier» (weighs), «er … cm høy» (is … cm tall), vektnedgang (weight loss; gives weight indirectly).<br>**Do not confuse with:** A change in weight («gått ned 5 kg», lost 5 kg) is not body weight. Record absolute values only.<br>**Examples:** «Vekt 78 kg, høyde 180 cm» → weight 78, height 180. |
| Vital signs | Body weight [kg] | 78 | Numeric | number | Body weight in kg closest to diagnosis/start of treatment. |
| Vital signs | Height [cm] | 180 | Numeric | number | Body height in cm. |
| **Social** |  |  |  |  | **Context:** Social background: education, employment, relationships and caring responsibilities.<br>**Synonyms:** sosialt, sos.: (common heading in notes), bor med (lives with), bor alene (lives alone), gift (married), samboer (cohabitant), enke/enkemann (widow/widower), skilt (divorced), særbo (living apart together), barn, barnebarn, pårørende (next of kin), jobber som (works as), yrke (occupation), ufør, uføretrygdet (disability benefit), sykmeldt (on sick leave), pensjonist, AAP (work assessment allowance), student, utdannet, fagbrev (trade certificate), høyskole, universitet.<br>**Do not confuse with:** Next of kin without caring responsibility. «Pensjonist» may mean old-age pension or disability pension; choose retired only for old-age pension.<br>**Examples:** «Gift, bor sammen med kona. To voksne barn. Jobber som snekker.» (Married, lives with his wife. Two adult children. Works as a carpenter.) → Marital status: Married/registered partner; Living arrangement: Cohabiting/living with partner; Employment status: Employed. |
| Social | Highest completed level of education |  | No education; Primary/lower secondary school; Upper secondary school; University/college < 4 years; University/college >= 4 years; Unknown | enum | Highest completed education. A trade/vocational certificate counts as upper secondary school. |
| Social | Employment status |  | Employed; Not employed; Retired (old-age pension); In education/student; Unknown | enum | Current attachment to working life. On sick leave from a job counts as employed. |
| Social | Marital status |  | Unmarried; Married/registered partner; Widow/widower/surviving partner; Divorced; Separated; Unknown | enum | Civil status (legal). |
| Social | Living arrangement |  | Not in a relationship; Cohabiting/living with partner; In a relationship, not living together; Unknown | enum | Actual living situation/relationship, regardless of civil status. |
| Social | Responsible for children under 18 years |  | Yes; No | enum | Whether the patient has daily caring responsibility for children under 18. |
| Social | Responsible for own children/others over 18 years |  | Yes; No | enum | Whether the patient has caring responsibility for adults (e.g. ill spouse, adult child with disability). |
| **Substance use** |  |  |  |  | **Context:** Use of tobacco and alcohol, current and former.<br>**Synonyms:** røyk, røyker, røykfri, sigaretter, sig./dag, pakkeår, py, pack-years, snus, snuser, e-sigarett, tobakk, alkohol, alk., drikker, enheter/uke, AE/uke (units/week), «moderat forbruk» (moderate use), avholds (teetotal), abstinent, tidligere storrøyker (former heavy smoker), sluttet å røyke (quit smoking).<br>**Do not confuse with:** Passive smoking. Snus/e-cigarettes belong to smokeless tobacco, not smoking status.<br>**Patterns:** Pack-years can be calculated from «20 sig/dag i 30 år» (20 cig/day for 30 years = 30 pack-years); give a calculated value only if both numbers are in the text. |
| Substance use | Smoking status |  | Never user; Current user; Former user | enum | Smoking of tobacco (cigarettes, cigars, pipe). |
| Substance use | Smoking, total pack-years |  | Numeric | number | Number of pack-years (packs of 20 per day × number of years). |
| Substance use | Smokeless tobacco status |  | Never user; Current user; Former user | enum | Snus, chewing tobacco, e-cigarettes etc. |
| Substance use | Alcohol status |  | Never user; Current user; Former user | enum | Use of alcohol. |
| Substance use | Alcohol, typical consumption, units per week |  | Numeric | number | Typical number of alcohol units per week. |
| **Primary diagnosis** |  |  |  |  | **Context:** The cancer diagnosis that triggers the current treatment pathway, with location and basis of diagnosis. If a main diagnosis is given, it indicates the reason for the stay (e.g. a metastasis).<br>**Synonyms:** diagnose, Dx, aktuelt, «henvises med» (referred with), ca., cancer, karsinom, malign, tumor, svulst, cT/pT, histologi, biopsisvar (biopsy result), PAD (pathology report), cytologi, ICD-10 codes (C00–D48), pakkeforløp (cancer patient pathway), forløpstype, MDT conclusion.<br>**Do not confuse with:** Previous cancer diagnoses (see *Previous cancer*). Differential diagnoses and suspicion («mistenkt», «suspekt», «kan ikke utelukkes» – suspected, cannot be ruled out) are not a confirmed diagnosis.<br>**Examples:** «Adenokarsinom i høyre lungeoverlapp, PAD-verifisert 12.03.» (Adenocarcinoma of the right upper lobe, verified by pathology 12.03.) → diagnosis C34.1, laterality Right, method Histological. |
| Primary diagnosis | Cancer patient pathway (tumour group) |  | Childhood cancer; Bone marrow and blood cancer; Breast cancer; Gynaecological cancer; Brain tumour; Head and neck cancer; Skin cancer; Cancer of the endocrine glands; Cancer of the digestive system; Cancer of the male genital organs; Cancer of the kidney and urinary tract; Lung cancer; Lymphoma; Neuroendocrine cancer; Sarcoma; Cancer of unknown primary/other cancer; Eye cancer | enum | Overall tumour group/cancer patient pathway the course belongs to. |
| Primary diagnosis | Primary diagnosis |  | ICD-10 | coded_value | Confirmed primary cancer diagnosis as ICD-10 code and text. The original disease of this cancer pathway. |
| Primary diagnosis | Main diagnosis |  | ICD-10 | coded_value | Confirmed main diagnosis as ICD-10 code and text. The reason for the stay, e.g. a metastasis resulting from the primary diagnosis. |
| Primary diagnosis | Anatomical location | Shoulder | Free text | string | Organ/body site of the primary tumour. |
| Primary diagnosis | Anatomical location, laterality | Right | Free text | string | Side of the primary tumour in paired organs. |
| Primary diagnosis | Date/time of clinical confirmation |  | ISO date/time | datetime | Date the diagnosis was confirmed (typically the date of the pathology/biopsy report). |
| Primary diagnosis | Basis of diagnosis (and TNM) |  | Clinical; Histological; Pathological; Radiological; Other diagnostics | enum | The most reliable basis for the diagnosis. |
| Primary diagnosis | Multifocal tumour |  | Yes; No | enum | Several tumour foci of the same cancer type in the same organ. |
| Primary diagnosis | Multiple primary tumours |  | Yes; No | enum | Two or more independent primary cancers at the same time. |
| Primary diagnosis | Morphological diagnosis |  | Free text | string | Histological type as described in the pathology report, e.g. «plateepitelkarsinom» (squamous cell carcinoma). |
| **Staging of solid tumours** |  |  |  |  | **Context:** TNM classification (clinical and pathological) of the primary tumour, lymph nodes and distant metastases.<br>**Synonyms:** TNM, stadium, stage, cT, cN, cM, pT, pN, pM, ycT/ypT (after neoadjuvant treatment), rT (recurrence), «T2N1M0», UICC, AJCC.<br>**Do not confuse with:** ypTNM after neoadjuvant treatment is not the primary pathological TNM; include it only if the schema has a field for it. Gleason, ISUP, grade and Ki-67 are not TNM.<br>**Patterns:** Composite strings such as «cT3bN1M0» or «pT2 pN0 (0/12)» are split into T, N and M. |
| Staging of solid tumours | Clinical TNM: Primary tumour (T) |  | cTx; cT0; cTis; cT1; cT1mic; cT1a; cT1b; cT1c; cT2; cT2a; cT2b; cT3; cT4; cT4a; cT4b; cT4c; cT4d | enum | Clinical T category (from examination and imaging). |
| Staging of solid tumours | Clinical TNM: Regional lymph nodes (N) |  | cNx; cN0; cN1; cN2; cN2a; cN2b; cN3; cN3a; cN3b | enum | Clinical N category. |
| Staging of solid tumours | Clinical TNM: Distant metastasis (M) |  | cM0; cM1; cM1a; cM1b | enum | Clinical M category. |
| Staging of solid tumours | Clinical recurrence (r) |  | Yes; No | enum | Whether the classification applies to a recurrence (r prefix). |
| Staging of solid tumours | Pathological TNM: Primary tumour (T) |  | pTx; pT0; pTis; pT1; pT1mic; pT1a; pT1b; pT1c; pT2; pT2a; pT2b; pT3; pT4; pT4a; pT4b; pT4c; pT4d | enum | Pathological T category from the surgical specimen. |
| Staging of solid tumours | Pathological TNM: Regional lymph nodes (N) |  | pNx; pN0; pN1; pN2; pN2a; pN2b; pN3; pN3a; pN3b | enum | Pathological N category. |
| Staging of solid tumours | Pathological TNM: Distant metastasis (M) |  | pM0; pM1; pM1a; pM1b | enum | Pathological M category. |
| Staging of solid tumours | Pathological recurrence (r) |  | Yes; No | enum | Whether the classification applies to a recurrence (r prefix). |
| Staging of solid tumours | TNM version | AJCC v8 | Text | string | Edition of TNM/AJCC, e.g. «AJCC v8» or «UICC 8». If not stated, UICC is usually used. |
| **Staging** |  |  |  |  | **Context:** Staging or grading systems other than TNM.<br>**Synonyms:** FIGO, FNCLCC, Ann Arbor, Lugano, ISS, Gleason, ISUP, WHO grade, grade 1–3, Binet, Rai.<br>**Do not confuse with:** CTCAE grade (adverse events) and ECOG (performance status). |
| Staging | Other tumour staging classification: type |  | FIGO stage; FNCLCC soft tissue; WHO bone; Modified NIH criteria; Other | enum | Which classification system is used. |
| Staging | Other tumour staging classification: grade | 3 | Numeric/text | string | The result in the chosen system, e.g. «IIB» or «3». |
| **Metastases** |  |  |  |  | **Context:** Regional lymph node metastases and distant metastases at diagnosis, with location and method of detection. Must be seen together with TNM staging: with N/M > 0 and none of these fields described, still assume metastasis, but without the additional information given here.<br>**Synonyms:** metastase, met., mets, spredning (spread), lymfeknutemetastase, glandelmetastase, patologiske glandler (pathological nodes), «forstørrede lymfeknuter» (enlarged lymph nodes), fjernspredning (distant spread), skjelettmetastaser, levermetastaser, lungemetastaser, hjernemetastaser, oligometastatisk, SN/sentinel node, schildvaktlymfeknute.<br>**Do not confuse with:** Reactive/non-specific lymph nodes. «Ingen tegn til metastaser» (no sign of metastases) gives No, not an empty field. |
| Metastases | Regional lymph node metastasis |  | Yes; No | enum | Whether metastases in regional lymph nodes have been detected. |
| Metastases | Method of detection, regional lymph node metastases |  | Biopsy; Other; Imaging; Cytology; Sentinel node removal; Resection; Unknown | enum | How the lymph node metastases were detected. SN = sentinel node. |
| Metastases | Anatomical location of lymph node metastasis | Pelvis | Free text | string | Lymph node station/region, e.g. «bekken» (pelvis), «nivå II hals» (neck level II). |
| Metastases | Laterality |  | Right; Left; Bilateral; Midline; Unknown | enum | Side of the lymph node metastasis. |
| Metastases | Distant metastases |  | Yes; No | enum | Whether distant metastases have been detected. |
| Metastases | Method of detection, distant metastases |  | Biopsy; Other; Imaging; Cytology; Sentinel node removal; Resection; Unknown | enum | How the distant metastases were detected. |
| Metastases | Anatomical location of distant metastasis | Liver | Free text | string | Organ of the distant metastasis, e.g. «lever» (liver), «skjelett» (skeleton). |
| Metastases | Laterality |  | Right; Left; Bilateral; Midline; Unknown | enum | Side of the distant metastasis. |
| **Imaging** |  |  |  |  | **Context:** Radiological and nuclear medicine examinations used in work-up or follow-up.<br>**Synonyms:** CT, MR, MRI, PET, PET-CT, PSMA-PET, FDG-PET, rtg, røntgen (X-ray), thorax, UL, ultralyd (ultrasound), skjelettscintigrafi, bone scan, «beskrevet av radiolog» (reported by radiologist), «rtg-svar» (radiology report).<br>**Do not confuse with:** Planning CT for radiotherapy (doseplan-CT) is not diagnostic imaging. |
| Imaging | Modality |  | X-ray; MRI; CT; PET; Ultrasound; Bone scintigraphy | enum | Type of imaging examination. PET-CT is recorded as PET. |
| Imaging | Protocol/examination name | MRI whole spine | Free text | string | Name of the examination, e.g. «MR totalcolumna» (MRI whole spine). (Note: «protokoll» here is not a clinical trial.) |
| Imaging | Examination date |  | ISO date | date | Date of the examination. |
| **Relevant current comorbidity** |  |  |  |  | **Context:** Diseases other than cancer that affect treatment or prognosis.<br>**Synonyms:** tidligere sykdommer, TS:, tidl. syk. (previous illnesses), kjent med (known to have), komorbiditet, «har også» (also has), hypertensjon, diabetes (DM1/DM2), KOLS (COPD), hjertesvikt (heart failure), AF/atrieflimmer (atrial fibrillation), angina, hjerteinfarkt (myocardial infarction), hjerneslag (stroke), nyresvikt (renal failure), demens, autoimmune disease.<br>**Do not confuse with:** Previous cancer (separate context). Regular medication without a stated diagnosis. |
| Relevant current comorbidity | Condition group | Cardiovascular disease | ICD-10 chapter | coded_value | Disease group (ICD-10 chapter), e.g. cardiovascular disease. |
| Relevant current comorbidity | Condition | I25.3 Aneurysm of heart | ICD-10 | coded_value | Specific diagnosis as ICD-10 code and text. |
| **Previous cancer and cancer treatment** |  |  |  |  | **Context:** Cancer and cancer treatment the patient has had before the current pathway.<br>**Synonyms:** tidligere kreft, tidl. ca. (previous cancer), «operert for … i 2015» (operated for … in 2015), «fikk strålebehandling mot …» (received radiotherapy to …), tidligere bestrålt (previously irradiated), tidligere kjemo, ferdigbehandlet (treatment completed), kontrollforløp (follow-up), kurert for (cured of), i remisjon (in remission).<br>**Do not confuse with:** Treatment in the current pathway. Recurrence of the same cancer belongs to primary diagnosis/staging (r) if that is what is being treated now. |
| Previous cancer and cancer treatment | Has the patient had cancer previously | Yes | Yes; No; Uncertain | enum | Whether the patient has had another cancer diagnosis before the current pathway. |
| Previous cancer and cancer treatment | Previous cancer diagnosis | C76.3 Malignant neoplasm of pelvis | ICD-10 | coded_value | Previous cancer diagnosis as ICD-10 code and text. |
| Previous cancer and cancer treatment | Date confirmed |  | ISO date | date | Approximate date of the previous diagnosis; the year is sufficient. |
| Previous cancer and cancer treatment | Has the patient received previous cancer treatment | Yes | Yes; No; Uncertain | enum | Whether the patient has received cancer treatment before the current pathway. |
| Previous cancer and cancer treatment | Procedure name | WEOA00 External beam radiotherapy, high energy (MV) | NCSP (NKPK) | coded_value | Previous treatment as NCSP code and text (radiotherapy, surgery, systemic). |
| Previous cancer and cancer treatment | Treatment start |  | ISO date | date | Start date of the previous treatment. |
| Previous cancer and cancer treatment | Treatment end |  | ISO date | date | End date of the previous treatment. |
| **Biomarkers** |  |  |  |  | **Context:** Samples and analyses (pathology, molecular pathology, blood tests) relevant for diagnosis or choice of treatment.<br>**Synonyms:** PAD, biopsi, prøvesvar (test result), rekv.nr., immunhistokjemi, IHC, ER/PR, HER2, Ki-67, PD-L1, p16, HPV, EGFR, ALK, KRAS, BRAF, BRCA1/2, MSI/MMR, IDH, MGMT, 1p/19q, PSA, CEA, CA-125, NGS, mutasjon, «positiv/negativ».<br>**Do not confuse with:** Routine blood tests (Hb, CRP, creatinine) unless used as a tumour marker.<br>**Patterns:** Test name and result usually appear together: «p16 positiv», «ER 90 %», «PSA 12,3». |
| Biomarkers | Requisition number |  | Free text | string | Requisition/sample number from the laboratory. |
| Biomarkers | Sample date |  | ISO date | date | Date the sample was taken. |
| Biomarkers | Specimen name/ID | 1-HØ; 2-HØ | Free text | string | The laboratory's labelling of the sample tube/block, e.g. «1-HØ». |
| Biomarkers | Sampling method | Surgical biopsy of breast | Free text | string | How the sample was taken, e.g. «grovnålsbiopsi» (core needle biopsy), «reseksjon» (resection). |
| Biomarkers | Specimen type | Tissue | Cells; tissue; cerebrospinal fluid sample | enum | Cells, tissue or cerebrospinal fluid. |
| Biomarkers | Test name | P16; DNA-BRCA2 | Free text | string | Name of the test/marker. |
| Biomarkers | Test result | Positive | Free text | string | Result as stated, e.g. «positiv», «90 %». |
| Biomarkers | Measurement type | Depth | Free text | string | Type of measurement, e.g. depth, size, margin. |
| Biomarkers | Measurement value | 2 mm | Free text | string | Measured value with unit. |
| **Performance status** |  |  |  |  | **Context:** General condition/functional level at diagnosis or start of treatment.<br>**Synonyms:** ECOG, WHO-status, WHO performance status, PS, allmenntilstand, AT (general condition), Karnofsky, KPS, CFS, Clinical Frailty Scale, skrøpelighet (frailty), «oppegående» (ambulatory), «sengeliggende» (bedridden), «i full jobb» (working full time).<br>**Do not confuse with:** «WHO grade» of a tumour (staging). CTCAE grade.<br>**Patterns:** «ECOG 1», «WHO 0–1», «PS 2». For a range, choose the highest value and flag uncertainty. Karnofsky can be converted approximately (100–90 → 0, 80–70 → 1, 60–50 → 2, 40–30 → 3, 20–10 → 4). |
| Performance status | ECOG score |  | 0-5 | integer | ECOG/WHO performance status 0–5. |
| Performance status | CFS score (Clinical Frailty Scale) |  | 1-9 | integer | Clinical Frailty Scale 1–9. Usually used for older patients, over 65 or 70 years. |
| **Baseline (CTCAE)** |  |  |  |  | **Context:** Symptoms/complaints before start of treatment, graded by CTCAE v5. Used as reference for later adverse events.<br>**Synonyms:** plager (complaints), symptomer, «CTCAE grad», «gr. 2».<br>**Do not confuse with:** Adverse events after start of treatment (belong to follow-up). Cancer symptoms may still be recorded as baseline. |
| Baseline (CTCAE) | CTCAE v5 term | Xerostomia | MedDRA | coded_value | CTCAE v5 term (MedDRA), e.g. «Dry mouth». |
| Baseline (CTCAE) | CTCAE v5 grade |  | 0-5 | integer | Grade 0–5. Give a grade only if explicitly stated or clearly described. |
| **Clinical trials** |  |  |  |  | **Context:** Participation in, or assessment for, a clinical trial/research protocol in connection with the pathway.<br>**Synonyms:** studie, studiepasient (trial patient), klinisk studie, forskningsstudie, utprøving, protokoll, studieprotokoll (protocol), inkludert i (included in), randomisert til (randomised to), randomisering, studiearm, standardarm, eksperimentell arm, screenet, screening, informert samtykke (informed consent), samtykket til deltakelse (consented to participate), eligible, inklusjonskriterier, eksklusjonskriterier, studiesykepleier (trial nurse), studiekoordinator, EudraCT, CTIS, NCT number, REK (regional ethics committee).<br>**Do not confuse with:** *Treatment protocol / guideline*: «behandles etter NBCG-protokoll» (treated according to the NBCG protocol), «kjemoprotokoll», «standard protokoll», «etter nasjonalt handlingsprogram» (according to national guidelines) are not trials unless inclusion, randomisation or consent is mentioned; *MRI/CT protocol* (imaging); *Quality registries* (NORPREG, Cancer Registry of Norway) are not clinical trials.<br>**Patterns:** Trial names are often acronyms in capital letters, often with numbers, hyphens or a group prefix (e.g. «PROGLIO», «DBCG RT-NATURAL», «NORDIC-9», «KEYNOTE-xxx»). Record unknown names verbatim, even if they are not in any known list. Status is derived from the verb: «vurderes for»/«screenes» (considered for/screened) → assessed; «inkludert»/«randomisert» → included; «ønsker ikke»/«ikke aktuell» (declines/not eligible) → declined/not eligible.<br>**Examples:** «Pasienten er inkludert i PROGLIO-studien, randomisert til protonarm.» (The patient is included in the PROGLIO trial, randomised to the proton arm.) → name: PROGLIO, status: included; «Vurderes for protokoll NORDIC-9.» (Considered for the NORDIC-9 protocol.) → name: NORDIC-9, status: assessed; «Behandles etter gjeldende protokoll for rektumcancer.» (Treated according to the current protocol for rectal cancer.) → no trial.<br>**Suggested additional fields:** status (assessed/screened, included, declined/not eligible, completed); verbatim text excerpt as evidence. |
| Clinical trials | Name of clinical trial | PROGLIO | Local/national trial list | string | The trial name/acronym as written in the text. |


## Treatment summary
| Category | Parameter name | Example | Value set | Type | LLM description |
|---|---|---|---|---|---|
| **Treatment summary** |  |  |  |  | **Context:** Overall treatment plan as decided at the MDT meeting, and the sequence of treatment modalities.<br>**Synonyms:** MDT, tverrfaglig møte (multidisciplinary meeting), multidisiplinært team, behandlingsplan (treatment plan), kurativ, kurativt siktemål (curative intent), radikal, palliativ, livsforlengende (life-prolonging), symptomlindrende, lindrende (symptom relief), lokal kontroll, neoadjuvant, preoperativ, induksjon, konkomitant, kjemoradioterapi, adjuvant, postoperativ.<br>**Do not confuse with:** The intent of individual treatments may differ from the MDT intent; use the MDT conclusion. |
| Treatment summary | Treatment intent at MDT (multidisciplinary team meeting) |  | Curative; Non-curative (life-prolonging); Non-curative (symptom relief); Non-curative (local control) | enum | The aim of the treatment as decided at the MDT. «Radikal» (radical) = curative. |
| Treatment summary | Treatment sequence (relative to surgery) |  | Neoadjuvant; Concomitant; Adjuvant; Neoadjuvant + concomitant; Neoadjuvant + adjuvant; Concomitant + adjuvant; Neoadjuvant + concomitant + adjuvant | enum | When non-surgical treatment is given relative to surgery. |
| **Radiotherapy** |  |  |  |  | **Context:** Radiotherapy given in the current pathway.<br>**Synonyms:** strålebehandling, stråleterapi, RT, ERT, bestråling (irradiation), fraksjoner, fx, fr, Gy, dose, boost, SIB, VMAT, IMRT, SBRT, SRS, stereotaksi, protonbehandling, protonterapi, brakyterapi, HDR, PDR, radiojod (radioiodine), Lutetium/Lu-177, rebestråling, re-RT, tidligere bestrålt område (previously irradiated area), komparativ plan, protonplan, sammenlignende doseplan (comparative plan).<br>**Do not confuse with:** Previous radiotherapy (separate context). The planning CT is not the start of treatment.<br>**Patterns:** «60 Gy/30 fx», «5 × 5 Gy», «68/60/50 Gy SIB», «2 Gy × 25». |
| Radiotherapy | Type of radiotherapy |  | Photon; Electron; Proton; Carbon ion; Brachytherapy; Radionuclide therapy | enum | Radiation type/treatment form. |
| Radiotherapy | Date of first fraction |  | ISO date | date | Date of the first delivered fraction. |
| Radiotherapy | Date of last fraction |  | ISO date | date | Date of the last delivered fraction. |
| Radiotherapy | Summary of dose and fractionation | VMAT/SIB 32 fx, 6 fx/wk 68/60/50 Gy | Free text | string | Short free text on technique, dose and fractionation, as written in the text. |
| Radiotherapy | Is the current treatment a re-irradiation |  | Re-irradiation type 1; Re-irradiation type 2; Repeat organ irradiation (same organ, no cumulative risk); Repeat irradiation (different organ); No | enum | Whether the treatment overlaps a previously irradiated area, and if so which type of re-irradiation. |
| Radiotherapy | Has a comparative proton plan been made |  | Yes; No | enum | Whether a comparative proton plan has been made (e.g. to assess proton therapy). |
| **Surgery** |  |  |  |  | **Context:** Surgical procedures for the cancer in the current pathway.<br>**Synonyms:** operert, operasjon, op., reseksjon, -ektomi (e.g. prostatektomi, mastektomi), lobektomi, eksisjon, disseksjon, glandeltoilette (lymph node dissection), laparoskopisk, robotassistert, R0/R1/R2, NCSP code.<br>**Do not confuse with:** Diagnostic biopsies (recorded under biomarkers/diagnosis), insertion of fiducial markers or PEG/port. |
| Surgery | Procedure code | CKD45 Endocryosurgery of retina | NCSP | coded_value | The procedure as NCSP code and text. |
| Surgery | Surgery performed for |  | Primary tumour; Local recurrence of primary tumour; Metastasis; Complications; Other | enum | What the procedure was aimed at. |
| Surgery | Date of surgery |  | ISO date | date | Date of surgery. |
| **Systemic anticancer therapy** |  |  |  |  | **Context:** Systemic anticancer therapy (SACT) in the current pathway.<br>**Synonyms:** kjemo, cytostatika, kur (course), regime, syklus, immunterapi, sjekkpunkthemmer (checkpoint inhibitor), PD-1, hormonbehandling, antihormonell, ADT, kastrasjonsbehandling (castration therapy), målrettet behandling (targeted therapy), TKI, antistoff (antibody), regimen names (FOLFOX, CAPOX, EC, TC, weekly cisplatin, temozolomide), active substance names.<br>**Do not confuse with:** Supportive medication (antiemetics, steroids as premedication, analgesics). |
| Systemic anticancer therapy | Name of drug/active substance/regimen | Capromab pendetide | Free text | string | Active substance, product name or regimen name. |
| Systemic anticancer therapy | Treatment category/type of systemic therapy |  | Chemotherapy; Immunotherapy; Hormonal therapy; Targeted therapy (small molecules) | enum | Type of systemic treatment. |
| Systemic anticancer therapy | Total amount in the period (amount/unit) | 48 µl | Amount + unit | string | Total amount given with unit, if stated. |
| Systemic anticancer therapy | Start date |  | ISO date | date | Date of the first dose. |
| Systemic anticancer therapy | End date |  | ISO date | date | Date of the last dose. |



## Follow-up
| Part | Category | Parameter name | Value set | Type | LLM description |
|---|---|---|---|---|---|
| Common to all reports | **Administrative personal data** |  |  |  | **Context:** Metadata about the follow-up report. Normally filled in automatically, not from free text. |
| Common to all reports | Administrative personal data | Report source (may be other than the radiotherapy centre) | Free text | string | Institution/department that sent the report. |
| Common to all reports | Administrative personal data | Registration date (report sent) | ISO date | date | Date the report was sent. |
| Common to all reports | Administrative personal data | Unique form identifier | UUID/local ID | string | Unique ID of the form. |
| Common to all reports | Administrative personal data | User identifier of the sender | Local user ID | string | Local user ID of the sender. |
| Common to all reports | **Demographics** |  |  |  | **Context:** As in *Admission and work-up*. |
| Common to all reports | Demographics | National identity number | Norwegian national identity number / D-number | string | 11-digit national identity number or D-number. |
| Common to all reports | Demographics | Municipality number (also in NPR) | Norwegian municipality numbers | coded_value | 4-digit municipality number (Statistics Norway) of the patient's municipality of residence. |
| Common to all reports | Demographics | Date of birth (also in NPR) | ISO date | date | The patient's date of birth. |
| Follow-up report | **Vital signs** |  |  |  | **Context:** As in *Admission and work-up*. |
| Follow-up report | Vital signs | Body weight [kg] | Numeric | number | Body weight in kg closest to diagnosis/start of treatment. |
| Follow-up report | Vital signs | Date of weight/height | ISO date | date | Date weight/height was measured. |
| Follow-up report | Vital signs | Height [cm] | Numeric | number | Body height in cm. |
| Follow-up report | **Disease status** |  |  |  | **Context:** Disease status at follow-up after treatment.<br>**Synonyms:** kontroll, oppfølging (follow-up), «ingen tegn til residiv» (no sign of recurrence), NED, tumorfri (tumour-free), komplett respons, CR, partiell respons, PR, stabil sykdom, SD, progresjon, PD, residiv, tilbakefall (relapse), lokalt residiv, regionalt residiv, biokjemisk residiv, PSA-stigning (rising PSA), nyoppståtte metastaser (new metastases), RECIST, RANO.<br>**Do not confuse with:** «PR» may mean partial response or progesterone receptor (biomarker). «Stabil» about general condition is not stable disease. |
| Follow-up report | Disease status | Disease status | Not applicable; No evidence of disease; Regression; Stable disease; Progression; Local recurrence; Locoregional recurrence; Biochemical recurrence | enum | Disease status at the follow-up visit. |
| Follow-up report | Disease status | Distant metastasis | Yes; No | enum | Whether new distant metastases have been detected. |
| Follow-up report | Disease status | Other | Yes; No | enum | Whether there is other relevant disease development. |
| Follow-up report | Disease status | Other/free text | Free text | string | Description of other disease development. |
| Follow-up report | Disease status | Basis for disease status | Clinical examination; Imaging; Pathology/Histology; Biochemistry; Other | multi_enum | What the disease status is based on (may be several). |
| Follow-up report | Disease status | Method of identification/free text | Free text | string | Free text on how the status was determined. |
| Follow-up report | Disease status | Date of detection | ISO date | date | Date of the examination that established the status. |
| Follow-up report | **Performance status** |  |  |  | **Context:** As in *Admission and work-up*. |
| Follow-up report | Performance status | ECOG score | 0-5 | integer | ECOG/WHO performance status 0–5. |
| Follow-up report | Performance status | CFS score (Clinical Frailty Scale) | 1-9 | integer | Clinical Frailty Scale 1–9. |
| Follow-up report | **Adverse events** |  |  |  | **Context:** Adverse events/late effects after treatment, graded by CTCAE v5 (not baseline).<br>**Synonyms:** senbivirkning, senskade (late effect), siden forrige kontroll (since last follow-up), tiltagende (increasing); otherwise as under Baseline (CTCAE). |
| Follow-up report | Adverse events | CTCAE v5 term | MedDRA | coded_value | CTCAE v5 term (MedDRA), e.g. «Dry mouth». |
| Follow-up report | Adverse events | CTCAE v5 grade | 0-5 | integer | Grade 0–5. Give a grade only if explicitly stated or clearly described. |
| Follow-up report | **Relevant biomarkers (not first priority)** |  |  |  | **Context:** As in *Admission and work-up*. |
| Follow-up report | Relevant biomarkers (not first priority) | Semi-structured biomarker text | Free text (first version) | string | Free text on relevant biomarker results at the follow-up visit, e.g. «PSA 0,2». |
| Follow-up report | **Clinical trials (not first priority)** |  |  |  | **Context:** As in *Admission and work-up*. |
| Follow-up report | Clinical trials (not first priority) | Name of clinical trial | Free text (first version) | string | The trial name/acronym as written in the text. |
