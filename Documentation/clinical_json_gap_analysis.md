# Gap-analyse: klinisk Markdown, Pydantic og LLM-JSON

**Dato:** 2026-12-31  
**Normativ kilde:** [clinical_datamodel.md](clinical_datamodel.md)  
**Sammenlignet med:** [EPJ.py](../model/Datamodel/EPJ.py) og [clinical_journal_llm_schema.json](clinical_journal_llm_schema.json)

## Konklusjon

`clinical_datamodel.md` er fasit for JSON-konsumentprosjektet. Pydantic-modellen
er tatt med som en separat sammenligningsflate, ikke som norm. JSON er nylig
oppdatert for sosialt, stimulantia, staging, funksjonsstatus, flere
primærdiagnosefelt og flere verdisett. De viktigste JSON-gapene fra forrige
analyse er dermed lukket.

Det står likevel igjen reelle avvik mellom de tre artefaktene:

- Administrative data er fortsatt bare beskrevet i JSON, ikke deklarert som
  properties. Dette området ble bevisst ikke endret.
- Pydantic mangler flere dokumenterte felt, blant annet CFS,
  primærdiagnosemetode og bekreftelsestidspunkt. Enkelte Pydantic-felter, som
  Karnofsky og klinisk stadium, er ikke beskrevet i Markdown.
- Pydantic-klasser finnes for laboratorieprøver, oppfølgingens bestanddeler og
  behandlingsdetaljer, men flere samlingsfelter som skulle koble dem til
  `Clinic`/`Course` står i triple-quoted strenger og er ikke aktive modellfelter.
- JSON har enkelte felter eller valg som er foreslått i Markdown, men ikke
  normativt oppført i tabellene, særlig status for studiedeltakelse.

## Metode

Hver rad vurderer først hva Markdown-fasiten krever, deretter om Pydantic og
JSON representerer dette. Pydantic-klasser regnes ikke som koblet inn i
datamodellen når tilhørende collection-felt er kommentert ut. JSON-tekst i
`description` regnes ikke som struktur: felt må finnes som properties med
passende type/verdisett.

Statusene beskriver samsvar med Markdown, ikke om en modell er «riktig» i
isolasjon:

- **Samsvarer:** feltet og strukturen er representert.
- **Delvis:** feltet finnes, men type, verdiområde eller relasjon avviker.
- **Mangler:** ingen aktiv struktur for Markdown-feltet.
- **Ekstra:** modellfelt uten tilsvarende normativt Markdown-felt.
- **Ikke vurdert/utenfor endring:** gapet er synlig, men ble ikke endret i
  siste JSON-oppdatering etter instruks.

## Sammenligning

| Område | Markdown-fasit | Pydantic (`EPJ.py`) | JSON Schema | Vurdering |
|---|---|---|---|---|
| Administrative data | FNR, kommunenummer, fødselsdato, registreringsdato og stråleterapisenter ved innkomst; oppfølgingsmetadata og gjentatte demografifelt | `Admin` har record-ID, organisasjon, pasient-ID/type, postnummer og fylke. `Course` har sendingstidspunkt. Kommunenummer og fødselsdato er ikke i disse feltene. | `Pasientforlop.administrativt` har bare beskrivelse; ingen properties. Oppfølging har bare registreringsdato av de opplistede metadatafeltene. | **Gap i begge modeller.** JSON er ikke oppdatert her etter uttrykkelig avgrensning. Pydantic har delvis andre administrative begreper. |
| Vitale tegn | Vekt og høyde ved innkomst; vekt, høyde og måledato ved oppfølging | `Clinic` har vekt og høyde som `CodeValue`; ingen oppfølgingsmelding-/måledato-relasjon i den viste modellen | Innkomst har vekt/høyde; oppfølging har vekt/høyde og dato | JSON **samsvarer**. Pydantic dekker innkomstverdiene, men ikke oppfølgingskonteksten. |
| Sosialt | Seks felt: utdanning, arbeidsstatus, samlivsstatus, samlivsform og omsorgsansvar for barn/voksne, med definerte verdisett | `Clinic` har utdanning, sivilstand, arbeid og to omsorgsfelt; mangler samlivsform. Feltene er generiske `Code` uten enum i denne modellen. | Alle seks properties finnes under `innkomst_og_utredning.sosialt`, med fasitens kodeverdier. | JSON **samsvarer**. Pydantic er **delvis**. |
| Stimulantia | Røykestatus, pakkeår, røykfri tobakk, alkoholstatus og enheter per uke | `Clinic` har røyking, pakkeår, røykfri tobakk og alkohol med `Code`/`CodeValue`; ingen fasit-enums. | Alle fem feltene finnes; status bruker dokumenterte verdier og mengder er numeriske. | JSON **samsvarer** med feltnivået. Pydantic er **delvis**; statusverdisett er ikke kodet i modellen. |
| Bildediagnostikk | Modalitet, undersøkelsesnavn og dato | `Radiology` definerer dato, modalitet og resymé; `Clinic.radiology`-koblingen står i triple-quoted blokk | `bildediagnostiske_undersøkelser[]` har modalitet, navn og dato | JSON **samsvarer** med Markdown-feltene. Pydantic har tilsvarende klasse, men mangler aktiv kobling til `Clinic`. |
| Komorbiditet og tidligere kreft/behandling | Komorbiditet, tidligere kreftdiagnose/-dato og tidligere behandling/prosedyre med datoer | `Comorbidity`, `PrevCancer` og `PrevTreatment` er definerte klasser; alle tilhørende `Clinic`-collections står i triple-quoted blokk | Komorbiditet og tidligere kreft/behandling er strukturerte properties/arrayer | JSON **samsvarer** på feltnivå. Pydantic-definisjonene er **ikke aktivt koblet** til `Clinic`. |
| Primærdiagnose | Forløpstype, ICD-10-diagnose, fritekst-lokalisering/-side, klinisk bekreftelsestidspunkt, diagnosemetode, multifokalitet, multiple primærtumorer og morfologi | `Course` har forløpstype. `Clinic` har ICD-10-diagnose, multifokalitet og multiple primærtumorer med grunnlagsfelt. Mangler eksplisitt metode, bekreftelsestidspunkt og morfologisk diagnose. | Feltene finnes, inkludert metode-enum, bekreftelsestidspunkt, multifokalitet, multiple primærtumorer og morfologi. Side er fritekst, men lokalisering er `Code`-objekt, ikke fasitens string. | JSON **delvis**: lokaliseringstypen avviker fra Markdown. Pydantic er **delvis** og har grunnlagsfelter som ikke er definert i Markdown. |
| Staging/TNM | Klinisk og patologisk T/N/M, residiv, TNM-versjon og annen klassifiseringstype/resultat med spesifiserte verdier | `Clinic` har c/p T/N/M og residiv, klinisk stadium og annen klassifisering. `cln_other_method` har fasitens typeverdier i `field_with_meta(values=...)`; dette dokumenterer valgene, men validerer dem ikke som enum. Mangler TNM-versjon. | `staging` har separate c/p T/N/M-enums, residiv, TNM-versjon og annen klassifisering med samme typeverdier og property `resultat`. `x-llm-hjelp.staging_type_resultat` gir veiledende resultater og kobler hver type til relevante `CodeForlopstype`-verdier; dette er kontekstuell hjelp, ikke valideringsregel. | JSON **samsvarer** med Markdown-feltene og har nå type-/forløpskontekst for LLM-uttrekk. Pydantic er **delvis**: mangler TNM-versjon og har ekstra `cln_ctnm_stage`, som ikke finnes i Markdown-tabellen. |
| Funksjonsstatus ved utredning | ECOG 0–5 og CFS 1–9 | `Clinic` har ECOG og Karnofsky; CFS mangler. | `funksjonsstatus` har ECOG 0–5 og CFS 1–9. | JSON **samsvarer**. Pydantic mangler CFS og har Karnofsky som **ekstra** felt. |
| Funksjonsstatus ved oppfølging | ECOG 0–5 og CFS 1–9 per oppfølgingsmelding | Ingen egen aktiv oppfølgingsmodell eller funksjonsstatus-relasjon funnet. | `Oppfolgingsmelding.funksjonsstatus` har ECOG/CFS. | JSON **samsvarer**. Pydantic **mangler** oppfølgingsstrukturen. |
| Prøvemateriale og biomarkører | Prøve-ID, dato, prøvetakingsmetode, materialtype, analysenavn/-verdi, målingstype og målingsverdi; flere av disse er angitt som fritekst | `LabSample` og `LabTest` er definert, men `lab_samples`/`lab_tests`-koblingene i `Clinic` er kommentert ut. Metode og analysenavn er `Code`, resultat er `CodeValueBoth`; separat målingstype mangler. | `biomarkører[]` har prøve- og analysefelter, materialtype-enum og målt resultat via `CodeValueBoth`. Metode og analysenavn er `Code`, og målingstype er ikke egen property. | JSON **delvis**: felt finnes, men metode/analysenavn/resultatstruktur avviker fra fasitens friteksttype, og målingstype mangler som egen property. Pydantic har klasser, men relasjonene er ikke aktive og målingstype mangler. |
| Metastaser | Lymfeknute/fjernmetastase, metode, lokalisering og side; metodeverdisett uten PET som egen verdi | `Mets`, `LymphMets` og `MetsMethod` er definert, men collection-feltene i `Clinic` er kommentert ut. Metode er generisk `Code`. | Strukturerte metastaseobjekter. Metode-enum følger Markdown; kroppsside bruker fasitens kodeverdier. | JSON **samsvarer** på feltnivå. Pydantic-definisjonene er **ikke aktivt koblet** til `Clinic`. |
| Kroppsside | Primærtumorens side er fritekst; metastaseside har enumverdier | `AnatomyFreeText` har fritekstside, mens `Anatomy`, `Mets` og `LymphMets` har `Code`-side. Collection-koblingene er kommentert ut. | Primærdiagnose bruker fritekst. Metastaser bruker kodeverdisett. | JSON **samsvarer** med skillet i Markdown. Pydantic har begge typer, men samlingskoblinger er inaktive. |
| Sykdomsstatus ved oppfølging | Status, fjernmetastase, annet, datagrunnlag, metode/fritekst og dato | Ingen egen oppfølgings-/sykdomsstatusklasse funnet i `EPJ.py`. | Feltene finnes i `Oppfolgingsmelding.sykdomsstatus`; status- og grunnlags-enums følger Markdown. | JSON **samsvarer**. Pydantic **mangler** oppfølgingsstatusmodellen. |
| Baseline og oppfølgingsbivirkninger | CTCAE-term og grad ved baseline; tilsvarende bivirkninger ved oppfølging | `Adverse` har term, grad og baseline-flag, men ingen aktiv collection-kobling fra `Clinic`. | Baseline-scoringer og oppfølgingsscoringer er separate arrayer. | JSON **samsvarer** semantisk. Pydantic har datafeltene, men aktiv relasjon mangler. |
| Kliniske studier | Studienavn i tabellen; status er nevnt som foreslått tilleggsfelt i kategoribeskrivelsen | `Studies` har navn, kommentar og kontaktperson; `Course.studies` er aktiv collection. Status mangler. | Studieobjekt har navn og status med de foreslåtte statusverdiene. | JSON er **utvidet** utover de konkrete tabellkolonnene, men følger tilleggsforslaget i Markdown-beskrivelsen. Pydantic mangler status. Gjør status normativ i Markdown-tabellen hvis den skal være del av stabil kontrakt. |
| Behandlingsoppsummering | MDT-intensjon/-kategori, kirurgi, medikamentell behandling og stråleterapi med tilhørende felter | `TreatmentSummary`, `TreatmentSurgery`, `TreatmentMedicine` og `TreatmentRT` finnes. Underobjekt-collections i `TreatmentSummary` står i triple-quoted blokk og er ikke aktive. | Episoder med nested kirurgi-, medikament- og RT-objekter. Behandlingskategori har nå fasitens sju kombinasjoner. | JSON **samsvarer** strukturelt med Markdown. Pydantic-klasser finnes, men nesting/relasjoner er **ikke aktive**; feltene kan derfor ikke traverseres som deklarerte collections. |

## Avvik som ble rettet i JSON

Siste JSON-endring lukket disse tidligere funnene:

- Sosiale properties og verdisett.
- Stagingfelter og separate kliniske/patologiske TNM-verdisett.
- ECOG/CFS ved utredning og oppfølging.
- Bekreftelsestidspunkt, multifokalitet og multiple primærtumorer.
- Stimulantiafelter og primærdiagnosemetode-enum.
- Materialtype-enum, sykdomsstatusens verdisett, kirurgisk kategori og
  metastaseutredningsmetoder.
- Fritekst for primærtumorens kroppsside og enum-kroppsside for metastaser.
- Studie-statusens foreslåtte statusverdier.
- Staging-hjelpestruktur med veiledende resultater og relevante forløpstyper
  fra `CodeForlopstype`; dette hjelper LLM-en med kontekst, men endrer ikke
  `resultat` fra fritekst eller gjør typekoblingen til en valideringsregel.
- Eksempelobjektets stagingdel er oppdatert til gjeldende c/p-TNM-felter og
  `annen_klassifisering.type`/`resultat`-struktur.

Administrative data er ikke endret. JSON har fortsatt ikke de maskinlesbare
administrative properties som Markdown beskriver.

## Viktigste gjenværende tiltak

1. Avklar om administrative data skal være del av JSON-konsumentens kontrakt;
   hvis ja, legg dem inn senere uten å utlede dem fra beskrivelser.
2. Bestem om `målingstype` skal være en egen biomarkør-property. Den finnes i
   Markdown, men ikke i dagens JSON eller Pydantic LabTest.
3. Hvis studie-status er del av kontrakten, flytt status og verdisettet fra
   Markdown-kategoribeskrivelsens forslag til den faktiske kliniske tabellen.
4. Avklar om Pydantic skal være kjørbar parallelmodell for samme innhold. I så
   fall må CFS, diagnosemetode/-dato/-morfologi, TNM-versjon og oppfølgingsdata
   modelleres; kommenterte collection-felter må erstattes med aktive felt hvis
   de skal inngå i Pydantic-validering.
5. Avklar ekstra Pydantic-felter (`Karnofsky`, klinisk stadium,
   multifokalitets-/multiple-primærgrunnlag) mot Markdown: enten dokumenter dem
   som del av klinisk kontrakt eller marker dem tydelig som interne/legacy.
6. Legg til en paritetstest som sammenligner dokumenterte felt og verdisett
   mot JSON og Pydantic hver for seg. Testen må skille aktive Pydantic-felt
   fra tekst i docstrings/triple-quoted uttrykk.

## Avgrensning

Dette er en strukturell og semantisk sammenligning av Markdown-tabellene,
Pydantic-deklarasjonene i `EPJ.py` og properties/verdisett i
`clinical_journal_llm_schema.json`. `clinical_datamodel.md` er fasit for
JSON-konsumentprosjektet. Analysen validerer ikke terminologikoder mot eksterne
kodeverk og gjenåpner ikke O3-sammenligningen i [O3_gap_analysis.md](O3_gap_analysis.md).