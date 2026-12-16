# NORPREG mot O3 – prioritert gap-analyse

**Sammenligningsgrunnlag:** NORPREG-modellene og dokumentasjonen i dette repoet mot
`terminologies/O3_20261106.json`.

## Kort oppsummering

NORPREG har god dekning av DICOM-basert stråleterapi: behandlingsplaner,
fraksjoner, doser, dose-referanser, felt, strukturer og DVH. Den kliniske
datamodellen dekker også mange av O3s pasient-, diagnose-, behandlings- og
oppfølgingsbegreper.

De viktigste gapene er likevel ikke kodeverkstekst, men **manglende skiller og
struktur**:

1. Oppfølgingsstatus og overlevelse mangler flere klinisk ulike tilstander og
   hendelser.
2. Planlagt forskrivning, fase, kursmål og dosebegrensninger er ikke modellert
   like eksplisitt som O3 skiller dem fra DICOM-planen og levert behandling.
3. TNM-/diagnosedata mangler en eksplisitt staging-versjon og noen
   O3-tilstander/valg for «ukjent» og enkelte kategorier.
4. Rebestråling finnes som en grov kategori, men ikke som en etterprøvbar,
   kvantitativ vurdering.
5. Pasientrapporterte utfall (PRO) mangler som egen struktur.

Ordlyd og SNOMED-/O3-kodeforskjeller som ikke endrer klinisk mening, er ikke
rangert som gap. Verdisett er vurdert etter om de uttrykker forskjellige
tilstander eller gir reelt informasjonstap, ikke etter om label-tekstene er
identiske.

## Omfang og metode

Sammenligningen omfatter kliniske felter i EPJ-modellen, NPR-rapporten,
RT-modellene og den dokumenterte Parquet-modellen for strukturer/DVH. Den
dekker både parameterbetydning, granularitet, longitudinell organisering og
meningsfulle forskjeller i valgmuligheter.

O3-feltene **Patient MRN** og **Fødselsnummer** behandles som samme
identifikator, slik at MRN sammenlignes med FNR. NORPREGs `record_id` er
derimot en pseudonymisert register-/koblingsnøkkel og ikke en MRN/FNR.

Følgende O3-områder er holdt utenfor analysen:

- Forsikring og betaling/finansiering av helsetjenester, inkludert O3
  `Insurance` og `Charge`.
- Genetikk og genomikk, inkludert genetisk disposisjon, `Genomics Marker`,
  `Genomics File` og genbaserte score.

Kliniske, ikke-genetiske biomarkører som PSA, p16, ER/PR og HER2 er fortsatt
relevante. O3s institusjons-/kapasitets- og ressursutnyttelsesmodeller er ikke
behandlet som mangler i pasientdatamodellen: de beskriver en annen
informasjonskontekst enn NORPREGs pasient-, forløps- og behandlingsdata.

**Prioritet:** P1 = vesentlig klinisk eller strukturelt gap; P2 = nyttig
analytisk/interoperabilitetsgap; P3 = valgfritt eller spesialisert gap.
Prioriteten er en anbefaling for NORPREG, ikke en direkte gjengivelse av O3s
«ValuePriority».

## Prioritert GAP-analyse

| Prioritet | Område | Hva NORPREG har | Hva O3 skiller ut / mangler hos oss | Anbefaling |
|---|---|---|---|---|
| **P1** | Sykdomsstatus og overlevelse | Oppfølging har sykdomsstatus, fjernmetastase, «annet», datagrunnlag og påvisningsdato. Valgene for status er «Ikke aktuell», «Ingen tegn til sykdom», «Regresjon», «Stabil sykdom», «Progresjon», «Lokalt residiv», «Lokoregionalt residiv» og «Biokjemisk residiv». | O3 skiller blant annet mellom «Under Treatment», NED, komplett/partiell respons, stabil/progredierende sykdom, indeterminert/pseudoprogresjon, primært/lokalt/nodalt/fjernt residiv, ctDNA-recidiv, sekundær primærkreft og metastatisk sykdom. O3 har også vitalstatus, dødsdato, dødsårsak og om dødsfallet tilskrives behandling; dette er ikke egne felt i den dokumenterte NORPREG-modellen. | Utvid statusmodellen med klinisk forskjellige respons-/residivtilstander og «ukjent/indeterminert». Vurder egne felt for vitalstatus og dødsdato, med hendelsesdato og datagrunnlag. Ikke slå respons, residiv og metastasering sammen til én verdi. |
| **P1** | RT-forskrivning, fase og målvolumdoser | `plan` har planlagt/levert totaldose, fraksjonsdose og antall fraksjoner. `dose_reference` har planlagt dose per normeringsvolum og skille mellom målvolum og organ-at-risk. `structure`/DVH har volum- og dosedata. | O3 skiller eksplisitt mellom kurs, fase, forskrivning, forskrivningsmål, behandlet plan, faktisk levert dose per mål og doseobjektiver for mål/OAR. NORPREG mangler egne forskrivnings-/faseobjekter, kumulative kurs-/fasedoser per målvolum og strukturerte doseobjektiver med betingelse, verdi og prioritet. | Behold eksisterende plan-/DICOM-data, men vurder egne relasjoner for forskrivning, fase, kursmål og OAR-doseobjektiver. Dette hindrer at planlagt dose, forskrevet dose og levert dose blandes sammen. |
| **P1** | Diagnose-/TNM-kontekst | ICD-10-diagnose, morfologitekst, lokalisasjon, side, klinisk og patologisk T/N/M, residiv og annen klassifisering finnes. | O3 har eksplisitt staging-system/-versjon og baseline-kontekst. NORPREG har ikke et generelt, eksplisitt felt for TNM/AJCC-versjon eller en tydelig baseline-markør knyttet til hver staging-observasjon. O3 skiller også radiografisk T-kategori fra klinisk og patologisk. | Registrer staging-system/versjon og tidspunkt/baseline sammen med hver staging-instans. Vurder radiografisk stadium separat der det er klinisk relevant. Behold ICD-10 som valgt NORPREG-standard, men dokumenter mapping til O3s ICD-versjonsfelt. |
| **P1** | Rebestråling | Behandlingsoppsummeringen har rebestrålingskategori, og NPR har dosekorreksjon/merknad. RT-modellen har plan-, dose- og DVH-data. | O3 har en egen rebestrålingsvurdering med komponent-/kumulativ verdi, tidligere kurs, tid siden behandling, vevsrestitusjonsfaktor, doseestimatets grunnlag og registreringsmetode. Dette kan ikke uttrykkes fullt ut med en kategori og en dosekorreksjon. | Behold dagens enkle felt, men vurder en egen vurderingsinstans med kobling til tidligere kurs/plan, vurderingsdato, dosegrunnlag, tidsintervall og eventuell registrering/DVH. |
| **P2** | Pasientrapporterte utfall (PRO) | Ingen egen struktur for spørreskjema, spørsmål og pasientsvar. | O3 modellerer instrument, spørsmål-ID, spørsmålstekst, svar og tidspunkt som longitudinelle observasjoner. | Innfør PRO bare dersom NORPREG skal samle slike data; bruk én observasjon per spørsmål/svar med instrument og dato. |
| **P2** | Metastaseutbredelse | Metastaser, lokalisasjon, side og utredningsmetode kan registreres; klinisk/patologisk M finnes. | O3 skiller blant annet lokal, oligometastatisk og utbredt sykdom, samt flere underkategorier for oligometastatisk forløp og residivsted. NORPREG har ikke et tilsvarende strukturert sykdomsutbredelses-/oligometastasefelt. | Vurder et separat, tidsfestet felt for utbredelse og oligometastatisk kategori. Ikke utled dette alene fra M-kategorien eller fritekstlokalisasjon. |
| **P2** | Behandlingsrekkefølge og systemisk behandling | MDT-intensjon/-kategori, kirurgi med NCSP-kode og dato, medikamentnavn/kategori/mengde/start/slutt og RT-oppsummering/datoer finnes. | O3 skiller om kirurgi, RT og systemisk behandling inngår i forløpet, tid fra diagnose til hver modalitet, samt systemisk behandlingskurs/syklus, syklusstatus og administrasjonsfrekvens. NORPREGs datoer kan støtte beregning av intervaller, men relasjonene og syklusene er ikke fullt eksplisitte. | Vurder å gjøre modalitetens plass i forløpet og behandlingslinje/syklus eksplisitt. Avledbare intervaller kan beregnes, men bør ha tydelig datakilde og dato for diagnosen/behandlingen. |
| **P2** | Kliniske studier | Studienavn, kommentar og kontaktperson finnes. | O3 har eksplisitt om pasienten har deltatt i studie og et studie-/protokollnummer. NORPREG mangler et standardisert statusfelt (for eksempel vurdert, inkludert, avslått eller avsluttet) og nummer/identifikator. | Legg til studiedeltakelsesstatus og stabil identifikator dersom studievariabler skal brukes analytisk. |
| **P2** | Pasientidentitet, kjønn og longitudinelle personopplysninger | FNR finnes som `patient_id`/NPR `PersNo`, men er dokumentasjonsfelt; `record_id` er pseudonym. NPR `Kjonn` har 0/1/2/9. Fødselsdato og enkelte måletidspunkter finnes. | FNR er en rimelig semantisk mapping til O3 MRN etter oppdragets premiss, men må ikke forveksles med pseudonym `record_id`. O3 skiller «Sex at Birth» fra «Gender Identity». `Kjonn` sier ikke alene hvilket av disse begrepene som menes, og kjønnsidentitet finnes ikke som eget felt. O3 bruker også alder-/dato-kontekst for longitudinelle observasjoner. | Dokumenter `Kjonn`-mappingen før eventuell O3-eksport; ikke map «Annet» automatisk til en O3-verdi med annen betydning. Bruk FNR kun i godkjent PHI-kontekst. Der alder kan beregnes fra fødselsdato og observasjonsdato, unngå unødvendig duplisering. |
| **P2** | Histologi, biomarkører og organspesifikk staging | ICD-10-diagnose, morfologitekst og generisk `LabSample`/`LabTest` med prøvedato, metode, prøvemateriale, analytt og resultat. Anatomisk lokalisering og TNM kan registreres generisk. | O3 har histologi med ICD-O-system/kode/beskrivelse og mer spesifikke felt for blant annet PSA/Gleason/prostatavolum, p16/HPV og brystmarkører (ER/PR/HER2/grad). NORPREGs fritekst/generiske labfelter kan bære deler av dette, men gir ikke nødvendigvis samme struktur, enheter eller analytisk validerte valg. | Kartlegg hvilke ikke-genetiske, organspesifikke felt som faktisk skal brukes. Prioriter standardisert histologi/analytt, verdi, enhet, metode og dato der det finnes et klinisk eller analytisk behov. |
| **P2** | Kjønn, røyking og utdanningsverdisett | NPR-kjønn har «Ukjent/Mann/Kvinne/Annet». Røykestatus har «Aldri brukt/Nåværende bruker/Tidligere bruker»; røykfri tobakk og alkohol har egne felter. Utdanning er gruppert i fem nivåer. | O3 har en egen «Gender Identity», mer detaljerte røykevalg (inkludert nåværende status ukjent/ukjent om noen gang røykt) og et eget felt for e-sigaretter. O3s utdanning skiller blant annet college uten grad, yrkesrettet/akademisk grad, bachelor-, master-, profesjons- og doktorgrad. | Hvis disse variablene skal sammenlignes direkte, legg til manglende «ukjent»-valg og skill e-sigarett fra annen røykfri tobakk. Avklar om utdanningens grovere nivåer er tilsiktet; dette er et granularitetsgap, ikke en tekstforskjell. |
| **P3** | RT-teknikk, bildeveiledning og behandlingsoppsett | RT-modellen har strålingstype/modalitet, feltgeometri, energi, MU, isosenter, scan mode, pasientorientering og fraksjons-/maskindata. | O3 har egne felt for teknikk, bildeveiledning, behandlingsposisjon, fidusialer, overflateveiledning, bevegelses-/pustekontroll, daglig blære-/tarmforberedelse og adaptive planendringer. Deler kan finnes i fritekst eller DICOM-kilder, men er ikke alle eksplisitte NORPREG-parametere. | Legg bare til felter der data er tilgjengelige og har et konkret registerformål; prioriter bildeveiledning, teknikk og planrevisjon framfor å kopiere alle O3-detaljer. |
| **P3** | Hendelser, fraksjonsdetaljer og kvalitetssikring | NPR/RT har kontakt- og fraksjonsdatoer, dose, nummer, MU, varighet, terminerings- og verifikasjonsstatus; RT har plandata og DVH. | O3 har kurs-hendelser, økter med bildeantall/oppsett, felt per behandlingsøkt/logg og egne behandlingsplan-QA-målinger. NORPREG dekker deler på aggregert plan-/fraksjonsnivå, men mangler hendelses- og QA-modeller. | Vurder bare dersom avbrudd, bildebruk, feltlevering per økt eller QA-resultat skal rapporteres eller analyseres. |
| **P3** | Vitaltegn, funksjonstester og omsorgstilgang | Høyde/vekt, ECOG, Karnofsky og subjektiv hørselsnedsettelse finnes; kommunenummer og behandlende HF finnes. | O3 har blant annet blodtrykk, puls, temperatur, funksjonstestresultater, funksjonsnedsettelse/omsorgsgiverstatus, språk, pasientrapportert rase/etnisitet, bosteds-/klinikkavstand og flere klinikk-/kontaktopplysninger. CFS er omtalt i NORPREG-dokumentasjonen, men er ikke et eksplisitt felt i `EPJ.py`. | Utvid kun for tydelig klinisk eller registerfaglig behov. Ikke kopier O3s PHI-/geografifelt ukritisk; de har særskilte personvern- og formålsbehov. |

## Dekningskart – parametergrupper i NORPREG

Statusen gjelder konseptuell dekning, ikke identisk feltstruktur. **God** betyr at
NORPREG har et rimelig tilsvarende felt eller datasett. **Delvis** betyr at
begrepet finnes, men med annen granularitet, valgmuligheter eller relasjon.
**Ikke modellert** betyr at ingen egen parameterstruktur ble funnet i
modellene/dokumentasjonen.

| NORPREG-parametergruppe | Viktigste NORPREG-felter/strukturer | Tilsvarende O3-område | Dekning |
|---|---|---|---|
| Pasientnøkkel og personidentifikasjon | `record_id`, `patient_id`, `patient_id_type`, NPR `PersNo`/`PIDno` | `Patient MRN`, `Anonymized Patient Identifier`, `Date of Birth`, `Year of Birth` | **Delvis** – FNR/MRN er semantisk sammenlignbart etter premisset, men pseudonym nøkkel og personidentifikator er ulike roller. |
| Demografi og målinger | Fødselsdato, kommune, postnummer/fylke, HF, vekt, høyde | `Patient Information`: alder/dato, bosted, høyde/vekt, vitalstatus og vitale tegn | **Delvis** – kjernefelter finnes; vitalstatus, flere vitaltegn og O3s bosteds-/kontaktfelter mangler. |
| Sosiale forhold og vaner | Utdanning, arbeid, sivilstand, omsorgsansvar, røyking, røykfri tobakk, alkohol | `Patient Information`: utdanning, tobakk/e-sigaretter, alkohol, funksjonsnedsettelse, språk og omsorgsgiverstatus | **Delvis** – gode overlapp, men ulike kategorier og manglende e-sigarett-/funksjonsnedsettelsesfelter. |
| Diagnose og staging | ICD-10, lokalisasjon/side, morfologi, c/pTNM, residiv, annen klassifisering, multifokalitet | `Diagnosis and Staging` og organspesifikke komponenter | **Delvis** – generisk diagnose/staging finnes; versjon, baseline og enkelte organspesifikke variabler/verdier mangler. |
| Metastaser og utredning | Metastase-/lymfeknutefelter, lokalisasjon, side, metode, bildediagnostikk | Metastatisk spredning, utbredelse, residivsted og utredningsmetode | **Delvis** – grunnleggende tilstedeværelse/lokalisasjon finnes; sykdomsutbredelse og oligo-kategorier mangler. |
| Komorbiditet og tidligere kreft/behandling | ICD-10-komorbiditet, tidligere kreftdiagnose/-dato og behandling/prosedyre | O3 diagnose-/behandlingshistorikk | **God/delvis** – konseptene finnes, men O3s detaljerte staging-/historikkrelasjoner er ikke identiske. |
| Biomarkører og prøver | Rekvisisjon, prøvedato/-materiale/-metode, analytt og resultat/enhet | `Lab Result` og organspesifikke markører | **Delvis** – generisk prøvestruktur er fleksibel, men mangler en del eksplisitte markørfelter. Genetikk/genomikk er utelatt fra vurderingen. |
| Funksjonsstatus | ECOG og Karnofsky i EPJ-modellen; CFS omtales i dokumentasjonen | `Performance Score` | **God** for ECOG/Karnofsky; CFS er ikke et eksplisitt felt i `EPJ.py`. |
| Bivirkninger | Baseline-/oppfølgingsbivirkning, MedDRA/CTCAE-term, grad, dato | `Provider Reported Toxicity` | **God** på hovedbegrep; kontroller at CTCAE-term-/gradmapping er stabil i eksport. |
| Sykdomsstatus ved oppfølging | Status, fjernmetastase, annet, vurderingsgrunnlag og dato | `Patient Treatment Outcome` | **Delvis** – tydelig konseptuelt overlapp, men flere klinisk meningsfulle O3-statusvalg mangler. |
| Pasientrapportert resultat | Ingen egen modell for PRO-spørsmål/svar | `Patient Reported Outcome` | **Ikke modellert**. |
| Kliniske studier | Studienavn, kommentar, kontaktperson | Studieindikator, studienummer, studierelatert pasientdata | **Delvis** – navn finnes; status/identifikator mangler. |
| Behandlingsintensjon og modaliteter | MDT-intensjon/-kategori; kirurgi, medikamentell behandling og RT-oppsummering med datoer | `Diagnosis and Staging - Treatment Overview`, kirurgiske/systemiske behandlingskurs | **Delvis** – behandlingsinnholdet finnes, men fase/syklus og eksplisitte relasjoner/tidsintervaller mangler. |
| NPR-kontakt og RT-kurs | `InnDato`, `UtDato`, `Omsorg`, `Kno`, `BehSerieId`, `PlanUID`, prosedyre, region, maskin | `Patient Encounter`, `Radiation Therapy Course`, økter og kurskoblinger | **Delvis/god** – datoer, ID-er, kontaktform og RT-kurskobling finnes; O3s økt-/hendelsesdetaljer er rikere. |
| RT-plan, fraksjon og dose | Planlagte/leverte doser og fraksjoner, datoer, plan-ID, maskin, MU, terminering/verifikasjon | `Radiation Therapy Prescription`, `Treated Radiation Therapy Plan`, `Radiation Therapy Course - Session` | **Delvis/god** – sterk dekning av DICOM-plan og levert behandling; svakere skille mellom forskrivning, fase og faktisk behandling. |
| Dose-referanse og struktur/DVH | Mål/OAR-type, normeringsvolum, dose, strukturtype/-volum, dose-statistikk og DVH-kurve | Kurs-/fase-/planmål, doseobjektiver, `Planning Structure Set`, `RTPlanning Structure`, DVH-metrikker | **Delvis/god** – DVH og strukturgeometri er sterke; forskrivningsmål, objektivbetingelser/prioritet og O3s mer generiske metrikker er ikke fullstendig parallelle. |
| Bilde, doseplan- og kvalitetsdata | DICOM-serie/planmetadata, CT-oppsett, feltparametere og enkelte beregnede mål | `Image`, doseplan-detaljer, bildeveiledning, QA og radiomics | **Delvis** – DICOM/RT-fysikk er godt representert, men O3s bildeveiledning, QA og radiomics er ikke generelle NORPREG-felt. |
| Administrative-/overføringsfelt | REDCap-ID-er, eksportmetadata, pseudonymiseringsnøkkel, `sent_organisation` | O3 pasient-/behandlingssted, organisasjon og tids-/identifikatorfelter | **Delvis/ikke direkte sammenlignbart** – tekniske koblingsnøkler og eksportfelt er NORPREG-spesifikke; de skal ikke telles som kliniske hull. |

## Verdisett der forskjellen kan gi reelt informasjonstap

| NORPREG-verdisett | O3-alternativer som ikke er tydelig representert | Vurdering |
|---|---|---|
| Oppfølgingsstatus | Under behandling; komplett/partiell respons; indeterminert/pseudoprogresjon; primært/nodalt/fjernt residiv; ctDNA-recidiv; sekundær primærkreft; metastatisk | **Viktig gap.** Disse er ikke bare alternative ord for «regresjon», «progresjon» eller «residiv». |
| Klinisk/patologisk TNM | O3s generiske valg inkluderer blant annet N2c, T2c/T3a/T3b, M1c, Mx og «Information Not Available»; NORPREGs lister har et annet utvalg og flere T4-underkategorier. | **Krever kontroll mot sykdomsspesifikk TNM-versjon.** O3s generiske liste skal ikke kopieres ukritisk; men versjon og eksplisitt ukjent/ikke tilgjengelig bør kunne bevares. |
| Røykestatus | O3 skiller «status ukjent»/«ukjent om noen gang røykt», nåværende status og e-sigaretter. | **Mulig informasjonstap.** NORPREGs nåværende/tidligere/aldri er enklere; e-sigaretter ligger ikke separat fra røykfri tobakk. |
| Kjønn | NPRs `Kjonn`: ukjent/mann/kvinne/annet. O3 har både sex ved fødsel og kjønnsidentitet med egne verdier. | **Semantisk gap.** Ikke løs med en enkel label-crosswalk; avklar hva kilden `Kjonn` faktisk måler. |
| Utdanning | NORPREG samler flere nivåer i grove grupper; O3 skiller blant annet college uten grad, yrkes-/akademisk grad, bachelor, master og doktorgrad. | **Granularitetsgap.** Kun viktig dersom utdanningsnivå skal analyseres på dette detaljnivået. |
| RT-doseenhet | NORPREG bruker Gy; O3 tillater Gy, cGy og CGE for dosefelter. | **Som regel håndterbart** ved normalisering cGy → Gy. CGE må bevares eller konverteres med tydelig enhet for relevant partikkelbehandling. |
| Strålingstype | NORPREGs DICOM `radiation_type`-felt mangler `ION`, selv om O3 har hadron-/ioneterapidetaljer og NORPREGs tillatte `beam_tx_modality`-liste inneholder ION-varianter. | **Konkret modell-/verdisettavvik.** Avklar og harmoniser RT-modell og tillatte verdier for ioneterapi. |

## Forslag til rekkefølge

1. Avklar og implementer det minste nødvendige settet for sykdomsstatus,
   vitalstatus og tidsfestede utfall.
2. Modellér forskrivning/fase/kursmål separat fra DICOM-plan og levert dose.
3. Legg til staging-versjon, baseline-kontekst og tydelige «ukjent/ikke
   tilgjengelig»-valg der kildene støtter det.
4. Bestem om rebestrålingsvurdering skal være en enkel kategori eller en
   kvantitativ, koblet vurdering.
5. Harmoniser konkrete verdisettavvik (særlig `ION`) og bestem om PRO,
   systemiske sykluser og organspesifikke biomarkører er innenfor registerets
   formål.

## Kilder i repoet

- [O3_20261106.json](../terminologies/O3_20261106.json)
- [clinical_datamodel.md](clinical_datamodel.md) og [EPJ.py](../model/Datamodel/EPJ.py)
- [npr_datamodel.md](npr_datamodel.md) og [NPR.py](../model/Datamodel/NPR.py)
- [rt_datamodel.md](rt_datamodel.md) og [RT.py](../model/Datamodel/RT.py)
- [rt_parameter_definition.csv](Terminologies/rt_parameter_definition.csv)
- [allowed_values/](Terminologies/allowed_values/)
