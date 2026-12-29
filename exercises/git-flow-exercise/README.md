# Workshop – Git Flow

I denna workshop kommer ni att arbeta i grupper om tre personer för att träna på hur Git och GitHub kan användas för att samarbeta i ett gemensamt utvecklingsprojekt.

Workshopen är uppdelad i tre etapper där ni successivt kommer att få uppleva olika situationer som kan uppstå när flera utvecklare arbetar parallellt i samma projekt.

## Syfte

Efter genomförd workshop ska ni ha tränat på att:

- Skapa och klona ett gemensamt repository.
- Skapa och växla mellan brancher.
- Stagea, committa, pusha och pulla förändringar.
- Skapa, granska och merga pull requests.
- Identifiera och lösa merge-konflikter.
- Samarbeta i samma fil utan att orsaka merge-konflikter.

Fokus ligger på Git och samarbete, inte på webbplatsens utseende. Ni behöver därför inte använda någon CSS i denna övning.

Använd **Git Bash** när ni arbetar lokalt.

---

## Lathund – Git-kommandon

<details>
<summary><strong>Visa lathund för Git-kommandon</strong></summary>

### Repository

| Kommando | Beskrivning |
| --- | --- |
| `git clone <repo-url>` | Klonar ett repository från GitHub till din dator. |
| `git status` | Visar aktuell branch och status för dina förändringar. |
| `git log --oneline` | Visar projektets commit-historik i ett förenklat format. |

### Brancher

| Kommando | Beskrivning |
| --- | --- |
| `git branch` | Visar alla lokala brancher och markerar den aktiva. |
| `git branch -a` | Visar både lokala brancher och kända brancher på GitHub. |
| `git branch <branch>` | Skapar en ny lokal branch. |
| `git checkout <branch>` | Växlar till en befintlig branch. |
| `git checkout -b <branch>` | Skapar en ny branch och växlar direkt till den. |
| `git branch -d <branch>` | Raderar en lokal branch om Git bedömer att den är mergad. |
| `git branch -D <branch>` | Tvingar fram radering av en lokal branch. Använd med försiktighet. |

### Stage och commit

| Kommando | Beskrivning |
| --- | --- |
| `git add <filnamn>` | Stagear en specifik fil. |
| `git add .` | Stagear samtliga förändringar i aktuell mapp och dess undermappar. |
| `git commit -m "Beskrivning"` | Skapar en commit med de stageade förändringarna. |
| `git diff` | Visar förändringar som ännu inte har stageats. |
| `git diff --staged` | Visar förändringar som har stageats inför nästa commit. |

### Kommunikation med GitHub

| Kommando | Beskrivning |
| --- | --- |
| `git fetch origin` | Hämtar information och förändringar från GitHub utan att merga dem till din aktiva branch. |
| `git pull origin <branch>` | Hämtar och integrerar förändringar från angiven branch till din aktiva branch. |
| `git push origin <branch>` | Pushar lokala commits från angiven branch till GitHub. |
| `git push -u origin <branch>` | Pushar en branch och kopplar den till motsvarande branch på GitHub. |
| `git push origin --delete <branch>` | Raderar en branch på GitHub. |

</details>

---

## Förberedelser

### Steg 1 – Skapa ett repository

1. Välj ut en person i gruppen som skapar ett nytt repository på GitHub med namnet `git-flow-workshop`.
2. Se till att repot initieras med en README-fil.
3. Bjud in övriga gruppmedlemmar som collaborators.
4. Samtliga gruppmedlemmar accepterar sina inbjudningar och klonar repot till sina respektive datorer.

```bash
git clone <repo-url>
```

Öppna därefter projektet i VS Code.

### Steg 2 – Skapa en dev-branch

En person i gruppen skapar en ny branch med namnet `dev` och pushar upp den till GitHub.

```bash
git checkout -b dev
git push origin dev
```

Övriga gruppmedlemmar hämtar den nya branchen och växlar över till den.

```bash
git fetch origin
git checkout dev
```

Kontrollera att samtliga gruppmedlemmar befinner sig på `dev` innan ni går vidare.

```bash
git branch
```

Under resten av workshopen kommer ni att utgå från `dev` när ni skapar era feature-brancher. Ni ska inte göra några förändringar direkt på `main` eller `dev`.

---

## Etapp 1 – Olika filer utan merge-konflikter

I den första etappen ska ni träna på det grundläggande arbetsflödet i Git genom att arbeta i separata filer.

### Uppgift

Varje gruppmedlem ska skapa en egen HTML-fil som döps efter personens förnamn, exempelvis `anna.html`.

HTML-filen ska innehålla:

- En grundläggande HTML-struktur.
- Ett `header`-element.
- Ett `main`-element.
- Ett `footer`-element.

Samtliga tre semantiska element ska lämnas tomma. Se till att elementens start- och sluttaggar ligger på separata rader och att det finns en tom rad mellan respektive element.

### Arbetsgång

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git checkout dev
git pull origin dev
```

2. Skapa en egen feature-branch. Byt ut `namn` mot ditt eget förnamn.

```bash
git checkout -b feature/namn-html
```

eller

```bash
git branch feature/namn-html
git checkout feature/namn-html
```

3. Skapa din HTML-fil enligt instruktionerna ovan.
4. Stagea och committa dina förändringar.

```bash
git add .
git commit -m "Skapar HTML-fil"
```

5. Pusha din feature-branch till GitHub.

```bash
git push origin feature/namn-html
```

6. Skapa en pull request på GitHub från din feature-branch till `dev`.
7. Låt en gruppmedlem granska och godkänna din pull request.
8. Merga din pull request till `dev`.

När samtliga gruppmedlemmars pull requests har mergats ska alla växla tillbaka till `dev` och hämta den senaste versionen av projektet.

```bash
git checkout dev
git pull origin dev
```

### Förväntat resultat

Samtliga gruppmedlemmar ska nu ha gruppens tre HTML-filer på sina respektive datorer.

Inga merge-konflikter bör ha uppstått eftersom ni har arbetat i olika filer.

**Gå inte vidare till nästa etapp förrän samtliga gruppmedlemmar är färdiga.**

---

## Etapp 2 – Samma fil med merge-konflikter

I den andra etappen ska ni medvetet orsaka merge-konflikter för att lära er varför de uppstår och hur de kan lösas.

### Uppgift

Välj gemensamt ut en av de tre HTML-filer som ni skapade i föregående etapp.

Samtliga gruppmedlemmar ska nu arbeta i denna HTML-fil och lägga till ett `h1`-element inuti filens `header`.

Ni ska alla välja olika texter till huvudrubriken, men placera elementet på exakt samma plats i HTML-filen.

### Arbetsgång

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git checkout dev
git pull origin dev
```

2. Skapa en ny feature-branch.

```bash
git checkout -b feature/namn-heading
```

eller

```bash
git branch feature/namn-heading
git checkout feature/namn-heading
```

3. Lägg till ditt `h1`-element i den gemensamt utvalda HTML-filen.
4. Stagea, committa och pusha dina förändringar.

```bash
git add .
git commit -m "Lägger till huvudrubrik"
git push origin feature/namn-heading
```

5. Skapa en pull request till `dev`.

**OBS! Ingen får merga sin pull request förrän samtliga gruppmedlemmar har skapat sina pull requests.**

När alla är färdiga ska ni turas om att granska och merga era pull requests, en i taget.

Den första pull requesten bör kunna mergas utan problem. Därefter bör ni upptäcka att GitHub inte längre kan merga övriga pull requests automatiskt.

Ni har nu orsakat en merge-konflikt!

### Lös merge-konflikterna

1. Öppna en pull request som innehåller en merge-konflikt.
2. Klicka på **Resolve conflicts** på GitHub.
3. Undersök vilka förändringar som orsakat konflikten.
4. Diskutera tillsammans vilken huvudrubrik ni vill behålla.
5. Redigera koden så att endast den önskade huvudrubriken återstår.
6. Se till att samtliga konfliktmarkeringar är borttagna.
7. Klicka på **Mark as resolved** och därefter **Commit merge**.
8. Granska och merga pull requesten.
9. Upprepa processen för eventuella återstående konflikter.

När samtliga pull requests har mergats ska alla återigen uppdatera sin lokala `dev`.

```bash
git checkout dev
git pull origin dev
```

### Förväntat resultat

Den gemensamma HTML-filen ska nu innehålla exakt ett `h1`-element med en huvudrubrik som ni tillsammans har kommit överens om.

**Gå inte vidare till nästa etapp förrän samtliga merge-konflikter är lösta och alla har den senaste versionen av projektet.**

---

## Etapp 3 – Samma fil utan merge-konflikter

I den tredje och sista etappen ska ni återigen arbeta parallellt i samma HTML-fil. Denna gång ska ni dock försöka undvika merge-konflikter genom att dela upp arbetet mellan er.

### Uppgift

Fortsätt arbeta i samma HTML-fil som i föregående etapp. Fördela följande uppgifter mellan gruppmedlemmarna.

#### Person 1 – Header

- Skapa ett `nav`-element.
- Lägg till tre länkar i navigationsmenyn.
- Behåll den befintliga huvudrubriken.

#### Person 2 – Main

- Lägg till en underrubrik.
- Lägg till en paragraf med valfritt innehåll.
- Lägg till en punktlista med minst tre listobjekt.

#### Person 3 – Footer

- Lägg till en paragraf med gruppmedlemmarnas namn.
- Lägg till ytterligare en paragraf med en copyrighttext.

### Arbetsgång

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git checkout dev
git pull origin dev
```

2. Skapa varsin ny feature-branch med ett namn som beskriver ert respektive ansvarsområde.

Exempel på branchnamn:

- `feature/header`
- `feature/main`
- `feature/footer`

3. Genomför din tilldelade uppgift.
4. Stagea, committa och pusha dina förändringar.
5. Skapa en pull request till `dev`.

**Viktigt! Ni får endast göra förändringar inuti det element som ni har tilldelats. Undvik även att formatera om hela HTML-filen.**

Precis som i föregående etapp får ingen merga sin pull request förrän samtliga gruppmedlemmar har skapat sina pull requests.

När alla är färdiga ska ni turas om att granska och merga era pull requests.

Uppdatera därefter era lokala `dev`-brancher.

### Förväntat resultat

Den gemensamma HTML-filen ska nu innehålla:

- En header med huvudrubrik och navigationsmeny.
- Ett main-element med underrubrik, paragraf och punktlista.
- En footer med gruppmedlemmarnas namn och copyrighttext.

Trots att ni har arbetat parallellt i samma HTML-fil bör ni denna gång inte ha fått några merge-konflikter.

---

## Avslutning – Merga dev till main

Nu när samtliga tre etapper är genomförda är det dags att föra över ert färdiga arbete till `main`.

1. Välj ut en person i gruppen som skapar en pull request från `dev` till `main`.
2. Låt övriga gruppmedlemmar granska och godkänna pull requesten.
3. Merga pull requesten till `main`.
4. Samtliga gruppmedlemmar växlar till `main` och hämtar den senaste versionen av projektet.

```bash
git checkout main
git pull origin main
```

Kontrollera att samtliga förändringar finns på `main`.

---

## Reflektion

Diskutera följande frågor tillsammans i gruppen innan ni avslutar workshopen.

1. Varför uppstod inga merge-konflikter i etapp 1?
2. Varför uppstod merge-konflikter i etapp 2?
3. Varför kunde ni arbeta i samma HTML-fil i etapp 3 utan att orsaka merge-konflikter?
4. Hur kan ni minska risken för merge-konflikter i framtida grupparbeten?
5. Varför är det viktigt att uppdatera sin lokala `dev` innan man skapar en ny feature-branch?
6. Vad är syftet med en pull request?
7. Varför arbetar vi på feature-brancher istället för direkt på `main`?

---

## Checklista

- [ ] Vi har skapat ett gemensamt repository.
- [ ] Samtliga har klonat repot.
- [ ] Vi har skapat en gemensam dev-branch.
- [ ] Samtliga har arbetat på egna feature-brancher.
- [ ] Samtliga har skapat och granskat pull requests.
- [ ] Vi har orsakat och löst merge-konflikter.
- [ ] Vi har samarbetat i samma fil utan merge-konflikter.
- [ ] Vi har mergat dev till main.
- [ ] Vi har diskuterat reflektionsfrågorna.

🎉 **Workshop klar!**
