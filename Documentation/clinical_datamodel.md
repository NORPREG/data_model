# NORPREG klinisk datamodell
Skrevet 2026-12-07.

Formålet med dette dokumentet er å gi et konsist skjema for den kliniske, generiske datamodellen i lesbart format.

Output i repo:
1. JSON-schema for LLM-ekstraksjon: [clinical_journal_llm_schema.json](clinical_journal_llm_schema.json)
2. Markdown-tabeller per seksjon (beholder oppdelingen innkomst/utredning, behandlingsoppsummering og oppfølgning)

Kilder i repo:
- [clinical_datamodel.md](clinical_datamodel.md)
- [Data/REDCap RT data dictionary.csv](Data/REDCap%20RT%20data%20dictionary.csv)
- [Data/Terminologies/ICD10.csv](Data/Terminologies/ICD10.csv)
- [Data/Terminologies/meddra_v5.csv](Data/Terminologies/meddra_v5.csv)
- [Data/Terminologies/ncsp_2025.csv](Data/Terminologies/ncsp_2025.csv)
- [Data/Terminologies/regionskoder_2025.csv](Data/Terminologies/regionskoder_2025.csv)

## Innkomst og utredning
| Kategori | Parameternavn | Eksempel | Verdisett | Type |
|---|---|---|---|---|
| Demografi | Fødselsnummer |  | Norsk fnr/D-nummer | string |
| Demografi | Kommunenummer (også i NPR) | 1201 | Regionskoder | coded_value |
| Demografi | Fødselsdato (også i NPR) |  | ISO-dato | date |
| Demografi | Registreringsdato (meldingsdato) |  | ISO-dato | date |
| Demografi | Stråleterapisenter (HF) | Haukeland universitetssykehus | HF-navn | string |
| Vitale tegn | Vekt [kg] | 78 | Numerisk | number |
| Vitale tegn | Høyde [cm] | 180 | Numerisk | number |
| Sosialt | Høyeste fullførte utdanningsnivå |  | Ingen utdanning; Grunnskole; Videregående; Universitet/høyskole < 4 år; Universitet/høyskole >= 4 år; Ukjent | enum |
| Sosialt | Arbeidsstatus |  | I arbeid; Ikke i arbeid; Alderspensjonist; Under utdanning/studerer; Ukjent | enum |
| Sosialt | Samlivsstatus |  | Ugift; Gift/Registrert partner; Enke/enkemann/gjenlevende partner; Skilt; Separert; Ukjent | enum |
| Sosialt | Samlivsform |  | Ikke i parforhold; Samboer/lever i parforhold; Parforhold, lever ikke sammen/særbo; Ukjent | enum |
| Sosialt | Ansvar for barn under 18 år |  | Ja; Nei | enum |
| Sosialt | Ansvar for egne barn/andre over 18 år |  | Ja; Nei | enum |
| Stimulantia | Røykestatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum |
| Stimulantia | Røyk samlet pakkeår |  | Numerisk | number |
| Stimulantia | Røykfri tobakkstatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum |
| Stimulantia | Alkoholstatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum |
| Stimulantia | Alkohol typisk bruk, enheter i uken |  | Numerisk | number |
| Primærdiagnose | Forløpstype |  | Barnekreft; Benmargs- og blodkreft; Brystkreft; Gynekologisk kreft; Hjernesvulst; Hode- og halskreft; Hudkreft; Kreft i endokrine kjertler; Kreft i fordøyelsessystemet; Kreft i mannlige kjønnsorganer; Kreft i nyre og urinveier; Lungekreft; Lymfom; Nevroendokrin kreft; Sarkom; Svulst av ukjent opprinnelse/annen kreft; Ørekreft | enum |
| Primærdiagnose | Problem/diagnosenavn |  | ICD10 | coded_value |
| Primærdiagnose | Anatomisk lokalisering | Skulder | Fritekst | string |
| Primærdiagnose | Anatomisk lokalisering kroppsside | Høyre | Fritekst | string |
| Primærdiagnose | Dato/tid for klinisk bekreftelse |  | ISO-dato/tid | datetime |
| Primærdiagnose | Metode for primærdiagnose (og TNM) |  | Klinisk; Histologisk; Patologisk; Radiologisk; Annen diagnostikk | enum |
| Primærdiagnose | Multifokal tumor |  | Ja; Nei | enum |
| Primærdiagnose | Multiple primærtumorer |  | Ja; Nei | enum |
| Primærdiagnose | Morfologisk diagnose |  | Fritekst | string |
| Staging solide svulster | Klinisk TNM: Primærtumor (T) |  | cTx; cT0; cTis; cT1; cT1mic; cT1a; cT1b; cT1c; cT2; cT2a; cT2b; cT3; cT4; cT4a; cT4b; cT4c; cT4d | enum |
| Staging solide svulster | Klinisk TNM: Regionale lymfeknuter (N) |  | cNx; cN0; cN1; cN2; cN2a; cN2b; cN3; cN3a; cN3b | enum |
| Staging solide svulster | Klinisk TNM: Fjernmetastase (M) |  | cM0; cM1; cM1a; cM1b | enum |
| Staging solide svulster | Klinisk residiv (r) |  | Ja; Nei | enum |
| Staging solide svulster | Patologisk TNM: Primærtumor (T) |  | pTx; pT0; pTis; pT1; pT1mic; pT1a; pT1b; pT1c; pT2; pT2a; pT2b; pT3; pT4; pT4a; pT4b; pT4c; pT4d | enum |
| Staging solide svulster | Patologisk TNM: Regionale lymfeknuter (N) |  | pNx; pN0; pN1; pN2; pN2a; pN2b; pN3; pN3a; pN3b | enum |
| Staging solide svulster | Patologisk TNM: Fjernmetastase (M) |  | pM0; pM1; pM1a; pM1b | enum |
| Staging solide svulster | Patologisk residiv (r) |  | Ja; Nei | enum |
| Staging solide svulster | TNM-versjon | AJCC v8 | Tekst | string |
| Staging | Annen klassifisering av tumorstadie: type |  | FIGO stadium; FNCLCC bløtvev; WHO ben; Modifisert NIH criteria; Annen | enum |
| Staging | Annen klassifisering av tumorstadie: grad | 3 | Numerisk/tekst | string |
| Metastaser | Regional lymfeknutemetastase |  | Ja; Nei | enum |
| Metastaser | Utredningsmetode regionale lymfeknutemetastaser |  | Biopsi; Annet; Bildediagnostikk; Cytologi; Fjerning av SN; Reseksjon; Ukjent | enum |
| Metastaser | Anatomisk lokalisering lymfeknutemetastase | Bekken | Fritekst | string |
| Metastaser | Kroppsside |  | Høyre; Venstre; Høyre og venstre; Midtlinje; Ukjent | enum |
| Metastaser | Fjernmetastaser |  | Ja; Nei | enum |
| Metastaser | Utredningsmetode fjernmetastaser |  | Biopsi; Annet; Bildediagnostikk; Cytologi; Fjerning av SN; Reseksjon; Ukjent | enum |
| Metastaser | Anatomisk lokalisering fjernmetastase | Lever | Fritekst | string |
| Metastaser | Kroppsside |  | Høyre; Venstre; Høyre og venstre; Midtlinje; Ukjent | enum |
| Bildediagnostikk | Modalitet |  | Røntgen; MR; CT; PET; Ultralyd; Skjelettscintigrafi | enum |
| Bildediagnostikk | Protokoll/undersøkelsesnavn | MR totalcolumna | Fritekst | string |
| Bildediagnostikk | Undersøkelsesdato |  | ISO-dato | date |
| Aktuell komorbiditet av betydning | Grov tilstand | Hjerte- og karsykdom | ICD10-kapittel | coded_value |
| Aktuell komorbiditet av betydning | Tilstand | I25.3 Hjerteaneurisme | ICD10 | coded_value |
| Tidligere kreft og kreftbehandling | Har pasienten hatt kreft tidligere | Ja | Ja; Nei; Usikker | enum |
| Tidligere kreft og kreftbehandling | Tidligere kreftdiagnose | C76.3 Ondartet svulst i bekken | ICD10 | coded_value |
| Tidligere kreft og kreftbehandling | Dato bekreftet |  | ISO-dato | date |
| Tidligere kreft og kreftbehandling | Har pasienten hatt tidligere kreftbehandling | Ja | Ja; Nei; Usikker | enum |
| Tidligere kreft og kreftbehandling | Prosedyrenavn | WEOA00 Ekstern stråleterapi, høyenergetisk (MV) | NKPK/NCSP | coded_value |
| Tidligere kreft og kreftbehandling | Behandlingsstart |  | ISO-dato | date |
| Tidligere kreft og kreftbehandling | Behandlingsslutt |  | ISO-dato | date |
| Biomarkorer | Rekvisisjonsnummer |  | Fritekst | string |
| Biomarkorer | Prøvedato |  | ISO-dato | date |
| Biomarkorer | Prøvemateriale navn/ID | 1-HØ; 2-HØ | Fritekst | string |
| Biomarkorer | Prøvetakingsmetode | kir. biopsi av mamma | Fritekst | string |
| Biomarkorer | Type prøvemateriale | Vev | Celler; vev; spinalvæskeprøve | enum |
| Biomarkorer | Analysenavn | P16; DNA-BRCA2 | Fritekst | string |
| Biomarkorer | Analyseverdi | positiv | Fritekst | string |
| Biomarkorer | Målingstype | dybde | Fritekst | string |
| Biomarkorer | Målingsverdi | 2 mm | Fritekst | string |
| Funksjonsvurdering | ECOG-grad |  | 0-5 | integer |
| Funksjonsvurdering | CFS-grad |  | 1-9 | integer |
| Baseline (CTCAE) | CTCAE v5-term | Xerostomia | MedDRA | coded_value |
| Baseline (CTCAE) | CTCAE v5-grad |  | 0-5 | integer |
| Kliniske studier | Navn på klinisk studie | PROGLIO | Lokal/nasjonal studieliste | string |


## Behandlingsoppsummering
| Kategori | Parameternavn | Eksempel | Verdisett | Type |
|---|---|---|---|---|
| Behandlingsoppsummering | Behandlingsintensjon ved MDT |  | Kurativt; Ikke kurativt (livsforlengende); Ikke kurativt (symptomlindrende); Ikke kurativt (lokalkontroll) | enum |
| Behandlingsoppsummering | Behandlingskategori (relativt til kirurgi) |  | Neoadjuvant; Konkomitant; Adjuvant; Neoadjuvant + konkomitant; Neoadjuvant + adjuvant; Konkomitant + adjuvant; Neoadjuvant + konkomitant + adjuvant | enum |
| Stråleterapi | Type stråleterapi |  | Foton; Elektron; Proton; Karbon; Brachyterapi; Radioisotop | enum |
| Stråleterapi | Dato for første fraksjon |  | ISO-dato | date |
| Stråleterapi | Dato for siste fraksjon |  | ISO-dato | date |
| Stråleterapi | Oppsummering av dose og fraksjonering | VMAT/SIB 32 fr, 6 fr/u 68/60/50 Gy | Fritekst | string |
| Stråleterapi | Er nåværende behandling en rebestråling |  | Rebestråling type I; type II; samme organ uten kumulativ fare; ulikt organ; Nei | enum |
| Stråleterapi | Er det gjort en komparativ protonplan |  | Ja; Nei | enum |
| Kirurgi | Prosedyrekode | CKD45 Endokryokirurgi av retina | NCSP | coded_value |
| Kirurgi | Operasjon utført for |  | Primærtumor; Lokalt residiv av primærtumor; Metastase; Komplikasjoner; Annet | enum |
| Kirurgi | Dato for utført operasjon |  | ISO-dato | date |
| Medikamentell kreftbehandling | Navn på legemiddel/virkestoff/kur | Capromab pendetid | Fritekst | string |
| Medikamentell kreftbehandling | Behandlingskategori/type MKB |  | Kjemoterapi; Immunterapi; Hormonell behandling; Målrettet terapi (small molecules) | enum |
| Medikamentell kreftbehandling | Totalmengde i perioden (mengde/enhet) | 48 µl | Mengde + enhet | string |
| Medikamentell kreftbehandling | Startdato for bruk |  | ISO-dato | date |
| Medikamentell kreftbehandling | Sluttdato for bruk |  | ISO-dato | date |



## Oppfølgning
| Del | Kategori | Parameternavn | Verdisett | Type |
|---|---|---|---|---|
| Generelt i alle meldinger | Administrative persondata | Kilde for melding (kan være annet enn strålesenter) | Fritekst | string |
| Generelt i alle meldinger | Administrative persondata | Registreringsdato (melding sent) | ISO-dato | date |
| Generelt i alle meldinger | Administrative persondata | Unik skjema-identifikator | UUID/lokal ID | string |
| Generelt i alle meldinger | Administrative persondata | Brukeridentifikator person som har sendt | Lokal bruker-ID | string |
| Generelt i alle meldinger | Demografi | Fødselsnummer | Norsk fnr/D-nummer | string |
| Generelt i alle meldinger | Demografi | Kommunenummer (også i NPR) | Regionskoder | coded_value |
| Generelt i alle meldinger | Demografi | Fødselsdato (også i NPR) | ISO-dato | date |
| Oppfølgingsmelding | Vitale tegn | Vekt [kg] | Numerisk | number |
| Oppfølgingsmelding | Vitale tegn | Dato for vekt/høyde | ISO-dato | date |
| Oppfølgingsmelding | Vitale tegn | Høyde [cm] | Numerisk | number |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Sykdomsstatus | Ikke aktuell; Ingen tegn til sykdom; Regresjon; Stabil sykdom; Progresjon; Lokalt residiv; Lokoregionalt residiv; Biokjemisk residiv | enum |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Fjernmetastase | Ja; Nei | enum |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Annet | Ja; Nei | enum |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Annet/fritekst | Fritekst | string |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Datagrunnlag for sykdomsstatus | Klinisk undersøkelse; Bildediagnostikk; Patologi/Histologi; Biokjemi; Annet | multi_enum |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Metode for identifikasjon/fritekst | Fritekst | string |
| Oppfølgingsmelding | Sykdomsstatus/Tumor event/Sykdomsutvikling | Dato for påvisning | ISO-dato | date |
| Oppfølgingsmelding | Funksjonsstatus | ECOG-grad | 0-5 | integer |
| Oppfølgingsmelding | Funksjonsstatus | CFS-grad | 1-9 | integer |
| Oppfølgingsmelding | Funksjonsstatus | CTCAE v5-term | MedDRA | coded_value |
| Oppfølgingsmelding | Funksjonsstatus | CTCAE v5-grad | 0-5 | integer |
| Oppfølgingsmelding | Relevante biomarkører (ikke førsteprioritet) | Semistrukturert biomarkørtekst | Fritekst (første versjon) | string |
| Oppfølgingsmelding | Kliniske studier (ikke førsteprioritet) | Navn på klinisk studie | Lokal verdisettliste (midlertidig) | string |
