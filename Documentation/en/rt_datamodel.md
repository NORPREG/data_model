# NORPREG RT data model
Written 2026-12-14. English translation of [../rt_datamodel.md](../rt_datamodel.md); the Norwegian version and the Pydantic models are authoritative.

The purpose of this document is to give a concise, human-readable schema of the radiotherapy (RT) data model in NORPREG. The data model describes data extracted automatically from DICOM objects (RT Plan, RT Structure Set, RT Dose, RT Treatment Record, CT) and reconciled with the NPR report from the oncology information system (OIS). See also [clinical_datamodel.md](clinical_datamodel.md) for the clinical data model and [npr_datamodel.md](npr_datamodel.md) for the NPR report.

Contents:
1. Tables per REDCap instrument (DICOM, plan, fraction, Dose Reference, beam, structures/DVH), generated from the Pydantic models
2. The Parquet archive for DVH and contour data (`Strukturer.py`)
3. Parameter definitions and value sets from `Terminologies/`
4. Known discrepancies between model and terminology

Free-text descriptions in the Pydantic models are in Norwegian and have been translated here; parameter names (`title`) are taken unchanged from the models where they are already in English. Code values (DICOM defined terms) are not translated.

Sources in the repository:
- [model/Datamodel/RT.py](../../model/Datamodel/RT.py)
- [model/Datamodel/Strukturer.py](../../model/Datamodel/Strukturer.py)
- [Terminologies/rt_parameter_definition.csv](../Terminologies/rt_parameter_definition.csv)
- [Terminologies/allowed_values/](../Terminologies/allowed_values/)
- [Terminologies/REDCap RT data dictionary.csv](../Terminologies/REDCap%20RT%20data%20dictionary.csv)

## Structure and linkage keys
Each patient is identified by `record_id` (a 7-character hexadecimal pseudonym, e.g. `a72bf40`). Below the patient, data are organised per treatment course (Course ID from the OIS, corresponding to `BehSerieId` in NPR) and per treatment plan (SOP Instance UID of the RT Plan). All RT instruments are repeating REDCap instruments.

```mermaid
flowchart TD
    P["Patient (record_id)"] --> C["Treatment course / Course ID (BehSerieId)"]
    C --> D["DICOM series (dicom)"]
    C --> PL["Treatment plan (plan) – plan_uid"]
    PL --> FX["Fractions (fraction)"]
    PL --> DR["Dose Reference (dose_reference)"]
    PL --> B["Treatment beams (beam)"]
    PL --> S["Structures/DVH (structure)"]
    PL -.-> PQ["Parquet archive: DVH curves and contours (Plan in Strukturer.py)"]
    FX -.-> NPR["NPR report (npr) – PlanUID / BehSerieId"]
```

| Instrument | Pydantic class | REDCap form | Link to treatment course | Link to plan | Granularity |
|---|---|---|---|---|---|
| DICOM datasets | `RT.DICOM` | `dicom` | `dcm_course_id` | – (via `study_instance_uid`/`series_instance_uid`) | One per DICOM series |
| Treatment plan | `RT.Plan` | `plan` | `plan_course_id` | `plan_uid` | One per RT Plan |
| Treatment fraction | `RT.Fraction` | `fraction` | `fx_course_id` | `fx_plan_uid` | One per delivered fraction |
| Dose Reference | `RT.DR` | `dosereference` | `dr_course_id` | `dr_plan_uid` | One per Dose Reference |
| Treatment beam | `RT.Beam` | `beam` | `beam_course_id` | `beam_plan_uid` | One per beam |
| Structures/DVH | `RT.DVH` | `structures` | `struct_course_id` | `struct_plan_uid` | One per structure per plan |
| Parquet archive | `Strukturer.Plan` | – (Parquet) | – | `plan_uid` | One per plan, lists per structure |

Common to all instruments:
- `record_id`: Linkage key in NORPREG (pseudonymised patient key).
- `redcap_repeat_instrument` / `redcap_repeat_instance`: Only used for transfer to REDCap (`transfer_only`), omitted from the tables below.
- The **Parameter name** column is the field's `title`, which is also used as alias in the Pydantic model. **Type** follows the same convention as in [clinical_datamodel.md](clinical_datamodel.md) (`string`, `number`, `integer`, `date`, `datetime`, `boolean`, `enum`, `coded_value`).
- DICOM dates (`DICOMDate`, `YYYYMMDD`) are normalised to ISO format `YYYY-MM-DD`.

## DICOM datasets
Pydantic: `RT.DICOM` · instrument: `dicom` · REDCap form: `dicom`

One row per DICOM series imported into NORPREG for the patient. Used for traceability and for linking to the plan, structure set, dose and images.

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `dcm_course_id` | DICOM Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `study_instance_uid` | Study instance UID | Linkage key to the DICOM dataset at Study level |  |  | Free text | string |
| `study_description` | Study description | Study description of the DICOM dataset at Study level |  |  | Free text | string |
| `import_datetime` | Import datetime | Date and time the dataset was imported into NORPREG |  |  | ISO date/time | datetime |
| `series_modality` | Series modality | Modality of the DICOM dataset at Series level |  |  | Free text | string |
| `series_description` | Series description | Series description of the DICOM dataset at Series level |  |  | Free text | string |
| `series_instance_uid` | Series instance UID | Linkage key to the DICOM dataset at Series level |  |  | Free text | string |
| `files_nb` | Files number | Number of files in the DICOM dataset for a single Series |  |  | Integer | integer |
| `series_date` | Series date | Date of the DICOM dataset at Series level |  |  | ISO date | date |
| `station_name` | Station name | Name of the device (station) that generated the DICOM dataset at Series level |  |  | Free text | string |

## Treatment plan
Pydantic: `RT.Plan` · instrument: `plan` · REDCap form: `plan`

One row per RT Plan (`plan_uid`). Combines information from the RT Plan with delivered doses calculated from RT Treatment Records (or from the NPR report, see `plan_delivered_source`).

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `plan_course_id` | FK Plan - Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `plan_uid` | Plan SOP Instance UID | SOP Instance UID of this RT Plan, used for linkage |  |  | Free text | string |
| `ct_study_date` | CT Study date | Date of the planning CT |  | `(0008,0020)` | ISO date | date |
| `plan_ct_series_uid` | CT Series UID | UID of the associated CT series |  | `(0020,000E)` | Free text | string |
| `plan_for_uid` | Frame of Reference UID |  |  | `(0020,0052)` | Free text | string |
| `plan_study_uid` | Plan Study UID |  |  | `(0020,000D)` | Free text | string |
| `plan_series_uid` | Plan Series UID |  |  | `(0020,000E)` | Free text | string |
| `plan_datetime` | RT Plan datetime | Date and time of the approved treatment plan |  | `(300A,0006)` | ISO date/time | datetime |
| `struct_datetime` | RT Structure datetime | Date and time of the delineated structures |  | `(3006,0008)` | ISO date/time | datetime |
| `dose_datetime` | RT Dose datetime | Date and time of the dose volume |  | `(300A,0006)` | ISO date/time | datetime |
| `plan_label_raw` | Plan label raw | Plan name (label) as given in the OIS |  | `(300A,0002)` | Free text | string |
| `plan_number` | Plan number | Plan number, NN or NN.M, as parsed from the OIS. Denotes treatment course.replan |  | `(300A,0002)` | Free text | string |
| `plan_name` | Plan name | Plan name without plan number |  | `(300A,0002)` | Free text | string |
| `total_dose_planned` | Total dose planned [Gy] | Planned dose in this treatment plan. Taken from the RT Plan | Gy | `(300A,0026)` | Numeric | number |
| `total_dose_delivered` | Total dose delivered [Gy] | Delivered dose in this treatment plan. Calculated as the summed dose to the (primary) Dose Reference in each treatment fraction / RT Record | Gy |  | Numeric | number |
| `fx_dose_planned` | Fraction dose planned [Gy] | Planned dose per fraction. Planned dose / number of fractions | Gy | `(300A,0026) / (300A,0078)` | Numeric | number |
| `fxs_planned` | Number of fractions planned | Planned number of fractions |  | `(300A,0078)` | Integer | integer |
| `fxs_delivered` | Number of fractions delivered | Delivered number of fractions (from the associated identified treatment fractions) |  | `(3008,0022)` | Integer | integer |
| `fx_delivered_from` | Fraction number delivered from | Lowest fraction number found in this treatment plan. Relevant for replanning |  | `(3008,0022)` | Integer | integer |
| `fx_delivered_to` | Fraction number delivered to | Highest fraction number found in this treatment plan. Relevant for replanning |  | `(3008,0022)` | Integer | integer |
| `fx_delivered_from_datetime` | Fraction datetime delivered from | First fraction date found in this treatment plan |  | `(3008,0250)` | ISO date/time | datetime |
| `fx_delivered_to_datetime` | Fraction datetime delivered to | Last fraction date found in this treatment plan |  | `(3008,0250)` | ISO date/time | datetime |
| `plan_completion` | Plan completion | Proportion of the planned Dose Reference dose that has been delivered for the whole treatment plan. Calculated as delivered dose to the primary Dose Reference from RT Records / planned dose to the primary Dose Reference. Given as a number between 0 (nothing delivered) and 1 (delivered as planned) |  |  | Numeric | number |
| `beam_count` | Beam count | Number of treatment beams in this treatment plan |  | `(300A,0080)` | Integer | integer |
| `patient_orientation` | Patient orientation | Patient position |  | `(0018,5100)` | HFP; HFS; HFDR; HFDL; FFDR; FFDL; FFP; FFS; LFP; LFS; RFP; RFS; AFDR; AFDL; PFDR; PFDL (see [plan_ct_patient_orientation.csv](../Terminologies/allowed_values/plan_ct_patient_orientation.csv)) | enum |
| `tps_manufacturer` | TPS manufacturer | Manufacturer of the Treatment Planning System (TPS) |  | `(0008,0070)` | Free text | string |
| `tps_software_name` | TPS software name | Software name of the Treatment Planning System (TPS) |  | `(0008,1090)` | Free text | string |
| `tps_software_version` | TPS software version | Software version of the Treatment Planning System (TPS). Comma-separated list if there are several. |  | `(0018,1020)` | Free text | string |
| `tx_modality` | Treatment modality | Treatment modality, based on `RadiationType`, including 3D or ARC. |  | `(300A,00C6)` | See [beam_tx_modality.csv](../Terminologies/allowed_values/beam_tx_modality.csv) | coded_value |
| `tx_time` | Treatment time | Treatment time, only relevant for brachytherapy | s | `(300A,0286)` | Numeric | number |
| `total_mu` | Total MUs | Total number of Monitor Units (MU) for the whole treatment plan |  | `(300A,0086)` | Numeric | number |
| `dose_grid_res_x` | Dose grid resolution X [mm] | Dose grid resolution in the X direction | mm | `(0028,0030)` | Numeric | number |
| `dose_grid_res_y` | Dose grid resolution X [mm] | Dose grid resolution in the Y direction | mm | `(0028,0030)` | Numeric | number |
| `heterogeneity_correction` | Heterogeneity correction | Tissue heterogeneity correction used in the dose calculation. Comma-separated list of the options used. |  | `(3004,0014)` | IMAGE; ROI_OVERRIDE; WATER (see [rtdose_heterogeneity_correction.csv](../Terminologies/allowed_values/rtdose_heterogeneity_correction.csv)) | coded_value |
| `complexity` | Plan complexity | Young's plan complexity, calculated with equal weighting in the X and Y directions (c1=c2=1). MU-weighted sum of the complexity of each beam, which in turn is an MU-weighted sum of the control point complexities. |  |  | Numeric | number |
| `plan_delivered_source` | Source for "delivered dose" | Which data source was used to calculate the delivered dose? |  |  | NPR; RTRECORD; (empty) | enum |

## Treatment fraction
Pydantic: `RT.Fraction` · instrument: `fraction` · REDCap form: `fraction`

One row per delivered fraction, taken from the RT Treatment Record and reconciled with the NPR report. For Mosaiq systems the NPR report is the primary source.

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `fx_course_id` | FK Fraction - Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `fx_plan_uid` | FK Fraction - Plan UID | Linkage key to the DICOM dataset at Plan UID level |  |  | Free text | string |
| `treatment_machine_name` | Treatment machine station name | Locally defined name of the treatment machine |  | `(300A,00B2)` | Free text | string |
| `treatment_machine_manufacturer` | Treatment machine manufacturer | Manufacturer of the treatment machine |  | `(0008,0070)` | Free text | string |
| `treatment_machine_model` | Treatment machine model name | Model name of the treatment machine |  | `(0008,1090)` | Free text | string |
| `fx_dose_delivered` | Fraction dose (delivered) [Gy] | Delivered dose for this treatment fraction. Summed BeamDose to the primary Dose Reference | Gy | `(300A,0084)` | Numeric | number |
| `fx_datetime` | Fraction datetime | Date and time of the treatment fraction |  | `(3008,0250)` | ISO date/time | datetime |
| `fx_number` | Fraction number | Fraction number (incrementing per fraction) |  | `(3008,0022)` | Integer | integer |
| `fx_mu_delivered` | Fraction MUs delivered | Number of Monitor Units (MU) delivered for this treatment fraction. Summed over all control points |  | `(3008,0044)` | Numeric | number |
| `fx_mu_planned` | Fraction MUs planned | Number of Monitor Units (MU) planned for this treatment fraction. Summed over all control points |  | `(3008,0042)` | Numeric | number |
| `fx_time_delivered` | Fraction time delivered [s] | Duration in seconds of this treatment fraction. Summed over the time of each delivered beam | s | `(3008,003B)` | Numeric | number |
| `cumulative_dose_delivered` | Cumulative dose delivered [Gy] | Cumulative dose so far for this treatment plan. Summed BeamDose to the primary Dose Reference in each RT Record | Gy | `(300A,0084)` | Numeric | number |
| `termination_status` | Termination status | Treatment termination status for this treatment fraction |  | `(3008,002A)` | NORMAL; OPERATOR; MACHINE; UNKNOWN (see [rtrecord_termination_status.csv](../Terminologies/allowed_values/rtrecord_termination_status.csv)) | enum |
| `termination_code` | Termination code | Treatment termination code for this treatment fraction |  |  | Free text | string |
| `verification_status` | Verification status | Treatment verification status for this treatment fraction |  | `(3008,002C)` | VERIFIED; VERIFIED_OVR; NOT_VERIFIED (see [rtrecord_verification_status.csv](../Terminologies/allowed_values/rtrecord_verification_status.csv)) | enum |
| `fx_completion` | Fraction completion | Proportion of the planned Dose Reference dose that has been delivered in this fraction. Calculated as delivered dose to the primary Dose Reference from RT Records / planned dose to the primary Dose Reference. Given as a number between 0 (nothing delivered) and 1 (delivered as planned) |  |  | Numeric | number |

## Dose Reference
Pydantic: `RT.DR` · instrument: `dose_reference` · REDCap form: `dosereference`

One row per Dose Reference (prescription/normalisation volume) in the plan. The primary Dose Reference (`dr_is_primary`) is used to calculate delivered doses and scaling factors.

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `dr_course_id` | FK Dose Reference - Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `dr_plan_uid` | FK Dose Reference - Plan UID | Linkage key to the DICOM dataset at Plan UID level |  |  | Free text | string |
| `dr_dose_uid` | RT DOse SOP Instance UID | Link to the dose grid (RT Dose) used for the calculation |  |  | Free text | string |
| `ref_dr_name` | Referenced Dose Reference name | Name of the Dose Reference, from the Description tag |  | `(300A,0016)` | Free text | string |
| `dr_type` | Dose Reference structure type | Dose Reference structure type |  | `(300A,0014)` | POINT; VOLUME; COORDINATES; SITE (see [dose_reference_volume_type.csv](../Terminologies/allowed_values/dose_reference_volume_type.csv)) | enum |
| `dr_ref_type` | Dose Reference type | Dose Reference category |  | `(300A,0020)` | TARGET; ORGAN_AT_RISK (see [dose_reference_reference_type.csv](../Terminologies/allowed_values/dose_reference_reference_type.csv)) | enum |
| `dr_dose_planned` | Planned dose to Dose Reference [Gy] | Planned dose to the Dose Reference | Gy | `(300A,0026)` | Numeric | number |
| `dr_dose_delivered` | Delivered dose to Dose Reference [Gy] | Delivered dose to the Dose Reference, summed over the treatment fractions | Gy |  | Numeric | number |
| `dr_max_dose` | Max dose to Dose Reference [Gy] | Maximum allowed dose to the Dose Reference | Gy |  | Numeric | number |
| `dr_is_primary` | Is the Dose Reference primary | Is this the primary Dose Reference? -> Used to calculate delivered doses |  | `(300A,061B)` | See [dose_reference_is_primary.csv](../Terminologies/allowed_values/dose_reference_is_primary.csv) | boolean |

## Treatment beam
Pydantic: `RT.Beam` · instrument: `beam` · REDCap form: `beam`

One row per treatment beam (field) in the plan. Geometry, MU and complexity are aggregated over the control points of the beam.

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `beam_course_id` | FK Beam - Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `beam_plan_uid` | FK Beam - Plan UID | Linkage key to the DICOM dataset at Plan UID level |  |  | Free text | string |
| `beam_tx_modality` | Treatment modality | Treatment modality derived from `radiation_type`, with a 3D / arc modifier where applicable. |  | `(300A,00C6)` | See [beam_tx_modality.csv](../Terminologies/allowed_values/beam_tx_modality.csv) | coded_value |
| `beam_number` | Beam number | Number identifying this beam |  | `(300A,00C0)` | Integer | integer |
| `beam_name` | Beam name | Beam name, often containing angle information |  | `(300A,00C3) / (300A,00C2)` | Free text | string |
| `fx_grp_number` | Fraction group number | Fraction group number |  | `(300A,0071)` | Integer | integer |
| `fx_count` | Fraction count | Total number of fractions for this beam |  | `(300A,0078)` | Integer | integer |
| `fx_grp_beam_count` | Fraction group beam count | Number of beams in this fraction group |  |  | Integer | integer |
| `beam_dose` | Beam dose [Gy] | Planned dose for this beam | Gy | `(300A,008B)` | Numeric | number |
| `beam_mu` | Beam Monitor Units | Number of Monitor Units (MU) for this beam |  |  | Numeric | number |
| `radiation_type` | Radiation type | Radiation type for this beam (without 3D modifier) |  | `(300A,00C6)` | PHOTON; ELECTRON; NEUTRON; PROTON (see [beam_radiation_type.csv](../Terminologies/allowed_values/beam_radiation_type.csv)) | enum |
| `beam_energy_min` | Min beam energy [MV / MeV] | Minimum nominal beam energy. The unit depends on the radiation type | MV / MeV | `(300A,0114)` | Numeric | number |
| `beam_energy_max` | Max beam energy [MV / MeV] | Maximum nominal beam energy. The unit depends on the radiation type | MV / MeV | `(300A,0114)` | Numeric | number |
| `beam_type` | Beam type | Beam type |  | `(300A,00C4)` | STATIC; DYNAMIC (see [beam_beam_type.csv](../Terminologies/allowed_values/beam_beam_type.csv)) | enum |
| `control_point_count` | Control point count | Number of control points for this beam |  |  | Integer | integer |
| `gantry_start` | Gantry start [deg] | Gantry start angle | deg | `(300A,011E)` | Numeric | number |
| `gantry_end` | Gantry end [deg] | Gantry end angle | deg | `(300A,011E)` | Numeric | number |
| `gantry_rot_dir` | Gantry rotation direction | Gantry rotation direction |  | `(300A,011F)` | CW; CC; NONE | enum |
| `gantry_range` | Gantry range [deg] | Gantry rotation range | deg | `(300A,011E)` | Numeric | number |
| `gantry_min` | Gantry min [deg] | Minimum gantry angle | deg | `(300A,011E)` | Numeric | number |
| `gantry_max` | Gantry max [deg] | Maximum gantry angle | deg | `(300A,011E)` | Numeric | number |
| `collimator_start` | Collimator start [deg] | Collimator start angle | deg | `(300A,0120)` | Numeric | number |
| `collimator_end` | Colimator end [deg] | Collimator end angle | deg | `(300A,0120)` | Numeric | number |
| `collimator_rot_dir` | Collimator rotation direction | Collimator rotation direction |  | `(300A,0121)` | CW; CC; NONE | enum |
| `collimator_range` | Collimator range [deg] | Collimator rotation range in degrees |  | `(300A,0120)` | Numeric | number |
| `collimator_min` | Collimator min [deg] | Minimum collimator angle | deg | `(300A,0120)` | Numeric | number |
| `collimator_max` | Collimator max [deg] | Maximum collimator angle | deg | `(300A,0120)` | Numeric | number |
| `couch_start` | Couch start [deg] | Couch (patient support) start angle | deg | `(300A,0122)` | Numeric | number |
| `couch_end` | Cough end [deg] | Couch (patient support) end angle | deg | `(300A,0122)` | Numeric | number |
| `couch_rot_dir` | Cough rotation direction | Couch rotation direction |  | `(300A,0122)` | CW; CC; NONE | enum |
| `couch_range` | Cough range [deg] | Couch rotation range in degrees |  | `(300A,0122)` | Numeric | number |
| `couch_min` | Cough min [deg] | Maximum couch angle | deg | `(300A,0122)` | Numeric | number |
| `couch_max` | Cough max [deg] | Minimum couch angle | deg | `(300A,0122)` | Numeric | number |
| `beam_dose_pt` | Beam dose Specification point [Gy] | Dose to the primary Dose Reference for this beam | Gy | `(300A,0082)` | Free text | string |
| `isocenter` | Isocenter position | Isocenter position in x,y,z | [cm, cm, cm] | `(300A,012C)` | Free text | string |
| `ssd` | Source to surface distance | Source to surface distance (SSD). If the treatment modality is ARC, the mean is calculated. | cm | `(300A,0130)` | Numeric | number |
| `treatment_machine` | Treatment machine name | (Local) name of the treatment machine |  | `(300A,00B2)` | Free text | string |
| `scan_mode` | Scan mode | How the beam is scanned during treatment. |  | `(300A,0308)` | NONE; UNIFORM; MODULATED; MODULATED_SPEC (see [beam_scan_mode.csv](../Terminologies/allowed_values/beam_scan_mode.csv)) | enum |
| `scan_spot_count` | Scan spot count | Number of spot positions used in spot scanning |  | `(300A,0392)` | Integer | integer |
| `beam_mu_per_deg` | Beam MUs per degree | Monitor Units per degree of rotation |  |  | Numeric | number |
| `beam_mu_per_cp` | Beam MUs per control point | Monitor Units per control point |  |  | Numeric | number |
| `area_min` | Area min [cm2] | Minimum field area | cm² |  | Numeric | number |
| `area_mean` | Area mean [cm2] | Mean field area | cm² |  | Numeric | number |
| `area_median` | Area median [cm2] | Median field area | cm² |  | Numeric | number |
| `area_max` | Area max [cm2] | Maximum field area | cm² |  | Numeric | number |
| `perim_min` | Beam perimeter min [cm] | Minimum field perimeter | cm |  | Numeric | number |
| `perim_mean` | Beam perimeter mean [cm] | Mean field perimeter | cm |  | Numeric | number |
| `perim_median` | Beam perimeter median [cm] | Median field perimeter | cm |  | Numeric | number |
| `perim_max` | Beam perimeter max [cm] | Maximum field perimeter | cm |  | Numeric | number |
| `x_perim_min` | Beam perimeter X min [cm] | Minimum field perimeter (X) | cm |  | Numeric | number |
| `x_perim_mean` | Beam perimeter X mean [cm] | Mean field perimeter (X) | cm |  | Numeric | number |
| `x_perim_median` | Beam perimeter X median [cm] | Median field perimeter (X) | cm |  | Numeric | number |
| `x_perim_max` | Beam perimeter X max [cm] | Maximum field perimeter (X) | cm |  | Numeric | number |
| `y_perim_min` | Beam perimeter Y min [cm] | Minimum field perimeter (Y) | cm |  | Numeric | number |
| `y_perim_mean` | Beam perimeter Y mean [cm] | Mean field perimeter (Y) | cm |  | Numeric | number |
| `y_perim_median` | Beam perimeter Y median [cm] | Median field perimeter (Y) | cm |  | Numeric | number |
| `y_perim_max` | Beam perimeter Y max [cm] | Maximum field perimeter (Y) | cm |  | Numeric | number |
| `complexity_min` | Field complexity min | Minimum Young's field complexity over all control points, calculated with equal weighting in the X and Y directions (c1=c2=1). |  |  | Numeric | number |
| `complexity_mean` | Field complexity mean | Mean Young's field complexity over all control points, calculated with equal weighting in the X and Y directions (c1=c2=1). |  |  | Numeric | number |
| `complexity_median` | Field complexity median | Median Young's field complexity over all control points, calculated with equal weighting in the X and Y directions (c1=c2=1). |  |  | Numeric | number |
| `complexity_max` | Field complexity max | Maximum Young's field complexity over all control points, calculated with equal weighting in the X and Y directions (c1=c2=1). |  |  | Numeric | number |
| `cp_mu_min` | Control point MU min | Lowest MU over all control points |  |  | Numeric | number |
| `cp_mu_mean` | Control point MU mean | Mean MU over all control points |  |  | Numeric | number |
| `cp_mu_median` | Control point MU median | Median MU over all control points |  |  | Numeric | number |
| `cp_mu_max` | Control point MU max | Highest MU over all control points |  |  | Numeric | number |
| `beam_complexity` | Beam complexity | Young's field complexity, calculated with equal weighting in the X and Y directions (c1=c2=1). MU-weighted sum of the control point complexities. |  |  | Numeric | number |

## Structures and DVH
Pydantic: `RT.DVH` · instrument: `structure` · REDCap form: `structures`

One row per structure (ROI) per plan. Geometric parameters from the RT Structure Set and dose-volume parameters from RT Dose. All dose values are scaled by `scaling_factor` so that they reflect the delivered (not planned) dose. Full DVHs and contours are stored in the Parquet archive (see separate section).

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `struct_course_id` | FK Structure - Course ID | Linkage key to the Course ID at OIS level |  |  | Free text | string |
| `struct_plan_uid` | FK Structure - Plan UID | Linkage key to the DICOM dataset at Plan UID level |  |  | Free text | string |
| `struct_uid` | RT Structure SOP Instance UID | SOP Instance UID of this RT Structure Set, used for linkage |  |  | Free text | string |
| `struct_dose_uid` | RT Dose SOP Instance UID | Link to the dose grid (RT Dose) used for the calculation |  |  | Free text | string |
| `ct_series_uid` | CT Series UID | Linkage key to the DICOM dataset at planning CT Series UID level |  |  | Free text | string |
| `struct_for_uid` | Frame of Reference UID |  |  | `(0020,0052)` | Free text | string |
| `is_dvh_plan_sum` | Is the DVH a plan-sum? | Whether the underlying structure describes a single plan or the whole treatment course (for a single target volume). Particularly relevant for replanning and plan-of-the-day. Possible linkages are the Frame of Reference or plan name numbering; not fully implemented. |  |  | Yes; No | boolean |
| `mapped_roi_name` | Mapped ROI name | Standardised / mapped structure name. Changes are expected, e.g. separate variables for unions, dose regions, left/right etc. Institution-specific parsing is needed, but the aim is to stay close to the KREMT standard |  |  | Free text | string |
| `dose_calc_sec` | Dose calculation time [s] | Time spent calculating the DVH |  |  | Numeric | number |
| `geom_calc_sec` | Geometric calculation time [s] | Time spent calculating the geometric parameters |  |  | Numeric | number |
| `outside_dose_volume` | Outside dose volume? | True if the structure lies outside the dose volume; in that case dose is not calculated. |  |  | Yes; No | boolean |
| `roi_name` | ROI name | Structure (ROI) name as given in the TPS |  | `(3006,0026)` | Free text | string |
| `roi_type` | ROI type | RT ROI Interpreted Type. Only a few of these types are stored, as control structures etc. are of no interest to the registry |  | `(3006,00A4)` | EXTERNAL; PTV; CTV; GTV; TREATED_VOLUME; IRRAD_VOLUME; OAR; BOLUS; AVOIDANCE; ORGAN; MARKER; REGISTRATION; ISOCENTER; CONTRAST_AGENT; CAVITY; BRACHY_CHANNEL; BRACHY_ACCESSORY; BRACHY_SRC_APP; SUPPORT; FIXATION; DOSE_REGION; CONTROL; DOSE_MEASUREMENT (see [structure_type.csv](../Terminologies/allowed_values/structure_type.csv)) | enum |
| `origin` | Structure origin | Was the structure delineated manually or with AI methods? Can be taken from an RT Structure Set tag, but more data are needed before deciding which tag to use. |  |  | Free text | string |
| `origin_software` | Structure delineation software | Software used for automatic delineation (auto-contouring). Can be taken from an RT Structure Set tag, but more data are needed before deciding which tag to use. |  |  | Free text | string |
| `volume` | Structure volume [cc] | Structure volume as calculated from the structure set | cm³ |  | Numeric | number |
| `min_dose` | Voxelwise min dose [Gy] | Minimum dose as calculated from the structure set and RT Dose | Gy |  | Numeric | number |
| `mean_dose` | Voxelwise mean dose [Gy] | Mean dose as calculated from the structure set and RT Dose | Gy |  | Numeric | number |
| `max_dose` | Voxelwise max dose [Gy] | Maximum dose as calculated from the structure set and RT Dose | Gy |  | Numeric | number |
| `dist_to_ptv_min` | Min distance to PTV [cm] | Minimum distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `dist_to_ptv_mean` | Mean distance to PTV [cm] | Mean distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `dist_to_ptv_median` | Median distance to PTV [cm] | Median distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `dist_to_ptv_max` | Max distance to PTV [cm] | Maximum distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `dist_to_ptv_25` | 25th percentile distance to PTV [cm] | 25th percentile of the distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `dist_to_ptv_75` | 75th percentile distance to PTV [cm] | 75th percentile of the distance between the contours of the structure and the (union) PTV | cm |  | Numeric | number |
| `scaling_factor` | Dose scaling factor | Scaling factor for the delivered DVH dose. All DVHs and dose values linked to this treatment plan are scaled by this factor. If the planned dose is 10 Gy but only 5 Gy was delivered, the factor is 0.5 and the dose/volume values reflect this. Calculated as delivered dose to the primary Dose Reference / planned dose to the primary Dose Reference |  |  | Numeric | number |
| `surface_area` | ROI surface area [cm2] | Surface area of the structure | cm² |  | Numeric | number |
| `ptv_overlap` | PTV overlap [cm3] | Overlap volume between the structure and the (union) PTV | cm³ |  | Numeric | number |
| `centroid` | ROI centroid [cm,cm,cm] | Centroid of the structure | [cm,cm,cm] |  | Free text | string |
| `dist_to_ptv_centroids` | Distance to PTV centroid [cm] | Distance between the centroids of the structure and the (union) PTV. Calculated with `shapely` | cm |  | Numeric | number |
| `spread_x` | Spread in X [cm] | Size in the X direction of the bounding box enclosing the structure. Calculated with `shapely` | cm |  | Numeric | number |
| `spread_y` | Spread in Y [cm] | Size in the Y direction of the bounding box enclosing the structure. Calculated with `shapely` | cm |  | Numeric | number |
| `spread_z` | Spread in Z [cm] | Size in the Z direction of the bounding box enclosing the structure. Calculated with `shapely` | cm |  | Numeric | number |
| `cross_section_max` | Max cross section [cm2] | Largest cross-sectional area of the structure over all slices. Calculated with `shapely` | cm² |  | Numeric | number |
| `cross_section_median` | Median cross section [cm2] | Median cross-sectional area of the structure over all slices. Calculated with `shapely` | cm² |  | Numeric | number |
| `centroid_dist_to_iso_min` | Centroid distance to isocenter min [cm] | Minimum distance between the structure centroid and the isocenter (over all beams). Calculated with `shapely` | cm |  | Numeric | number |
| `centroid_dist_to_iso_max` | Centroid distance to isocenter max [cm] | Maximum distance between the structure centroid and the isocenter (over all beams). Calculated with `shapely` | cm |  | Numeric | number |
| `integral_dose` | Integral dose [cm3 Gy] | Integral dose to the structure, calculated as mean dose * volume | Gy cm³ |  | Numeric | number |
| `color` | ROI color | ROI display color as given in the TPS. | hex (RR,GG,BB) | `(3006,002A)` | Free text | string |
| `d2` | D2 [Gy] | Minimum dose to the hottest 2% of the structure | Gy |  | Numeric | number |
| `d10` | D10% [Gy] | Minimum dose to the hottest 10% of the structure | Gy |  | Numeric | number |
| `d20` | D20% [Gy] | Minimum dose to the hottest 20% of the structure | Gy |  | Numeric | number |
| `d30` | D30% [Gy] | Minimum dose to the hottest 30% of the structure | Gy |  | Numeric | number |
| `d40` | D40% [Gy] | Minimum dose to the hottest 40% of the structure | Gy |  | Numeric | number |
| `d50` | D50% [Gy] | Minimum dose to the hottest 50% of the structure | Gy |  | Numeric | number |
| `d60` | D60% [Gy] | Minimum dose to the hottest 60% of the structure | Gy |  | Numeric | number |
| `d70` | D70% [Gy] | Minimum dose to the hottest 70% of the structure | Gy |  | Numeric | number |
| `d80` | D80% [Gy] | Minimum dose to the hottest 80% of the structure | Gy |  | Numeric | number |
| `d90` | D90% [Gy] | Minimum dose to the hottest 90% of the structure | Gy |  | Numeric | number |
| `d98` | D98% [Gy] | Minimum dose to the hottest 98% of the structure | Gy |  | Numeric | number |
| `d2cc` | D2cc [Gy] | Minimum dose to the hottest 2 cm³ of the structure | Gy |  | Numeric | number |
| `v5gy` | V5Gy [%] | Relative volume of the structure receiving at least 5 Gy | % |  | Numeric | number |
| `v10gy` | V10Gy [%] | Relative volume of the structure receiving at least 10 Gy | % |  | Numeric | number |
| `v15gy` | V15Gy [%] | Relative volume of the structure receiving at least 15 Gy | % |  | Numeric | number |
| `v20gy` | V20Gy [%] | Relative volume of the structure receiving at least 20 Gy | % |  | Numeric | number |
| `v25gy` | V25Gy [%] | Relative volume of the structure receiving at least 25 Gy | % |  | Numeric | number |
| `v30gy` | V30Gy [%] | Relative volume of the structure receiving at least 30 Gy | % |  | Numeric | number |
| `v35gy` | V35Gy [%] | Relative volume of the structure receiving at least 35 Gy | % |  | Numeric | number |
| `v40gy` | V40Gy [%] | Relative volume of the structure receiving at least 40 Gy | % |  | Numeric | number |
| `v45gy` | V45Gy [%] | Relative volume of the structure receiving at least 45 Gy | % |  | Numeric | number |
| `v50gy` | V50Gy [%] | Relative volume of the structure receiving at least 50 Gy | % |  | Numeric | number |
| `v55gy` | V55Gy [%] | Relative volume of the structure receiving at least 55 Gy | % |  | Numeric | number |
| `v60gy` | V60Gy [%] | Relative volume of the structure receiving at least 60 Gy | % |  | Numeric | number |
| `v65gy` | V65Gy [%] | Relative volume of the structure receiving at least 65 Gy | % |  | Numeric | number |
| `v70gy` | V70Gy [%] | Relative volume of the structure receiving at least 70 Gy | % |  | Numeric | number |
| `v95` | V95% [%] | Volume of the structure receiving at least 95% of the planned target dose | % |  | Numeric | number |
| `struct_delivered_source` | Source for "delivered dose" | Which data source was used to calculate the delivered dose? |  |  | NPR; RTRECORD; (empty) | enum |

## Parquet archive for DVH and contours (`Strukturer.py`)
Pydantic: `Strukturer.Plan`

Array data (full DVH curves and ROI contours) are too large for REDCap and are therefore stored in a Parquet database with one row per treatment plan. The row holds plan metadata followed by parallel lists, where index *i* refers to the same structure in all lists (`structure_names[i]`, `structure_types[i]`, `dvh_doses_gy_nested[i]`, …).

- **DVH**: `dvh_doses_gy_nested[i]` (bin centres in Gy: 0.05, 0.15, … up to Dmax) and `dvh_relative_volumes_nested[i]` (relative volume 0–1) form the cumulative DVH of structure *i*. Calculated with dicompyler.
- **Contours**: `roi_coords_x/y/z_mm_nested[i]` are flat vectors with all contour points of structure *i*. `roi_coords_offsets_nested[i]` gives the indices where each new contour (new Z slice) starts in the x/y/z lists.
- Linkage to the REDCap data is via `pseudo_key` (= `record_id`) and `plan_uid`.

| Variable | Parameter name | Description | Unit | DICOM tag | Value set | Type |
|---|---|---|---|---|---|---|
| `hf` | Health trust (HF) | Which KREST-XXX the data belong to |  |  | Free text | string |
| `pseudo_key` | Linkage key in NORPREG | Assigned automatically for each patient. Format is a 7-character hexadecimal string (e.g. a72bf40). |  |  | Free text | string |
| `plan_year` | Treatment plan year | Year (YYYY) of the treatment plan (Study Date) |  | `(0008,0051)` | Integer | integer |
| `plan_uid` | Plan UID | SOP Instance UID of the RT Plan object, used for linkage |  |  | Free text | string |
| `plan_name` | Plan name | Description of the treatment plan |  | `(300A,0002)` | Free text | string |
| `structure_names` | Structure names | Name of the structure, from the RT Structure Set |  | `(3006,0026)` | List, one value per structure | list[string] |
| `structure_types` | Structure types | Type of the structure (organ, PTV, ...), from the RT Structure Set |  | `(3006,00A4)` | See [structure_type.csv](../Terminologies/allowed_values/structure_type.csv) | list[string] |
| `structure_volumes` | Structure volumes | Calculated from the contour coordinates with dicompyler | cc |  | List, one value per structure | list[number] |
| `dose_calc_sec` | Dose calculation time | Duration of the full dose calculation. Algorithm dependent: small structures are interpolated more. | s |  | List, one value per structure | list[number] |
| `dvh_relative_volumes_nested` | DVH: relative volume vector | Volumes range from 0 to 1. To be read together with dvh_doses_gy_nested. Calculated with dicompyler. |  |  | List with one numeric vector per structure | list[list[number]] |
| `dvh_doses_gy_nested` | DVH: dose vector | Dose axis with bin-centre values, from 0.05 Gy, 0.15 Gy, ... up to Dmax for the structure. To be read together with dvh_relative_volumes_nested. Calculated with dicompyler. | Gy |  | List with one numeric vector per structure | list[list[number]] |
| `roi_coords_x_mm_nested` | ROI: X coordinate vector | Flat vector of all X coordinates, to be read together with Y,Z. The resolution is given by the RT Structure Set. |  |  | List with one numeric vector per structure | list[list[number]] |
| `roi_coords_y_mm_nested` | ROI: Y coordinate vector | Flat vector of all Y coordinates, to be read together with X,Z. The resolution is given by the RT Structure Set. |  |  | List with one numeric vector per structure | list[list[number]] |
| `roi_coords_z_mm_nested` | ROI: Z coordinate vector | Flat vector of all Z coordinates, to be read together with X,Y. The resolution is given by the RT Structure Set (= contour slice thickness). |  |  | List with one numeric vector per structure | list[list[number]] |
| `roi_coords_offsets_nested` | ROI: contour offset vector | Each element gives the index where each new contour (Z slice) starts in the x,y,z ROI lists |  |  | List with one numeric vector per structure | list[list[number]] |

## Parameter definitions (`rt_parameter_definition.csv`)
[rt_parameter_definition.csv](../Terminologies/rt_parameter_definition.csv) defines RT parameters per DICOM context, independently of the REDCap field names above. The file also contains contexts that are so far only partly covered by `RT.py` (`plan_ct`, `rtdose`). The value kinds are:

| Value kind | Meaning |
|---|---|
| `text` | Free text |
| `scalar` | Single (numeric) value |
| `code` | Coded value from a value set (see the `allowed` column / `allowed_values/`) |
| `vector3` | (x, y, z) vector |
| `stats` | Statistics over several values (e.g. min/mean/median/max) |


### RT Plan (`rtplan`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `plan_name` | Plan name (label) as given in the OIS |  | text | `(300A,0002)` |  |
| `plan_number_parsed` | Plan number, NN or NN.M, as parsed from the OIS. Denotes treatment course.replan |  | text | `(300A,0002)` |  |
| `plan_name_parsed` | Plan name without plan number |  | text | `(300A,0002)` |  |
| `total_dose_planned` | Planned dose in this treatment plan. Taken from the RT Plan | Gy | scalar | `(300A,0026)` |  |
| `fxs_planned_count` | Planned number of fractions |  | scalar | `(300A,0078)` |  |
| `tps_manufacturer` | Manufacturer of the Treatment Planning System (TPS) |  | text | `(0008,0070)` |  |
| `tps_software_name` | Software name of the Treatment Planning System (TPS) |  | text | `(0008,1090)` |  |
| `tps_software_version` | Software version of the Treatment Planning System (TPS). Comma-separated list if there are several |  | text | `(0018,1020)` |  |
| `plan_complexity` | Young's plan complexity, calculated with equal weighting in the X and Y directions (c1=c2=1). MU-weighted sum of the complexity of each beam, which in turn is an MU-weighted sum of the control point complexities |  | scalar |  |  |

### Planning CT (`plan_ct`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `series_description` | Series description of the planning CT |  | text | `(0008,103E)` |  |
| `study_description` | Study description of the planning CT |  | text | `(0008,1030)` |  |
| `number_of_images` | Number of images in the planning CT |  | scalar |  |  |
| `slice_thickness` | Slice thickness of the planning CT | mm | scalar | `(0018,0050)` |  |
| `image_position_patient` | (x,y,z) position of the upper left corner of the image series | mm | vector3 | `(0020,0032)` |  |
| `manufacturer` | CT manufacturer |  | text | `(0008,0070)` |  |
| `model_name` | CT model name |  | text | `(0008,1090)` |  |
| `station_name` | Station name / local name of the CT |  | text | `(0008,1010)` |  |
| `patient_orientation` | Patient position |  | code | `(0018,5100)` | HFP; HFS; HFDR; HFDL; FFDR; FFDL; FFP; FFS; LFP; LFS; RFP; RFS; AFDR; AFDL; PFDR; PFDL (see [plan_ct_patient_orientation.csv](../Terminologies/allowed_values/plan_ct_patient_orientation.csv)) |

### RT Dose (`rtdose`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `dose_summation_type` | How the dose is summed |  | code | `(3004,000A)` | PLAN; MULTI_PLAN; PLAN_OVERVIEW; FRACTION; BEAM; BRACHY; FRACTION_SESSION; BEAM_SESSION; BRACHY_SESSION; CONTROL_POINT; RECORD (see [rtdose_dose_summation_type.csv](../Terminologies/allowed_values/rtdose_dose_summation_type.csv)) |
| `normalization_point` | Dose normalization point |  | vector3 | `(3004,0008)` |  |
| `spatial_transform` | Use of spatial transformation (see RTDose.reg_id) |  | code | `(3004,0005)` | NONE; RIGID; NON_RIGID (see [rtdose_spatial_transform.csv](../Terminologies/allowed_values/rtdose_spatial_transform.csv)) |
| `dose_type` | Dose type (e.g. biological effect) |  | code | `(3004,0004)` | PHYSICAL; EFFECTIVE; ERROR (see [rtdose_dose_type.csv](../Terminologies/allowed_values/rtdose_dose_type.csv)) |
| `dose_grid_resolution` | Dose grid resolution (*PixelSpacing, SliceThickness) | mm | vector3 | `(0018,0050),(0028,0030)` |  |
| `heterogeneity_correction` | Tissue heterogeneity correction used in the dose calculation. Comma-separated list of the options used |  | text | `(3004,0014)` | See [rtdose_heterogeneity_correction.csv](../Terminologies/allowed_values/rtdose_heterogeneity_correction.csv) |

### Treatment beam (`beam`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `fx_group_number` | Fraction group number |  | scalar | `(300A,0071)` |  |
| `fx_group_beam_count` | Number of beams in this fraction group |  | scalar | `(300A,0080)` |  |
| `fx_count` | Total number of fractions in the fraction group |  | scalar | `(300A,0078)` |  |
| `energy` | Minimum / maximum nominal beam energy. The unit depends on the radiation type | MV | stats | `(300A,0114)` |  |
| `field_area` | Statistics for field area | cm² | stats |  |  |
| `field_perimeter` | Statistics for field perimeter | cm | stats |  |  |
| `cp_complexity` | Statistics for Young's field complexity over all control points, calculated with equal weighting in the X and Y directions (c1=c2=1) |  | stats |  |  |
| `cp_mu` | Statistics for MU over all control points | MU | stats |  |  |
| `cp_count` | Number of control points for this beam |  | scalar | `(300A,0111)` |  |
| `isocenter` | Isocenter position in x,y,z | cm | vector3 | `(300A,012C)` |  |
| `tx_modality` | Treatment modality derived from radiation_type, with a 3D / arc modifier where applicable. |  | code | `(300A,00C6)` | PHOTON 3D; PHOTON Arc; ELECTRON 3D; ELECTRON Arc; NEUTRON 3D; NEUTRON Arc; PROTON 3D; PROTON Arc; ION 3D; ION Arc (see [beam_tx_modality.csv](../Terminologies/allowed_values/beam_tx_modality.csv)) |
| `tx_machine` | (Local) name of the treatment machine |  | text | `(300A,00B2)` |  |
| `scan_mode` | How the beam is scanned during treatment. |  | code | `(300A,0308)` | NONE; UNIFORM; MODULATED; MODULATED_SPEC (see [beam_scan_mode.csv](../Terminologies/allowed_values/beam_scan_mode.csv)) |
| `modulated_scan_mode_type` | Defines the specialisation of a modulated scan_mode |  | code | `(300A,0309)` | STATIONARY; LEAPING; LINEAR (see [beam_modulated_scan_mode_type.csv](../Terminologies/allowed_values/beam_modulated_scan_mode_type.csv)) |
| `scan_spot_count` | Number of spot positions used in spot scanning |  | scalar | `(300A,0392)` |  |
| `beam_dose` | Planned dose for this beam | Gy | scalar | `(300A,0088)` |  |
| `beam_dose_pt` | Dose to the primary Dose Reference for this beam | Gy | scalar | `(300A,0082)` |  |
| `beam_mu` | Number of Monitor Units (MU) for this beam | MU | scalar | `(300A,0086)` |  |
| `beam_type` | Motion characteristic of the beam |  | code | `(300A,00C4)` | STATIC; DYNAMIC (see [beam_beam_type.csv](../Terminologies/allowed_values/beam_beam_type.csv)) |
| `beam_complexity` | Young's field complexity, calculated with equal weighting in the X and Y directions (c1=c2=1). MU-weighted sum of the control point complexities |  | scalar |  |  |
| `radiation_type` | Radiation type for this beam (without 3D modifier) |  | code | `(300A,00C6)` | PHOTON; ELECTRON; NEUTRON; PROTON; ION (see [beam_radiation_type.csv](../Terminologies/allowed_values/beam_radiation_type.csv)) |
| `collimator_rotation` | Statistics for collimator rotation | deg | stats | `(300A,0120)` |  |
| `couch_rotation` | Statistics for couch rotation | deg | stats | `(300A,0122)` |  |
| `gantry_rotation` | Statistics for gantry rotation | deg | stats | `(300A,011E)` |  |
| `ssd` | Source to surface distance (SSD). If the treatment modality is ARC, the mean is calculated. | mm | scalar | `(300A,0130)` |  |

### Dose Reference (`dose_reference`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `name` | Name of the Dose Reference, from the Description tag |  | text | `(300A,0016)` |  |
| `volume_type` | Type of Dose Reference (point, volume, coordinates, or anatomical site) |  | code | `(300A,0014)` | POINT; VOLUME; COORDINATES; SITE (see [dose_reference_volume_type.csv](../Terminologies/allowed_values/dose_reference_volume_type.csv)) |
| `reference_type` | Dose Reference category |  | code | `(300A,0020)` | TARGET; ORGAN_AT_RISK (see [dose_reference_reference_type.csv](../Terminologies/allowed_values/dose_reference_reference_type.csv)) |
| `planned_dose` | Planned dose to the Dose Reference | Gy | scalar | `(300A,0026)` |  |
| `is_primary` | Is this the primary Dose Reference? Used to calculate delivered doses |  | code | `(300A,061B)` | See [dose_reference_is_primary.csv](../Terminologies/allowed_values/dose_reference_is_primary.csv) |
| `max_dose` | Maximum allowed dose to the Dose Reference | Gy | scalar | `(300A,0023)` |  |

### RT Treatment Record / fraction (`rtrecord`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `machine_name` | Locally defined name of the treatment machine |  | text | `(300A,00B2)` |  |
| `machine_model` | Model name of the treatment machine |  | text | `(0008,1090)` |  |
| `machine_manufacturer` | Manufacturer of the treatment machine |  | text | `(0008,0070)` |  |
| `dose_delivered` | Delivered dose for this treatment fraction. Summed BeamDose to the primary Dose Reference | Gy | scalar | `(300A,0084)` |  |
| `number` | Fraction number (incrementing per fraction) |  | scalar | `(300A,0022)` |  |
| `mu_delivered` | Number of Monitor Units (MU) delivered for this treatment fraction. Summed over all control points | MU | scalar | `(3008,0044)` |  |
| `mu_planned` | Number of Monitor Units (MU) planned for this treatment fraction. Summed over all control points | MU | scalar | `(3008,0038)` |  |
| `time_delivered` | Duration in seconds of this treatment fraction. Summed over the time of each delivered beam | s | scalar | `(3008,003B)` |  |
| `cumulative_dose_delivered` | Cumulative dose so far for this treatment plan. Summed BeamDose to the primary Dose Reference in each RT Record | Gy | scalar |  |  |
| `termination_status` | Treatment termination status for this treatment fraction |  | code | `(3008,002A)` | NORMAL; OPERATOR; MACHINE; UNKNOWN (see [rtrecord_termination_status.csv](../Terminologies/allowed_values/rtrecord_termination_status.csv)) |
| `verification_status` | Treatment verification status for this treatment fraction |  | code | `(3008,002C)` | VERIFIED; VERIFIED_OVR; NON_VERIFIED (see [rtrecord_verification_status.csv](../Terminologies/allowed_values/rtrecord_verification_status.csv)) |

### Structure, geometry (`structure`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `volume` | Structure volume as calculated from the structure set | cc | scalar |  |  |
| `name_mapped` | Standardised / mapped structure name. Changes are expected, e.g. separate variables for unions, dose regions, left/right etc. Institution-specific parsing is needed, but the aim is to stay close to the KREMT standard |  | text |  |  |
| `type` | RT ROI Interpreted Type. Only a few of these types are stored, as control structures etc. are of no interest to the registry |  | code | `(3006,00A4)` | EXTERNAL; PTV; CTV; GTV; TREATED_VOLUME; IRRAD_VOLUME; OAR; BOLUS; AVOIDANCE; ORGAN; MARKER; REGISTRATION; ISOCENTER; CONTRAST_AGENT; CAVITY; BRACHY_CHANNEL; BRACHY_ACCESSORY; BRACHY_SRC_APP; BRACHY_CHNL_SHLD; SUPPORT; FIXATION; DOSE_REGION; CONTROL; DOSE_MEASUREMENT; uncategorized (see [structure_type.csv](../Terminologies/allowed_values/structure_type.csv)) |
| `geom_calc_time` | Time spent calculating the geometric parameters | s | scalar |  |  |
| `delin_software` | Software used for automatic delineation (auto-contouring). Can be taken from an RT Structure Set tag, but more data are needed before deciding which tag to use. |  | text |  |  |
| `ptv_distance` | Statistics for the distance between the contours of the structure and the (union) PTV | cm | stats |  |  |
| `surface_area` | Surface area of the structure | cm² | scalar |  |  |
| `cross_section` | Statistics for the cross-sectional area of the structure over all slices | cm | stats |  |  |
| `centroid_isocenter_dist` | Statistics for the distance between the structure centroid and the isocenter (over all beams) | cm | stats |  |  |
| `centroid` | Centroid of the structure (x,y,z) | cm | vector3 |  |  |
| `spread_size` | Size of the bounding box enclosing the structure (x,y,z) | cm | vector3 |  |  |
| `ptv_centroid_dist` | Distance between the centroids of the structure and the (union) PTV | cm | scalar |  |  |
| `ptv_overlap` | Overlap volume between the structure and the (union) PTV | cc | scalar |  |  |

### Structure, dose (`structure_dose`)
| Parameter | Description | Unit | Value kind | DICOM tag | Value set |
|---|---|---|---|---|---|
| `dose_stats` | Dose statistics for the structure (full DVH in the Parquet archive) |  | stats |  |  |
| `dose_calc_time` | Time spent calculating the DVH | s | scalar |  |  |
| `scaling_factor` | Scaling factor for the delivered DVH dose. All DVHs and dose values linked to this treatment plan are scaled by this factor. If the planned dose is 10 Gy but only 5 Gy was delivered, the factor is 0.5 and the dose/volume values reflect this. Calculated as delivered dose to the primary Dose Reference / planned dose to the primary Dose Reference |  | scalar |  |  |

## Value sets (`allowed_values/`)
The code lists in [Terminologies/allowed_values/](../Terminologies/allowed_values/) follow the DICOM standard (PS3.3) unless otherwise stated. The file name is `<context>_<parameter>.csv`.


#### [beam_beam_type.csv](../Terminologies/allowed_values/beam_beam_type.csv)
| Code | Description |
|---|---|
| `STATIC` | All Control Point Sequence (300A,0111) Attributes remain unchanged between consecutive pairs of control points with changing Cumulative Meterset Weight (300A,0134). |
| `DYNAMIC` | One or more Control Point Sequence (300A,0111) Attributes change between one or more consecutive pairs of control points with changing Cumulative Meterset Weight (300A,0134) |

#### [beam_modulated_scan_mode_type.csv](../Terminologies/allowed_values/beam_modulated_scan_mode_type.csv)
| Code | Description |
|---|---|
| `STATIONARY` | The Meterset is delivered while the beam spot is at the specified position. The beam is always turned off when the position changes. |
| `LEAPING` | The Meterset is mainly delivered at the specified spot position, while some of the Meterset is delivered while the spot is moved from the prior spot position. This mode also supports turning off the beam between spot positions. |
| `LINEAR` | The Meterset is delivered uniformly while the beam spot position changes. This mode also supports turning off the beam between line segments. |

#### [beam_radiation_type.csv](../Terminologies/allowed_values/beam_radiation_type.csv)
| Code | Description |
|---|---|
| `PHOTON` | Photons |
| `ELECTRON` | Electrons |
| `NEUTRON` | Neutrons |
| `PROTON` | Protons |
| `ION` | Heavy ions |

#### [beam_scan_mode.csv](../Terminologies/allowed_values/beam_scan_mode.csv)
| Code | Description |
|---|---|
| `NONE` | No beam scanning is performed. |
| `UNIFORM` | Between control points, the beam is scanned to create a uniform lateral fluence distribution across the field. |
| `MODULATED` | Between control points, the beam is scanned to create a modulated lateral fluence distribution across the field. |
| `MODULATED_SPEC` | Between control points, the beam is scanned to create a modulated lateral fluence distribution across the field. The specific scan mode is defined by Modulated Scan Mode Type (300A,0309). |

#### [beam_tx_modality.csv](../Terminologies/allowed_values/beam_tx_modality.csv)
| Code | Description |
|---|---|
| `PHOTON 3D` | Intensity-modulated radiation therapy (IMRT) with photons |
| `PHOTON Arc` | Volumetric modulated arc therapy (VMAT) with photons |
| `ELECTRON 3D` | Intensity-modulated radiation therapy (IMRT) with electrons |
| `ELECTRON Arc` | Volumetric modulated arc therapy (VMAT) with electrons |
| `NEUTRON 3D` | Intensity-modulated radiation therapy (IMRT) with neutrons |
| `NEUTRON Arc` | Volumetric modulated arc therapy (VMAT) with neutrons |
| `PROTON 3D` | Intensity-modulated Proton Therapy (IMPT) |
| `PROTON Arc` | Spot-scanning proton arc therapy (SPArc) |
| `ION 3D` | Intensity-modulated Ion Therapy |
| `ION Arc` | Spot-scanning ion arc therapy |

#### [dose_reference_is_primary.csv](../Terminologies/allowed_values/dose_reference_is_primary.csv)
| Code | Description |
|---|---|
| `False` | Is not primary Dose Reference |
| `True` | Primary Dose Reference, used for normalization |

#### [dose_reference_reference_type.csv](../Terminologies/allowed_values/dose_reference_reference_type.csv)
| Code | Description |
|---|---|
| `TARGET` | treatment target (corresponding to GTV, PTV, or CTV in [ICRU Report 50]) |
| `ORGAN_AT_RISK` | Organ at Risk (as defined in [ICRU Report 50]) |

#### [dose_reference_volume_type.csv](../Terminologies/allowed_values/dose_reference_volume_type.csv)
| Code | Description |
|---|---|
| `POINT` | dose reference point specified as ROI |
| `VOLUME` | dose reference volume specified as ROI |
| `COORDINATES` | point specified by Dose Reference Point Coordinates (300A,0018) |
| `SITE` | dose reference clinical site |

#### [plan_ct_patient_orientation.csv](../Terminologies/allowed_values/plan_ct_patient_orientation.csv)
| Code | Description |
|---|---|
| `HFP` | Head First-Prone |
| `HFS` | Head First-Supine |
| `HFDR` | Head First-Decubitus Right |
| `HFDL` | Head First-Decubitus Left |
| `FFDR` | Feet First-Decubitus Right |
| `FFDL` | Feet First-Decubitus Left |
| `FFP` | Feet First-Prone |
| `FFS` | Feet First-Supine |
| `LFP` | Left First-Prone |
| `LFS` | Left First-Supine |
| `RFP` | Right First-Prone |
| `RFS` | Right First-Supine |
| `AFDR` | Anterior First-Decubitus Right |
| `AFDL` | Anterior First-Decubitus Left |
| `PFDR` | Posterior First-Decubitus Right |
| `PFDL` | Posterior First-Decubitus Left |

#### [rtdose_dose_summation_type.csv](../Terminologies/allowed_values/rtdose_dose_summation_type.csv)
| Code | Description |
|---|---|
| `PLAN` | dose calculated for entire delivery of all fraction groups of RT Plan |
| `MULTI_PLAN` | dose calculated for entire delivery of 2 or more RT Plans |
| `PLAN_OVERVIEW` | dose calculated with respect to plan overview parameters |
| `FRACTION` | dose calculated for entire delivery of a single Fraction Group within RT Plan |
| `BEAM` | dose calculated for entire delivery of one or more Beams within RT Plan |
| `BRACHY` | dose calculated for entire delivery of one or more Brachy Application Setups within RT Plan |
| `FRACTION_SESSION` | dose calculated for a single session ("fraction") of a single Fraction Group within RT Plan |
| `BEAM_SESSION` | dose calculated for a single session ("fraction") of one or more Beams within RT Plan |
| `BRACHY_SESSION` | dose calculated for a single session ("fraction") of one or more Brachy Application Setups within RT Plan |
| `CONTROL_POINT` | dose calculated for one or more Control Points within a Beam for a single fraction |
| `RECORD` | dose calculated for RT Beams Treatment Record |

#### [rtdose_dose_type.csv](../Terminologies/allowed_values/rtdose_dose_type.csv)
| Code | Description |
|---|---|
| `PHYSICAL` | physical dose |
| `EFFECTIVE` | physical dose after correction for biological effect using user-defined modeling technique |
| `ERROR` | difference between desired and planned dose |

#### [rtdose_heterogeneity_correction.csv](../Terminologies/allowed_values/rtdose_heterogeneity_correction.csv)
| Code | Description |
|---|---|
| `IMAGE` | image data |
| `ROI_OVERRIDE` | one or more ROI densities override image or water values where they exist |
| `WATER` | entire volume treated as water equivalent |

#### [rtdose_spatial_transform.csv](../Terminologies/allowed_values/rtdose_spatial_transform.csv)
| Code | Description |
|---|---|
| `NONE` | No transformation. Calculated on the original image set |
| `RIGID` | Only Rigid transform used (see definition in Section C.20.2.1.2) |
| `NON_RIGID` | Any other transform used |

#### [rtrecord_termination_status.csv](../Terminologies/allowed_values/rtrecord_termination_status.csv)
| Code | Description |
|---|---|
| `NORMAL` | treatment terminated normally |
| `OPERATOR` | operator terminated treatment |
| `MACHINE` | machine terminated treatment for other than NORMAL condition |
| `UNKNOWN` | status at termination unknown |

#### [rtrecord_verification_status.csv](../Terminologies/allowed_values/rtrecord_verification_status.csv)
| Code | Description |
|---|---|
| `VERIFIED` | treatment verified |
| `VERIFIED_OVR` | treatment verified with at least one out-of-range value overridden |
| `NOT_VERIFIED` | treatment verified manually |

#### [structure_type.csv](../Terminologies/allowed_values/structure_type.csv)
| Code | Description |
|---|---|
| `EXTERNAL` | external patient contour |
| `PTV` | Planning Target Volume (as defined in [ICRU Report 50]) |
| `CTV` | Clinical Target Volume (as defined in [ICRU Report 50]) |
| `GTV` | Gross Tumor Volume (as defined in [ICRU Report 50]) |
| `TREATED_VOLUME` | Treated Volume (as defined in [ICRU Report 50]) |
| `IRRAD_VOLUME` | Irradiated Volume (as defined in [ICRU Report 50]) |
| `OAR` | Organ at Risk (as defined in [ICRU Report 50]) |
| `BOLUS` | patient bolus to be used for external beam therapy |
| `AVOIDANCE` | region in which dose is to be minimized |
| `ORGAN` | patient organ |
| `MARKER` | patient marker or marker on a localizer |
| `REGISTRATION` | registration ROI |
| `ISOCENTER` | treatment isocenter to be used for external beam therapy |
| `CONTRAST_AGENT` | volume into which a contrast agent has been injected |
| `CAVITY` | patient anatomical cavity |
| `BRACHY_CHANNEL` | brachytherapy channel |
| `BRACHY_ACCESSORY` | brachytherapy accessory device |
| `BRACHY_SRC_APP` | brachytherapy source applicator |
| `BRACHY_CHNL_SHLD` | brachytherapy channel shield |
| `SUPPORT` | external patient support device |
| `FIXATION` | external patient fixation or immobilization device |
| `DOSE_REGION` | ROI to be used as a dose reference |
| `CONTROL` | ROI to be used in control of dose optimization and calculation |
| `DOSE_MEASUREMENT` | ROI representing a dose measurement device, such as a chamber or TLD |

## Known discrepancies between model and terminology
The following inconsistencies have been observed between `RT.py`/`Strukturer.py`, `rt_parameter_definition.csv` and `allowed_values/`. The tables above reproduce the Pydantic model as it is.

| # | Area | Discrepancy |
|---|---|---|
| 1 | `Beam.radiation_type` | `RT.py` allows `PHOTON; ELECTRON; NEUTRON; PROTON`. The terminology additionally includes `ION` (and `ION 3D`/`ION Arc` in `beam_tx_modality.csv`). |
| 2 | `DVH.roi_type` | `RT.py` lacks `BRACHY_CHNL_SHLD` (present in `structure_type.csv`) and `uncategorized` (present in `rt_parameter_definition.csv`). |
| 3 | `Fraction.verification_status` | `rt_parameter_definition.csv` uses `NON_VERIFIED`; `RT.py` and `rtrecord_verification_status.csv` use `NOT_VERIFIED` (correct DICOM term). |
| 4 | DICOM tags | Different tags in model vs. terminology: fraction number `(3008,0022)` vs `(300A,0022)`; planned MU `(3008,0042)` vs `(3008,0038)`; beam dose `(300A,008B)` vs `(300A,0088)`. `Plan.dose_datetime` uses the same tag as `plan_datetime` (`(300A,0006)`). |
| 5 | Units | `Beam.ssd` is given in cm in `RT.py`, but in mm in `rt_parameter_definition.csv` (the DICOM value is in mm). Energy: “MV / MeV” vs “MV”. |
| 6 | Fields missing in `RT.py` | `beam.modulated_scan_mode_type` and most `plan_ct`/`rtdose` parameters (e.g. `slice_thickness`, `dose_summation_type`, `dose_type`, `spatial_transform`) have a value set/definition but no dedicated field in `RT.py`. |
| 7 | `Strukturer.Plan.plan_year` | The DICOM tag is given as `(0008,0051)`; Study Date is `(0008,0020)`. |
| 8 | Titles/descriptions | Typo “Cough” for “Couch” in the couch fields; `dose_grid_res_y` has the title “… X [mm]”; the descriptions of `couch_min`/`couch_max` are swapped. |
| 9 | Instrument names | Pydantic uses `dose_reference` and `structure`, whereas the REDCap forms are called `dosereference` and `structures`. |
