## Innholdsfortegnelse

Nr.        | Tema                                                    | Fullført                 | Hvem?
-----------|---------------------------------------------------------|--------------------------|-------
[ 1](#k1)  | Kommunikasjon                                           | <ul><li>- [x] </li></ul> | Arild
[ 2](#t2)  | Testing                                                 | <ul><li>- [x] </li></ul> | Vetle
[ 3](#p3)  | Prosjektmetodikk                                        | <ul><li>- [ ] </li></ul> | Vetle
[ 4](#v4)  | Versjonskontroll                                        | <ul><li>- [x] </li></ul> | Vetle/Vabø
[ 5](#s5)  | Spesifisering og krav                                   | <ul><li>- [ ] </li></ul> | Mathias
[ 6](#p6)  | Planlegging/MVP                                         | <ul><li>- [x] </li></ul> | André 
[ 7](#r7)  | Realisere et krav, akseptansekriterier og Intro til UML | <ul><li>- [x] </li></ul> | Lars
[ 8](#r8)  | Refaktorering                                           | <ul><li>- [x] </li></ul> | Mathias
[ 9](#l9)  | Logging                                                 | <ul><li>- [ ] </li></ul> | Lars
[10](#i10) | Introduksjon til Design og UX                           | <ul><li>- [x] </li></ul> | André 
[11](#b11) | Build/deploy/arkitektur                                 | <ul><li>- [ ] </li></ul> | Mathias
[12](#k12) | Kodekvalitet/SRP                                        | <ul><li>- [ ] </li></ul> |
[13](#p13) | Personvern/etikk                                        | <ul><li>- [ ] </li></ul> |
[14](#d14) | Designmønstre                                           | <ul><li>- [x] </li></ul> | Lars
[15](#l15) | Lovverk, åndsverk og lisenser                           | <ul><li>- [ ] </li></ul> |
[16](#s16) | Sikkerhet og brukbarhet                                 | <ul><li>- [ ] </li></ul> |
[17](#s17) | Spørsmål og svar fra tidligere eksamener                | <ul><li>- [ ] </li></ul> |
[18](#o18) | Ordbok                                                  | <ul><li>- [ ] </li></ul> |

---

<a name="k1"></a>
## 1. Kommunikasjon
Vellykket kommunikasjon er tilfellet når:
- Meldingen betyr det samme for mottaker og avsender
- Meldingen er nyttig for mottakeren

### Kroppsspråk
Eksempler hvordan kroppsspråk kan brukes til å forbedre kommunikasjon og samarbeid:

- Utrykke avslappethet ved å senke skuldre, være blid og åpen for kommunikasjon
- Øyekontakt (tillit), ansiktsmimikk
- Ikke stå over noen andre, prøv å være på samme høydenivå, eksempelvis ved å sette seg ned
- Ikke invader andres personlige område
- Ikke vær bakoverlent med kryssede armer/ben (antyder negativitet)
- Vær fremoverlent (antyder interesse)

### Respekt
- for andres tid
- for andres oppmerksomhet
- alle blir frustrerte over ting uten nytteverdi, vær kritisk til hvem som blir
  inkludert
- tilstrekkelig mengde informasjon: nok til å forstå, ikke mer enn nødvendig
- alle er travle
- for andres forståelse
- for andres mangel på forståelse

### Issue tracking
- Viktig prosjektorganiseringsverktøy
- Eksempler: Github Project board, Trello, Jira osv.
- Kan også være fysisk: tavle med lapper
- Formelt, brukes av både team og kunder/brukere
- Inneholder: hvilke arbeidsoppgaver finnes?
- Inneholder: Hva er status på arbeidsoppgaver?
- Inneholder: Hvem jobber med hva?
- Inneholder: Kommentarer på pågående oppgaver
- Inneholder: Historie på kommunikasjon og valg som blir tatt på oppgaver

### Par-programmering
 - Lag et arbeidsmiljø som tilrettelegger for begge parter (like my plass etc)
 - Interkasjoner som gjør samarbeidet lettere. (Hei hvordan har du det og lignende piss)
 - Dette fører til regelmessig feedback.
 - Vi har to roller: driver og navigator
 - Driver er den som styrer tastur og mus, med andre ord den som koder
 - Navigator er den som ser på koden, stiller kritiske spørsmål og ser på hvordan koden vil passe inn i det større bildet (prosjektet)
 - Viktig å bytte roller ofte, slik at begge er likestilt og man oppnår flere perspektiv

---

<a name="t2"></a>
## 2. Testing
### TDD (Test Drevet Utvikling)
Tester skrives først, før det finnes noe annen kode. Koden skrives for å få testene til å passere, og hver gang man får syntaksfeil (klasse som mangler etc.) kan man implementere det som mangler. Når koden kompilerer vil testen feile og man kan begynne å implementere forretningslogikken.

Et annet viktig prinsipp er at det ikke skal skrives mer kode en det som krever for å få testen til å bli grønn

Når testene passerer kan man begynne å refaktorere for å forbedre koden.

Fokus på testing gjør koden mer testbar og uavhengig (mindre rigid kode). Dette gjør det lettere å gjøre endringer i koden over tid.

Det er viktig at kvaliteten på testene er høy slik at testene ikke hindrer nødvendige endringer i koden

TDD følger denne rekkefølgen: Red (tester feiler) -> Grønn (tester passerer) -> Refaktorering (Øke kodekvalitet, lesbarhet etc.)

Tester skal følge denne formen: Arrange, act and assert.

Det finnes tre lover i TDD:
1. Det er ikke tillat å skrive mer på testen enn det som holder for at den skal feile. Compilation feil er også feil.
2. Det er ikke tillat å skrive **NOE** produksjons-kode som ikke gjør at en test passerer.
3. Det er ikke tillat å skrive **mer** produksjons-kode enn det som gjør at testen passerer.

I tillegg finnes det tre lover for å skape fremdrift i TDD:
1. Fake it: Returnér det som trengs. Det er bedre å ha noe som fungerer enn ingenting.
2. Obvious implementation: Hvis du er sikker på hva som skal til for at testens skal passere, skriv det!
3. Triangulation: Del opp problemet i mindre deler og løs disse.

### Type tester

**Enhetstester** tester spesifikke deler av systemet. De tester ofte funksjoner eller deler av funksjoner. De skal være raske ettersom de skal kjøres ofte.

**Integrasjonstester** tester spesifikke deler av systemet og at disse interagerer på riktig måte. Disse tar ofte lengre tid, og kjøres ikke like ofte som enhetstester.

**GUI-tester** tester elementer av GUI, enten manuelt eller automatisk. Disse kan teste at oppførselen er korrekt, feks at de rette elementene dukker opp når en knapp klikkes på.

**Mock-tester** tester funksjoner som interagerer med moduler eller eksterne API-er (ofte databaser). Disse brukes ved behov for å kontrollere ytre faktorer. Disse kan redusere mengden integrasjonstester.

**System-tester** tester helheten av systemet, i kontrast til integrasjonstester som tester koblingen mellom deler av systemet. Disse tester hele stacken - frontend, backend, forretningslogikk, persistance-layer osv.

**Ytelsetester** utforsker grensene til ytelsen av et system. Disse genererer reelle (eller enda større) last på et kjørende system. Disse brukes ofte sammen med analyseverktøy for å sjekke hvordan ulike moduler oppfører seg.

**Regresjonstester**. En regresjon er at noe som har virket tidligere, slutter å virke i senere tid. Disse tester at all den eksisterende funksjonaliteten fortsatt virker etter du har lagt på ny funksjonalitet.

**Akseptansetester** utføres ofte av en kunde med det formål å godkjenne eller underkjenne ny funksjonalitet, enten det er manuelt eller automatisk.

**Utforskende tester** handler om å utforske programvare, gjøres manuelt. Feks klikke på rare og uventede steder i brukergrensesnittet. Gjøres som oftest på system- eller integrasjonsnivå.

**Sikkerhetstesting og penetrasjonstesting** tester programvaren for å se om systemet tilfredstiller sikkerhetskrav. Disse er gjerne en kombinasjon av manuelle og automatiske.

**Hypotesetesting** brukes ofte for å teste matematiske funksjoner/komplekse scenario der du trenger tilfelidgheter/mye ulik input.

## Hva gjør testing for oss?
Tester er en form for dokumentasjon, den viser hvordan koden er ment til å brukes. De avslører også antagelser. Testkode er også kode, som krever samme type vedlikehold og omtanke som resten av prosjektet.

### Open-Closed Principle
Open-Closed Principle handler om at koden skal være åpen for utvidelser og stengt for modifikasjon. Når koden får nye funksjonaliteter, skal man ikke måtte endre koden som allerede eksisterer. Ideelt sett skal man kunne legge til ny kode og alt som eksisterte skal fungere som før

Praktisk sett bruker man Interfaces i open-closed principle for å forhindre modifikasjon av eksisterende kode selv om man legger til ny funksjonalitet.

---

<a name="p3"></a>
## 3. Prosjektmetodikk

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme. Vetle.

---

<a name="v4"></a>
## 4. Versjonskontroll
### Working directory
Working Directory er arbeidsområdet ditt lokalt på en disk der du har sjekket ut en gitt commit fra et repository.

### Staging area
Staging area er der git får oversikt over alle endringene som er gjort og som skal legges til i git. Basert på disse endringene beregner git en hash som er summen av endringene som gjøres. Når du gjør git add <filer> blir endringene i filene tatt med fra working directory til staging area. Når du så gjør git commit vil alle endringene som er lagt til i staging area legges til i ditt lokale repository, hvor alle endringene du har gjort også er lagt til.

### Fordeler med Versjonskontroll
Versjonskontroll gjør at du sporer endringene du har gjort. Du får oversikt over hvilke endringer som er gjort, når, og av hvem. Du får backup hvis du har arbeidet på ulike enheter, du er garantert at det er samme versjon av koden så lenge alle har samme commit. Lettere å dele kode. Lettere å eksperimentere fordi du kan kaste endringene og gå tilbake til “forrige savegave” (forrige punkt der du vet at koden virker). Reduserer risiko ved å gjøre endringer og øker tryggheten når man utvikler (gitt ryddig commit-historikk og regelmessige commits).

---

<a name="s5"></a>
## 5. Spesifisering og krav
Mathias

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="p6"></a>
## 6. Planlegging / MVP

### MVP

- Først introdusert av Eric Ries, Lean Startup
- Konsept som går ut på at utvikleren leverer en enkel versjon av produktet til kunden, slik at kunden kan teste og gi tilbakemelding til teamet.
- Bedre for kunden å teste produktet enn at kunden skal fortelle hvordan produktet skal være.
- Kan også skaffe inntjening tidligere
- Dette kan bidra til et bedre samarbeid, og et mer velutviklet produkt som kunden er fornøyd med.
- Skaffer viktig informasjon fra kunden s.a. utviklingen blir mer effektiv.
- Mest mulig læring for minst mulig jobb
- Har nok features til:
-validere det som skiller dette produktet fra andre
-tiltrekke seg noen første brukere
- prøve ut høy risikoelementer

---

<a name="r7"></a>
## 7. Realisere et krav
### Fra brukerhistorie til implementasjon
- Mer detaljering av problemet.
- Gå i dybden på noen brukerhistorier og gjøre dem om til noe som det går an å jobbe med.

### Behaviour Driven Development (BDD)

BDD er en agile utviklingsmetodikk som sentrerer seg rundt akseptansekriterier og bygger på Test Driven Development. Utviklingen er eksempeldrevet hvor vi finner avgrensninger og funksjonalitet i systemet ved hjelp av konkrete eksempler. Den oppfordrer til samarbeid mellom utviklere. BDD følger de samme prinsippene som TDD, men skiller seg ut i forhold til ønsket utfall/oppførsel av en enhet av programmet. Her er det forretningslogikken som sier hvilke kriterier den ønskede oppførselen skal være.

### Outside-in Development

Outside-in development skiller seg fra andre agile software development metoder i form av at fokuset ligger i å prioritere aksjonærene(shareholders). Teorien er at for å lage god software, må utviklerne ha en god forståelse av målene og motivasjonen til aksjonærene. Målet med metoden er å lage et forbruksvennlig produkt som møter eller overgår forventningene til klienten. Outside-in er ment til å supplere eksisterende software devlopment metoder.

### UML: visualisering av struktur og flyt

UML står for unified modelling language. Det er et visuelt språk for å vise flyt og relasjoner. Vanlige bruksområder der alle disse handler om oppførsel og modellering av oppførsel:
- Flyt gjennom program
- Oppgaverekkefølge
- Interaksjonsdesign

To eksempler på bruk av UML:
- Relasjon mellom klasser/moduler ([klassediagram](#klasse))
- Eksempler på objekter med verdier ([objektdiagram](#objekt))

Mer informasjon her:
- https://tallyfy.com/uml-diagram/
- https://www.smartdraw.com/uml-diagram/

<a name="klasse"></a>
### Klassediagram

- Inneholder klassenavn
- Lister viktige variabler/egenskaper ved klassen
- Lister viktige metoder
- Som oftest vises ikke alt
- Viser relasjon mellom to klasser vha linjer
- Hva er en relasjon?
- Annotasjoner på linjene definerer hvilken type relasjon to klasser har
- Tegn opp: en til en, en til mange, arv, interface

<a name="objekt"></a>
### Objektdiagram

- Representerer en tilstand på et gitt tidspunkt i applikasjonen
- Viser klasser som er instansiert til konkrete objekter
- Tegn inn hvilke verdier ulike felter i klassene har på det tidspunktet
- Brukes ofte for å forklare endringer i tilstand på ulike tidspunkt
- Viser relevante feltvariabler (de som er viktig for det man diskuterer)
- Viser ikke metodesignaturer

---

<a name="r8"></a>
## 8. Refaktorering
Mathias

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="l9"></a>
## 9. Logging

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="i10"></a>
## 10. Introduksjon til Design og UX

### UX (User Experience)

- Handler om å skape best mulig brukeropplevelse
- God brukeropplevelse: 
    - Useable
      - Må være designet til å være enkel å bruke og forstå
    - Useful
      - Må dekke alle behov og være brukbart for målgruppen
    - Desirable
      - Systemet bør være ønsket av brukeren, med bruk av bilder, identitet og merkevare
    - Accesible 
      - Tilrettelagt for brukere med spesielle behov (Bline, fargeblinde, høreselhemmede etc)
    - Credible
      - Brukerne må kunne stole på informasjonen i Systemet
    - Valuable
- Hva er viktig å legge vekt på?
    - Prosess, design og brukervennlighet
    - Skal ikke bare "se fint ut", må også fungere
- UX pyramiden [Link](https://marvelapp.com/wp-content/uploads/2017/03/1-yg6d6inNRg4dJAWBuVcNFQ.png)
    - Fokusere på det grunnleggende først
    - Handler om å gjøre prioriteringer innenfor gitte rammer, Tid, kostnad er ofte slik rammer. 
- Hva er viktig å huske på som UX designer?
    - Logisk for deg som utvikler (designer) er ikke nødvendigvis logisk for andre
    - Ikke anta hva bruker tenker og vil gjøre 
      - Vis heller løsningen til andre og få feedback
    - Viktig å huske på at UX kommer tidlig inn i utviklingsprosjektet
- UX briller: Typisk yrkesskade som rammer de som jobber med brukeropplevelse og design


### DX (Developer Experience)

- De trenger også en god brukeropplevelse når de jobber med utvikling, testing eller andre deler
- Hva definerer god DX?
  - Automatisering
    - Repetetive oppgaver
  - Arkitektur
    - Enkel vs kompleks oppsett og drifting
  - Kultur og prosess
    - Dekker behovet til utvikleren, samt at det skal være gøy å utvikle. 

### UX og etikk 

- Noen lager forvirrende design med vilje for å "forvirre brukeren"
- Dark patterns: 
  - Lage et system som endrer brukerens atferd 
  - Typiske lurespørsmål, skjulte kostnader, villedning, 
  - Eksempel:
    - I 2010 ble Amazon [anklaget](https://nrkbeta.no/2021/01/14/forbrukerradet-anklager-amazon-for-a-manipulere-brukere/) av forbrukerrådet for å gjøre det mest mulig vanskelig for brukeren å avslutte abonnomentet. 
    
  

---

<a name="b11"></a>
## 11. Build/deploy/arkitektur
Mathias

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="k12"></a>
## 12. Kodekvalitet/SRP

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="p13"></a>
## 13. Personvern/etikk

### Personvernforordningen
Personvernforordningen er et lovverk som skal regulere hvordan personopplysninger behandles, og privatpersoners rettigheter til egne personopplysninger i møte med alle som ønsker å bruke deres data.

Hensikten med Personvernforordningen er å sikre at personer skal ha kontroll på sine egne data, hva som finnes (samle inn) og hva informasjonen brukes til. Bedrifter skal ikke kunne selge videre personopplysninger uten at personen får vite og samtykker til det. Bedrifter skal tvinges til å opptre redelig og rettferdig, eksempelvis rundt samtykke. Det skal være like lett å trekke tilbake samtykke som at det er gitt, og det er krav til at personen skal vite at samtykke er gitt.

### GDPR
- Lovverket som regulerer personopplysninger i EU heter personvernforordningen
- General Data Protection Regulation
- EU/Europa ligger nok først i løypen her, andre steder er dette ikke kommet
  like langt
- California har nylig vedtatt en tilsvarende lovverk, California Consumer
  Privacy Act (CCPA)

GDRP Regulerer:
* Hva data kan brukes til (uten å hente inn samtykke)
* At data ikke kan brukes til noe annet enn originalt formål
* At data skal kunne slettes eller korrigeres
* Data skal kunne utleveres på et fornuftig format
* Samtykke skal kunne tas tilbake (like lett som det ble gitt)
* Samtykke skal bekreftes (personen skal vite at samtykke er gitt)
* Data skal ikke lagres lenger enn nødvendig, lagres og behandles sikkert
* Personvern skal være standardinnstillingen (opt-in heller enn opt-out)

---

<a name="d14"></a>
## 14. Designmønstre

### Stinkende/dårlig kode og SOLID:
Kode begynner å lukte ganske fort, sannsyneligvis etter 2-3 linjer. Prinsipper som gjør at kode stinker:
- Rigid (rigidity): Omfattende å endre koden
- Skjør (fragility): Uventede konsekvenser ved endringer av koden
- Immobil (immobility): Vanskelig å dele opp koden i mindre deler
- Viskøs(viscosity): Koden motsetter seg endring, det er krevende å følge
  designprinsipper

Dette kan fikses ved å følge prinsippet SOLID, enseste som er pensum er S som står for Single Responsibility Principle:

- Single Responsibility Principle: hver bit av koden har kun et ansvarsområde (dette gjelder på alt fra funksjons- til klasse, til pakkenivå). Skill abstraksjonsnivå og ulike ansvarsområder.

Vanskelig kode:
- Overkomplisert kode er like ille som rotete eller uleselig kode
- Unødig kompleksitet: designvalg som ikke gir noen reell fordel
- Unødig repetisjon: copy/paste, særlig hvis ikke *alt* er likt
- Ugjennomsiktig kode: det er vanskelig å forstå hva koden gjør, språket er for generelt, generaliseringen er tatt for langt (opacity)

Det har over tid utviklet seg løsninger på gjentakende og velkjente problemstillinger i form av designmønstre.
### Tre hovedtyper i designmønstre:
1. Opprettelsesmønstre (Creational design patterns)

Creational er designmønstre som omhandler hvordan vi oppretter eller
instansierer objekter. Den håndterer kontroll på hvor mange instanser det finnes av en klasse, hvordan skjule implementasjonsdetaljer for andre deler av koden (generalisering) og det å gjøre det enklere å jobbe med objekter med mange parametre.

2. Oppførselsmønstre (Behavioural design patterns)

Oppførselsmønstre omhandler hvordan vi håndterer oppførsel og kommunikasjon på et strukturelt nivå. Strukturere kode slik at oppførsel blir gjenbrukbart, eller skjermer resten av koden for detaljer i oppførsel. Handler ofte om hvordan objekter kommuniserer med hverandre.

3. Strukturelle mønstre (Structural design patterns)

I strukturelle mønstre er klasse- og objektkomposisjon er viktig, bruk av interface osv. Det handler også om kommunikasjon, men da i form av egenskaper og ikke oppførsel. Kan f.eks. være bruk av ulike eksterne API-er som skal oppføre seg som ett for resten av koden. skjerming av deler av koden (lage flaskehalser som alle må gjennom for å ha kontroll).

For mer informasjon om spesifikke prinsipper se linken:
https://sourcemaking.com/design_patterns

---

<a name="l15"></a>
## 15. Lovverk, åndsverk og lisenser

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="s16"></a>
## 16. Sikkerhet og brukbarhet

Må gjøres. Legg til ditt navn om du jobber med dette slik at vi ikke jobber med samme.

---

<a name="s17"></a>
## 17. Spørsmål og svar fra tidligere eksamener

Spørsmål om MVP 
1. Hva er hensikten?
- Tilbakemelding fra kundene, er de fornøyd? Hva gjøres videre? Hva bør endres?
- Skaffe en større oversikt over hva som må gjøres videre og hva som skal endres.
- Levere best mulig produkt
- Skaffe en bedre forståelse av kundenes ønske.
- Teste nye idéer
2. Hvordan oppgaver bør prioriteres
- Hva må settes opp? (Fra slidsa)
- Testmiljø og produksjonsmiljø
- Bygg/deploy- pipeline
- Avtaler om drift og støtte
3. Hva oppnår teamet?
- Bedre samarbeid mellom kunde og utviklere
- En mer fornøyd kunde
- Hvis hele business caset ditt er bygget opp rundt en feature, få testet den så tidlig som mulig slik at du kan justere kurs (hva betyr dette?)
- Tilbakemelding fra kundene:
- Hvordan bruker de systemet?
- Finner de riktige funksjoner?
- Godt UI design?
- Hva savner brukerne?
- Hvor mange skal bruke systemet?

---

<a name="o18"></a>
## 18. Ordbok

* MVP - Minimum Viable Product.
* Kråkesølv - Oppgave med tilsynelatende verdi, som egentlig ikke er viktig.
* Isfjell - Oppgave som er for stor og tar for lang tid.

---
