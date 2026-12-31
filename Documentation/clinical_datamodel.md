# NORPREG klinisk datamodell
Skrevet 2026-12-07.

Formålet med dette dokumentet er å gi et konsist skjema for den kliniske, generiske datamodellen i lesbart format.

Output i repo:
1. JSON-schema for LLM-ekstraksjon: [clinical_journal_llm_schema.json](clinical_journal_llm_schema.json)
2. Markdown-tabeller per seksjon (beholder oppdelingen innkomst/utredning, behandlingsoppsummering og oppfølgning)

Kilder i repo:
- [clinical_datamodel.md](clinical_datamodel.md)
- [Terminologies/REDCap RT data dictionary.csv](Terminologies/REDCap%20RT%20data%20dictionary.csv)
- [Terminologies/ICD10.csv](Terminologies/ICD10.csv)
- [Terminologies/meddra_v5.csv](Terminologies/meddra_v5.csv)
- [Terminologies/ncsp_2025.csv](Terminologies/ncsp_2025.csv)
- [Terminologies/regionskoder_2025.csv](Terminologies/regionskoder_2025.csv)
- [Terminologies/kliniske_kreftstudier.json](Terminologies/kliniske_kreftstudier.json)

## Generelle regler for LLM-uttrekk
Kolonnen *LLM-beskrivelse* er kilden til `description` i [clinical_journal_llm_schema.json](clinical_journal_llm_schema.json) og utkast til Pydantic-modellen [EPJ.py](../model/Datamodel/EPJ.py). Hver kategori innledes med en egen rad (kategorinavn i fet skrift) som beskriver konteksten: synonymer/ledetekster, feilkoblinger og mønstre. Parameterradene under har feltbeskrivelsen.

- Fyll bare ut felt som har støtte i teksten; ellers `null`. Ikke gjett.
- Ta med verbatim tekstutdrag som belegg der skjemaet tillater det.
- Datoer normaliseres til ISO-format (`YYYY-MM-DD`). Ufullstendige datoer («våren 2019») angis så presist som mulig og markeres som usikre.
- Negasjoner («ingen tegn til», «ikke røyker», «avkreftet») skal tolkes, ikke ignoreres.
- Journalnotater bruker mange forkortelser; se synonymer per kategori.

## Innkomst og utredning
| Kategori | Parameternavn | Eksempel | Verdisett | Type | Beskrivelse |
|---|---|---|---|---|---|
| **Demografi** |  |  |  |  | **Kontekst:** Administrative persondata om pasienten og behandlende stråleterapisenter. Hentes primært fra strukturerte kilder (NPR/EPJ), sjelden fra fritekst.<br>**Synonymer:** fnr, fødselsnr., personnummer, D-nummer, f. (født), bosted, hjemkommune, HF, sykehus, avdeling, henvist fra.<br>**Ikke forveksle med:** Henvisende sykehus (kan være et annet enn stråleterapisenteret). Datoer for diagnose eller henvisning (ikke registreringsdato). |
| Demografi | Fødselsnummer |  | Norsk fnr/D-nummer | string | 11-sifret fødselsnummer eller D-nummer. |
| Demografi | Kommunenummer (også i NPR) | 1201 | Norske kommunenumre | coded_value | 4-sifret kommunenummer (SSB) for pasientens bostedskommune. |
| Demografi | Fødselsdato (også i NPR) |  | ISO-dato | date | Pasientens fødselsdato. |
| Demografi | Registreringsdato (meldingsdato) |  | ISO-dato | date | Datoen meldingen/skjemaet ble opprettet, ikke dato for diagnose eller behandling. |
| Demografi | Stråleterapisenter (HF) | Haukeland universitetssykehus | HF-navn | string | Helseforetaket som gir strålebehandlingen. |
| **Vitale tegn** |  |  |  |  | **Kontekst:** Kroppsvekt og høyde målt ved diagnose eller ved oppstart av behandling.<br>**Synonymer:** vekt, kroppsvekt, kg, høyde, cm, BMI, «veier», «er … cm høy», vektnedgang (gir indirekte vekt).<br>**Ikke forveksle med:** Vektendring («gått ned 5 kg») er ikke vekt. Ta bare med en absolutt verdi.<br>**Eksempler:** «Vekt 78 kg, høyde 180 cm» → vekt 78, høyde 180. |
| Vitale tegn | Vekt [kg] | 78 | Numerisk | number | Kroppsvekt i kg nærmest diagnosetidspunkt/behandlingsstart. |
| Vitale tegn | Høyde [cm] | 180 | Numerisk | number | Kroppshøyde i cm. |
| Vitale tegn | Dato for vekt/høyde | ISO-dato | date | Dato vekt/høyde ble målt. |
| **Sosialt** |  |  |  |  | **Kontekst:** Sosial bakgrunn: utdanning, arbeid, samlivsforhold og omsorgsansvar.<br>**Synonymer:** sosialt, sos.: (vanlig overskrift i journal), bor med, bor alene, gift, samboer, enke/enkemann, skilt, særbo, barn, barnebarn, pårørende, jobber som, yrke, ufør, uføretrygdet, sykmeldt, pensjonist, AAP, student, utdannet, fagbrev, høyskole, universitet.<br>**Ikke forveksle med:** Pårørende uten omsorgsansvar. «Pensjonist» kan være alderspensjon eller uføretrygd; velg alderspensjonist bare ved alderspensjon.<br>**Eksempler:** «Gift, bor sammen med kona. To voksne barn. Jobber som snekker.» → Samlivsstatus: Gift/Registrert partner; Samlivsform: Samboer/lever i parforhold; Arbeidsstatus: I arbeid. |
| Sosialt | Høyeste fullførte utdanningsnivå |  | Ingen utdanning; Grunnskole; Videregående; Universitet/høyskole < 4 år; Universitet/høyskole >= 4 år; Ukjent | enum | Høyeste fullførte utdanning. Fagbrev/yrkesfag regnes som videregående. |
| Sosialt | Arbeidsstatus |  | I arbeid; Ikke i arbeid; Alderspensjonist; Under utdanning/studerer; Ukjent | enum | Nåværende tilknytning til arbeidslivet. Sykmeldt fra jobb regnes som i arbeid. |
| Sosialt | Samlivsstatus |  | Ugift; Gift/Registrert partner; Enke/enkemann/gjenlevende partner; Skilt; Separert; Ukjent | enum | Sivilstand (juridisk). |
| Sosialt | Samlivsform |  | Ikke i parforhold; Samboer/lever i parforhold; Parforhold, lever ikke sammen/særbo; Ukjent | enum | Faktisk boforhold/parforhold, uavhengig av sivilstand. |
| Sosialt | Ansvar for barn under 18 år |  | Ja; Nei | enum | Om pasienten har daglig omsorgsansvar for barn under 18 år. |
| Sosialt | Ansvar for egne barn/andre over 18 år |  | Ja; Nei | enum | Om pasienten har omsorgsansvar for voksne (f.eks. syk ektefelle, voksent barn med funksjonsnedsettelse). |
| **Stimulantia** |  |  |  |  | **Kontekst:** Bruk av tobakk og alkohol, nåværende og tidligere.<br>**Synonymer:** røyk, røyker, røykfri, sigaretter, sig./dag, pakkeår, py, pack-years, snus, snuser, e-sigarett, tobakk, alkohol, alk., drikker, enheter/uke, AE/uke, «moderat forbruk», avholds, abstinent, tidligere storrøyker, sluttet å røyke.<br>**Ikke forveksle med:** Passiv røyking. Snus/e-sigarett hører til røykfri tobakk, ikke røykestatus.<br>**Mønstre:** Pakkeår kan beregnes fra «20 sig/dag i 30 år» (= 30 pakkeår); oppgi bare beregnet verdi dersom begge tall står i teksten. |
| Stimulantia | Røykestatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum | Røyking av tobakk (sigaretter, sigar, pipe). |
| Stimulantia | Røyk samlet pakkeår |  | Numerisk | number | Antall pakkeår (pakker à 20 per dag × antall år). |
| Stimulantia | Røykfri tobakkstatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum | Snus, skrå, e-sigarett o.l. |
| Stimulantia | Alkoholstatus |  | Aldri brukt; Nåværende bruker; Tidligere bruker | enum | Bruk av alkohol. |
| Stimulantia | Alkohol typisk bruk, enheter i uken |  | Numerisk | number | Typisk antall alkoholenheter per uke. |
| **Primærdiagnose** |  |  |  |  | **Kontekst:** Kreftdiagnosen som utløser det aktuelle behandlingsforløpet, med lokalisasjon og diagnosegrunnlag. Dersom det er oppgitt en hoveddiagnose, peker denne på årsaken til oppholdet (f.eks. en metastase).<br>**Synonymer:** diagnose, Dx, aktuelt, «henvises med», ca., cancer, karsinom, malign, tumor, svulst, cT/pT, histologi, biopsisvar, PAD (patologisk-anatomisk diagnose), cytologi, ICD-10-koder (C00–D48), pakkeforløp, forløpstype, MDT-konklusjon.<br>**Ikke forveksle med:** Tidligere kreftdiagnoser (se *Tidligere kreft*). Differensialdiagnoser og mistanke («mistenkt», «suspekt», «kan ikke utelukkes») er ikke bekreftet diagnose.<br>**Eksempler:** «Adenokarsinom i høyre lungeoverlapp, PAD-verifisert 12.03.» → diagnose C34.1, kroppsside Høyre, metode Histologisk. |
| Primærdiagnose | Forløpstype |  | Barnekreft; Benmargs- og blodkreft; Brystkreft; Gynekologisk kreft; Hjernesvulst; Hode- og halskreft; Hudkreft; Kreft i endokrine kjertler; Kreft i fordøyelsessystemet; Kreft i mannlige kjønnsorganer; Kreft i nyre og urinveier; Lungekreft; Lymfom; Nevroendokrin kreft; Sarkom; Svulst av ukjent opprinnelse/annen kreft; Øyekreft | enum | Overordnet kreftgruppe/pakkeforløp forløpet tilhører. |
| Primærdiagnose | Primærdiagnose |  | ICD10 | coded_value | Bekreftet primær kreftdiagnose som ICD-10-kode og tekst. |
| Primærdiagnose | Anatomisk lokalisering | Skulder | Fritekst | string | Organ/kroppssted for primærtumor. |
| Primærdiagnose | Anatomisk lokalisering kroppsside | Høyre | Fritekst | string | Side for primærtumor ved parede organer. |
| Primærdiagnose | Dato/tid for klinisk bekreftelse |  | ISO-dato/tid | datetime | Dato diagnosen ble bekreftet (typisk dato for PAD/biopsisvar). |
| Primærdiagnose | Metode for primærdiagnose (og TNM) |  | Klinisk; Histologisk; Patologisk; Radiologisk; Annen diagnostikk | enum | Sikreste grunnlag for diagnosen. |
| Primærdiagnose | Multifokal tumor |  | Ja; Nei | enum | Flere tumorfokus i samme organ av samme krefttype. |
| Primærdiagnose | Multiple primærtumorer |  | Ja; Nei | enum | To eller flere uavhengige primære kreftsykdommer samtidig. |
| Primærdiagnose | Morfologisk diagnose |  | Fritekst | string | Histologisk type som beskrevet i PAD, f.eks. «plateepitelkarsinom». |
| **Staging solide svulster** |  |  |  |  | **Kontekst:** TNM-klassifikasjon (klinisk og patologisk) for primærtumor, lymfeknuter og fjernmetastaser.<br>**Synonymer:** TNM, stadium, stage, cT, cN, cM, pT, pN, pM, ycT/ypT (etter neoadjuvant behandling), rT (residiv), «T2N1M0», UICC, AJCC.<br>**Ikke forveksle med:** ypTNM etter neoadjuvant behandling er ikke primær patologisk TNM; ta det med bare om skjemaet har felt for det. Gleason, ISUP, grad, Ki-67 er ikke TNM.<br>**Mønstre:** Sammensatte strenger som «cT3bN1M0» eller «pT2 pN0 (0/12)» skal deles opp i T, N og M. |
| Staging solide svulster | Klinisk TNM: Primærtumor (T) |  | cTx; cT0; cTis; cT1; cT1mic; cT1a; cT1b; cT1c; cT2; cT2a; cT2b; cT3; cT4; cT4a; cT4b; cT4c; cT4d | enum | Klinisk T-kategori (fra undersøkelse og bildediagnostikk). |
| Staging solide svulster | Klinisk TNM: Regionale lymfeknuter (N) |  | cNx; cN0; cN1; cN2; cN2a; cN2b; cN3; cN3a; cN3b | enum | Klinisk N-kategori. |
| Staging solide svulster | Klinisk TNM: Fjernmetastase (M) |  | cM0; cM1; cM1a; cM1b | enum | Klinisk M-kategori. |
| Staging solide svulster | Klinisk residiv (r) |  | Ja; Nei | enum | Om klassifikasjonen gjelder residiv (r-prefiks). |
| Staging solide svulster | Patologisk TNM: Primærtumor (T) |  | pTx; pT0; pTis; pT1; pT1mic; pT1a; pT1b; pT1c; pT2; pT2a; pT2b; pT3; pT4; pT4a; pT4b; pT4c; pT4d | enum | Patologisk T-kategori fra operasjonspreparat. |
| Staging solide svulster | Patologisk TNM: Regionale lymfeknuter (N) |  | pNx; pN0; pN1; pN2; pN2a; pN2b; pN3; pN3a; pN3b | enum | Patologisk N-kategori. |
| Staging solide svulster | Patologisk TNM: Fjernmetastase (M) |  | pM0; pM1; pM1a; pM1b | enum | Patologisk M-kategori. |
| Staging solide svulster | Patologisk residiv (r) |  | Ja; Nei | enum | Om klassifikasjonen gjelder residiv (r-prefiks). |
| Staging solide svulster | TNM-versjon | AJCC v8 | Tekst | string | Utgave av TNM/AJCC, f.eks. «AJCC v8» eller «UICC 8». Dersom ikke noe er angitt, brukes vanligvis UICC. |
| **Staging** |  |  |  |  | **Kontekst:** Andre stadie- eller gradsystemer enn TNM.<br>**Synonymer:** FIGO, FNCLCC, Ann Arbor, Lugano, ISS, Gleason, ISUP, WHO-grad, grad 1–3, Binet, Rai.<br>**Ikke forveksle med:** CTCAE-grad (bivirkninger) og ECOG (funksjonsstatus). |
| Staging | Annen klassifisering av tumorstadie: type |  | FIGO stadium; FNCLCC bløtvev; WHO-gradering (spesifiser tumorgruppe); Modifisert NIH criteria; Ann Arbor; Lugano; Rai; Binet; International Staging System (ISS) for myelomatose; Revised International Staging System (R-ISS) for myelomatose; R2-ISS for myelomatose; Enneking; AFIP/Miettinen; Gleason score; ISUP grade group; INRGSS; Annen | enum | Hvilket klassifikasjonssystem som er brukt. |
| Staging | Annen klassifisering av tumorstadie: resultat | 3 | Numerisk/tekst | string | Resultatet i valgt system, f.eks. «IIB» eller «3». |

Mulige resultater per staging-type. Listene er veiledende der klassifikasjonen
avhenger av tumorgruppe eller utgave. CodeForlopstype bruker de aggregerte
forløpstypene fra skjemaet; «Alle» angir at ingen delmengde er ment å avgrense
typen. Dette er kontekstuell hjelp, ikke en klinisk valideringsregel. Bevar
resultatet slik det står i teksten; ikke velg staging-type bare fordi
resultatstrengen passer flere systemer.

| Aktuelle kreftforløp | staging-type | verdisett |
|---|---|---|
| Gynekologisk kreft | FIGO stadium | 0; I; IA; IA1; IA2; IB; IB1; IB2; IB3; IC; IC1; IC2; IC3; II; IIA; IIA1; IIA2; IIB; III; IIIA; IIIA1; IIIA2; IIIB; IIIC; IIIC1; IIIC2; IV; IVA; IVB; FIGO-spesifikke underinndelinger etter tumorsted og utgave |
| Sarkom | FNCLCC bløtvev | Grad 1; Grad 2; Grad 3 |
| Alle | WHO-gradering (spesifiser tumorgruppe) | WHO grad 1; WHO grad 2; WHO grad 3; WHO grad 4; tumorgruppespesifikke grader/termer |
| Kreft i fordøyelsessystemet | Modifisert NIH criteria | Svært lav risiko; Lav risiko; Intermediær risiko; Høy risiko |
| Lymfom | Ann Arbor | I; II; III; IV; suffiks A; suffiks B; suffiks E; suffiks X; sammensatte stadier/modifikatorer slik de er rapportert |
| Lymfom | Lugano | I; II; III; IV; suffiks E; bulky-modifikator der den er rapportert; sammensatte stadier slik de er rapportert |
| Benmargs- og blodkreft | Rai | 0; I; II; III; IV |
| Benmargs- og blodkreft | Binet | A; B; C |
| Benmargs- og blodkreft | International Staging System (ISS) for myelomatose | I; II; III |
| Benmargs- og blodkreft | Revised International Staging System (R-ISS) for myelomatose | I; II; III |
| Benmargs- og blodkreft | R2-ISS for myelomatose | I; II; III; IV |
| Sarkom | Enneking | IA; IB; IIA; IIB; III |
| Kreft i fordøyelsessystemet | AFIP/Miettinen | Ingen risiko; Svært lav risiko; Lav risiko; Intermediær risiko; Høy risiko |
| Kreft i mannlige kjønnsorganer | Gleason score | Gleason sum 6–10; rapporterte mønstre, f.eks. 3+3=6; 3+4=7; 4+3=7; 4+4=8; 4+5=9; 5+4=9; 5+5=10 |
| Kreft i mannlige kjønnsorganer | ISUP grade group | Gruppe 1; Gruppe 2; Gruppe 3; Gruppe 4; Gruppe 5 |
| Barnekreft | INRGSS | L1; L2; M; MS |
| Alle | Annen | Fritekst: bevar type/resultat ordrett når systemet ikke finnes i listen eller ikke kan bestemmes sikkert. |

FIGO- og WHO-resultater er ikke universelle skalaer: tilgjengelige stadier/grader
avhenger av tumorsted, klassifikasjonsutgave og eventuelle underinndelinger.
Ann Arbor/Lugano-resultater kan inneholde flere suffikser samtidig, for eksempel
«IIIEBX»; registrer hele uttrykket i resultatfeltet og ikke normaliser bort
suffiksene.

| Kategori | Parameternavn | Eksempel | Verdisett | Type | Beskrivelse |
|---|---|---|---|---|---|
| **Metastaser** |  |  |  |  | **Kontekst:** Regionale lymfeknutemetastaser og fjernmetastaser ved diagnose, med lokalisasjon og utredningsmetode. Må sees i sammenheng med TNM-gradering: Med N/M > 0 og uten disse, anta likevel metastase men uten tilleggsinformasjonen som angitt her.<br>**Synonymer:** metastase, met., mets, spredning, lymfeknutemetastase, glandelmetastase, patologiske glandler, «forstørrede lymfeknuter», fjernspredning, skjelettmetastaser, levermetastaser, lungemetastaser, hjernemetastaser, oligometastatisk, SN/sentinel node, schildvaktlymfeknute.<br>**Ikke forveksle med:** Reaktive/uspesifikke lymfeknuter. «Ingen tegn til metastaser» skal gi Nei, ikke tomt felt. |
| Metastaser | Regional lymfeknutemetastase |  | Ja; Nei | enum | Om det er påvist metastaser i regionale lymfeknuter. |
| Metastaser | Utredningsmetode regionale lymfeknutemetastaser |  | Biopsi; Annet; Bildediagnostikk; Cytologi; Fjerning av SN; Reseksjon; Ukjent | enum | Hvordan lymfeknutemetastasene er påvist. SN = sentinel node / vaktpostlymfeknute. |
| Metastaser | Anatomisk lokalisering lymfeknutemetastase | Bekken | Fritekst | string | Lymfeknutestasjon/region, f.eks. «bekken», «nivå II hals». |
| Metastaser | Kroppsside |  | Høyre; Venstre; Høyre og venstre; Midtlinje; Ukjent | enum | Side for lymfeknutemetastase. |
| Metastaser | Fjernmetastaser |  | Ja; Nei | enum | Om det er påvist fjernmetastaser. |
| Metastaser | Utredningsmetode fjernmetastaser |  | Biopsi; Annet; Bildediagnostikk; Cytologi; Fjerning av SN; Reseksjon; Ukjent | enum | Hvordan fjernmetastasene er påvist. |
| Metastaser | Anatomisk lokalisering fjernmetastase | Lever | Fritekst | string | Organ for fjernmetastase, f.eks. «lever», «skjelett». |
| Metastaser | Kroppsside |  | Høyre; Venstre; Høyre og venstre; Midtlinje; Ukjent | enum | Side for fjernmetastase. |
| **Bildediagnostikk** |  |  |  |  | **Kontekst:** Radiologiske og nukleærmedisinske undersøkelser brukt i utredning eller oppfølging.<br>**Synonymer:** CT, MR, MRI, PET, PET-CT, PSMA-PET, FDG-PET, rtg, røntgen, thorax, UL, ultralyd, skjelettscintigrafi, bone scan, «beskrevet av radiolog», «rtg-svar».<br>**Ikke forveksle med:** Doseplan-CT (planleggings-CT til stråleterapi) er ikke diagnostisk bildediagnostikk. |
| Bildediagnostikk | Modalitet |  | Røntgen; MR; CT; PET; Ultralyd; Skjelettscintigrafi | enum | Type bildeundersøkelse. PET-CT registreres som PET. |
| Bildediagnostikk | Protokoll/undersøkelsesnavn | MR totalcolumna | Fritekst | string | Undersøkelsens navn, f.eks. «MR totalcolumna». (Merk: «protokoll» her er ikke klinisk studie.) |
| Bildediagnostikk | Undersøkelsesdato |  | ISO-dato | date | Dato for undersøkelsen. |
| **Aktuell komorbiditet av betydning** |  |  |  |  | **Kontekst:** Andre sykdommer enn kreft som har betydning for behandling eller prognose.<br>**Synonymer:** tidligere sykdommer, TS:, tidl. syk., kjent med, komorbiditet, «har også», hypertensjon, diabetes (DM1/DM2), KOLS, hjertesvikt, AF/atrieflimmer, angina, hjerteinfarkt, hjerneslag, nyresvikt, demens, autoimmun sykdom.<br>**Ikke forveksle med:** Tidligere kreft (egen kontekst). Faste medisiner uten nevnt diagnose. |
| Aktuell komorbiditet av betydning | Grov tilstand | Hjerte- og karsykdom | ICD10-kapittel | coded_value | Sykdomsgruppe (ICD-10-kapittel), f.eks. hjerte- og karsykdom. |
| Aktuell komorbiditet av betydning | Tilstand | I25.3 Hjerteaneurisme | ICD10 | coded_value | Spesifikk diagnose som ICD-10-kode og tekst. |
| **Tidligere kreft og kreftbehandling** |  |  |  |  | **Kontekst:** Kreftsykdom og kreftbehandling pasienten har hatt før det aktuelle forløpet.<br>**Synonymer:** tidligere kreft, tidl. ca., «operert for … i 2015», «fikk strålebehandling mot …», tidligere bestrålt, tidligere kjemo, ferdigbehandlet, kontrollforløp, kurert for, i remisjon.<br>**Ikke forveksle med:** Behandling i det aktuelle forløpet. Residiv av samme kreft hører til primærdiagnose/staging (r) dersom det er dette som behandles nå. |
| Tidligere kreft og kreftbehandling | Har pasienten hatt kreft tidligere | Ja | Ja; Nei; Usikker | enum | Om pasienten har hatt en annen kreftdiagnose før det aktuelle forløpet. |
| Tidligere kreft og kreftbehandling | Tidligere kreftdiagnose | C76.3 Ondartet svulst i bekken | ICD10 | coded_value | Tidligere kreftdiagnose som ICD-10-kode og tekst. |
| Tidligere kreft og kreftbehandling | Dato bekreftet |  | ISO-dato | date | Omtrentlig dato for tidligere diagnose; årstall er nok. |
| Tidligere kreft og kreftbehandling | Har pasienten hatt tidligere kreftbehandling | Ja | Ja; Nei; Usikker | enum | Om pasienten har fått kreftbehandling før det aktuelle forløpet. |
| Tidligere kreft og kreftbehandling | Prosedyrenavn | WEOA00 Ekstern stråleterapi, høyenergetisk (MV) | NKPK/NCSP | coded_value | Tidligere behandling som NCSP-kode og tekst (stråling, kirurgi, medikamentell). |
| Tidligere kreft og kreftbehandling | Behandlingsstart |  | ISO-dato | date | Startdato for tidligere behandling. |
| Tidligere kreft og kreftbehandling | Behandlingsslutt |  | ISO-dato | date | Sluttdato for tidligere behandling. |
| **Biomarkører** |  |  |  |  | **Kontekst:** Prøver og analyser (patologi, molekylærpatologi, blodprøver) med betydning for diagnose eller behandlingsvalg.<br>**Synonymer:** PAD, biopsi, prøvesvar, rekv.nr., immunhistokjemi, IHC, ER/PR, HER2, Ki-67, PD-L1, p16, HPV, EGFR, ALK, KRAS, BRAF, BRCA1/2, MSI/MMR, IDH, MGMT, 1p/19q, PSA, CEA, CA-125, NGS, mutasjon, «positiv/negativ».<br>**Ikke forveksle med:** Rutineblodprøver (Hb, CRP, kreatinin) med mindre de er brukt som tumormarkør.<br>**Mønstre:** Analysenavn + resultat står ofte tett: «p16 positiv», «ER 90 %», «PSA 12,3». |
| Biomarkører | Rekvisisjonsnummer |  | Fritekst | string | Rekvisisjons-/prøvenummer fra laboratoriet. |
| Biomarkører | Prøvedato |  | ISO-dato | date | Dato prøven ble tatt. |
| Biomarkører | Prøvemateriale navn/ID | 1-HØ; 2-HØ | Fritekst | string | Laboratoriets merking av prøveglass/blokk, f.eks. «1-HØ». |
| Biomarkører | Prøvetakingsmetode | kir. biopsi av mamma | Fritekst | string | Hvordan prøven ble tatt, f.eks. «grovnålsbiopsi», «reseksjon». |
| Biomarkører | Type prøvemateriale | Vev | Celler; vev; spinalvæskeprøve | enum | Celler, vev eller spinalvæske. |
| Biomarkører | Analysenavn | P16; DNA-BRCA2 | Fritekst | string | Navn på analysen/markøren. |
| Biomarkører | Analyseverdi | positiv | Fritekst | string | Resultat som angitt, f.eks. «positiv», «90 %». |
| Biomarkører | Målingstype | dybde | Fritekst | string | Type mål, f.eks. dybde, størrelse, margin. |
| Biomarkører | Målingsverdi | 2 mm | Fritekst | string | Målt verdi med enhet. |
| **Funksjonsstatus** |  |  |  |  | **Kontekst:** Allmenntilstand/funksjonsnivå ved diagnose eller behandlingsstart.<br>**Synonymer:** ECOG, WHO-status, WHO performance status, PS, allmenntilstand, AT, Karnofsky, KPS, CFS, Clinical Frailty Scale, skrøpelighet, «oppegående», «sengeliggende», «i full jobb».<br>**Ikke forveksle med:** «WHO-grad» for tumor (staging). CTCAE-grad.<br>**Mønstre:** «ECOG 1», «WHO 0–1», «PS 2». Ved intervall, velg høyeste verdi og marker usikkerhet. Karnofsky kan oversettes omtrentlig (100–90 → 0, 80–70 → 1, 60–50 → 2, 40–30 → 3, 20–10 → 4). |
| Funksjonsstatus | ECOG-grad |  | 0-5 | integer | ECOG/WHO funksjonsstatus 0–5. |
| Funksjonsstatus | CFS-grad |  | 1-9 | integer | Clinical Frailty Scale 1–9. Benyttes vanligvis for eldre pasienter, over 65 eller 70 år. |
| **Baseline (CTCAE)** |  |  |  |  | **Kontekst:** Symptomer/plager før behandlingsstart, gradert etter CTCAE v5. Brukes som referanse for senere bivirkninger.<br>**Synonymer:** plager, symptomer, «CTCAE grad», «gr. 2».<br>**Ikke forveksle med:** Bivirkninger etter behandlingsstart (hører til oppfølging). Kreftsymptomer kan likevel registreres som baseline. |
| Baseline (CTCAE) | CTCAE v5-term | Xerostomia | MedDRA | coded_value | CTCAE v5-term (MedDRA), f.eks. «Dry mouth». |
| Baseline (CTCAE) | CTCAE v5-grad |  | 0-5 | integer | Grad 0–5. Angi bare grad som er eksplisitt gitt eller tydelig beskrevet. |
| **Kliniske studier** |  |  |  |  | **Kontekst:** Deltakelse i, eller vurdering for, klinisk studie/forskningsprotokoll i forbindelse med forløpet.<br>**Synonymer:** studie, studiepasient, klinisk studie, forskningsstudie, utprøving, protokoll, studieprotokoll, inkludert i, randomisert til, randomisering, studiearm, standardarm, eksperimentell arm, screenet, screening, informert samtykke, samtykket til deltakelse, eligible, inklusjonskriterier, eksklusjonskriterier, studiesykepleier, studiekoordinator, EudraCT, CTIS, NCT-nummer, REK. Bruk [Terminologies/kliniske_kreftstudier.json](Terminologies/kliniske_kreftstudier.json) som ledetråd -- enten fra `tittel` eller `stikktittel`.<br>**Ikke forveksle med:** *Behandlingsprotokoll / retningslinje*: «behandles etter NBCG-protokoll», «kjemoprotokoll», «standard protokoll», «etter nasjonalt handlingsprogram» er ikke studier, med mindre inklusjon, randomisering eller samtykke er nevnt; *MR-/CT-protokoll* (bildediagnostikk); *Kvalitetsregistre* (NORPREG, Kreftregisteret) er ikke kliniske studier.<br>**Mønstre:** Studienavn er ofte akronymer med store bokstaver, gjerne med tall, bindestrek eller gruppeprefiks (f.eks. «PROGLIO», «DBCG RT-NATURAL», «NORDIC-9», «KEYNOTE-xxx»). Ta med ukjente navn ordrett, også om de ikke finnes i noen kjent liste. Status utledes av verbet: «vurderes for»/«screenes» → vurdert; «inkludert»/«randomisert» → inkludert; «ønsker ikke»/«ikke aktuell» → avslått/ikke aktuell.<br>**Eksempler:** «Pasienten er inkludert i PROGLIO-studien, randomisert til protonarm.» → navn: PROGLIO, status: inkludert; «Vurderes for protokoll NORDIC-9.» → navn: NORDIC-9, status: vurdert; «Behandles etter gjeldende protokoll for rektumcancer.» → ingen studie.<br>**Foreslåtte tilleggsfelt:** status (vurdert/screenet, inkludert, avslått/ikke aktuell, avsluttet); verbatim tekstutdrag som belegg. |
| Kliniske studier | Navn på klinisk studie | PROGLIO | Lokal/nasjonal studieliste | string | Studiens navn/akronym slik det står i teksten. |


## Behandlingsoppsummering
| Kategori | Parameternavn | Eksempel | Verdisett | Type | LLM-beskrivelse |
|---|---|---|---|---|---|
| **Behandlingsoppsummering** |  |  |  |  | **Kontekst:** Overordnet plan for behandlingen som vedtatt i MDT-møte, og rekkefølgen av behandlingsmodaliteter.<br>**Synonymer:** MDT, tverrfaglig møte, multidisiplinært team, behandlingsplan, kurativ, kurativt siktemål, radikal, palliativ, livsforlengende, symptomlindrende, lindrende, lokal kontroll, neoadjuvant, preoperativ, induksjon, konkomitant, kjemoradioterapi, adjuvant, postoperativ.<br>**Ikke forveksle med:** Intensjon for enkeltbehandlinger kan avvike fra MDT-intensjonen; bruk MDT-konklusjonen. |
| Behandlingsoppsummering | Behandlingsintensjon ved MDT |  | Kurativt; Ikke kurativt (livsforlengende); Ikke kurativt (symptomlindrende); Ikke kurativt (lokalkontroll) | enum | Siktemålet med behandlingen slik det er bestemt i MDT. «Radikal» = kurativ. |
| Behandlingsoppsummering | Behandlingskategori (relativt til kirurgi) |  | Neoadjuvant; Konkomitant; Adjuvant; Neoadjuvant + konkomitant; Neoadjuvant + adjuvant; Konkomitant + adjuvant; Neoadjuvant + konkomitant + adjuvant | enum | Når ikke-kirurgisk behandling gis i forhold til operasjon. |
| **Stråleterapi** |  |  |  |  | **Kontekst:** Strålebehandling gitt i det aktuelle forløpet.<br>**Synonymer:** strålebehandling, stråleterapi, RT, ERT, bestråling, fraksjoner, fx, fr, Gy, dose, boost, SIB, VMAT, IMRT, SBRT, SRS, stereotaksi, protonbehandling, protonterapi, brakyterapi, HDR, PDR, radiojod, Lutetium/Lu-177, rebestråling, re-RT, tidligere bestrålt område, komparativ plan, protonplan, sammenlignende doseplan.<br>**Ikke forveksle med:** Tidligere strålebehandling (egen kontekst). Doseplan-CT er ikke behandlingsstart.<br>**Mønstre:** «60 Gy/30 fx», «5 × 5 Gy», «68/60/50 Gy SIB», «2 Gy × 25». |
| Stråleterapi | Type stråleterapi |  | Foton; Elektron; Proton; Karbon; Brachyterapi; Radioisotop | enum | Strålingstype/behandlingsform. |
| Stråleterapi | Dato for første fraksjon |  | ISO-dato | date | Dato for første gitte fraksjon. |
| Stråleterapi | Dato for siste fraksjon |  | ISO-dato | date | Dato for siste gitte fraksjon. |
| Stråleterapi | Oppsummering av dose og fraksjonering | VMAT/SIB 32 fr, 6 fr/u 68/60/50 Gy | Fritekst | string | Kort fritekst om teknikk, dose og fraksjonering, slik det står i teksten. |
| Stråleterapi | Er nåværende behandling en rebestråling |  | Rebestråling type I; type II; samme organ uten kumulativ fare; ulikt organ; Nei | enum | Om behandlingen overlapper med tidligere bestrålt område, og i så fall hvilken type rebestråling. |
| Stråleterapi | Er det gjort en komparativ protonplan |  | Ja; Nei | enum | Om det er laget en sammenlignende protonplan (f.eks. for vurdering av protonbehandling). |
| **Kirurgi** |  |  |  |  | **Kontekst:** Kirurgiske inngrep for kreftsykdommen i det aktuelle forløpet.<br>**Synonymer:** operert, operasjon, op., reseksjon, ektomi (f.eks. prostatektomi, mastektomi), lobektomi, eksisjon, disseksjon, glandeltoilette, laparoskopisk, robotassistert, R0/R1/R2, NCSP-kode.<br>**Ikke forveksle med:** Diagnostiske biopsier (registreres under biomarkører/diagnose), innleggelse av markører eller PEG/port. |
| Kirurgi | Prosedyrekode | CKD45 Endokryokirurgi av retina | NCSP | coded_value | Inngrepet som NCSP-kode og tekst. |
| Kirurgi | Operasjon utført for |  | Primærtumor; Lokalt residiv av primærtumor; Metastase; Komplikasjoner; Annet | enum | Hva inngrepet var rettet mot. |
| Kirurgi | Dato for utført operasjon |  | ISO-dato | date | Operasjonsdato. |
| **Medikamentell kreftbehandling** |  |  |  |  | **Kontekst:** Systemisk kreftbehandling (MKB) i det aktuelle forløpet.<br>**Synonymer:** kjemo, cytostatika, kur, regime, syklus, immunterapi, sjekkpunkthemmer, PD-1, hormonbehandling, antihormonell, ADT, kastrasjonsbehandling, målrettet behandling, TKI, antistoff, kurnavn (FOLFOX, CAPOX, EC, TC, cisplatin ukentlig, temozolomid), virkestoffnavn.<br>**Ikke forveksle med:** Støttemedisiner (kvalmestillende, steroider som premedisinering, smertestillende). |
| Medikamentell kreftbehandling | Navn på legemiddel/virkestoff/kur | Capromab pendetid | Fritekst | string | Virkestoff, preparatnavn eller kurnavn. |
| Medikamentell kreftbehandling | Behandlingskategori/type MKB |  | Kjemoterapi; Immunterapi; Hormonell behandling; Målrettet terapi (small molecules) | enum | Type systemisk behandling. |
| Medikamentell kreftbehandling | Totalmengde i perioden (mengde/enhet) | 48 µl | Mengde + enhet | string | Total gitt mengde med enhet, dersom oppgitt. |
| Medikamentell kreftbehandling | Startdato for bruk |  | ISO-dato | date | Dato for første dose. |
| Medikamentell kreftbehandling | Sluttdato for bruk |  | ISO-dato | date | Dato for siste dose. |



## Oppfølgning
| Del | Kategori | Parameternavn | Verdisett | Type | LLM-beskrivelse |
|---|---|---|---|---|---|
| Generelt i alle meldinger | **Administrative persondata** |  |  |  | **Kontekst:** Metadata om oppfølgingsmeldingen. Fylles normalt automatisk, ikke fra fritekst. |
| Generelt i alle meldinger | Administrative persondata | Kilde for melding (kan være annet enn strålesenter) | Fritekst | string | Institusjon/avdeling som har sendt meldingen. |
| Generelt i alle meldinger | Administrative persondata | Registreringsdato (melding sent) | ISO-dato | date | Dato meldingen ble sendt. |
| Generelt i alle meldinger | Administrative persondata | Unik skjema-identifikator | UUID/lokal ID | string | Unik ID for skjemaet. |
| Generelt i alle meldinger | Administrative persondata | Brukeridentifikator person som har sendt | Lokal bruker-ID | string | Lokal bruker-ID for avsender. |
| Generelt i alle meldinger | **Demografi** |  |  |  | **Kontekst:** Som i *Innkomst og utredning*. |
| Generelt i alle meldinger | Demografi | Fødselsnummer | Norsk fnr/D-nummer | string | 11-sifret fødselsnummer eller D-nummer. |
| Generelt i alle meldinger | Demografi | Kommunenummer (også i NPR) | Norske kommunenumre | coded_value | 4-sifret kommunenummer (SSB) for pasientens bostedskommune. |
| Generelt i alle meldinger | Demografi | Fødselsdato (også i NPR) | ISO-dato | date | Pasientens fødselsdato. |
| Oppfølgingsmelding | **Vitale tegn** |  |  |  | **Kontekst:** Som i *Innkomst og utredning*. |
| Oppfølgingsmelding | Vitale tegn | Vekt [kg] | Numerisk | number | Kroppsvekt i kg nærmest diagnosetidspunkt/behandlingsstart. |
| Oppfølgingsmelding | Vitale tegn | Dato for vekt/høyde | ISO-dato | date | Dato vekt/høyde ble målt. |
| Oppfølgingsmelding | Vitale tegn | Høyde [cm] | Numerisk | number | Kroppshøyde i cm. |
| Oppfølgingsmelding | **Sykdomsstatus** |  |  |  | **Kontekst:** Sykdomsstatus ved kontroll etter behandling.<br>**Synonymer:** kontroll, oppfølging, «ingen tegn til residiv», NED, tumorfri, komplett respons, CR, partiell respons, PR, stabil sykdom, SD, progresjon, PD, residiv, tilbakefall, lokalt residiv, regionalt residiv, biokjemisk residiv, PSA-stigning, nyoppståtte metastaser, RECIST, RANO.<br>**Ikke forveksle med:** «PR» kan bety partiell respons eller progesteronreseptor (biomarkør). «Stabil» om allmenntilstand er ikke stabil sykdom. |
| Oppfølgingsmelding | Sykdomsstatus | Sykdomsstatus | Ikke aktuell; Ingen tegn til sykdom; Regresjon; Stabil sykdom; Progresjon; Lokalt residiv; Lokoregionalt residiv; Biokjemisk residiv | enum | Sykdomsstatus ved kontrollen. |
| Oppfølgingsmelding | Sykdomsstatus | Fjernmetastase | Ja; Nei | enum | Om nye fjernmetastaser er påvist. |
| Oppfølgingsmelding | Sykdomsstatus | Annet | Ja; Nei | enum | Om det er annen relevant sykdomsutvikling. |
| Oppfølgingsmelding | Sykdomsstatus | Annet/fritekst | Fritekst | string | Beskrivelse av annen sykdomsutvikling. |
| Oppfølgingsmelding | Sykdomsstatus | Datagrunnlag for sykdomsstatus | Klinisk undersøkelse; Bildediagnostikk; Patologi/Histologi; Biokjemi; Annet | multi_enum | Hva sykdomsstatus er basert på (kan være flere). |
| Oppfølgingsmelding | Sykdomsstatus | Metode for identifikasjon/fritekst | Fritekst | string | Fritekst om hvordan status er fastslått. |
| Oppfølgingsmelding | Sykdomsstatus | Dato for påvisning | ISO-dato | date | Dato for undersøkelsen som påviste status. |
| Oppfølgingsmelding | **Funksjonsstatus** |  |  |  | **Kontekst:** Som i *Innkomst og utredning*. |
| Oppfølgingsmelding | Funksjonsstatus | ECOG-grad | 0-5 | integer | ECOG/WHO funksjonsstatus 0–5. |
| Oppfølgingsmelding | Funksjonsstatus | CFS-grad (Clinical Frailty Score) | 1-9 | integer | Clinical Frailty Scale 1–9. |
| Oppfølgingsmelding | **Bivirkninger** |  |  |  | **Kontekst:** Bivirkninger/senskader etter behandling, gradert etter CTCAE v5 (ikke baseline).<br>**Synonymer:** senbivirkning, senskade, siden forrige kontroll, tiltagende; ellers som under Baseline (CTCAE). |
| Oppfølgingsmelding | Bivirkninger | CTCAE v5-term | MedDRA | coded_value | CTCAE v5-term (MedDRA), f.eks. «Dry mouth». |
| Oppfølgingsmelding | Bivirkninger | CTCAE v5-grad | 0-5 | integer | Grad 0–5. Angi bare grad som er eksplisitt gitt eller tydelig beskrevet. |
| Oppfølgingsmelding | **Relevante biomarkører (ikke førsteprioritet)** |  |  |  | **Kontekst:** Som i *Innkomst og utredning*. |
| Oppfølgingsmelding | Relevante biomarkører (ikke førsteprioritet) | Biomarkørtekst | Fritekst (første versjon) | string | Fritekst om relevante biomarkørsvar ved kontrollen, f.eks. «PSA 0,2». |
| Oppfølgingsmelding | **Kliniske studier (ikke førsteprioritet)** |  |  |  | **Kontekst:** Som i *Innkomst og utredning*. |
| Oppfølgingsmelding | Kliniske studier (ikke førsteprioritet) | Navn på klinisk studie | Fritekst (første versjon) | string | Studiens navn/akronym slik det står i teksten. |
