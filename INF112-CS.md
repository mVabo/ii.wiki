## Innholdsfortegnelse

Nr.        | Tema                                                    | Fullført                 | Hvem?
-----------|---------------------------------------------------------|--------------------------|-------
[ 1](#k1)  | Kommunikasjon                                           | <ul><li>- [x] </li></ul> | Arild
[ 2](#t2)  | Testing                                                 | <ul><li>- [x] </li></ul> | Vetle/Vabø
[ 3](#p3)  | Prosjektmetodikk                                        | <ul><li>- [x] </li></ul> | Vetle
[ 4](#v4)  | Versjonskontroll                                        | <ul><li>- [x] </li></ul> | Vabø
[ 5](#s5)  | Spesifisering og krav                                   | <ul><li>- [ ] </li></ul> | Mathias
[ 6](#p6)  | Planlegging/MVP                                         | <ul><li>- [x] </li></ul> | André 
[ 7](#r7)  | Realisere et krav, akseptansekriterier og Intro til UML | <ul><li>- [x] </li></ul> | Lars
[ 8](#r8)  | Refaktorering                                           | <ul><li>- [x] </li></ul> | Mathias
[ 9](#l9)  | Logging                                                 | <ul><li>- [x] </li></ul> | Lars
[10](#i10) | Introduksjon til Design og UX                           | <ul><li>- [x] </li></ul> | André 
[11](#b11) | Build/deploy/arkitektur                                 | <ul><li>- [ ] </li></ul> | Mathias
[12](#k12) | Kodekvalitet/SRP                                        | <ul><li>- [ ] </li></ul> | Arild
[13](#p13) | Personvern/etikk                                        | <ul><li>- [ ] </li></ul> | Arild
[14](#d14) | Designmønstre                                           | <ul><li>- [x] </li></ul> | Lars
[15](#l15) | Lovverk, åndsverk og lisenser                           | <ul><li>- [x] </li></ul> | Vetle
[16](#s16) | Sikkerhet og brukbarhet                                 | <ul><li>- [x] </li></ul> | André 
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

## Prosjektmetodikk

It-bransjen er en umoden bransje (vi regner fra 60-tallet), dette har konsekvenser som at utviklingen går veldig fort og vi vet enda ikke hva som virkelig fungerer (prosjekt-metodikker). Prosjekt- og arbeidsmetodikk handler om hvordan folk skal samarbeide. 

Et prosjekt har en livssyklus: Planlegging/utredning -> Implementasjon -> Forvaltning, som gjentar seg gjennom hele levetident il prosjektet. Et prosjekt er aldri helt ferdig (vedlikehold og forvaltning).

Verden er i hurtig og konstant endring, derfor trenger vi smidige prosjekt-metodikker som tar høyde for disse endringene fortløpende. De alle fleste (om ikke alle) prosjektmetodikker idag følger til varierende grad "Agile manifesto".

#### Agile Manifesto

Agile manifesto handler om hvordan vi vil jobbe, og om hva som egentlig er viktig i et utviklingsprosjekt. Denne inneholder 4 punkter (eller regler) om hvordan utvikling bør foregå:

1. Individuals and interactions over processes and tools
En person i et prosjektteam er ikke en ressurs, denne personen har en unik kompetanser, bakgrunn, kontekst og synspunkter. Stor kostand involvert i å bytte ut et team-medlem. 

2. Working software over comprehensive documentation. 
Tidligere kunne software bli levert med enorme avhandlinger av dokumentasjon. Problemet er at dokumentasjonen lyver ofte, særlig hvis det er mye av det. Nå er vi mer kritisk til hva som skal inngå i dokumentasjonen, og vi skal ikke bruke mer tid på å skrive dokumentasjon enn kode. Hvis løsingen/koden krever dokumentasjon for å være brukbar, er det mest sannsynlig et symptom på et annet problem. 

3. Customer collaboration over contract negotiation
Best resultat ved hyppig dokumentasjon med kunden. Kontraktene burde heller si noe om hvordan samarbeiud skal foregå og rammene, men ikke hva som skal lages (i mer enn veldig overordnede former.)

4. Responding to change over following a plan
Vi vet at verden endrer seg, derfor kan vi ikke planlegge over lengre tid. Ved tett kontakt med kunden kan vi oppdage feil fortløpende og rette opp i eventuelle feil, eller endre planen. 

## Prosjektmetodikker

Prosjekt-metodikker er en samling av ulike teknikker for få prosjekter til å fungere bedre. De første metodikkene involverte strengere regler, med mange roller og aktiviteter, senere metodikker har mindre føringer. Nå er de aller fleste metodikker smidige og følger Agile Manifesto. Felles for disse er noen viktige punkter:

 - Ikke planlegge altfor langt frem i tid.
 - Lage de viktigste tingene først. Dette gir et brukbart system raskere, derav raskere feedback.
 - Prøve å ikke gjøre for mye på en gang
 - Alle i teamet skal være i samme båt
 - Lære av det som allerede er gjort
 - Jevnlig tilbakemelding!


### Extreme Programming (XP)

Extreme Programming eller XP regnes som en rigid arbeidsmetodikk og handler i stor grad om aktivitetene som skal til for å få et prosjekt til å bli vellykket. Dette er daglige aktiviteter som teammedlemmer utfører for å høyne kvaliteten på prosjektleveranser og arbeidsmiljøet. Noen av de vanligste er; testdrevet utvikling (TDD), parprogrammering, kodekvalitetsprinsipper, Continous Integration (CI), akseptansetester etc. Første aktivitet i XP er vanligvis en planleggingsfase hvor målet er å få ned historier (gjøremål) som er viktigst. Dette hovedsaklig for å få en oversikt over overordnede mål. Denne aktiviteten gjentas hver 2. til 3. måned (også kalt release). Så startes en **iterasjon** i XP, hvor oppgavene fra første fase brytes ned i mindre oppdager som skal ferdigstilles på 2-3 uker. Etterhvert kan man justere farten (hvor mange oppgaver i en iterasjon) etter hvor lang tid teamet bruker på hver oppgave. Sentralt i XP er feedback-loopen, på flere nivåer. 
Vi får **umiddelbar** feedback fra parprogrammering eller TDD. 
Vi får **daglig** feedback fra standup eller fordeling av hvem som jobber med hvem. 
Vi får **ukentlig** feedback gjennom akseptansetester.
Vi får feedback hver **2. til 3. uke** etter hver iterasjon og planning av neste iterasjon.
Annet viktig punkt med XP er at ingen oppgaver skal inn i en påbegynt iterasjon. XP har vanligvis roller slik som programmerer, tester, coach osv. Coach er den som har oversikt på teamet og sørger for at alle klarer å levere så bra som mulig.

### Scrum

Scrum fokuserer mindre på aktiviteter (som pargrammering, TDD) og er derfor mindre rigid enn XP. Derimot har den et likt tidsperspektiv som XP, en iterasjon i XP kalles en sprint i Scrum. Denne sprinten varer vanligvis i 2-4 uker. Sprinten starter med en planlegging av hva som skal inngå i sprinten. Etter sprinten, utføres en retrospektiv hvor man ser tilbake på hva som funket/ikke funket. Det finnes ingen regler for hvordan team-medlemmer jobber sammen eller organiserer seg, det finnes derimot en begrensning på arbeidet i en sprint/iterasjon. Det er ikke lov å legge inn flere oppgaver enn det som kan løses i en sprint og det er ikke lov å legge inn nye oppgaver i en påbegynt sprint. Rollene i Scrum er vanligvis produkteier (utenfor team), scrum master, utvikler osv. Scrum master har ansvar for at prosjekt-metodikken følges og utføres riktig. 

### Kanban

Kanban er den minst rigide av disse prosjekt-metodikkene og den som setter minst begrensninger. I motsetning til XP og Scrum, har vi ingen iterasjon eller sprint, det handler om kontinuerlig flyt. Til enhver tid vil det være oppgaver i alle deler av prosjekttavlen og teamet avgjør når det er behov for å planlegge mer arbeid. På grunn av dette setter Kanban større krav til disiplin, men tillater samtidig endriger når det er nødvendig. Den enest reelle begrensningen i Knaban er antall oppgaver som kan utføres samtidig.Dette fordi kontekstbytte er kostbart! Antallet er noe teamet blir enige om. 

Vi avslutter med noen viktige punkter om prosjekt-metodikker:
1. Målet er rask feedback. Derfor vil vi begrense arbeidsmengene til enhver tid og så prioritere på nytt etter feedback.
2. Vi må kunne nedre kurs ved behov. Lær av fortiden og feedback.
3. Levere verdi kontinuerlig. Ved å levere hurtig, får kunden verdi raskt.

Illustrasjon av Scrum vs Kanban

![Scrum Vs Kanban](https://i.imgur.com/P4iK28n.png)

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

Logging er en lagret liste av hendelser sortert på tid. Den inneholder:
- Tidspunkt
- Hva
- Hvem
- Resultat

Det er analyse av logger som avdekker innbrudd, som f.eks. det hos Equifax. Her ble informasjonen(også personlig identifiserende informasjon(PII)) til 150 millioner amerikanere og 15 millioner briter sendt på avveie. Logging er data for andre brukere enn primærbrukrne av et system. Dette kan være trafikkhistorikk, bruksmønstre eller overvåkning(oppdage at ting som ikke burde skjedd har skjedd). Logging har evnen til å hente ut informasjon for å svare på spørsmål vi ikke vet enda.

SLF4J - Simple Logging Facade for Java er et standardisert grensesnitt for logging i Java.

**Hva skal logges?**
- Vesentlige hendelser. Kan være opprettelse av bruker, sletting av bruker, logget på, logget av
- Uventede hendelser. Kan være exeptions, try/catch
- Kontakt med verden utenfor

**Hva skal ikke logges?**
- Store binære datastrømmer
- Informasjon dekket av GDPR
- PCI-DSS - Payment Card Industry Data Security Standard
- Personlig indentifiserbar informasjon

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

### Hva er kodekvalitet?

Kodekvalitet er forskjellige ting i forksjellige domener.
Eksempler på domener:
- Nettverk eller operativsystemer med C-programmering
- High-performance computing
- Hardware-spesifikasjoner (VHDL)
- Applikasjonsutvikling (Java)
Domener vil ha forskjellige krav, og kodekvalitet innenfor disse domenene vil derfor bety forskjellige ting. Det viktigste er at koden er lesbar for andre innenfor samme domene. Likevel vil en mer generell lesbarhet være et universelt krav, som vil gjelde på tvers av alle domener.

Kode man skriver skal leses og forstås av mennesker. Mennesker er begrenset, og kan ikke holde mer enn 3-7 ting i hjernen samtidig. Verden endrer seg, og det gjør de fleste andre ting også. Derfor må man ta hensyn og ha et fremoverrettet tankesett med tanke på både funksjonalitet og utforming av kode.

### Hvordan kan man forbedre kodekvalitet?

- Abstraksjon
- Principle of Least Astonishment (PLA)
- Kommentarer
- Keep It Simple Smart Person (KISS)
- Navngivning
- Don't Repeat Yourself
- Reduce side effects
- Single Responsibility Principle (SRP)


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

## Lovverk, åndsverk og lisenser

### Hva er opphavsrett?
- "Eneretten som skaperen av et verk får til å fremstille eksemplarer, og gjøre det tilgjengelig for allmenheten.
- Et verk er et uttrykk for original og individuell skapende åndsinnsats
- En rett som oppstår i det verket er skapt.
- Uten krav registrering
Retten er tidsbegrenset
- I Norge, reguleres dette av Åndverksloven
- Datamaskinprogrammer går under åndsverkloven

### To forutsetninger for beskyttelse
1. Åndsverket må være skapt av personer
2. Verket må ha preg av noe (nytt og) originalt, og være uttrykk for en individuelt skapende åndsinnsats

### Hva vernes av opphavsretten?
- Gjelder ikke bare uttrykket i opprinnelig form, men også i "endret skikkelse, i oversettelse eller bearbeidelse."
- Gjelder ikke generiske ideer, teknikker, metoder eller lignende som ligger bak
- Fungerer i hovedssak som ettligningsvern
- Gir innehaver av opphavsretten
    - Rett til å avgjøre om og hvordan et verk skal kunne benyttes
    - Rett til å avgjøre hvem som skulle få adgang til å utnytte verket
    - Rett til å bestemme vilkår for bruk. f.eks om det skal betales

### Fair use
- "Fair use" er et prinsipp fra US-opphavsrett
- Gir anledning til å bruke verket uten tillatelse fra den som har opphavsrett
- Et begrep vi ikke har i Norge, men som likevel er dekket under åndverksloven
- Sitatrett, kopiering for privat bruk, eller lån fra bibliotek er eksempler på dette

### En kort historie om fri programvare og åpen kildekode

#### 1950-60 årene
- Hardware, OS og kompilatorer leveres stort sett sammen med kildekode.
- Programmet gjøres tilgjengelig for andre under "public domain"
- 1953 - A-2 releases som første eksempel av fri programvare. Alle kunder fikk kildekode, og ble oppfordret til å sende forbedringer tilbake til UNIVAC
- IBM stormaskin ble solgt med kildekode inkludert
SHARE og DECUS brukergrupper som fasiliterer deling av kildekode og programmer
- 1959 SHARE OS blir released for IBM 704

#### 1960-70 årene
- 1969 (nice :) ) ARPANET
- 60-70 årene begynner en programvareindustri å oppstå
- Konkurranse mellom leverandører av programvare
- AT&T dsitribuerer tidlige UNIX versjoner, gratis. (Fra 80-tallet og utover selges disse under kommersielle lisenser.)
- 1974 - Programvare omfattes av copyright i USA for første gang
- Flere og flere selskaper går over til å ikke distribuere kildekode.
- 1978 TeX, releases av Donald Knuth som fri programvare

#### Fri programvare - Én side av 80-tallet 
- 1983 Apple Computer Inc, v. Franklin Computer Corp. for første gang i US rettsystem. OS kan beskyttes av copyright (dom i 1988)
- 1983 RMS oppretter GNU prosjektet
- 1985 Free Software Foundation (FSF)
- 1989 GNU General Public License v1
- Linux
    - Første versjon releases i 1991
    - Blir i 1992, re-lisensiert under GPL v2
    - Siste brikken i Richard Stallmans GNU prosjekt er på plass

### Open source

- 1999 Gir Eric S. Raymond ut en bok "The Catheadral and the Bazaar" som omhandler to type open source modeller
    - The Catheadral model: Kildekode alltid tilgjengelig for brukere ved release, men utvikles av en "lukket" gruppe (feks GNU, Emacs, GCC)
    - The Bazaar model: "Linux-modellen", produktet utvikles offentlig kontinuerlig over Internet (den verdensomspennende interwebben)


### Angrep på fri programvare

Angrep på linux:
- SCO proprietær UNIX leverandør saksøker IBM for brudd på opphavesrett
- Taper saken i ulike instanser og går konkurs

Angrep på FSF/GPL


### FOSS lisenser

Hva er fri programvare?

Fri programvare referer til brukernes frihet ti å kjøre, kopiere, distribuere, studere, forandre på og forbedre programvaren/ Mer presist referer det til fire typer frihet, for brukerne av programvaren:

0. Friheten til å kjøre programmet som du ønsker, uansett hensikt
1. Friheten til å studere hvordan programmet virker, og tilpasse det til dinebehov
2. Friheten til å redistribuere kopier så du kan hjelpe din neste
3. Friheten til å forbedre programmet, og gi det ut med dine forbedringer til offentlig eie, slik at hele samfunnet kan få utbytte.


### Copyleft

"Copyleft is a general method for making a program (or other work) free, and requiring all modified and extended versions of the program ot be free as well"


### Permissive lisenser

Lisenser med færre restriksjoner på hvordan programvaren kan distribueres. Feks MIT License.

"Do whatever you want, Use at your own risk, Acknowledge me"

---

<a name="s16"></a>
## 16. Sikkerhet og brukbarhet

### Hva er sikkerhet?

- Beskyttelse av verdier mot skade

- Konfidensialitet
- Integritet
- Tilgjengelighet 

### Identitet 
- Hvem er du?
  - Ikke alltid fysisk identitet
  - Man kan ha mange identiteter
- Hva har du lov til?
  - Nå og i fremtiden
  - Begrenset tilgang til systemet
    - Bruker: Bruke Systemet
    - Admin: Endre/ jobbe med systemet
  - Har lov til å be om flere tilganger

Autentisering: 
- Prosess for å sjekke om personen (eller enhet) som ber om tilgang er riktig identitet. 
  - Passord og brukernavn
  - To-faktor autentisering (MFA: Multi Faktor Autentisering) 
  - Biometrics
    - Fingerprint
    - Ansiktgjenkjenning

**MFA** 
- Multifaktor, bruk mer enn en type
  - Ting du vet (kunnskap): Passord, pin, otp
  - Ting du har (besittelse): Bankkort, nøkkel, minnepinne
  - Ting du er (inherence): biologi: fingerprint, ansiktgjenkjenning
  - Sted du er: Nettverk, GPS 


Eksempel:
- Uttak av minibank: Krever bankkort (besittelse) og pin-kode (kunnskap)

**Out of band**
(må finne litt mer om dette) 
- Fysisk kontakt
- Telenett
- posten
- andre nettverk 

### Risikovurdering

- En trussel som utnytter en sårbarhet fører til trusselscenario, det utløser risiko som skader verdi 

Hvordan vurdere risiko:
- Risikomatrise (Sannsynlighet og konsekvens)
- Se slide 24/25 på forelesningen for illustrasjoner. 

Hvilke verdier finnes?
- Penger, informasjon, omdømme, fysiske verdier, mennesker etc 

Hvilke trusler finnes?
- Målrettet angrep, forretningsspionasje, hacking, utpressere

**OWASP** 
- Open source rammeverk 
- [Top 10](https://www.cloudflare.com/learning/security/threats/owasp-top-10/)
- Gir råd om sikkerhet 

### Angrep 
- Injections 
  - XXS
  - SQL Injections
  - Inputs 

### Hvordan unngå angrep?
- Ikke eksponer mer data enn nødvendig 
- Kjente feil er en meget vanlig angrepsfaktor
- Feilmeldinger
- Sårbarheter i databaser må sikres 

### Security by obscurity 
- Ha et system på passordene
- Sekvensielle passord 
- Hardkodede passord 
- Data som er lagret på et obskurt sted (lite kjent, vanskelig å forstå, ubetydelig)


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
