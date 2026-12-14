# NORPREG NPR-datamodell
Skrevet 2026-12-14.

Formålet med dette dokumentet er å gi et konsist skjema for NPR-rapporten (stråleterapirapportering til Norsk pasientregister) slik den mottas i NORPREG, i lesbart format. NPR-rapporten hentes fra onkologisk informasjonssystem (OIS) og brukes både som selvstendig datakilde og som kilde for leverte fraksjoner i RT-datamodellen (særlig for Mosaiq-systemer). Se også [clinical_datamodel.md](clinical_datamodel.md) og [rt_datamodel.md](rt_datamodel.md).

Kilder i repo:
- [model/Datamodel/NPR.py](../model/Datamodel/NPR.py)
- [Terminologies/REDCap RT data dictionary.csv](Terminologies/REDCap%20RT%20data%20dictionary.csv) (skjema `npr`)
- [Terminologies/prosedyrekoder_2025.csv](Terminologies/prosedyrekoder_2025.csv)
- [Terminologies/ncsp_2025.csv](Terminologies/ncsp_2025.csv)
- [Terminologies/regionskoder_2025.csv](Terminologies/regionskoder_2025.csv)
- [Terminologies/ICD10.csv](Terminologies/ICD10.csv)

## Oppbygning
Pydantic: `NPR.NPR` · instrument: `npr` · REDCap-skjema: `npr`

NPR-rapporten har én rad per kontakt (`Kno`), dvs. per oppmøte/behandlingsfraksjon eller doseplanleggingsprosedyre. Rapporten er et repeterende REDCap-instrument under pasienten (`record_id`).

Kolonnen **Bruk** angir hvordan feltet behandles:
- **Overføres**: Overføres til NORPREG.
- **Kun dokumentasjon** (`document_only`): Finnes i kilderapporten, men overføres ikke (direkte identifiserende eller redundante felt).
- **Kun overføring** (`transfer_only`): Tekniske felt for REDCap-overføringen (`redcap_repeat_instance`, `redcap_repeat_instrument`) samt `record_id`.

Merk at dosefeltene er definert som `str` i Pydantic-modellen, men inneholder desimaltall (Gy).

## Kobling
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `record_id` | Pasientnøkkel i NORPREG |  |  | Fritekst |  | string | Kun overføring |
| `Kno` | Kontakt ID | Unik identifikator for oppmøte / behandlingsfraksjon |  | Fritekst |  | string | Overføres |
| `PlanUID` | Plan UID | Unik identifikator for behandlingsplanen, svarer til SOP Instance UID for RT PLAN |  | Fritekst |  | string | Overføres |
| `BehSerieId` | Behandlingsserie ID | Fra OIS. Benyttes som global Course ID i NORPREG |  | Fritekst |  | string | Overføres |
| `PIDno` | Pseudonymisert nøkkel i Aria |  |  | Fritekst |  | string | Kun dokumentasjon |

## Kontakt
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `InnDato` | Inn-dato | Tidspunkt for start av fraksjon |  | ISO-dato/tid |  | datetime | Overføres |
| `UtDato` | Ut-dato | Tidspunkt for slutt av fraksjon |  | ISO-dato/tid |  | datetime | Overføres |
| `Omsorg` | Omsorgsnivå | Poliklinisk eller inneliggende kontakt |  | 3; 8 | FinnKode 8406 | enum | Overføres |
| `NyPas` | Ny pasient | Indikerer om dette er første fraksjon for pasienten (1) eller ikke (0) |  | 1 = første fraksjon; 0 = ikke første |  | string | Overføres |

## Behandlingsserie
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `BehSerieNavn` | Behandlingsserienavn |  |  | Fritekst |  | string | Overføres |
| `BehSerieStart` | Tid for start av behandlingserie |  |  | ISO-dato/tid |  | datetime | Overføres |
| `Intensjon` | Intensjon | Behandlingsintensjon |  | Kurativ; Palliativ; Annet; Ukjent | FinnKode 9186 | enum | Overføres |
| `Hdiag` | Diagnosekode |  |  | [ICD10.csv](Terminologies/ICD10.csv) | ICD10 | coded_value | Overføres |

## Behandling
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `Pkode` | Prosedyrekode | Type behandling eller doseplanlegging |  | [prosedyrekoder_2025.csv](Terminologies/prosedyrekoder_2025.csv) (utdrag, se under); fullt kodeverk i [ncsp_2025.csv](Terminologies/ncsp_2025.csv) | Norsk klinisk prosedyrekodeverk (FinnKode 7275) | coded_value | Overføres |
| `Machine` | Maskin ID | Unik identifikator for behandlingsmaskinen |  | Fritekst |  | string | Overføres |
| `RegionKode` | Regionskode | ID for anatomisk region angitt for stråleterapi |  | [regionskoder_2025.csv](Terminologies/regionskoder_2025.csv) | FinnKode 9184 | coded_value | Overføres |
| `RegionNavn` | Regionsnavn | Navn på anatomisk region angitt for stråleterapi |  | [regionskoder_2025.csv](Terminologies/regionskoder_2025.csv) | FinnKode 9184 | coded_value | Overføres |
| `RefVolumNavn` | Referansevolum Navn | Denne samsvarer med primært normeringsvolum (Dose Reference) |  | Fritekst |  | string | Overføres |
| `RefVolumId` | Referansevolum ID | Unik identifikator for referansevolumet |  | Fritekst |  | string | Overføres |

## Dose
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `PlanTotDose` | Totalt planlagt dose | Til primært normeringsvolum | Gy | Numerisk |  | string (numerisk) | Overføres |
| `PlanDose` | Planlagt fraksjonsdose | Til primært normeringsvolum | Gy | Numerisk |  | string (numerisk) | Overføres |
| `GittDose` | Gitt fraksjonsdose | Til primært normeringsvolum | Gy | Numerisk |  | string (numerisk) | Overføres |
| `DoseKorr` | Dosekorreksjon | Legges til ved rebestrålinger | Gy | Numerisk |  | string (numerisk) | Overføres |
| `DKMerknad` | Dosekorreksjon merknad |  |  | Fritekst |  | string | Overføres |

## Demografi
| Variabel | Parameternavn | Beskrivelse | Enhet | Verdisett | Kodeverk | Type | Bruk |
|---|---|---|---|---|---|---|---|
| `PersNo` | Fødselsnummer |  |  | Norsk fnr/D-nummer |  | string | Kun dokumentasjon |
| `Fodselsdato` | Fødselsdato |  |  | ISO-dato |  | date | Overføres |
| `Fodselsar` | Fødselsår |  |  | Fritekst |  | string | Kun dokumentasjon |
| `Kjonn` | Kjønn | Kjønn. 0 = Ukjent, 1 = Mann, 2 = Kvinne, 9 = Annet |  | 0 = Ukjent; 1 = Mann; 2 = Kvinne; 9 = Annet | FinnKode 3101 | enum | Overføres |
| `Komm` | Kommunenummer |  |  | Kommunenummer (4 siffer, SSB) |  | coded_value | Overføres |
| `Bydel` | Bydelsnummer | Kun relevant for Oslo |  | Bydelsnummer | FinnKode 3403 | coded_value | Overføres |

## Kobling mot RT-datamodellen
NPR-rapporten kobles mot DICOM-baserte RT-data via plan-UID og behandlingsserie. Tabellen viser tilsvarende felt i [rt_datamodel.md](rt_datamodel.md).

| NPR-felt | RT-felt | Kommentar |
|---|---|---|
| `PlanUID` | `plan.plan_uid`, `fraction.fx_plan_uid`, `beam.beam_plan_uid`, `dose_reference.dr_plan_uid`, `structure.struct_plan_uid` | SOP Instance UID for RT Plan |
| `BehSerieId` | `*_course_id` (f.eks. `plan.plan_course_id`, `dicom.dcm_course_id`) | Brukes som global Course ID i NORPREG |
| `InnDato` | `fraction.fx_datetime` | Tidspunkt for fraksjon |
| `GittDose` | `fraction.fx_dose_delivered` | Levert fraksjonsdose til primært normeringsvolum |
| `PlanDose` | `plan.fx_dose_planned` | Planlagt fraksjonsdose |
| `PlanTotDose` | `plan.total_dose_planned`, `dose_reference.dr_dose_planned` (primær) | Totalt planlagt dose til primært normeringsvolum |
| `RefVolumNavn` | `dose_reference.ref_dr_name` (der `dr_is_primary` = sann) | Primært normeringsvolum |
| `Machine` | `fraction.treatment_machine_name`, `beam.treatment_machine` | Behandlingsapparat |
| – | `plan.plan_delivered_source`, `structure.struct_delivered_source` = `NPR` | Angir at levert dose er beregnet fra NPR-rapporten |

## Prosedyrekoder for stråleterapi (`prosedyrekoder_2025.csv`)
Utdrag av Norsk klinisk prosedyrekodeverk (NCSP/NKPK, FinnKode 7275) som er aktuelle for `Pkode`. Fullt kodeverk finnes i [ncsp_2025.csv](Terminologies/ncsp_2025.csv).

| Kode | Beskrivelse |
|---|---|
| `WEGT00` | Kontroll av strålefelt, statisk |
| `WEGT05` | Kontroll av strålefelt, dynamisk |
| `WEGT10` | Kontroll av pasientens anatomi før behandling, statisk |
| `WEGT15` | Kontroll av kilde/applikatorposisjon ved brakyterapi |
| `WEGT20` | Dosimetrisk kontroll av pasientdoser |
| `WEGX07` | Simulering av strålefelt før behandling på simulator eller behandlingsapparat uten CT doseplan |
| `WEGX11` | CT-basert doseplan uten simulator med automatisk generert målvolum eller uten inntegning av målvolum, ett målvolum |
| `WEGX12` | CT-basert doseplan uten simulator med automatisk generert målvolum eller uten inntegning av målvolum, to målvolum |
| `WEGX13` | CT-basert doseplan uten simulator med automatisk generert målvolum eller uten inntegning av målvolum, minst tre målvolum |
| `WEGX21` | CT-basert doseplan med ett målvolum basert på manuell inntegning |
| `WEGX22` | CT-basert doseplan med to målvolum basert på manuell inntegning |
| `WEGX23` | CT-basert doseplan med minst tre målvolum basert på manuell inntegning |
| `WEGX31` | Doseplan for IMRT/VMAT med ett målvolum basert på manuell inntegning |
| `WEGX32` | Doseplan for IMRT/VMAT med to målvolum basert på manuell inntegning |
| `WEGX33` | Doseplan for IMRT/VMAT med minst tre målvolum basert på manuell inntegning |
| `WEGX34` | 4D-Doseplan med/uten IMRT/VMAT |
| `WEGX40` | Doseplan for spesialopplegg IKA |
| `WEGX45` | Doseplanlegging for brakyterapi |
| `WEGX50` | Implantasjon av markør for lokalisasjon av strålefelt |
| `WEGX60` | MR-basert doseplan, hode |
| `WEGX61` | MR-basert doseplan, hals |
| `WEGX62` | MR-basert doseplan, bekken |
| `WEGX70` | NM Tumor dosimetri |
| `WEGX71` | NM Dosimetri MTA |
| `WEGX80` | Doseplan for radionuklidterapi mht. målvolum |
| `WEGX81` | Doseplan for radionuklidterapi mht. normalvev |
| `WEOA00` | Ekstern stråleterapi, høyenergetisk (MV) |
| `WEOA05` | Ekstern stråleterapi, lavenergetisk (kV) |
| `WEOA10` | Ekstern stråleterapi, helkropp |
| `WEOA15` | Ekstern stråleterapi med spesialapparat |
| `WEOA20` | Adaptiv strålebehandling med replanlegging basert på anatomiske endringer |
| `WEOB00` | Brakyterapi, applikatorinnsetting |
| `WEOB05` | Brakyterapi med høy doserate (HDR) |
| `WEOB10` | Brakyterapi med pulset doserate (PDR) |
| `WEOB15` | Brakyterapi med lav doserate (LDR) |
| `WEOB20` | Brakyterapi, intravaskulær (IVBT) |
| `WEOC00` | Protonterapi |
| `WEOC10` | Karbonterapi |

## Regionskoder (`regionskoder_2025.csv`)
`RegionKode`/`RegionNavn` angir anatomisk region for stråleterapien (FinnKode 9184). Kodelisten har 369 koder og ligger i [regionskoder_2025.csv](Terminologies/regionskoder_2025.csv). Eksempler:

| Kode | Region |
|---|---|
| `-1` | INGEN MARKERING |
| `1` | HODE/HALS, INS. OVERFL. |
| `2` | HODE/HALS, MULT.LOK. OVERFL. |
| `3` | ANSIKT, INS. OVERFL. |
| `4` | ANSIKT, MULT. LOK. OVERFL. |
| `5` | HODEBUNN OVERFL. |

## Merknader
- `Omsorg` (FinnKode 8406) har tillatte verdier `3` og `8` i modellen; betydningen av kodene er ikke beskrevet i repoet utover «poliklinisk eller inneliggende kontakt».
- `Intensjon` (FinnKode 9186) bruker tekstverdier, ikke tallkoder.
- REDCap-dictionaryen har tittelen «Planlagt fraksjonskode [Gy]» for `PlanDose`; Pydantic-modellen bruker «Planlagt fraksjonsdose».
- `PIDno`, `PersNo` og `Fodselsar` er `document_only`, overføres ikke og finnes derfor ikke i REDCap-skjemaet `npr`.
