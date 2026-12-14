# NORPREG RT-datamodell
Skrevet 2026-12-14.

Formålet med dette dokumentet er å gi et konsist skjema for stråleterapidatamodellen (RT) i NORPREG i lesbart format. Datamodellen beskriver data som hentes automatisk fra DICOM-objekter (RT Plan, RT Structure, RT Dose, RT Record, CT) og samkjøres med NPR-rapporten fra onkologisk informasjonssystem (OIS). Se også [clinical_datamodel.md](clinical_datamodel.md) for den kliniske datamodellen og [npr_datamodel.md](npr_datamodel.md) for NPR-rapporten.

Innhold:
1. Tabeller per REDCap-instrument (DICOM, plan, fraksjon, normeringsvolum, felt, strukturer/DVH), generert fra Pydantic-modellene
2. Parquet-arkivet for DVH- og konturdata (`Strukturer.py`)
3. Parameterdefinisjoner og verdisett fra `Terminologies/`
4. Kjente avvik mellom modell og terminologi

Kilder i repo:
- [model/Datamodel/RT.py](../model/Datamodel/RT.py)
- [model/Datamodel/Strukturer.py](../model/Datamodel/Strukturer.py)
- [Terminologies/rt_parameter_definition.csv](Terminologies/rt_parameter_definition.csv)
- [Terminologies/allowed_values/](Terminologies/allowed_values/)
- [Terminologies/REDCap RT data dictionary.csv](Terminologies/REDCap%20RT%20data%20dictionary.csv)

## Oppbygning og koblingsnøkler
Hver pasient identifiseres med `record_id` (7-karakter heksadesimal pseudonym, f.eks. `a72bf40`). Under pasienten er dataene organisert per behandlingsserie (Course ID fra OIS, tilsvarer `BehSerieId` i NPR) og per behandlingsplan (SOP Instance UID for RT Plan). Alle RT-instrumenter er repeterende REDCap-instrumenter.

```mermaid
flowchart TD
    P["Pasient (record_id)"] --> C["Behandlingsserie / Course ID (BehSerieId)"]
    C --> D["DICOM-serier (dicom)"]
    C --> PL["Behandlingsplan (plan) – plan_uid"]
    PL --> FX["Fraksjoner (fraction)"]
    PL --> DR["Normeringsvolum (dose_reference)"]
    PL --> B["Behandlingsfelt (beam)"]
    PL --> S["Strukturer/DVH (structure)"]
    PL -.-> PQ["Parquet-arkiv: DVH-kurver og konturer (Plan i Strukturer.py)"]
    FX -.-> NPR["NPR-rapport (npr) – PlanUID / BehSerieId"]
```

| Instrument | Pydantic-klasse | REDCap-skjema | Kobling til behandlingsserie | Kobling til plan | Granularitet |
|---|---|---|---|---|---|
| DICOM-datasett | `RT.DICOM` | `dicom` | `dcm_course_id` | – (via `study_instance_uid`/`series_instance_uid`) | Én per DICOM-serie |
| Behandlingsplan | `RT.Plan` | `plan` | `plan_course_id` | `plan_uid` | Én per RT Plan |
| Behandlingsfraksjon | `RT.Fraction` | `fraction` | `fx_course_id` | `fx_plan_uid` | Én per levert fraksjon |
| Normeringsvolum | `RT.DR` | `dosereference` | `dr_course_id` | `dr_plan_uid` | Én per Dose Reference |
| Behandlingsfelt | `RT.Beam` | `beam` | `beam_course_id` | `beam_plan_uid` | Én per felt |
| Strukturer/DVH | `RT.DVH` | `structures` | `struct_course_id` | `struct_plan_uid` | Én per struktur per plan |
| Parquet-arkiv | `Strukturer.Plan` | – (Parquet) | – | `plan_uid` | Én per plan, lister per struktur |

Felles for alle instrumenter:
- `record_id`: Koblingsnøkkel i NORPREG (pseudonym pasientnøkkel).
- `redcap_repeat_instrument` / `redcap_repeat_instance`: Kun for overføring til REDCap (`transfer_only`), utelatt fra tabellene under.
- Kolonnen **Parameternavn** er feltets `title`, som også brukes som alias i Pydantic-modellen. **Type** følger samme konvensjon som i [clinical_datamodel.md](clinical_datamodel.md) (`string`, `number`, `integer`, `date`, `datetime`, `boolean`, `enum`, `coded_value`).
- Datoer fra DICOM (`DICOMDate`, `YYYYMMDD`) normaliseres til ISO-format `YYYY-MM-DD`.

## DICOM-datasett
Pydantic: `RT.DICOM` · instrument: `dicom` · REDCap-skjema: `dicom`

Én rad per DICOM-serie som er importert til NORPREG for pasienten. Brukes til sporbarhet og kobling mot plan, struktursett, dose og bilder.

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `dcm_course_id` | DICOM Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `study_instance_uid` | Study instance UID | Koblingsnøkkel mot DICOM-datasett på Study-nivå |  |  | Fritekst | string |
| `study_description` | Study description | Studiebeskrivelse fra DICOM-datasett på Study-nivå |  |  | Fritekst | string |
| `import_datetime` | Import datetime | Dato og tid for import av datasett i NORPREG |  |  | ISO-dato/tid | datetime |
| `series_modality` | Series modality | Modalitet for DICOM-datasett på Series-nivå |  |  | Fritekst | string |
| `series_description` | Series description | Seriebeskrivelse fra DICOM-datasett på Series-nivå |  |  | Fritekst | string |
| `series_instance_uid` | Series instance UID | Koblingsnøkkel mot DICOM-datasett på Series-nivå |  |  | Fritekst | string |
| `files_nb` | Files number | Antall filer i DICOM-datasett for enkelt Series |  |  | Heltall | integer |
| `series_date` | Series date | Dato for DICOM-datasett på Series-nivå |  |  | ISO-dato | date |
| `station_name` | Station name | Navn på enkeltmodalitet som har generert DICOM-datasett på Series-nivå |  |  | Fritekst | string |

## Behandlingsplan
Pydantic: `RT.Plan` · instrument: `plan` · REDCap-skjema: `plan`

Én rad per RT Plan (`plan_uid`). Kombinerer informasjon fra RT Plan med leverte doser beregnet fra RT Record (eller NPR-rapporten, se `plan_delivered_source`).

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `plan_course_id` | FK Plan - Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `plan_uid` | Plan SOP Instance UID | Denne RT Plan filens SOP Instance UID, brukes for å koble mot denne |  |  | Fritekst | string |
| `ct_study_date` | CT Study date | Dato for Plan CT |  | `(0008,0020)` | ISO-dato | date |
| `plan_ct_series_uid` | CT Series UID | UID for den tilknyttede CT-serien |  | `(0020,000E)` | Fritekst | string |
| `plan_for_uid` | Frame of Reference UID |  |  | `(0020,0052)` | Fritekst | string |
| `plan_study_uid` | Plan Study UID |  |  | `(0020,000D)` | Fritekst | string |
| `plan_series_uid` | Plan Series UID |  |  | `(0020,000E)` | Fritekst | string |
| `plan_datetime` | RT Plan datetime | Dato og tid for godkjent behandlingsplan |  | `(300A,0006)` | ISO-dato/tid | datetime |
| `struct_datetime` | RT Structure datetime | Dato og tid for inntegnede strukturer |  | `(3006,0008)` | ISO-dato/tid | datetime |
| `dose_datetime` | RT Dose datetime | Dato og tid for dosevolum |  | `(300A,0006)` | ISO-dato/tid | datetime |
| `plan_label_raw` | Plan label raw | Plannavn (label) som angitt hos OIS |  | `(300A,0002)` | Fritekst | string |
| `plan_number` | Plan number | Plannummer, NN eller NN.M, som tolket fra OIS. Angir behandlingsserie.replan |  | `(300A,0002)` | Fritekst | string |
| `plan_name` | Plan name | Plannavn uten plannummer |  | `(300A,0002)` | Fritekst | string |
| `total_dose_planned` | Total dose planned [Gy] | Planlagt dose i denne behandlingsplanen. Hentet fra RT Plan | Gy | `(300A,0026)` | Numerisk | number |
| `total_dose_delivered` | Total dose delivered [Gy] | Levert dose i denne behandlingsplanen. Beregnet som summert dose til (primært) normeringsvolum i hver behandlingsfraksjon / RT Record | Gy |  | Numerisk | number |
| `fx_dose_planned` | Fraction dose planned [Gy] | Planlagt fraksjonsdose. Planlagte dose / antall fraksjoner | Gy | `(300A,0026) / (300A,0078)` | Numerisk | number |
| `fxs_planned` | Number of fractions planned | Planlagt antall fraksjoner |  | `(300A,0078)` | Heltall | integer |
| `fxs_delivered` | Number of fractions delivered | Levert antall fraksjoner (fra tilhørende identifiserte behandlingsfraksjoner) |  | `(3008,0022)` | Heltall | integer |
| `fx_delivered_from` | Fraction number delivered from | Minste fraksjonsnummer funnet i denne behandlingsplanen. Relevant for replanlegging |  | `(3008,0022)` | Heltall | integer |
| `fx_delivered_to` | Fraction number delivered to | Største fraksjonsnummer funnet i denne behandlingsplanen. Relevant for replanlegging |  | `(3008,0022)` | Heltall | integer |
| `fx_delivered_from_datetime` | Fraction datetime delivered from | Første fraksjonsdato funnet i denne behandlingsplanen |  | `(3008,0250)` | ISO-dato/tid | datetime |
| `fx_delivered_to_datetime` | Fraction datetime delivered to | Siste fraksjonsdato funnet i denne behandlingsplanen |  | `(3008,0250)` | ISO-dato/tid | datetime |
| `plan_completion` | Plan completion | Hvor mye av dose til normeringsvolum er levert i henhold til planlagt for hele behandlingsplanen. Den er beregnet som levert dose til primært normeringsvolum fra RT Records / planlagt dose til primært normeringsvolum Angis som tall mellom 0 (ingenting levert) og 1 (levert som planlagt) |  |  | Numerisk | number |
| `beam_count` | Beam count | Antall behandlingsfelt i denne behandlingsplanen |  | `(300A,0080)` | Heltall | integer |
| `patient_orientation` | Patient orientation | Pasientens leie |  | `(0018,5100)` | HFP; HFS; HFDR; HFDL; FFDR; FFDL; FFP; FFS; LFP; LFS; RFP; RFS; AFDR; AFDL; PFDR; PFDL (se [plan_ct_patient_orientation.csv](Terminologies/allowed_values/plan_ct_patient_orientation.csv)) | enum |
| `tps_manufacturer` | TPS manufacturer | Leverandør av programvare for behandlingsplan (TPS, Treatment Planning System) |  | `(0008,0070)` | Fritekst | string |
| `tps_software_name` | TPS software name | Navn på programvare for behandlingsplan (TPS, Treatment Planning System) |  | `(0008,1090)` | Fritekst | string |
| `tps_software_version` | TPS software version | Versjon av programvare for behandlingsplan (TPS, Treatment Planning System). Kommaseparert liste dersom det finnes flere. |  | `(0018,1020)` | Fritekst | string |
| `tx_modality` | Treatment modality | Behandlingsmodalitet, basert på `RadiationType`, inkluderer 3D eller ARC. |  | `(300A,00C6)` | Se [beam_tx_modality.csv](Terminologies/allowed_values/beam_tx_modality.csv) | coded_value |
| `tx_time` | Treatment time | Behandlingstid, kun relevant for brakyterapi | s | `(300A,0286)` | Numerisk | number |
| `total_mu` | Total MUs | Totalt antall Monitor Units (MUs) for hele behandlingsplanen |  | `(300A,0086)` | Numerisk | number |
| `dose_grid_res_x` | Dose grid resolution X [mm] | Oppløsning i dosegrid i X-retning | mm | `(0028,0030)` | Numerisk | number |
| `dose_grid_res_y` | Dose grid resolution X [mm] | Oppløsning i dosegrid i Y-retning | mm | `(0028,0030)` | Numerisk | number |
| `heterogeneity_correction` | Heterogeneity correction | Heterogeneitetskorreksjon for vev for doseberegning. Kommaseparert liste over ulike valg som er gjort. |  | `(3004,0014)` | IMAGE; ROI_OVERRIDE; WATER (se [rtdose_heterogeneity_correction.csv](Terminologies/allowed_values/rtdose_heterogeneity_correction.csv)) | coded_value |
| `complexity` | Plan complexity | Young's plankompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1). MU-vektet sum av hver beams kompleksitet, som igjen er en MU-vektet sum av kontrollpunktenes kompleksitet. |  |  | Numerisk | number |
| `plan_delivered_source` | Source for "delivered dose" | Hvilken datakilde er brukt for å beregne levert dose? |  |  | NPR; RTRECORD; (tom) | enum |

## Behandlingsfraksjon
Pydantic: `RT.Fraction` · instrument: `fraction` · REDCap-skjema: `fraction`

Én rad per levert fraksjon, hentet fra RT Record og samkjørt med NPR-rapporten. For Mosaiq-systemer er NPR-rapporten primærkilden.

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `fx_course_id` | FK Fraction - Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `fx_plan_uid` | FK Fraction - Plan UID | Koblingsnøkkel mot DICOM-datasett på Plan UID-nivå |  |  | Fritekst | string |
| `treatment_machine_name` | Treatment machine station name | Lokalt definert navn på behandlingsapparat |  | `(300A,00B2)` | Fritekst | string |
| `treatment_machine_manufacturer` | Treatment machine manufacturer | Leverandør av behandlingsapparat |  | `(0008,0070)` | Fritekst | string |
| `treatment_machine_model` | Treatment machine model name | Modellnavn på behandlingsapparat |  | `(0008,1090)` | Fritekst | string |
| `fx_dose_delivered` | Fraction dose (delivered) [Gy] | Levert dose for denne behandlingsfraksjonen. Summert BeamDose til primært normeringsvolum | Gy | `(300A,0084)` | Numerisk | number |
| `fx_datetime` | Fraction datetime | Dato og tid for behandlingsfraksjon |  | `(3008,0250)` | ISO-dato/tid | datetime |
| `fx_number` | Fraction number | Fraksjonsnummer (økende per fraksjon) |  | `(3008,0022)` | Heltall | integer |
| `fx_mu_delivered` | Fraction MUs delivered | Antall Monitor Units (MU) levert for denne behandlingsfraksjonen. Summert for hvert kontrollpunt |  | `(3008,0044)` | Numerisk | number |
| `fx_mu_planned` | Fraction MUs planned | Antall Monitor Units (MU) planlagt for denne behandlingsfraksjonen. Summert for hvert kontrollpunt |  | `(3008,0042)` | Numerisk | number |
| `fx_time_delivered` | Fraction time delivered [s] | Lengde i tid i sekunder for denne behandlingsfraksjonen. Summert fra tiden for hvert leverte felt | s | `(3008,003B)` | Numerisk | number |
| `cumulative_dose_delivered` | Cumulative dose delivered [Gy] | Kumulativ dose så langt for denne behandlingsplanen. Summert BeamDose til primært normeringsvolum i hver RT Record | Gy | `(300A,0084)` | Numerisk | number |
| `termination_status` | Termination status | Termineringsstatus for denne behandlingsfraksjonen |  | `(3008,002A)` | NORMAL; OPERATOR; MACHINE; UNKNOWN (se [rtrecord_termination_status.csv](Terminologies/allowed_values/rtrecord_termination_status.csv)) | enum |
| `termination_code` | Termination code | Termineringskode for denne behandlingsfraksjonen |  |  | Fritekst | string |
| `verification_status` | Verification status | Verifikasjonsstatus for denne behandlingsfraksjonen |  | `(3008,002C)` | VERIFIED; VERIFIED_OVR; NOT_VERIFIED (se [rtrecord_verification_status.csv](Terminologies/allowed_values/rtrecord_verification_status.csv)) | enum |
| `fx_completion` | Fraction completion | Hvor mye av dose til normeringsvolum er levert i henhold til planlagt i denne fraksjonen. Den er beregnet som levert dose til primært normeringsvolum fra RT Records / planlagt dose til primært normeringsvolum Angis som tall mellom 0 (ingenting levert) og 1 (levert som planlagt) |  |  | Numerisk | number |

## Normeringsvolum (Dose Reference)
Pydantic: `RT.DR` · instrument: `dose_reference` · REDCap-skjema: `dosereference`

Én rad per normeringsvolum i planen. Det primære normeringsvolumet (`dr_is_primary`) brukes til å beregne leverte doser og skaleringsfaktorer.

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `dr_course_id` | FK Dose Reference - Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `dr_plan_uid` | FK Dose Reference - Plan UID | Koblingsnøkkel mot DICOM-datasett på Plan UID-nivå |  |  | Fritekst | string |
| `dr_dose_uid` | RT DOse SOP Instance UID | Kobling mot Dosematrisen beregningen er gjort med |  |  | Fritekst | string |
| `ref_dr_name` | Referenced Dose Reference name | Navn på normeringsvolum, fra Description taggen |  | `(300A,0016)` | Fritekst | string |
| `dr_type` | Dose Reference structure type | Strukturtype på normeringsvolum |  | `(300A,0014)` | POINT; VOLUME; COORDINATES; SITE (se [dose_reference_volume_type.csv](Terminologies/allowed_values/dose_reference_volume_type.csv)) | enum |
| `dr_ref_type` | Dose Reference type | Kategori av normeringsvolum |  | `(300A,0020)` | TARGET; ORGAN_AT_RISK (se [dose_reference_reference_type.csv](Terminologies/allowed_values/dose_reference_reference_type.csv)) | enum |
| `dr_dose_planned` | Planned dose to Dose Reference [Gy] | Planlagt dose til normeringsvolum | Gy | `(300A,0026)` | Numerisk | number |
| `dr_dose_delivered` | Delivered dose to Dose Reference [Gy] | Levert dose til normeringsvolum, som summert fra behandlingsfraksjonene | Gy |  | Numerisk | number |
| `dr_max_dose` | Max dose to Dose Reference [Gy] | Største tillatt dose til normeringsvolum | Gy |  | Numerisk | number |
| `dr_is_primary` | Is the Dose Reference primary | Er det primært normeringsvolum? -> Brukes til beregning av leverte doser |  | `(300A,061B)` | Se [dose_reference_is_primary.csv](Terminologies/allowed_values/dose_reference_is_primary.csv) | boolean |

## Behandlingsfelt
Pydantic: `RT.Beam` · instrument: `beam` · REDCap-skjema: `beam`

Én rad per behandlingsfelt i planen. Geometri, MU og kompleksitet er aggregert over feltets kontrollpunkter.

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `beam_course_id` | FK Beam - Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `beam_plan_uid` | FK Beam - Plan UID | Koblingsnøkkel mot DICOM-datasett på Plan UID-nivå |  |  | Fritekst | string |
| `beam_tx_modality` | Treatment modality | Behandlingsmodalitet tolket fra `radiation_type`: Får 3D / arc modifikator dersom det er benyttet. |  | `(300A,00C6)` | Se [beam_tx_modality.csv](Terminologies/allowed_values/beam_tx_modality.csv) | coded_value |
| `beam_number` | Beam number | Tallangivelsen for dette feltet |  | `(300A,00C0)` | Heltall | integer |
| `beam_name` | Beam name | Feltnavn, inneholder ofte vinkelinformasjon |  | `(300A,00C3) / (300A,00C2)` | Fritekst | string |
| `fx_grp_number` | Fraction group number | Gruppenummeret til fraksjonen |  | `(300A,0071)` | Heltall | integer |
| `fx_count` | Fraction count | Totalt antall fraksjoner for dette feltet |  | `(300A,0078)` | Heltall | integer |
| `fx_grp_beam_count` | Fraction group beam count | Antall felt i denne fraksjonsgruppen |  |  | Heltall | integer |
| `beam_dose` | Beam dose [Gy] | Planlagt dose for dette feltet | Gy | `(300A,008B)` | Numerisk | number |
| `beam_mu` | Beam Monitor Units | Antall Monitor Units (MUs) for dette feltet |  |  | Numerisk | number |
| `radiation_type` | Radiation type | Strålingstype for dette feltet (uten 3D modifikator) |  | `(300A,00C6)` | PHOTON; ELECTRON; NEUTRON; PROTON (se [beam_radiation_type.csv](Terminologies/allowed_values/beam_radiation_type.csv)) | enum |
| `beam_energy_min` | Min beam energy [MV / MeV] | Minste energi for strålefeltet. Enheten avhenger av strålingstypen | MV / MeV | `(300A,0114)` | Numerisk | number |
| `beam_energy_max` | Max beam energy [MV / MeV] | Største energi for strålefeltet. Enheten avhenger av strålingstypen | MV / MeV | `(300A,0114)` | Numerisk | number |
| `beam_type` | Beam type | Felttype |  | `(300A,00C4)` | STATIC; DYNAMIC (se [beam_beam_type.csv](Terminologies/allowed_values/beam_beam_type.csv)) | enum |
| `control_point_count` | Control point count | Antall kontrollpunkter for dette feltet |  |  | Heltall | integer |
| `gantry_start` | Gantry start [deg] | Gantry startvinkel | deg | `(300A,011E)` | Numerisk | number |
| `gantry_end` | Gantry end [deg] | Gantry sluttvinkel | deg | `(300A,011E)` | Numerisk | number |
| `gantry_rot_dir` | Gantry rotation direction | Retning til gantryrotasjon |  | `(300A,011F)` | CW; CC; NONE | enum |
| `gantry_range` | Gantry range [deg] | Hvor mye gantry roterer | deg | `(300A,011E)` | Numerisk | number |
| `gantry_min` | Gantry min [deg] | Minste gantryvinkel | deg | `(300A,011E)` | Numerisk | number |
| `gantry_max` | Gantry max [deg] | Største gantryvinkel | deg | `(300A,011E)` | Numerisk | number |
| `collimator_start` | Collimator start [deg] | Kollimator startvinkel | deg | `(300A,0120)` | Numerisk | number |
| `collimator_end` | Colimator end [deg] | Kollimator sluttvinkel | deg | `(300A,0120)` | Numerisk | number |
| `collimator_rot_dir` | Collimator rotation direction | Retning til kollimatorrotasjon |  | `(300A,0121)` | CW; CC; NONE | enum |
| `collimator_range` | Collimator range [deg] | Hvor mange grader kollimator roterer |  | `(300A,0120)` | Numerisk | number |
| `collimator_min` | Collimator min [deg] | Minste kollimatorvinkel | deg | `(300A,0120)` | Numerisk | number |
| `collimator_max` | Collimator max [deg] | Største kollimatorvinkel | deg | `(300A,0120)` | Numerisk | number |
| `couch_start` | Couch start [deg] | Bord startvinkel | deg | `(300A,0122)` | Numerisk | number |
| `couch_end` | Cough end [deg] | Bord sluttvinkel | deg | `(300A,0122)` | Numerisk | number |
| `couch_rot_dir` | Cough rotation direction | Retning til bordrotasjon |  | `(300A,0122)` | CW; CC; NONE | enum |
| `couch_range` | Cough range [deg] | Hvor mange grader bord roterer |  | `(300A,0122)` | Numerisk | number |
| `couch_min` | Cough min [deg] | Største bordvinkel | deg | `(300A,0122)` | Numerisk | number |
| `couch_max` | Cough max [deg] | Minste bordvinkel | deg | `(300A,0122)` | Numerisk | number |
| `beam_dose_pt` | Beam dose Specification point [Gy] | Dose til primært normeringsvolum for dette feltet | Gy | `(300A,0082)` | Fritekst | string |
| `isocenter` | Isocenter position | Isosenterposisjon i x,y,z | [cm, cm, cm] | `(300A,012C)` | Fritekst | string |
| `ssd` | Source to surface distance | Avstand mellom kilde og overflate. Dersom behandlingsmodalitetet er ARC, beregnes gjennomsnittet. | cm | `(300A,0130)` | Numerisk | number |
| `treatment_machine` | Treatment machine name | (Lokalt) navn på behandlingsapparat |  | `(300A,00B2)` | Fritekst | string |
| `scan_mode` | Scan mode | Hvordan strålen scannes under behandling. |  | `(300A,0308)` | NONE; UNIFORM; MODULATED; MODULATED_SPEC (se [beam_scan_mode.csv](Terminologies/allowed_values/beam_scan_mode.csv)) | enum |
| `scan_spot_count` | Scan spot count | Hvor mange punkter som benyttes under spot scanning |  | `(300A,0392)` | Heltall | integer |
| `beam_mu_per_deg` | Beam MUs per degree | Hvor mange monitoreringsenheter per rotasjonsgrad |  |  | Numerisk | number |
| `beam_mu_per_cp` | Beam MUs per control point | Hvor mange monitoreringsenheter per kontrollpunkt |  |  | Numerisk | number |
| `area_min` | Area min [cm2] | Minste feltareal | cm² |  | Numerisk | number |
| `area_mean` | Area mean [cm2] | Gjennomsnittlig feltareal | cm² |  | Numerisk | number |
| `area_median` | Area median [cm2] | Median feltareal | cm² |  | Numerisk | number |
| `area_max` | Area max [cm2] | Største feltareal | cm² |  | Numerisk | number |
| `perim_min` | Beam perimeter min [cm] | Minste feltomkrets | cm |  | Numerisk | number |
| `perim_mean` | Beam perimeter mean [cm] | Gjennomsnittlig feltomkrets | cm |  | Numerisk | number |
| `perim_median` | Beam perimeter median [cm] | Median feltomkrets | cm |  | Numerisk | number |
| `perim_max` | Beam perimeter max [cm] | Største feltomkrets | cm |  | Numerisk | number |
| `x_perim_min` | Beam perimeter X min [cm] | Minste feltomkrets (X) | cm |  | Numerisk | number |
| `x_perim_mean` | Beam perimeter X mean [cm] | Gjennomsnittlig feltomkrets (X) | cm |  | Numerisk | number |
| `x_perim_median` | Beam perimeter X median [cm] | Median feltomkrets (X) | cm |  | Numerisk | number |
| `x_perim_max` | Beam perimeter X max [cm] | Største feltomkrets (X) | cm |  | Numerisk | number |
| `y_perim_min` | Beam perimeter Y min [cm] | Minste feltomkrets (Y) | cm |  | Numerisk | number |
| `y_perim_mean` | Beam perimeter Y mean [cm] | Gjennomsnittlig feltomkrets (Y) | cm |  | Numerisk | number |
| `y_perim_median` | Beam perimeter Y median [cm] | Median feltomkrets (Y) | cm |  | Numerisk | number |
| `y_perim_max` | Beam perimeter Y max [cm] | Største feltomkrets (Y) | cm |  | Numerisk | number |
| `complexity_min` | Field complexity min | Minste Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1) over alle kontrollpunktene. |  |  | Numerisk | number |
| `complexity_mean` | Field complexity mean | Gjennomsnittlig Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1) over alle kontrollpunktene. |  |  | Numerisk | number |
| `complexity_median` | Field complexity median | Median Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1) over alle kontrollpunktene. |  |  | Numerisk | number |
| `complexity_max` | Field complexity max | Største Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1) over alle kontrollpunktene. |  |  | Numerisk | number |
| `cp_mu_min` | Control point MU min | Lavest MU over alle kontrollpunktene |  |  | Numerisk | number |
| `cp_mu_mean` | Control point MU mean | Gjennomsnittlig MU over alle kontrollpunktene |  |  | Numerisk | number |
| `cp_mu_median` | Control point MU median | Median MU over alle kontrollpunktene |  |  | Numerisk | number |
| `cp_mu_max` | Control point MU max | Største MU over alle kontrollpunktene |  |  | Numerisk | number |
| `beam_complexity` | Beam complexity | Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1). MU-vektet sum av kontrollpunktenes kompleksitet. |  |  | Numerisk | number |

## Strukturer og DVH
Pydantic: `RT.DVH` · instrument: `structure` · REDCap-skjema: `structures`

Én rad per struktur (ROI) per plan. Geometriske parametere fra RT Structure og dose/volum-parametere fra RT Dose. Alle doseverdier er skalert med `scaling_factor` slik at de reflekterer levert (ikke planlagt) dose. Fullstendige DVH-er og konturer ligger i Parquet-arkivet (se egen seksjon).

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `struct_course_id` | FK Structure - Course ID | Koblingsnøkkel mot Course ID på OIS-nivå |  |  | Fritekst | string |
| `struct_plan_uid` | FK Structure - Plan UID | Koblingsnøkkel mot DICOM-datasett på Plan UID-nivå |  |  | Fritekst | string |
| `struct_uid` | RT Structure SOP Instance UID | Denne RT Structure filens SOP Instance UID, brukes for å koble mot denne |  |  | Fritekst | string |
| `struct_dose_uid` | RT Dose SOP Instance UID | Kobling mot Dosematrisen beregningen er gjort med |  |  | Fritekst | string |
| `ct_series_uid` | CT Series UID | Koblingsnøkkel mot DICOM-datasett på Plan CT Series UID-nivå |  |  | Fritekst | string |
| `struct_for_uid` | Frame of Reference UID |  |  | `(0020,0052)` | Fritekst | string |
| `is_dvh_plan_sum` | Is the DVH a plan-sum? | Beskriver underliggende struktur en enkelt plan eller hele behandlingsforløpet (for enkelt målvolum). Spesielt aktuell ved replan og plan-of-the-day. Aktuelle koblinger kan være Frame of Reference eller nummerering av plannavn, ikke ferdig implementert. |  |  | Ja; Nei | boolean |
| `mapped_roi_name` | Mapped ROI name | Standardisert / mappet navn på struktur. Her kommer nok litt endringer, f.eks. egne variabler for union, doseregioner, høyre/venstre etc. Behov for egen parsing per institusjon, men håper vi kan ligge tett opp mot KREMT-standarden |  |  | Fritekst | string |
| `dose_calc_sec` | Dose calculation time [s] | Tid brukt på å beregne DVH |  |  | Numerisk | number |
| `geom_calc_sec` | Geometric calculation time [s] | Tid brukt på å beregne de ulike geometriske parameterne |  |  | Numerisk | number |
| `outside_dose_volume` | Outside dose volume? | Sann dersom strukturen faller utenfor dosevolumet -- i så fall beregnes ikke dosen. |  |  | Ja; Nei | boolean |
| `roi_name` | ROI name | Navn på struktur som angitt i TPS |  | `(3006,0026)` | Fritekst | string |
| `roi_type` | ROI type | Strukturtype. Kun et fåtall av disse typene lagres, da kontrollstrukturer o.l. er uinteressant for registeret |  | `(3006,00A4)` | EXTERNAL; PTV; CTV; GTV; TREATED_VOLUME; IRRAD_VOLUME; OAR; BOLUS; AVOIDANCE; ORGAN; MARKER; REGISTRATION; ISOCENTER; CONTRAST_AGENT; CAVITY; BRACHY_CHANNEL; BRACHY_ACCESSORY; BRACHY_SRC_APP; SUPPORT; FIXATION; DOSE_REGION; CONTROL; DOSE_MEASUREMENT (se [structure_type.csv](Terminologies/allowed_values/structure_type.csv)) | enum |
| `origin` | Structure origin | Er strukturen inntegnet manuelt eller via AI-metoder? Kan hentes fra RT Struct tag, men må samle inn litt data før vi kan konkludere hva som kan brukes. |  |  | Fritekst | string |
| `origin_software` | Structure delineation software | Programvare benyttet for automatisk inntegning. Kan hentes fra RT Struct tag, men må samle inn litt data før vi kan konkludere hva som kan brukes. |  |  | Fritekst | string |
| `volume` | Structure volume [cc] | Strukturvolum som beregnet fra struktursettet | cm³ |  | Numerisk | number |
| `min_dose` | Voxelwise min dose [Gy] | Minste dose som beregnet fra struktursettet og RT dose | Gy |  | Numerisk | number |
| `mean_dose` | Voxelwise mean dose [Gy] | Gjennomsnittlig dose som beregnet fra struktursettet og RT dose | Gy |  | Numerisk | number |
| `max_dose` | Voxelwise max dose [Gy] | Største dose som beregnet fra struktursettet og RT dose | Gy |  | Numerisk | number |
| `dist_to_ptv_min` | Min distance to PTV [cm] | Minste avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `dist_to_ptv_mean` | Mean distance to PTV [cm] | Gjennomsnittlig avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `dist_to_ptv_median` | Median distance to PTV [cm] | Median avstand avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `dist_to_ptv_max` | Max distance to PTV [cm] | Største avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `dist_to_ptv_25` | 25th percentile distance to PTV [cm] | 25. persentil for avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `dist_to_ptv_75` | 75th percentile distance to PTV [cm] | 75. persentil fo avstand mellom konturene for aktuell struktur og (union) PTV | cm |  | Numerisk | number |
| `scaling_factor` | Dose scaling factor | Skaleringsfaktor for levert DVH-dose. Alle DVH-er og doseverdier tilknyttet denne behandlingsplanen er skalert med denne faktoren.Så dersom planlagt dose er 10 Gy, men bare 5 Gy er levert, vil denne faktoren være 0.5 og dose/volum-verdiene vil reflektere dette.Den er beregnet som levert dose til primært normeringsvolum / planlagt dose til primært normeringsvolum |  |  | Numerisk | number |
| `surface_area` | ROI surface area [cm2] | Overflatearealet til strukturen | cm² |  | Numerisk | number |
| `ptv_overlap` | PTV overlap [cm3] | Volum for overlapp mellom aktuell struktur og (union) PTV | cm³ |  | Numerisk | number |
| `centroid` | ROI centroid [cm,cm,cm] | Sentroiden til aktuell struktur | [cm,cm,cm] |  | Fritekst | string |
| `dist_to_ptv_centroids` | Distance to PTV centroid [cm] | Avstand mellom sentroider for aktuell struktur og (union) PTV. Beregnet med `shapely` | cm |  | Numerisk | number |
| `spread_x` | Spread in X [cm] | Størrese i X-retning på rektangulær prisme som dekker aktuell struktur. Beregnet med `shapely` | cm |  | Numerisk | number |
| `spread_y` | Spread in Y [cm] | Størrese i Y-retning på rektangulær prisme som dekker aktuell struktur. Beregnet med `shapely` | cm |  | Numerisk | number |
| `spread_z` | Spread in Z [cm] | Størrese i Z-retning på rektangulær prisme som dekker aktuell struktur. Beregnet med `shapely` | cm |  | Numerisk | number |
| `cross_section_max` | Max cross section [cm2] | Største tverrsnitt for aktuell struktur over alle snitt. Beregnet med `shapely` | cm² |  | Numerisk | number |
| `cross_section_median` | Median cross section [cm2] | Median tverrsnitt for aktuell struktur over alle snitt. Beregnet med `shapely` | cm² |  | Numerisk | number |
| `centroid_dist_to_iso_min` | Centroid distance to isocenter min [cm] | Minste avstand mellom sentroide for aktuell struktur og isosenter (over alle felt). Beregnet med `shapely` | cm |  | Numerisk | number |
| `centroid_dist_to_iso_max` | Centroid distance to isocenter max [cm] | Største avstand mellom sentroide for aktuell struktur og isosenter (over alle felt). Beregnet med `shapely` | cm |  | Numerisk | number |
| `integral_dose` | Integral dose [cm3 Gy] | Integraldose til aktuell struktur, beregnet som gjennomsnittsdose * volum | Gy cm³ |  | Numerisk | number |
| `color` | ROI color | Farge til ROI som angitt i TPS. | hex (RR,GG,BB) | `(3006,002A)` | Fritekst | string |
| `d2` | D2 [Gy] | Dose til 2% av aktuell struktur | Gy |  | Numerisk | number |
| `d10` | D10% [Gy] | Dose til 10% av aktuell struktur | Gy |  | Numerisk | number |
| `d20` | D20% [Gy] | Dose til 20% av aktuell struktur | Gy |  | Numerisk | number |
| `d30` | D30% [Gy] | Dose til 30% av aktuell struktur | Gy |  | Numerisk | number |
| `d40` | D40% [Gy] | Dose til 40% av aktuell struktur | Gy |  | Numerisk | number |
| `d50` | D50% [Gy] | Dose til 50% av aktuell struktur | Gy |  | Numerisk | number |
| `d60` | D60% [Gy] | Dose til 60% av aktuell struktur | Gy |  | Numerisk | number |
| `d70` | D70% [Gy] | Dose til 70% av aktuell struktur | Gy |  | Numerisk | number |
| `d80` | D80% [Gy] | Dose til 80% av aktuell struktur | Gy |  | Numerisk | number |
| `d90` | D90% [Gy] | Dose til 90% av aktuell struktur | Gy |  | Numerisk | number |
| `d98` | D98% [Gy] | Dose til 98% av aktuell struktur | Gy |  | Numerisk | number |
| `d2cc` | D2cc [Gy] | Dose til 2cc av aktuell struktur | Gy |  | Numerisk | number |
| `v5gy` | V5Gy [%] | Volumet av aktuell struktur som mottar 5 Gy | % |  | Numerisk | number |
| `v10gy` | V10Gy [%] | Volumet av aktuell struktur som mottar 10 Gy | % |  | Numerisk | number |
| `v15gy` | V15Gy [%] | Volumet av aktuell struktur som mottar 15 Gy | % |  | Numerisk | number |
| `v20gy` | V20Gy [%] | Volumet av aktuell struktur som mottar 20 Gy | % |  | Numerisk | number |
| `v25gy` | V25Gy [%] | Volumet av aktuell struktur som mottar 25 Gy | % |  | Numerisk | number |
| `v30gy` | V30Gy [%] | Volumet av aktuell struktur som mottar 30 Gy | % |  | Numerisk | number |
| `v35gy` | V35Gy [%] | Volumet av aktuell struktur som mottar 35 Gy | % |  | Numerisk | number |
| `v40gy` | V40Gy [%] | Volumet av aktuell struktur som mottar 40 Gy | % |  | Numerisk | number |
| `v45gy` | V45Gy [%] | Volumet av aktuell struktur som mottar 45 Gy | % |  | Numerisk | number |
| `v50gy` | V50Gy [%] | Volumet av aktuell struktur som mottar 50 Gy | % |  | Numerisk | number |
| `v55gy` | V55Gy [%] | Volumet av aktuell struktur som mottar 55 Gy | % |  | Numerisk | number |
| `v60gy` | V60Gy [%] | Volumet av aktuell struktur som mottar 60 Gy | % |  | Numerisk | number |
| `v65gy` | V65Gy [%] | Volumet av aktuell struktur som mottar 65 Gy | % |  | Numerisk | number |
| `v70gy` | V70Gy [%] | Volumet av aktuell struktur som mottar 70 Gy | % |  | Numerisk | number |
| `v95` | V95% [%] | Volumet av aktuell struktur som mottar 95% av planlagt dose til målvolum | % |  | Numerisk | number |
| `struct_delivered_source` | Source for "delivered dose" | Hvilken datakilde er brukt for å beregne levert dose? |  |  | NPR; RTRECORD; (tom) | enum |

## Parquet-arkiv for DVH og konturer (`Strukturer.py`)
Pydantic: `Strukturer.Plan`

Array-data (fullstendige DVH-kurver og ROI-konturer) er for store for REDCap og lagres derfor i en Parquet-database med én rad per behandlingsplan. Raden inneholder planmetadata, og deretter parallelle lister der indeks *i* svarer til samme struktur i alle listene (`structure_names[i]`, `structure_types[i]`, `dvh_doses_gy_nested[i]`, …).

- **DVH**: `dvh_doses_gy_nested[i]` (bin-sentre i Gy: 0.05, 0.15, … opp til Dmax) og `dvh_relative_volumes_nested[i]` (relativt volum 0–1) utgjør kumulativ DVH for struktur *i*. Beregnet med dicompyler.
- **Konturer**: `roi_coords_x/y/z_mm_nested[i]` er flate vektorer med alle konturpunktene for struktur *i*. `roi_coords_offsets_nested[i]` angir indeksene der hver nye kontur (nytt Z-snitt) starter i x/y/z-listene.
- Kobling mot REDCap-dataene skjer via `pseudo_key` (= `record_id`) og `plan_uid`.

| Variabel | Parameternavn | Beskrivelse | Enhet | DICOM-tag | Verdisett | Type |
|---|---|---|---|---|---|---|
| `hf` | Helseforetak | Hvilken KREST-XXX dataene tilhører |  |  | Fritekst | string |
| `pseudo_key` | Koblingsnøkkel i NORPREG | Angis automatisk for hver pasient. Format er 7-karakter heksadesimal (f.eks. a72bf40). |  |  | Fritekst | string |
| `plan_year` | År for doseplan | År (YYYY) for doseplan (Study Date) |  | `(0008,0051)` | Heltall | integer |
| `plan_uid` | Plan UID | SOP Instance UID for RT PLAN objektet, brukes som kobling |  |  | Fritekst | string |
| `plan_name` | Plan name | Beskrivelse av doseplanen |  | `(300A,0002)` | Fritekst | string |
| `structure_names` | Strukturnavn | Navn på gjeldende struktur, fra RT Structure |  | `(3006,0026)` | Liste, én verdi per struktur | list[string] |
| `structure_types` | Strukturtype | Type på gjelende struktur (organ, PTV, ...), fra RT Structure |  | `(3006,00A4)` | Se [structure_type.csv](Terminologies/allowed_values/structure_type.csv) | list[string] |
| `structure_volumes` | Strukturvolum | Beregnet fra koordinatene med dicompyler | cc |  | Liste, én verdi per struktur | list[number] |
| `dose_calc_sec` | Doseberegningstid | Hvor lang tid for hele doseberegningen. Avhengig av algoritme: Små strukturer interpoleres mer. | s |  | Liste, én verdi per struktur | list[number] |
| `dvh_relative_volumes_nested` | DVH: vektor med relative volumer | Volumene går fra (0...1). Må sees i sammenheng med dvh_doses_gy_nested. Beregnet med dicompyler. |  |  | Liste med én numerisk vektor per struktur | list[list[number]] |
| `dvh_doses_gy_nested` | DVH: vektor med dose | Doseakse med bincenter-verdier, fra 0.05 Gy, 0.15 Gy, ... til Dmax for angitt struktur. Må sees i sammenheng med dvh_relative_volumes_nested. Beregned med dicompyler. | Gy |  | Liste med én numerisk vektor per struktur | list[list[number]] |
| `roi_coords_x_mm_nested` | ROI: Vektor med X-koordinater | Endimensjonal vektor med alle X-koordinatene, må sees i sammenheng med Y,Z. Oppløsningen er angitt i RT Structure. |  |  | Liste med én numerisk vektor per struktur | list[list[number]] |
| `roi_coords_y_mm_nested` | ROI: Vektor med Y-koordinater | Endimensjonal vektor med alle Y-koordinatene, må sees i sammenheng med X,Z. Oppløsningen er angitt i RT Structure. |  |  | Liste med én numerisk vektor per struktur | list[list[number]] |
| `roi_coords_z_mm_nested` | ROI: Vektor med Z-koordinater | Endimensjonal vektor med alle Z-koordinatene, må sees i sammenheng med X,Y. Oppløsningen er angitt i RT Structure (= struktur-snittykkelse). |  |  | Liste med én numerisk vektor per struktur | list[list[number]] |
| `roi_coords_offsets_nested` | ROI: Vektor med Z-offsets | Hvert element angir hvor hver nye Z-koordinat begynner i x,y,z ROI-listene |  |  | Liste med én numerisk vektor per struktur | list[list[number]] |

## Parameterdefinisjoner (`rt_parameter_definition.csv`)
[rt_parameter_definition.csv](Terminologies/rt_parameter_definition.csv) definerer RT-parametere per DICOM-kontekst, uavhengig av REDCap-feltnavnene over. Filen inneholder også kontekster som foreløpig bare delvis er dekket av `RT.py` (`plan_ct`, `rtdose`). Verditypene er:

| Verditype | Betydning |
|---|---|
| `text` | Fritekst |
| `scalar` | Enkeltverdi (tall) |
| `code` | Kodet verdi fra verdisett (se `allowed`-kolonnen / `allowed_values/`) |
| `vector3` | (x, y, z)-vektor |
| `stats` | Statistikk over flere verdier (f.eks. min/gjennomsnitt/median/maks) |


### RT Plan (`rtplan`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `plan_name` | Plannavn (label) som angitt hos OIS |  | text | `(300A,0002)` |  |
| `plan_number_parsed` | Plannummer, NN eller NN.M, som tolket fra OIS. Angir behandlingsserie.replan |  | text | `(300A,0002)` |  |
| `plan_name_parsed` | Plannavn uten plannummer |  | text | `(300A,0002)` |  |
| `total_dose_planned` | Planlagt dose i denne behandlingsplanen. Hentet fra RT Plan | Gy | scalar | `(300A,0026)` |  |
| `fxs_planned_count` | Planlagt antall fraksjoner |  | scalar | `(300A,0078)` |  |
| `tps_manufacturer` | Leverandør av programvare for behandlingsplan (TPS, Treatment Planning System) |  | text | `(0008,0070)` |  |
| `tps_software_name` | Navn på programvare for behandlingsplan (TPS, Treatment Planning System) |  | text | `(0008,1090)` |  |
| `tps_software_version` | Versjon av programvare for behandlingsplan (TPS, Treatment Planning System). Kommaseparert liste dersom det finnes flere |  | text | `(0018,1020)` |  |
| `plan_complexity` | Young’s plankompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1). MU-vektet sum av hver beams kompleksitet, som igjen er en MU-vektet sum av kontrollpunktenes kompleksitet |  | scalar |  |  |

### Plan-CT (`plan_ct`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `series_description` | Seriebeskrivelsen til plan CT settet |  | text | `(0008,103E)` |  |
| `study_description` | Studiebeskrivelsen til plan CT settet |  | text | `(0008,1030)` |  |
| `number_of_images` | Antall bilder i plan CT settet |  | scalar |  |  |
| `slice_thickness` | Snittykkelse i plan CT settet | mm | scalar | `(0018,0050)` |  |
| `image_position_patient` | (x,y,z) posisjonen til øverste venstre hjørnet i bildeserien | mm | vector3 | `(0020,0032)` |  |
| `manufacturer` | Leverandør av CT |  | text | `(0008,0070)` |  |
| `model_name` | Modellnavn på CT |  | text | `(0008,1090)` |  |
| `station_name` | Stasjonsnavn / lokalt navn på CT |  | text | `(0008,1010)` |  |
| `patient_orientation` | Pasientens leie |  | code | `(0018,5100)` | HFP; HFS; HFDR; HFDL; FFDR; FFDL; FFP; FFS; LFP; LFS; RFP; RFS; AFDR; AFDL; PFDR; PFDL (se [plan_ct_patient_orientation.csv](Terminologies/allowed_values/plan_ct_patient_orientation.csv)) |

### RT Dose (`rtdose`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `dose_summation_type` | Hvordan dosen er summert |  | code | `(3004,000A)` | PLAN; MULTI_PLAN; PLAN_OVERVIEW; FRACTION; BEAM; BRACHY; FRACTION_SESSION; BEAM_SESSION; BRACHY_SESSION; CONTROL_POINT; RECORD (se [rtdose_dose_summation_type.csv](Terminologies/allowed_values/rtdose_dose_summation_type.csv)) |
| `normalization_point` | Normaliseringspunktet for dosen |  | vector3 | `(3004,0008)` |  |
| `spatial_transform` | Bruk av romlig transformasjon (se RTDose.reg_id) |  | code | `(3004,0005)` | NONE; RIGID; NON_RIGID (se [rtdose_spatial_transform.csv](Terminologies/allowed_values/rtdose_spatial_transform.csv)) |
| `dose_type` | Dosetype (f.eks. biologisk effekt) |  | code | `(3004,0004)` | PHYSICAL; EFFECTIVE; ERROR (se [rtdose_dose_type.csv](Terminologies/allowed_values/rtdose_dose_type.csv)) |
| `dose_grid_resolution` | Doseoppløsning (*PixelSpacing, SliceThickness) | mm | vector3 | `(0018,0050),(0028,0030)` |  |
| `heterogeneity_correction` | Heterogeneitetskorreksjon for vev for doseberegning. Kommaseparert liste over ulike valg som er gjort |  | text | `(3004,0014)` | Se [rtdose_heterogeneity_correction.csv](Terminologies/allowed_values/rtdose_heterogeneity_correction.csv) |

### Behandlingsfelt (`beam`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `fx_group_number` | Gruppenummeret til fraksjonen |  | scalar | `(300A,0071)` |  |
| `fx_group_beam_count` | Antall felt i denne fraksjonsgruppen |  | scalar | `(300A,0080)` |  |
| `fx_count` | Totalt antall fraksjoner i fraksjonsgruppen |  | scalar | `(300A,0078)` |  |
| `energy` | Minste / største energi for strålefeltet. Enheten avhenger av strålingstypen | MV | stats | `(300A,0114)` |  |
| `field_area` | Statistikk for feltareal | cm² | stats |  |  |
| `field_perimeter` | Statistikk for feltomkrets | cm | stats |  |  |
| `cp_complexity` | Statistikk for Young’s feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1) over alle kontrollpunktene |  | stats |  |  |
| `cp_mu` | Statistikk for MU over alle kontrollpunktene | MU | stats |  |  |
| `cp_count` | Antall kontrollpunkter for dette feltet |  | scalar | `(300A,0111)` |  |
| `isocenter` | Isosenterposisjon i x,y,z | cm | vector3 | `(300A,012C)` |  |
| `tx_modality` | Behandlingsmodalitet tolket fra radiation_type: Får 3D / arc modifikator dersom det er benyttet. |  | code | `(300A,00C6)` | PHOTON 3D; PHOTON Arc; ELECTRON 3D; ELECTRON Arc; NEUTRON 3D; NEUTRON Arc; PROTON 3D; PROTON Arc; ION 3D; ION Arc (se [beam_tx_modality.csv](Terminologies/allowed_values/beam_tx_modality.csv)) |
| `tx_machine` | (Lokalt) navn på behandlingsapparat |  | text | `(300A,00B2)` |  |
| `scan_mode` | Hvordan strålen scannes under behandling. |  | code | `(300A,0308)` | NONE; UNIFORM; MODULATED; MODULATED_SPEC (se [beam_scan_mode.csv](Terminologies/allowed_values/beam_scan_mode.csv)) |
| `modulated_scan_mode_type` | Definerer spesialisering av en modulert scan_mode |  | code | `(300A,0309)` | STATIONARY; LEAPING; LINEAR (se [beam_modulated_scan_mode_type.csv](Terminologies/allowed_values/beam_modulated_scan_mode_type.csv)) |
| `scan_spot_count` | Hvor mange punkter som benyttes under spot scanning |  | scalar | `(300A,0392)` |  |
| `beam_dose` | Planlagt dose for dette feltet | Gy | scalar | `(300A,0088)` |  |
| `beam_dose_pt` | Dose til primært normeringsvolum for dette feltet | Gy | scalar | `(300A,0082)` |  |
| `beam_mu` | Antall Monitor Units (MUs) for dette feltet | MU | scalar | `(300A,0086)` |  |
| `beam_type` | Bevegelsesmønster til feltet |  | code | `(300A,00C4)` | STATIC; DYNAMIC (se [beam_beam_type.csv](Terminologies/allowed_values/beam_beam_type.csv)) |
| `beam_complexity` | Young's feltkompleksitet, beregnet ved jevn vekting i X- og Y- planet (c1=c2=1). MU-vektet sum av kontrollpunktenes kompleksitet |  | scalar |  |  |
| `radiation_type` | Strålingstype for dette feltet (uten 3D modifikator) |  | code | `(300A,00C6)` | PHOTON; ELECTRON; NEUTRON; PROTON; ION (se [beam_radiation_type.csv](Terminologies/allowed_values/beam_radiation_type.csv)) |
| `collimator_rotation` | Statistikk for kollimatorrotasjon | deg | stats | `(300A,0120)` |  |
| `couch_rotation` | Statistikk for bordrotasjon | deg | stats | `(300A,0122)` |  |
| `gantry_rotation` | Statistikk for gantryrotasjon | deg | stats | `(300A,011E)` |  |
| `ssd` | Avstand mellom kilde og overflate. Dersom behandlingsmodalitetet er ARC, beregnes gjennomsnittet. | mm | scalar | `(300A,0130)` |  |

### Normeringsvolum (`dose_reference`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `name` | Navn på normeringsvolum, fra Description taggen |  | text | `(300A,0016)` |  |
| `volume_type` | Type av normeringsvolum (punkt, volum, koordinater, eller anatomisk sted) |  | code | `(300A,0014)` | POINT; VOLUME; COORDINATES; SITE (se [dose_reference_volume_type.csv](Terminologies/allowed_values/dose_reference_volume_type.csv)) |
| `reference_type` | Kategori av normeringsvolum |  | code | `(300A,0020)` | TARGET; ORGAN_AT_RISK (se [dose_reference_reference_type.csv](Terminologies/allowed_values/dose_reference_reference_type.csv)) |
| `planned_dose` | Planlagt dose til normeringsvolum | Gy | scalar | `(300A,0026)` |  |
| `is_primary` | Er det primært normeringsvolum? Brukes til beregning av leverte doser |  | code | `(300A,061B)` | Se [dose_reference_is_primary.csv](Terminologies/allowed_values/dose_reference_is_primary.csv) |
| `max_dose` | Største tillatt dose til normeringsvolum | Gy | scalar | `(300A,0023)` |  |

### RT Record / fraksjon (`rtrecord`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `machine_name` | Lokalt definert navn på behandlingsapparat |  | text | `(300A,00B2)` |  |
| `machine_model` | Modellnavn på behandlingsapparat |  | text | `(0008,1090)` |  |
| `machine_manufacturer` | Leverandør av behandlingsapparat |  | text | `(0008,0070)` |  |
| `dose_delivered` | Levert dose for denne behandlingsfraksjonen. Summert BeamDose til primært normeringsvolum | Gy | scalar | `(300A,0084)` |  |
| `number` | Fraksjonsnummer (økende per fraksjon) |  | scalar | `(300A,0022)` |  |
| `mu_delivered` | Antall Monitor Units (MU) levert for denne behandlingsfraksjonen. Summert for hvert kontrollpunt | MU | scalar | `(3008,0044)` |  |
| `mu_planned` | Antall Monitor Units (MU) planlagt for denne behandlingsfraksjonen. Summert for hvert kontrollpunt | MU | scalar | `(3008,0038)` |  |
| `time_delivered` | Lengde i tid i sekunder for denne behandlingsfraksjonen. Summert fra tiden for hvert leverte felt | s | scalar | `(3008,003B)` |  |
| `cumulative_dose_delivered` | Kumulativ dose så langt for denne behandlingsplanen. Summert BeamDose til primært normeringsvolum i hver RT Record | Gy | scalar |  |  |
| `termination_status` | Termineringsstatus for denne behandlingsfraksjonen |  | code | `(3008,002A)` | NORMAL; OPERATOR; MACHINE; UNKNOWN (se [rtrecord_termination_status.csv](Terminologies/allowed_values/rtrecord_termination_status.csv)) |
| `verification_status` | Verifikasjonsstatus for denne behandlingsfraksjonen |  | code | `(3008,002C)` | VERIFIED; VERIFIED_OVR; NON_VERIFIED (se [rtrecord_verification_status.csv](Terminologies/allowed_values/rtrecord_verification_status.csv)) |

### Struktur, geometri (`structure`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `volume` | Strukturvolum som beregnet fra struktursettet | cc | scalar |  |  |
| `name_mapped` | Standardisert / mappet navn på struktur. Her kommer nok litt endringer, f.eks. egne variabler for union, doseregioner, høyre/venstre etc. Behov for egen parsing per institusjon, men håper vi kan ligge tett opp mot KREMT-standarden |  | text |  |  |
| `type` | Strukturtype. Kun et fåtall av disse typene lagres, da kontrollstrukturer o.l. er uinteressant for registeret |  | code | `(3006,00A4)` | EXTERNAL; PTV; CTV; GTV; TREATED_VOLUME; IRRAD_VOLUME; OAR; BOLUS; AVOIDANCE; ORGAN; MARKER; REGISTRATION; ISOCENTER; CONTRAST_AGENT; CAVITY; BRACHY_CHANNEL; BRACHY_ACCESSORY; BRACHY_SRC_APP; BRACHY_CHNL_SHLD; SUPPORT; FIXATION; DOSE_REGION; CONTROL; DOSE_MEASUREMENT; uncategorized (se [structure_type.csv](Terminologies/allowed_values/structure_type.csv)) |
| `geom_calc_time` | Tid brukt på å beregne de ulike geometriske parameterne | s | scalar |  |  |
| `delin_software` | Programvare benyttet for automatisk inntegning. Kan hentes fra RT Struct tag, men må samle inn litt data før vi kan konkludere hva som kan brukes. |  | text |  |  |
| `ptv_distance` | Statistikk for avstand mellom konturene for aktuell struktur og (union) PTV | cm | stats |  |  |
| `surface_area` | Overflatearealet til strukturen | cm² | scalar |  |  |
| `cross_section` | Statistikk for tverrsnitt for aktuell struktur over alle snitt | cm | stats |  |  |
| `centroid_isocenter_dist` | Statistikk for avstand mellom sentroide for aktuell struktur og isosenter (over alle felt) | cm | stats |  |  |
| `centroid` | Sentroiden til aktuell struktur (x,y,z) | cm | vector3 |  |  |
| `spread_size` | Størrelse på rektangulær prisme som dekker aktuell struktur (x,y,z) | cm | vector3 |  |  |
| `ptv_centroid_dist` | Avstand mellom sentroider for aktuell struktur og (union) PTV | cm | scalar |  |  |
| `ptv_overlap` | Volum for overlapp mellom aktuell struktur og (union) PTV | cc | scalar |  |  |

### Struktur, dose (`structure_dose`)
| Parameter | Beskrivelse | Enhet | Verditype | DICOM-tag | Verdisett |
|---|---|---|---|---|---|
| `dose_stats` | Dosestatistikk for aktuell struktur (hele DVH i Parquet-arkiv) |  | stats |  |  |
| `dose_calc_time` | Tid brukt på å beregne DVH | s | scalar |  |  |
| `scaling_factor` | Skaleringsfaktor for levert DVH-dose. Alle DVH-er og doseverdier tilknyttet denne behandlingsplanen er skalert med denne faktoren.Så dersom planlagt dose er 10 Gy, men bare 5 Gy er levert, vil denne faktoren være 0.5 og dose/volum-verdiene vil reflektere dette.Den er beregnet som levert dose til primært normeringsvolum / planlagt dose til primært normeringsvolum |  | scalar |  |  |

## Verdisett (`allowed_values/`)
Kodelistene i [Terminologies/allowed_values/](Terminologies/allowed_values/) følger DICOM-standarden (PS3.3) der ikke annet er angitt. Filnavnet er `<kontekst>_<parameter>.csv`.


#### [beam_beam_type.csv](Terminologies/allowed_values/beam_beam_type.csv)
| Kode | Beskrivelse |
|---|---|
| `STATIC` | All Control Point Sequence (300A,0111) Attributes remain unchanged between consecutive pairs of control points with changing Cumulative Meterset Weight (300A,0134). |
| `DYNAMIC` | One or more Control Point Sequence (300A,0111) Attributes change between one or more consecutive pairs of control points with changing Cumulative Meterset Weight (300A,0134) |

#### [beam_modulated_scan_mode_type.csv](Terminologies/allowed_values/beam_modulated_scan_mode_type.csv)
| Kode | Beskrivelse |
|---|---|
| `STATIONARY` | The Meterset is delivered while the beam spot is at the specified position. The beam is always turned off when the position changes. |
| `LEAPING` | The Meterset is mainly delivered at the specified spot position, while some of the Meterset is delivered while the spot is moved from the prior spot position. This mode also supports turning off the beam between spot positions. |
| `LINEAR` | The Meterset is delivered uniformly while the beam spot position changes. This mode also supports turning off the beam between line segments. |

#### [beam_radiation_type.csv](Terminologies/allowed_values/beam_radiation_type.csv)
| Kode | Beskrivelse |
|---|---|
| `PHOTON` | Fotoner |
| `ELECTRON` | Elektroner |
| `NEUTRON` | Nøytroner |
| `PROTON` | Protoner |
| `ION` | Tyngre ioner |

#### [beam_scan_mode.csv](Terminologies/allowed_values/beam_scan_mode.csv)
| Kode | Beskrivelse |
|---|---|
| `NONE` | No beam scanning is performed. |
| `UNIFORM` | Between control points, the beam is scanned to create a uniform lateral fluence distribution across the field. |
| `MODULATED` | Between control points, the beam is scanned to create a modulated lateral fluence distribution across the field. |
| `MODULATED_SPEC` | Between control points, the beam is scanned to create a modulated lateral fluence distribution across the field. The specific scan mode is defined by Modulated Scan Mode Type (300A,0309). |

#### [beam_tx_modality.csv](Terminologies/allowed_values/beam_tx_modality.csv)
Disse er arvert fra navngivningen i DVH Analytics.
Det kan være fordelaktig med en mapping ala "PHOTON 3D": "IMRT".

| Kode | Beskrivelse |
|---|---|
| `PHOTON 3D` | Intensity-modulated Radiation Therapy (IMRT) med fotoner |
| `PHOTON Arc` | Volumetric Modulated Arc Therapy (VMAT) med fotoner |
| `ELECTRON 3D` | Intensity-modulated Radiation Therapy (IMRT) med elektroner |
| `ELECTRON Arc` | Volumetric Modulated Arc Therapy (VMAT) med elektroner |
| `NEUTRON 3D` | Intensity-modulated Radiation Therapy (IMRT) med nøytroner |
| `NEUTRON Arc` | Volumetric Modulated Arc Therapy (VMAT) med nøytroner |
| `PROTON 3D` | Intensity-modulated Proton Therapy (IMPT) |
| `PROTON Arc` | Spot-scanning proton arc therapy (SPArc) |
| `ION 3D` | Intensity-modulated Ion Therapy |
| `ION Arc` | Spot-scanning ion arc therapy |

#### [dose_reference_is_primary.csv](Terminologies/allowed_values/dose_reference_is_primary.csv)
| Kode | Beskrivelse |
|---|---|
| `False` | Is not primary Dose Reference |
| `True` | Primary Dose Reference, used for normalization |

#### [dose_reference_reference_type.csv](Terminologies/allowed_values/dose_reference_reference_type.csv)
| Kode | Beskrivelse |
|---|---|
| `TARGET` | treatment target (corresponding to GTV, PTV, or CTV in [ICRU Report 50]) |
| `ORGAN_AT_RISK` | Organ at Risk (as defined in [ICRU Report 50]) |

#### [dose_reference_volume_type.csv](Terminologies/allowed_values/dose_reference_volume_type.csv)
| Kode | Beskrivelse |
|---|---|
| `POINT` | dose reference point specified as ROI |
| `VOLUME` | dose reference volume specified as ROI |
| `COORDINATES` | point specified by Dose Reference Point Coordinates (300A,0018) |
| `SITE` | dose reference clinical site |

#### [plan_ct_patient_orientation.csv](Terminologies/allowed_values/plan_ct_patient_orientation.csv)
| Kode | Beskrivelse |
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

#### [rtdose_dose_summation_type.csv](Terminologies/allowed_values/rtdose_dose_summation_type.csv)
| Kode | Beskrivelse |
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

#### [rtdose_dose_type.csv](Terminologies/allowed_values/rtdose_dose_type.csv)
| Kode | Beskrivelse |
|---|---|
| `PHYSICAL` | physical dose |
| `EFFECTIVE` | physical dose after correction for biological effect using user-defined modeling technique |
| `ERROR` | difference between desired and planned dose |

#### [rtdose_heterogeneity_correction.csv](Terminologies/allowed_values/rtdose_heterogeneity_correction.csv)
| Kode | Beskrivelse |
|---|---|
| `IMAGE` | image data |
| `ROI_OVERRIDE` | one or more ROI densities override image or water values where they exist |
| `WATER` | entire volume treated as water equivalent |

#### [rtdose_spatial_transform.csv](Terminologies/allowed_values/rtdose_spatial_transform.csv)
| Kode | Beskrivelse |
|---|---|
| `NONE` | No transformation. Calculated on the original image set |
| `RIGID` | Only Rigid transform used (see definition in Section C.20.2.1.2) |
| `NON_RIGID` | Any other transform used |

#### [rtrecord_termination_status.csv](Terminologies/allowed_values/rtrecord_termination_status.csv)
| Kode | Beskrivelse |
|---|---|
| `NORMAL` | treatment terminated normally |
| `OPERATOR` | operator terminated treatment |
| `MACHINE` | machine terminated treatment for other than NORMAL condition |
| `UNKNOWN` | status at termination unknown |

#### [rtrecord_verification_status.csv](Terminologies/allowed_values/rtrecord_verification_status.csv)
| Kode | Beskrivelse |
|---|---|
| `VERIFIED` | treatment verified |
| `VERIFIED_OVR` | treatment verified with at least one out-of-range value overridden |
| `NOT_VERIFIED` | treatment verified manually |

#### [structure_type.csv](Terminologies/allowed_values/structure_type.csv)
| Kode | Beskrivelse |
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

## Kjente avvik mellom modell og terminologi
Følgende uoverensstemmelser er observert mellom `RT.py`/`Strukturer.py`, `rt_parameter_definition.csv` og `allowed_values/`. Tabellene over gjengir Pydantic-modellen slik den er.

| # | Område | Avvik |
|---|---|---|
| 1 | `Beam.radiation_type` | `RT.py` tillater `PHOTON; ELECTRON; NEUTRON; PROTON`. Terminologien inkluderer i tillegg `ION` (og `ION 3D`/`ION Arc` i `beam_tx_modality.csv`). |
| 2 | `DVH.roi_type` | `RT.py` mangler `BRACHY_CHNL_SHLD` (finnes i `structure_type.csv`) og `uncategorized` (finnes i `rt_parameter_definition.csv`). |
| 3 | `Fraction.verification_status` | `rt_parameter_definition.csv` bruker `NON_VERIFIED`; `RT.py` og `rtrecord_verification_status.csv` bruker `NOT_VERIFIED` (DICOM-korrekt). |
| 4 | DICOM-tagger | Ulike tagger i modell vs. terminologi: fraksjonsnummer `(3008,0022)` vs `(300A,0022)`; planlagte MU `(3008,0042)` vs `(3008,0038)`; feltdose `(300A,008B)` vs `(300A,0088)`. `Plan.dose_datetime` bruker samme tag som `plan_datetime` (`(300A,0006)`). |
| 5 | Enheter | `Beam.ssd` er angitt i cm i `RT.py`, men mm i `rt_parameter_definition.csv` (DICOM-verdien er i mm). Energi: «MV / MeV» vs «MV». |
| 6 | Manglende felt i `RT.py` | `beam.modulated_scan_mode_type` og de fleste `plan_ct`-/`rtdose`-parametere (f.eks. `slice_thickness`, `dose_summation_type`, `dose_type`, `spatial_transform`) har verdisett/definisjon, men ikke eget felt i `RT.py`. |
| 7 | `Strukturer.Plan.plan_year` | DICOM-tag er angitt som `(0008,0051)`; Study Date er `(0008,0020)`. |
| 8 | Titler/beskrivelser | Skrivefeil «Cough» for «Couch» i bordfelt; `dose_grid_res_y` har tittel «… X [mm]»; beskrivelsene for `couch_min`/`couch_max` er byttet om. |
| 9 | Instrumentnavn | Pydantic bruker `dose_reference` og `structure`, mens REDCap-skjemaene heter `dosereference` og `structures`. |
