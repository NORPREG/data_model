# NORPREG NPR data model
Written 2026-12-14. English translation of [../npr_datamodel.md](../npr_datamodel.md); the Norwegian version and the Pydantic model are authoritative.

The purpose of this document is to give a concise, human-readable schema of the NPR report (radiotherapy reporting to the Norwegian Patient Registry, *Norsk pasientregister*) as received in NORPREG. The NPR report is extracted from the oncology information system (OIS) and is used both as an independent data source and as the source of delivered fractions in the RT data model (in particular for Mosaiq systems). See also [clinical_datamodel.md](clinical_datamodel.md) and [rt_datamodel.md](rt_datamodel.md).

The NPR variable names (`InnDato`, `BehSerieId`, …) are defined by the Norwegian Patient Registry and are kept in Norwegian. Parameter names and descriptions have been translated.

Sources in the repository:
- [model/Datamodel/NPR.py](../../model/Datamodel/NPR.py)
- [Terminologies/REDCap RT data dictionary.csv](../Terminologies/REDCap%20RT%20data%20dictionary.csv) (form `npr`)
- [Terminologies/prosedyrekoder_2025.csv](../Terminologies/prosedyrekoder_2025.csv)
- [Terminologies/ncsp_2025.csv](../Terminologies/ncsp_2025.csv)
- [Terminologies/regionskoder_2025.csv](../Terminologies/regionskoder_2025.csv)
- [Terminologies/ICD10.csv](../Terminologies/ICD10.csv)

## Structure
Pydantic: `NPR.NPR` · instrument: `npr` · REDCap form: `npr`

The NPR report has one row per contact (`Kno`), i.e. per attendance/treatment fraction or treatment planning procedure. The report is a repeating REDCap instrument under the patient (`record_id`).

The **Use** column states how the field is handled:
- **Transferred**: Transferred to NORPREG.
- **Documentation only** (`document_only`): Present in the source report but not transferred (directly identifying or redundant fields).
- **Transfer only** (`transfer_only`): Technical fields for the REDCap transfer (`redcap_repeat_instance`, `redcap_repeat_instrument`) and `record_id`.

Note that the dose fields are defined as `str` in the Pydantic model but contain decimal numbers (Gy).

## Linkage
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `record_id` | Patient key in NORPREG |  |  | Free text |  | string | Transfer only |
| `Kno` | Contact ID | Unique identifier of the attendance / treatment fraction |  | Free text |  | string | Transferred |
| `PlanUID` | Plan UID | Unique identifier of the treatment plan, equal to the SOP Instance UID of the RT Plan |  | Free text |  | string | Transferred |
| `BehSerieId` | Treatment course ID | From the OIS. Used as the global Course ID in NORPREG |  | Free text |  | string | Transferred |
| `PIDno` | Pseudonymised key in ARIA |  |  | Free text |  | string | Documentation only |

## Contact
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `InnDato` | Contact start date/time | Start time of the fraction |  | ISO date/time |  | datetime | Transferred |
| `UtDato` | Contact end date/time | End time of the fraction |  | ISO date/time |  | datetime | Transferred |
| `Omsorg` | Level of care | Outpatient or inpatient contact |  | 3; 8 | FinnKode 8406 | enum | Transferred |
| `NyPas` | New patient | Indicates whether this is the patient's first fraction (1) or not (0) |  | 1 = first fraction; 0 = not first |  | string | Transferred |

## Treatment course
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `BehSerieNavn` | Treatment course name |  |  | Free text |  | string | Transferred |
| `BehSerieStart` | Start time of the treatment course |  |  | ISO date/time |  | datetime | Transferred |
| `Intensjon` | Intent | Treatment intent |  | Kurativ (curative); Palliativ (palliative); Annet (other); Ukjent (unknown) | FinnKode 9186 | enum | Transferred |
| `Hdiag` | Diagnosis code |  |  | [ICD10.csv](../Terminologies/ICD10.csv) | ICD10 | coded_value | Transferred |

## Treatment
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `Pkode` | Procedure code | Type of treatment or treatment planning |  | [prosedyrekoder_2025.csv](../Terminologies/prosedyrekoder_2025.csv) (excerpt, see below); full code system in [ncsp_2025.csv](../Terminologies/ncsp_2025.csv) | Norsk klinisk prosedyrekodeverk (FinnKode 7275) | coded_value | Transferred |
| `Machine` | Machine ID | Unique identifier of the treatment machine |  | Free text |  | string | Transferred |
| `RegionKode` | Region code | ID of the anatomical region specified for radiotherapy |  | [regionskoder_2025.csv](../Terminologies/regionskoder_2025.csv) | FinnKode 9184 | coded_value | Transferred |
| `RegionNavn` | Region name | Name of the anatomical region specified for radiotherapy |  | [regionskoder_2025.csv](../Terminologies/regionskoder_2025.csv) | FinnKode 9184 | coded_value | Transferred |
| `RefVolumNavn` | Reference volume name | Corresponds to the primary Dose Reference |  | Free text |  | string | Transferred |
| `RefVolumId` | Reference volume ID | Unique identifier of the reference volume |  | Free text |  | string | Transferred |

## Dose
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `PlanTotDose` | Total planned dose | To the primary Dose Reference | Gy | Numeric |  | string (numeric) | Transferred |
| `PlanDose` | Planned dose per fraction | To the primary Dose Reference | Gy | Numeric |  | string (numeric) | Transferred |
| `GittDose` | Delivered dose per fraction | To the primary Dose Reference | Gy | Numeric |  | string (numeric) | Transferred |
| `DoseKorr` | Dose correction | Added for re-irradiation | Gy | Numeric |  | string (numeric) | Transferred |
| `DKMerknad` | Dose correction remark |  |  | Free text |  | string | Transferred |

## Demographics
| Variable | Parameter name | Description | Unit | Value set | Terminology | Type | Use |
|---|---|---|---|---|---|---|---|
| `PersNo` | National identity number |  |  | Norwegian national identity number / D-number |  | string | Documentation only |
| `Fodselsdato` | Date of birth |  |  | ISO date |  | date | Transferred |
| `Fodselsar` | Year of birth |  |  | Free text |  | string | Documentation only |
| `Kjonn` | Sex | Sex. 0 = Unknown, 1 = Male, 2 = Female, 9 = Other |  | 0 = Unknown; 1 = Male; 2 = Female; 9 = Other | FinnKode 3101 | enum | Transferred |
| `Komm` | Municipality number |  |  | Municipality number (4 digits, Statistics Norway) |  | coded_value | Transferred |
| `Bydel` | City district number | Only relevant for Oslo |  | City district number | FinnKode 3403 | coded_value | Transferred |

## Linkage to the RT data model
The NPR report is linked to the DICOM-based RT data via the plan UID and the treatment course. The table lists the corresponding fields in [rt_datamodel.md](rt_datamodel.md).

| NPR field | RT field | Comment |
|---|---|---|
| `PlanUID` | `plan.plan_uid`, `fraction.fx_plan_uid`, `beam.beam_plan_uid`, `dose_reference.dr_plan_uid`, `structure.struct_plan_uid` | SOP Instance UID of the RT Plan |
| `BehSerieId` | `*_course_id` (e.g. `plan.plan_course_id`, `dicom.dcm_course_id`) | Used as the global Course ID in NORPREG |
| `InnDato` | `fraction.fx_datetime` | Time of the fraction |
| `GittDose` | `fraction.fx_dose_delivered` | Delivered dose per fraction to the primary Dose Reference |
| `PlanDose` | `plan.fx_dose_planned` | Planned dose per fraction |
| `PlanTotDose` | `plan.total_dose_planned`, `dose_reference.dr_dose_planned` (primary) | Total planned dose to the primary Dose Reference |
| `RefVolumNavn` | `dose_reference.ref_dr_name` (where `dr_is_primary` = true) | Primary Dose Reference |
| `Machine` | `fraction.treatment_machine_name`, `beam.treatment_machine` | Treatment machine |
| – | `plan.plan_delivered_source`, `structure.struct_delivered_source` = `NPR` | Indicates that the delivered dose was calculated from the NPR report |

## Procedure codes for radiotherapy (`prosedyrekoder_2025.csv`)
Excerpt of the Norwegian Classification of Surgical and Medical Procedures (NCSP/NKPK, FinnKode 7275) relevant for `Pkode`. The full code system is in [ncsp_2025.csv](../Terminologies/ncsp_2025.csv). The descriptions below are unofficial English translations of the Norwegian code texts.

| Code | Description |
|---|---|
| `WEGT00` | Verification of radiation field, static |
| `WEGT05` | Verification of radiation field, dynamic |
| `WEGT10` | Verification of patient anatomy before treatment, static |
| `WEGT15` | Verification of source/applicator position in brachytherapy |
| `WEGT20` | Dosimetric verification of patient doses |
| `WEGX07` | Simulation of radiation fields before treatment on a simulator or treatment machine without a CT-based treatment plan |
| `WEGX11` | CT-based treatment plan without simulator, with automatically generated or no delineated target volume, one target volume |
| `WEGX12` | CT-based treatment plan without simulator, with automatically generated or no delineated target volume, two target volumes |
| `WEGX13` | CT-based treatment plan without simulator, with automatically generated or no delineated target volume, at least three target volumes |
| `WEGX21` | CT-based treatment plan with one manually delineated target volume |
| `WEGX22` | CT-based treatment plan with two manually delineated target volumes |
| `WEGX23` | CT-based treatment plan with at least three manually delineated target volumes |
| `WEGX31` | IMRT/VMAT treatment plan with one manually delineated target volume |
| `WEGX32` | IMRT/VMAT treatment plan with two manually delineated target volumes |
| `WEGX33` | IMRT/VMAT treatment plan with at least three manually delineated target volumes |
| `WEGX34` | 4D treatment plan with/without IMRT/VMAT |
| `WEGX40` | Treatment plan for special techniques, not classified elsewhere |
| `WEGX45` | Treatment planning for brachytherapy |
| `WEGX50` | Implantation of fiducial marker for localisation of radiation field |
| `WEGX60` | MR-based treatment plan, head |
| `WEGX61` | MR-based treatment plan, neck |
| `WEGX62` | MR-based treatment plan, pelvis |
| `WEGX70` | Nuclear medicine tumor dosimetry |
| `WEGX71` | Nuclear medicine dosimetry, MTA |
| `WEGX80` | Treatment plan for radionuclide therapy with respect to target volume |
| `WEGX81` | Treatment plan for radionuclide therapy with respect to normal tissue |
| `WEOA00` | External beam radiotherapy, high energy (MV) |
| `WEOA05` | External beam radiotherapy, low energy (kV) |
| `WEOA10` | External beam radiotherapy, total body |
| `WEOA15` | External beam radiotherapy with special equipment |
| `WEOA20` | Adaptive radiotherapy with replanning based on anatomical changes |
| `WEOB00` | Brachytherapy, applicator insertion |
| `WEOB05` | High dose rate (HDR) brachytherapy |
| `WEOB10` | Pulsed dose rate (PDR) brachytherapy |
| `WEOB15` | Low dose rate (LDR) brachytherapy |
| `WEOB20` | Intravascular brachytherapy (IVBT) |
| `WEOC00` | Proton therapy |
| `WEOC10` | Carbon ion therapy |

## Region codes (`regionskoder_2025.csv`)
`RegionKode`/`RegionNavn` specify the anatomical region treated with radiotherapy (FinnKode 9184). The code list has 369 codes and is found in [regionskoder_2025.csv](../Terminologies/regionskoder_2025.csv). The region names are in Norwegian. Examples:

| Code | Region (Norwegian) |
|---|---|
| `-1` | INGEN MARKERING |
| `1` | HODE/HALS, INS. OVERFL. |
| `2` | HODE/HALS, MULT.LOK. OVERFL. |
| `3` | ANSIKT, INS. OVERFL. |
| `4` | ANSIKT, MULT. LOK. OVERFL. |
| `5` | HODEBUNN OVERFL. |

## Remarks
- `Omsorg` (level of care, FinnKode 8406) has the allowed values `3` and `8` in the model; the meaning of the codes is not described in the repository beyond “outpatient or inpatient contact”.
- `Intensjon` (FinnKode 9186) uses Norwegian text values, not numeric codes.
- The REDCap dictionary has the title “Planlagt fraksjonskode [Gy]” (“planned fraction code”) for `PlanDose`; the Pydantic model uses “Planlagt fraksjonsdose” (planned dose per fraction).
- `PIDno`, `PersNo` and `Fodselsar` are `document_only`, are not transferred and are therefore not present in the REDCap form `npr`.
