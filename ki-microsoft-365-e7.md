# KI i Microsoft 365 E7: lisens, tre nivåer og tre prosesser

Sist oppdatert: 2026-12-04

Hva som ligger i E7 og i E5-fundamentet, hva som er forbruk, de tre nivåene for KI, og hvordan de brukes i tre definerte prosesser: rekruttering, møter og rapportering på portefølje. Til slutt livssyklus for agenter, tekniske forutsetninger, mulighetsrom og Clipchamp.

Fakta er hentet fra Microsofts egne sider 4. desember 2026. Vurderingene er mine egne og er merket som det.

Kjernen: E7 er E5 pluss Copilot, Entra Suite og Agent 365 i én lisens. Lisensen dekker det ansatte gjør selv med Copilot. Det som går på forbruk er agenter som kjører uten en bruker, og agenter for folk uten lisens. Start på laveste nivå som løser oppgaven.

## 1. Hva som ligger i E7 og i E5-fundamentet

Microsoft 365 E7 («The Frontier Suite») ble allment tilgjengelig 1. mai 2026. Listepris er 99 USD per bruker per måned med årlig binding. Norsk pris må hentes fra partner. E7 finnes med og uten Teams.

### Nytt i E7

| Del | Hva det er |
|---|---|
| **Microsoft 365 Copilot** | KI i Teams, Outlook, Word, Excel og PowerPoint, med arbeidsdata og brukerens egne tilganger. Researcher, Analyst, Facilitator og Agent Builder følger med |
| **Microsoft Agent 365** | Register, eier, tilgang, risiko og kostnad for alle agenter, også agenter fra andre leverandører |
| **Microsoft Entra Suite** | Tilgang for brukere og agenter: Private Access, Internet Access, identitetsstyring (ID Governance), ID Protection og Verified ID |

### E5-fundamentet

| Del | Hva det er |
|---|---|
| **Microsoft 365 og Teams** | Office-appene, Exchange, SharePoint, OneDrive og Teams. Power BI Pro og Clipchamp Standard følger med |
| **Entra ID P2** | Identitet og tilgang |
| **Purview** | Data og etterlevelse: følsomhetsmerking, automatisk merking, regler mot datatap (DLP), avansert eDiscovery, innsiderisiko og Communication Compliance |
| **Purview, innsikt i KI-bruk** | DSPM for AI. Viser hvilke data KI-appene bruker og hvor risikoen for overdeling er. Har ferdige policyer for risikabel KI-bruk som slås på med ett klikk |
| **Intune** | Enhetsstyring |
| **Defender XDR** | Trusseldeteksjon for endepunkt, identitet, e-post, samarbeid og skyapper. Oppdager også bruk av generative KI-apper |
| **Copilot Chat** | KI-chat med nettsøk og nettbaserte agenter. Arbeidsdata krever Copilot-lisensen |
| **Security Copilot** | For kvalifiserte E5- og E7-kunder. Hjelper sikkerhetsteamet med å undersøke hendelser. 400 beregningsenheter (SCU) per 1000 lisenser per måned, maks 10 000. Vilkårene må bekreftes for vår avtale |

### Sett fra tre vinkler

| Vinkel | E5-fundamentet | Nytt i E7 |
|---|---|---|
| **KI-funksjoner** | Copilot Chat mot nettet. Security Copilot | Copilot på arbeidsdata i appene, ferdige agenter og Agent Builder |
| **Styring** | Purview: merking, DLP, eDiscovery og DSPM for AI | Agent 365: register, eierskap, godkjenning og kostnad per agent. ID Governance for brukere og agenter |
| **Sikkerhet** | Entra ID P2, Defender XDR og Intune | Private Access og Internet Access. Sikring av agenter med Entra, Purview og Defender |

Fire ting å merke seg:

- Fundamentet gjør mye av styringsjobben. DSPM for AI og Defender viser KI-bruk og overdeling allerede i E5, før Copilot er rullet ut.
- KI-funksjonene krever ikke E7. Copilot kan kjøpes som tillegg til E3 og E5, og Agent 365 alene for 15 USD per bruker per måned. E7 lønner seg når man vil ha alt.
- Agent 365 lisensieres per bruker, ikke per agent. Agentene trenger ikke egne lisenser.
- Navnene varierer i Microsofts dokumentasjon. Microsoft 365 Copilot og Microsoft Copilot brukes om hverandre. Den fulle lisensen kalles nå Premium, i motsetning til Copilot Chat og Copilot Basic. DSPM for AI er i ferd med å gå inn i en ny, samlet DSPM.

### Inkludert i lisensen, og hva som er forbruk

Microsoft deler nå Copilot i to. Hverdags-KI ligger i lisensen til fast pris per bruker. Avansert KI, altså arbeid man gir fra seg til agenter som jobber lenge eller uten tilsyn, går på forbruk og krever lisensen i bunn.

Inkludert, alltid:

- E5: Purview, Defender, Entra ID P2 og Intune
- Microsoft 365 Copilot med arbeidsdata
- Microsoft Agent 365
- Microsoft Entra Suite
- SharePoint Advanced Management

Forbruk:

- **Copilot Studio-agenter.** Kjøringene måles i Copilot Credits.
- **Autofyll-kolonner i SharePoint.** Henter ut, oppsummerer eller lager innhold fra filer i et dokumentbibliotek og lagrer det i kolonner. Betaling etter bruk.
- **Avanserte funksjoner.** Cowork, avansert arbeid i SharePoint og OneDrive, og agenter med Work IQ.

Forbruk måles i Copilot Credits. De kjøpes som forhåndsbetalte pakker eller betales etter bruk gjennom et Azure-abonnement. Ubrukte kreditter fra en pakke overføres ikke til neste måned.

Detaljene, bruk for bruk:

| Bruk | Dekket av lisensen? |
|---|---|
| Ansatt med Copilot-lisens bruker Copilot i appene | Ja, innenfor grenser for rimelig bruk |
| Ansatt med Copilot-lisens bruker en agent, og agenten handler med brukerens identitet | Ja, også agenter bygget i Copilot Studio. Kjøringen måles, men vises som ikke-fakturerte kreditter |
| Autofyll-kolonner i SharePoint | Nei. Betaling etter bruk |
| Avansert arbeid i SharePoint og OneDrive, og de kraftigste modellene | Nei. Forbruk |
| Agent som kjører autonomt, startet av en hendelse eller en tidsplan | Nei. Forbruk til standard sats, også når alle har lisens |
| Agent for brukere uten Copilot-lisens, eller for eksterne som kandidater | Nei. Forbruk |
| Cowork, Copilot Code og Autopilot | Nei. Lisensen gir tilgang, men bruken faktureres som forbruk |
| Work IQ API og enkelte modeller i Copilot Chat og Office | Nei. Forbruk, styrt i admin-senteret |
| Agent på arbeidsdata for brukere som bare har Copilot Chat | Nei. Betales etter bruk |
| Egne modeller fra Azure Foundry | Nei. Faktureres separat i Azure |
| Security Copilot ut over de inkluderte enhetene | Nei |
| Copilot i Power BI | Nei. Krever Fabric-kapasitet F2 eller Premium P1. Power BI Pro er ikke nok |
| Porteføljer i Planner | Nei. Krever Planner and Project Plan 3 |
| Agent 365 | Ja. Ingen forbrukskostnad foreløpig |

Satser i Copilot Studio, for å forstå hva som driver kostnaden:

| Handling | Copilot Credits |
|---|---|
| Klassisk svar | 1 |
| Generativt svar | 2 |
| Agenthandling | 5 |
| Oppslag i virksomhetens data (tenant graph grounding) | 10 |
| Agentflyt, per 100 handlinger | 13 |
| Resonneringsmodell, per 1000 tokens | 10 |

Ett svar som slår opp i virksomhetens data koster altså 12 kreditter. Lange instrukser og resonneringsmodeller driver forbruket raskt opp.

### Kostnadsstyring

Styres i Cost management i Microsoft 365 admin-senter.

- **Av til det slås på.** Forbrukstjenestene er synlige for brukerne, men ingenting faktureres før en administrator har laget en utgiftspolicy.
- **Budsjetter.** Per bruker, gruppe og agent, med varsler når forbruket når en terskel.
- **Ved grensen.** Virksomheten velger hva som skjer: en advarsel, en måte å be om mer på, eller stopp.
- **Innsyn.** Rapporter per bruker, gruppe, agent, tjeneste og betalingsmåte. Agent 365 viser i tillegg hvor mange som bruker agentene og hvor mange timer de kjører. Det gjør det mulig å se hvor KI faktisk brukes, og hvor det lønner seg å satse.
- **Fordeling.** Forbruket kan legges på riktig avdeling gjennom Azure-abonnement eller ressursgruppe.
- **For brukeren.** Den enkelte ser sitt eget kredittforbruk i Copilot. Når noen når grensen for rimelig bruk i lisensen, får de en advarsel og kan bytte til automatisk modellvalg uten kostnad.

## 2. Tre nivåer

| | Nivå 1: Copilot i appene | Nivå 2: Agenter uten kode | Nivå 3: Copilot Studio |
|---|---|---|---|
| **Hva** | Ferdige funksjoner i Word, Excel, PowerPoint, Outlook og Teams, pluss ferdige agenter som Researcher, Analyst og Facilitator | Egne agenter i Agent Builder: en instruks og utvalgte kunnskapskilder, for eksempel et SharePoint-område | Agenter med handlinger i andre systemer, koblinger, arbeidsflyt og autonom kjøring |
| **Hvem lager** | Ingen. Brukeren tar det i bruk | Fagpersoner, i dialog med Copilot | Utvikler eller lavkode-bygger sammen med IT |
| **Kan** | Svare, oppsummere, analysere og lage utkast | Svare ut fra avgrenset kunnskap og følge en fast mal | Utføre handlinger, kjøre uten bruker, nå eksterne brukere |
| **Kan ikke** | Følge virksomhetens egne maler og regler uten at man ber om det hver gang | Handlinger mot eksterne tjenester. Brukes ikke i gruppe- og 1:1-chat i Teams | Lite. Begrensningen er kostnad og styring |
| **Kostnad** | I lisensen | I lisensen for lisensierte brukere | Forbruk ved autonom kjøring og for brukere uten lisens |
| **Styring** | Tilganger og følsomhetsetiketter | Deling, og godkjenning før publisering i virksomhetens katalog | Miljøer for utvikling, test og produksjon, regler for koblinger, Agent 365 |

Vurdering: start på nivå 1 og gå opp bare når det trengs. Nivå 2 når samme instruks og kilder brukes om igjen. Nivå 3 når agenten må gjøre noe i et annet system, kjøre uten at noen spør, eller nå folk utenfor virksomheten.

### Nivå 1 i detalj: KI i verktøyene dere allerede bruker

| Verktøy | Hva Copilot gjør |
|---|---|
| **Copilot Chat med arbeidsdata** | Svarer på tvers av e-post, møter, filer og chat som brukeren har tilgang til |
| **Word** | Utkast, omskriving og oppsummering av dokumenter |
| **Excel** | Analyse, formler og diagrammer |
| **PowerPoint** | Presentasjoner fra dokumenter |
| **Outlook** | Oppsummering av e-posttråder, svarutkast og møteforberedelse |
| **Teams** | Transkripsjon, oppsummering og oppgaver. Facilitator fører KI-notater i møtet |
| **Agenter** | Researcher og Analyst er ferdige. Egne agenter lages i Agent Builder uten kode, og det er nivå 2 |
| **Cowork og Autopilot** | Utfører oppgaver på tvers av Outlook, Teams og Office, med godkjenning underveis. Går på forbruk. Autopilot ble annonsert som forhåndsversjon |

Kontekst er det viktigste for KI. Copilot er nyttig fordi den kjenner arbeidsdataene: e-post, møter, filer og chat, avgrenset av brukerens egne tilganger. Microsoft kaller dette laget Work IQ. Derfor er orden i data og tilganger den viktigste forutsetningen, og derfor gir en agent med riktige kilder bedre svar enn en generell chat.

### Nivå 2 i detalj: Agent Builder

Den enkle veien til en egen agent. Ingen utvikler trengs.

- **Beskriv agenten.** Forklar med vanlig språk hva den skal gjøre, eller skriv instruksjonen selv.
- **Gi den kilder.** SharePoint-filer og -områder, nettsider, og data fra andre systemer via Copilot-koblinger.
- **Test den.** Prøv agenten før den deles.
- **Del den.** Med kollegaer eller grupper, eller send den inn til virksomhetens katalog for godkjenning.

Begrensninger:

- Agenten kan ikke utføre handlinger i andre systemer.
- Den kan ikke brukes i gruppechat og 1:1-chat i Teams.
- SharePoint-filer deles automatisk bare med bestemte sikkerhetsgrupper. Ellers må tilgangene settes manuelt.
- Nettsider som kilde kan være sperret av administrator.

### Nivå 3 i detalj: Copilot Studio

Neste nivå. Samme byggeklosser, men mer avansert, og det krever mer teknisk kompetanse og forvaltning.

| Område | Hva Copilot Studio gir |
|---|---|
| **Koblinger** | Agenten henter data og utfører handlinger i andre systemer |
| **Arbeidsflyt** | Faste sekvenser av steg som kjøres likt hver gang. Agenten kan starte på en hendelse eller en tidsplan |
| **Kunnskap** | Flere og større kilder, og oppslag i hele virksomhetens data |
| **Kanaler** | Copilot, Teams og SharePoint, og eksterne kanaler som en nettside |
| **Styring** | Miljøer for utvikling, test og produksjon, regler for koblinger, og kontrollert utrulling |

Det som følger med på kjøpet: noen må eie agenten, noen må forvalte miljøene, og forbruket må ha et budsjett.

### Fra nivå 2 til nivå 3

En agent fra Agent Builder kan kopieres til Copilot Studio. Kopien er et øyeblikksbilde og holdes ikke synkronisert, og noen kunnskapskilder må settes opp på nytt.

## 3. Funksjonen i prosessene

### Rekruttering (eksempelprosess)

Rekruttering viser alle tre nivåene, og den viser hvor KI må stoppe. E7 har ingen egen rekrutteringsmodul. Søknadene ligger vanligvis i et rekrutteringssystem utenfor Microsoft 365.

| Steg | Nivå 1 | Nivå 2 | Nivå 3 | Mennesket avgjør |
|---|---|---|---|---|
| **1. Behov og stillingsprofil** | Copilot i Word lager utkast fra tidligere profiler | Agent «Stillingsprofil» med virksomhetens maler og kompetansekrav | | Leder godkjenner profilen |
| **2. Annonse** | Utkast, språkvask og varianter. Stillingsvideo i Clipchamp | Samme agent sikrer lik tone og faste formuleringer | Publisering til karriereside via kobling | HR godkjenner teksten |
| **3. Søknadsmottak** | | | Agent som svarer kandidater på praktiske spørsmål. Ekstern kanal, altså forbruk | |
| **4. Vurdering og utvelgelse** | Vurderingsskjema som er likt for alle | | | Mennesker leser, vurderer og rangerer. KI siler ikke |
| **5. Intervju** | Intervjuguide. Transkripsjon og oppsummering i Teams når kandidaten er informert | Agent «Intervjuguide» med spørsmålsbank per rolle | Booking og påminnelser som arbeidsflyt | Panelet vurderer |
| **6. Tilbud** | Utkast til tilbudsbrev | | Arbeidsflyt for godkjenning og signering | Leder beslutter |
| **7. Onboarding** | Velkomstvideo i Clipchamp | Onboardingagent på personalhåndbok og teamets sider | Agent som bestiller utstyr og tilganger | |

Grensene (egen vurdering, avklar med jurist):

- KI som brukes til rekruttering og utvelgelse er høyrisiko etter vedlegg III i EUs KI-forordning. Kravene gjelder i EU fra 2. desember 2027, etter utsettelsen i forordning (EU) 2026/1744.
- Norsk KI-lov er ikke vedtatt. Regjeringen planlegger proposisjon våren 2027.
- Personopplysningsloven og GDPR, likestillings- og diskrimineringsloven og arbeidsmiljøloven gjelder allerede.
- Tommelfingerregel: KI lager utkast, struktur og oppsummering. Mennesker rangerer og avgjør.

### Møter

| Fase | Nivå 1 | Nivå 2 | Nivå 3 |
|---|---|---|---|
| **Før** | Copilot lager agenda og brief fra e-post og dokumenter. Cowork forbereder møtebrief | Agent «Saksunderlag» med fast mal for innkalling og saksfremlegg | |
| **Under** | Copilot i Teams oppsummerer og svarer på spørsmål. Facilitator fører felles notater, følger agenda og tid | | |
| **Etter** | Ferdig sammendrag i Recap-fanen. Facilitator lager Word-dokument fra møtet. Cowork sender oppfølging etter godkjenning | Agent «Beslutningslogg» som svarer på hva som ble vedtatt og når | Arbeidsflyt som legger aksjoner i Planner eller saksystem og purrer på frister |

Merk:

- Spørsmål til Copilot etter møtet krever at transkripsjon var på.
- Copilot virker ikke i møter arrangert av andre organisasjoner.
- Facilitator virker bare i planlagte møter, ikke kanalmøter, direktemøter eller samtaler. Svarene er synlige for alle. Krever at Loop er slått på.
- PowerPoint fra møtet med Facilitator er i preview.
- Cowork går på forbruk, også for brukere med lisens.

Vurdering: lavest risiko og raskest gevinst av de tre prosessene. Bestem først når transkripsjon skal være på, og hvordan deltakerne får beskjed. La det være av i personalsaker og medarbeidersamtaler.

### Rapportering på portefølje

| Del | Nivå 1 | Nivå 2 | Nivå 3 |
|---|---|---|---|
| **Samle status** | Planner Agent lager statusrapport for én plan. Copilot i Excel analyserer porteføljedata | Agent «Porteføljestatus» med prosjektområdene på SharePoint som kilde. Svarer på hvilke prosjekter som er røde og hvorfor | Autonom agent som henter status fra prosjekt- og økonomisystem hver måned og purrer prosjektledere som mangler status |
| **Skrive rapporten** | Copilot i Word og PowerPoint lager utkast. Researcher sammenstiller fra flere kilder | Samme agent skriver i fast rapportmal hver gang | Agenten setter sammen porteføljerapporten og sender den til godkjenning |
| **Dele** | Clipchamp gjør presentasjonen om til kort video | | Fast utsendelse etter godkjenning |

Merk:

- Planner Agent het tidligere Project Manager Agent. Den krever Copilot-lisens, og minst ti oppgaver i enkle planer.
- Porteføljer i Planner krever Planner and Project Plan 3. Porteføljeanalyse i Copilot var merket «kommer snart» i en Microsoft-presentasjon fra 2026.
- Copilot i Power BI krever Fabric-kapasitet i tillegg.
- En autonom rapportagent går på forbruk, siden den kjører uten bruker.

Vurdering: størst gevinst der status i dag samles inn manuelt. Forutsetningen er én sannhetskilde per prosjekt. Et menneske må kontrollere tallene før rapporten går ut.

## 4. Livssyklus for agenter

| Fase | Hva skjer | Verktøy |
|---|---|---|
| **1. Behov** | Formål, eier, datakilder og risiko avklares. DPIA når agenten behandler personopplysninger | |
| **2. Bygg** | Agenten lages i et utviklingsmiljø | Agent Builder eller Copilot Studio |
| **3. Test** | Evalueringer med reelle spørsmål. Resultatene lagres sammen med versjonen | Copilot Studio |
| **4. Godkjenn og publiser** | Agenten sendes inn. Administrator godkjenner eller avviser, og bestemmer hvem som får bruke den | Agentregisteret i Microsoft 365 admin-senter |
| **5. Drift** | Oversikt over eier, bruk, kostnad og risikosignaler. Aktivitet logges | Agent 365, Cost management, Purview |
| **6. Endring** | Endring i instruks, kunnskap, verktøy eller modell behandles som ny versjon: utvikling, evaluering, produksjon | Løsninger og pipelines i Power Platform |
| **7. Avvikling** | Agenter uten eier får ny eier, eller blokkeres og fjernes. Tilganger ryddes | Agent 365 |

Prinsipper fra Microsofts veiledning:

- Hver agent har en eier, bare tilgangen den trenger, og en logg over hva den gjør.
- Agenter endrer seg oftere enn vanlige apper. Behandle hver endring som en utgivelse.
- En risikabel agent kan blokkeres med en gang mens sikkerhet undersøker.

Forskjellen mellom nivåene:

- **Nivå 2.** Styres med deling og godkjenning til katalogen. Bygging i Agent Builder kan ikke slås av for seg så lenge agenter er slått på.
- **Nivå 3.** Krever miljøstrategi, pakking i løsninger, automatisert utrulling og kildekontroll.

## 5. Tekniske forutsetninger

### Grunnlag for Copilot

- Jobbkonto i Entra ID for hver bruker.
- Postkasse i Exchange Online for alt som bruker e-post, kalender og møter.
- OneDrive-konto. Flere Copilot-funksjoner og alle Clipchamp-prosjekter lagres der.
- Microsoft 365-appene installert per bruker. Copilot virker ikke med enhetsbasert lisens.
- Teams-lisens. Velger man E7 uten Teams, må Teams kjøpes separat.
- Transkripsjon eller opptak slått på i Teams.
- Loop slått på i Teams for Facilitator.
- Clipchamp slått på av administrator.

### Data og tilganger

Copilot og agentene ser det brukeren allerede har tilgang til. Er SharePoint-områder delt for bredt, finner Copilot det frem.

- Gå gjennom deling med SharePoint Advanced Management.
- Innfør følsomhetsetiketter og regler mot datatap i Purview.
- Samle kildedata i SharePoint og OneDrive, ikke på lokale disker.

### Tillegg for agenter

- Minst én bruker med Agent 365-lisens for å slå på Agent 365. E5 er anbefalt grunnlag.
- Power Platform-miljøer for utvikling, test og produksjon når Copilot Studio tas i bruk.
- Regler for hvilke koblinger agenter får bruke.
- Sikkerhetsgruppe for hvem som får bygge i Copilot Studio.
- Azure-abonnement knyttet til en faktureringspolicy når forbruk skal betales etter bruk.
- Utgiftsgrenser i Cost management.

### Organisasjon og juss (egen vurdering, avklar med jurist)

- **Personvernkonsekvens (DPIA).** Datatilsynet og NTNU testet Copilot i sandkassen i 2024, rapporten heter «Copilot med personvernbriller på». Anbefalingen er at hver virksomhet gjør sin egen DPIA for sin egen bruk.
- **Tillitsvalgte.** Transkripsjon og logging kan brukes til kontroll av ansatte. Kontrolltiltak skal drøftes etter arbeidsmiljøloven kapittel 9.
- **Språk.** Norsk bokmål står på Microsofts liste over støttede språk for jobbkontoer. Nynorsk står ikke der.
- **Eierskap og opplæring.** Verdien kommer av at noen eier prosessene og lærer opp folk. Lisensen alene gir lite.

## 6. Mulighetsrom

| Horisont | Nivå | Rekruttering | Møter | Porteføljerapportering |
|---|---|---|---|---|
| **Nå**, med lisensen alene | 1 | Utkast til profil, annonse og intervjuguide | Oppsummering, aksjoner og Facilitator | Statusrapport per plan og rapportutkast |
| **Neste**, noen uker | 2 | Agenter for stillingsprofil, intervjuguide og onboarding | Agenter for saksunderlag og beslutningslogg | Agent for porteføljestatus med fast mal |
| **Senere**, noen måneder | 3 | Kandidatdialog og onboarding som flyt | Aksjoner rett i oppgavesystem med purring | Autonom innsamling og sammenstilling |

Det som begrenser mulighetsrommet (egen vurdering):

- **Data.** Agentene blir ikke bedre enn kildene. Rotete prosjektområder gir rotete porteføljerapport.
- **Juss.** Rekruttering har en tydelig grense ved siling og rangering.
- **Forbruk.** Nivå 3 koster per kjøring. Regn på det før det skaleres.
- **Eierskap.** Hver agent trenger en eier i fagmiljøet, ikke bare i IT.

Anbefalt rekkefølge: møter først, så porteføljerapportering, så rekruttering med støtteoppgavene.

## 7. Clipchamp

Microsofts videoredigerer i nettleseren (Edge og Chrome). Clipchamp Standard følger med E3 og E5, og dermed E7. Premium for jobbkontoer legger bare til flere stock-videoer og bilder.

### Hva jobbversjonen kan

| Område | Funksjon |
|---|---|
| Opptak | Skjerm, webkamera eller begge, inntil 30 minutter per opptak |
| Teksting | Automatisk transkripsjon og undertekster, nedlasting som SRT |
| Redigering | Klipp videoen ved å redigere transkripsjonen. Auto cut fjerner pauser. Støyfjerning og bakgrunnsfjerning på bilder |
| Tale | Tekst-til-tale med KI-stemmer |
| Profil | Brand kit med farger, fonter og logo, delt i hele organisasjonen. Egne maler som kan deles |
| Lagring og deling | Prosjekter i OneDrive. Eksport opptil 4K til OneDrive, SharePoint og Stream |
| Lag video med Copilot | Skriv en prompt eller legg ved en PowerPoint. Copilot lager manus, KI-stemme og setter sammen stock-klipp. Videoen kan redigeres videre |

### Begrensninger

- Lag video med Copilot bruker stock-klipp. Den genererer ikke nye bilder eller video, så uttrykket blir generisk.
- PowerPoint-filer med beskyttet følsomhetsetikett kan ikke brukes.
- Ingen direkte eksport til YouTube, LinkedIn eller TikTok fra jobbkonto. Last ned MP4 og last opp manuelt.
- Ikke noe malgalleri fra Microsoft, ingen animerte titler og ingen automatisk sammensetting av egne opptak.
- Mobilappen virker bare med privat konto, og prosjekter kan ikke flyttes fra privat til jobbkonto.
- Redigeringen skjer lokalt i nettleseren, så maskinen må tåle det.

### Hva det kan gi av verdi

| Prosess | Verdi |
|---|---|
| **Rekruttering** | Stillingsvideo, «møt teamet», velkomst- og onboardingvideoer |
| **Møter** | Tre minutters video til dem som ikke var der. Forhåndsinnspilt gjennomgang, så møtet brukes til diskusjon |
| **Porteføljerapportering** | Månedsrapport som kort video laget fra presentasjonen. Skjermopptak av dashbord med kommentar |
| **Opplæring** | Skjermopptak med teksting som svarer på spørsmål som går igjen |

Vurdering: verdien ligger i at det er billig og nært. Det er allerede betalt for, innholdet blir liggende i Microsoft 365 med vanlig tilgangsstyring, og teksting kommer nesten gratis. Verdien er lav for påkostet reklamefilm, og for team som ikke kommer til å lage video uansett.

### Slik sjekker jeg det ut

En test på 30–60 minutter:

1. Åpne app-velgeren i Microsoft 365, velg Flere apper og Clipchamp. Mangler den, er den ikke slått på.
2. Lag en video med Copilot fra en eksisterende PowerPoint, for eksempel siste porteføljerapport.
3. Ta et skjermopptak på tre minutter. Kjør auto cut og norsk teksting. Se hvor mye som må rettes, særlig fagord.
4. Test tekst-til-tale på norsk.
5. Eksporter til SharePoint og del lenken. Noter tidsbruken.

Beslutningsregel: under 30 minutter fra idé til delbar video, og tekstingen trenger lite retting. Da er det verdt å ta i bruk.

## Må sjekkes

- Norsk pris for E7, og om vi har varianten med eller uten Teams.
- Hva som faktisk er slått på i vår tenant: transkripsjon, Loop, Facilitator, Clipchamp, agenter.
- Hva Cowork vil koste i Copilot Credits for vår bruk. Microsoft har en kalkulator for det.
- Vilkårene for Security Copilot i vår avtale, og om DSPM for AI er slått på.
- Status og pris for Autopilot. Kildene spriker.
- Om Teams Premium og Planner and Project Plan 3 inngår i E7. Jeg fant ikke bekreftelse på det.
- Om porteføljeanalyse i Copilot er lansert.
- Kvaliteten på norsk i møteoppsummering og teksting, særlig dialekt og fagord.

## Kilder

Lisens og innhold:

- [Microsoft 365 E7 and Agent 365 are now generally available](https://techcommunity.microsoft.com/blog/microsoft_365blog/microsoft-365-e7-and-agent-365-are-now-generally-available/4516295) (Microsoft, mai 2026)
- [Compare Microsoft Copilot in Microsoft 365 E3, E5, and E7](https://learn.microsoft.com/en-us/copilot/plan/compare-copilot-e3-e5-e7) (Microsoft Learn, oppdatert november 2026)
- [Security Copilot for Microsoft 365 E5 and E7 customers](https://learn.microsoft.com/en-us/copilot/security/security-copilot-inclusion) (Microsoft Learn)
- [Microsoft Agent 365 Licensing FAQs](https://www.microsoft.com/licensing/faqs/122) (Microsoft)
- [Which Copilot is right for your organization](https://learn.microsoft.com/en-us/copilot/microsoft-365/which-copilot-for-your-organization) (Microsoft Learn)
- [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing) (Microsoft Learn)
- [Data Security Posture Management for AI](https://learn.microsoft.com/en-us/purview/dspm-for-ai) (Microsoft Learn)
- [Protect AI assets with Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/ai-agent-protection) (Microsoft Learn)

Forbruk:

- [Evolution of the Copilot pricing model](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/evolution-of-the-copilot-pricing-model/4559416) (Microsoft)
- [Microsoft Splits the Copilot Pricing Model Into Everyday and Advanced AI](https://futurumgroup.com/?p=96130) (Futurum)
- [Copilot Studio licensing](https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing) (Microsoft Learn)
- [Copilot Credits billing rates](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management) (Microsoft Learn)
- [Usage-based billing and cost management for Copilot Credits](https://learn.microsoft.com/en-us/copilot/plan/usage-based-billing-overview-copilot-credits) (Microsoft Learn)
- [Microsoft Copilot pay-as-you-go overview](https://learn.microsoft.com/en-us/copilot/plan/pay-as-you-go-overview) (Microsoft Learn)
- [Fabric Copilot capacity](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity) (Microsoft Learn)
- [Overview of autofill columns in SharePoint](https://learn.microsoft.com/en-us/microsoft-365/documentprocessing/autofill-overview) (Microsoft Learn)

Nivåer og livssyklus:

- [Agent Builder overview](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-agent-builder) (Microsoft Learn)
- [Choose between Agent Builder and Copilot Studio](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-experience) (Microsoft Learn)
- [Application lifecycle management for Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm) (Microsoft Learn)
- [Overview of Microsoft Agent 365](https://learn.microsoft.com/en-us/microsoft-agent-365/overview) (Microsoft Learn)
- [Manage agents for Copilot in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-copilot-agents-integrated-apps) (Microsoft Learn)

Funksjoner og forutsetninger:

- [Microsoft Copilot requirements](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-requirements) (Microsoft Learn)
- [Supported languages for Microsoft Copilot](https://support.microsoft.com/en-us/office/supported-languages-for-microsoft-copilot-94518d61-644b-4118-9492-617eea4801d8) (Microsoft, oppdatert september 2026)
- [Catch up on meetings with Microsoft Copilot in Teams](https://support.microsoft.com/en-us/copilot-teams) (Microsoft)
- [Facilitator in Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams) (Microsoft Learn)
- [Microsoft Copilot Cowork](https://learn.microsoft.com/en-us/copilot/microsoft-365/cowork/) (Microsoft Learn)
- [Researcher agent](https://learn.microsoft.com/en-us/copilot/microsoft-365/researcher-agent) (Microsoft Learn)
- [Access Planner Agent](https://support.microsoft.com/planner/copilot/access-planner-agent) (Microsoft)
- [Bringing AI assistance to basic plans in Microsoft Planner](https://techcommunity.microsoft.com/blog/plannerblog/bringing-ai-assistance-to-basic-plans-in-microsoft-planner/4500074) (Microsoft)

Clipchamp:

- [Microsoft Clipchamp service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/windows-365-service-description/microsoft-clipchamp-service-description) (Microsoft Learn)
- [Feature comparison between Clipchamp for work and personal versions](https://support.microsoft.com/en-us/clipchamp/feature-comparison-between-clipchamp-for-work-and-personal-versions) (Microsoft)
- [What are the Clipchamp paid plans and how do they work?](https://support.microsoft.com/en-us/clipchamp/what-are-the-clipchamp-paid-plans-and-how-do-they-work) (Microsoft)
- [How to create video with Copilot](https://support.microsoft.com/en-us/clipchamp/how-to-create-video-with-copilot) (Microsoft)

Juss:

- [EU AI Omnibus enters into force, amending the AI Act](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act) (White & Case, juli 2026)
- [Tung vil sende KI-loven med endringer på høring](https://www.regjeringen.no/no/aktuelt/tung-vil-sende-ki-loven-med-endringer-pa-horing/id3169693/) (regjeringen.no)
- [Microsoft Copilot i offentlig sektor](https://www.ntnu.no/adm/it/copilot) (NTNU, sandkasseprosjektet med Datatilsynet)
