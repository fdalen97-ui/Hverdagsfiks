# Produktledelse: produktrisiko og empowered teams

Sist oppdatert: 2026-12-01

Notater fra sammendrag av Marty Cagans to bøker: *Inspired: How to Create Tech Products Customers Love* og *Empowered*.

Kjernen: de fleste ideer virker ikke slik man tror. Finn ut av det før det bygges, og la teamet som eier problemet finne løsningen.

## De fire produktrisikoene

| Risiko | Spørsmålet | Eies av | Testes med |
|---|---|---|---|
| **Verdi** (value) | Vil kundene faktisk ha dette? Vil de kjøpe det eller velge å bruke det? | Produktleder | Kundeintervjuer, etterspørselstest, A/B-test |
| **Brukbarhet** (usability) | Skjønner brukerne hvordan de skal bruke det? | Designer | Brukertest med prototype |
| **Gjennomførbarhet** (feasibility) | Kan vi bygge det med teknologien, kompetansen og tiden vi har? | Tech lead og utviklerne | Teknisk prototype |
| **Forretning** (business viability) | Fungerer det for forretningen: forretningsmodell, juss, marginer, salg, support? | Produktleder | Gjennomgang med juss, økonomi, salg og andre interessenter |

Alle fire skal være avklart før teamet bruker tid på å bygge ordentlig. Én ubesvart risiko er nok til at produktet feiler.

## Verdi: bygg de riktige tingene

- Mange ting feiler når de bygges. Cagans to ubehagelige sannheter: minst halvparten av ideene virker ikke, og de som virker trenger flere runder før de gir verdi.
- Derfor prototype. En prototype skal gi svar raskt og billig, ikke være et halvferdig produkt.
- Målet er å finne sannheten, ikke å få rett.
- Test hele tiden. Amazon, Google og Netflix kjører eksperimenter kontinuerlig.
- Forstå brukeratferd og brukeropplevelse løpende. Se på hva folk faktisk gjør, ikke bare hva de sier.

### Prototyper i *Inspired*

| Type | Svarer på |
|---|---|
| Brukerprototype (klikkbar skisse) | Brukbarhet, og et første inntrykk av verdi |
| Teknisk prototype | Gjennomførbarhet: går dette an å bygge? |
| Live-data-prototype | Verdi: bruker ekte kunder dette med ekte data? |
| Hybrid | Kombinasjon, for eksempel ekte forside med manuelt arbeid bak |

## Empowered product teams

Teamet får et problem å løse, ikke en liste med funksjoner å bygge.

Eksempel: «Vi må redusere onboarding-tiden fra 3 til 2 dager.» Hvordan det løses er teamets ansvar.

| | Feature team | Empowered team |
|---|---|---|
| Får | Veikart med funksjoner | Et problem og et mål |
| Måles på | Leveranser (output) | Resultat (outcome) |
| Ansvar | Levere det som ble bestilt | Finne en løsning som virker |
| Ledelsens rolle | Bestemme løsningen | Gi kontekst, mål og coaching |

Ownership: teamet eier både løsningen og resultatet. Uten ansvar for resultatet blir det bare en bestilling med penere navn.

## Retning: mission, visjon, strategi og mål

Produktlederens jobb er å sette retning og gi kontekst, ikke å bestemme løsningen. Teamet kan bare ta eierskap til et problem når de vet hvorfor det er viktig.

| Nivå | Spørsmålet | Kjennetegn |
|---|---|---|
| **Mission** | Hvorfor finnes vi? Hva er målet vårt? | Kort, varig og lett å huske |
| **Visjon** | Hvordan ser det ut i fremtiden når vi har lykkes? | En historie om fremtiden som folk vil være med på |
| **Strategi** | Hvordan kommer vi dit? | Valg og rekkefølge: hva gjør vi først, og hva lar vi ligge |
| **Mål (OKR)** | Hva skal dette teamet oppnå nå? | Målbart resultat, vanligvis per kvartal |

- Mission og visjon handler om historien. Uten en god historie blir målene bare tall.
- Strategi handler også om når: få ting om gangen, i riktig rekkefølge.
- Strategien sier hva som skal løses. Metodikken (prototyping og testing, se over) er hvordan teamet jobber seg frem til løsningen.

### OKR: Objectives and Key Results

- **Objective:** hva vi vil oppnå, formulert som et problem å løse.
- **Key results:** hvordan vi ser at vi har lykkes. Målbart, og et resultat, ikke en aktivitet.

Eksempel for onboarding-teamet:

| | |
|---|---|
| Objective | Nye kunder kommer raskt i gang |
| Key result | Onboarding-tiden ned fra 3 til 2 dager |
| Ikke et key result | «Lansere ny onboarding-veiviser». Det er en leveranse, ikke et resultat |

Lederen gir målet og konteksten. Teamet finner løsningen og tar eierskap til resultatet.

## Teamet

- Tverrfaglig og fast: produktleder, designer, utviklere (frontend og backend) og test/QA.
- Spotify organiserte dette som *squads*: små, selvstyrte team med hver sin product owner og en agile coach (omtrent Scrum Master-rollen). Squads samles i *tribes*, fag går på tvers i *chapters*.
- Scrum og Spotify sier *product owner*. Cagan sier *product manager* og mener rollen er større enn å stelle backloggen: den som har rollen står ansvarlig for verdi og forretning.

## Sjekkliste før noe bygges

1. Hvilket problem løser vi, hvilket mål (OKR) hører det til, og hvordan måler vi at det er løst?
2. Verdi: hva er beviset for at kundene vil ha det?
3. Brukbarhet: har ekte brukere prøvd en prototype?
4. Gjennomførbarhet: har utviklerne sett på det tidlig, ikke først ved sprintstart?
5. Forretning: er juss, økonomi og salg hørt?
6. Hva er den billigste testen som kan vise at vi tar feil?
