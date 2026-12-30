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
- Samarbeta i samma projekt och filer.

Fokus ligger på Git och samarbete, inte på webbplatsens utseende. Ni behöver därför inte använda någon CSS i denna övning.

Använd **Git Bash** när ni arbetar lokalt. Moment markerade **På GitHub** utförs manuellt i webbläsaren. Övriga Git-kommandon körs lokalt i terminalen.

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
| `git switch <branch>` | Växlar till en befintlig branch. |
| `git branch -d <branch>` | Raderar en lokal branch om Git bedömer att den är mergad. |
| `git branch -D <branch>` | Tvingar fram radering av en lokal branch. Använd med försiktighet. |

### Stage och commit

| Kommando | Beskrivning |
| --- | --- |
| `git add <filnamn>` | Stagear en specifik fil. |
| `git add .` | Stagear samtliga förändringar i aktuell mapp och dess undermappar. |
| `git add --all` | Stagear samtliga förändringar i hela repot. |
| `git commit -m "Beskrivning"` | Skapar en commit med de stageade förändringarna. |

### Kommunikation med GitHub

| Kommando | Beskrivning |
| --- | --- |
| `git fetch` | Hämtar information och förändringar från GitHub utan att merga dem till din aktiva branch. |
| `git pull` | Hämtar och integrerar förändringar från din aktiva branchs upstream. |
| `git push` | Pushar lokala commits till GitHub (normalt till branchens upstream med samma namn). |
| `git push -u origin <branch>` | Pushar en branch första gången och konfigurerar dess upstream. |
| `git branch -vv` | Visar lokala brancher och deras upstream. |

### Upstream

En upstream är kopplingen mellan en lokal branch och den branch på GitHub som den följer. Första gången ni pushar en ny lokal branch använder ni `git push -u origin <branch>`. Därefter räcker det normalt med `git push` och `git pull`.

Ersätt platshållare som `<branch>` och `<repo-url>` med faktiska värden utan vinkelparenteser.

</details>

---

## Förberedelser

### Steg 1 – Skapa ett repository

**På GitHub:**

1. Välj ut en person i gruppen som skapar ett nytt repository på GitHub med namnet `git-flow-workshop`.
2. Se till att repot initieras med en README-fil och att standardbranchen heter `main`.
3. Bjud in övriga gruppmedlemmar som collaborators.
4. Övriga gruppmedlemmar accepterar sina inbjudningar.

**Lokalt:**

Samtliga gruppmedlemmar klonar repot till sina respektive datorer.

```bash
git clone <repo-url>
```

Öppna därefter projektmappen i VS Code och kontrollera att terminalen befinner sig i projektmappen.

### Steg 2 – Skapa en dev-branch

**Lokalt:**

En person i gruppen skapar en ny branch med namnet `dev` och pushar upp den till GitHub.

```bash
git branch dev
git switch dev
git push -u origin dev
```

Flaggan `-u` konfigurerar upstream. Övriga gruppmedlemmar hämtar därefter den nya branchen och växlar över till den.

```bash
git fetch
git switch dev
```

När `dev` inte redan finns lokalt skapar `git switch dev` normalt en lokal branch som automatiskt följer `origin/dev`.

Kontrollera att samtliga gruppmedlemmar befinner sig på `dev` innan ni går vidare.

```bash
git branch -vv
```

Kontrollera att `dev` är markerad med `*` och följer `origin/dev`.

Under resten av workshopen kommer ni att utgå från `dev` när ni skapar era feature-brancher. Ni ska inte göra några förändringar direkt på `main` eller `dev`.

---

### Steg 3 – Pull requests

En pull request är en förfrågan om att slå ihop förändringar från en branch med en annan. Använd följande instruktioner i samtliga etapper.

<details>
<summary><strong>Visa instruktioner för pull requests</strong></summary>

#### Skapa en pull request – På GitHub

1. Öppna ert repository i webbläsaren och välj **Pull requests**.
2. Klicka på **New pull request**.
3. Välj `dev` som **base** (branchen som ska ta emot ändringarna).
4. Välj din feature-branch som **compare** (branchen som innehåller ändringarna).
5. Kontrollera ändringarna och klicka på **Create pull request**.
6. Ange en beskrivande titel och klicka på **Create pull request** igen.

#### Granska en pull request – På GitHub

En annan gruppmedlem öppnar pull requesten, väljer **Files changed**, granskar ändringarna och klickar på **Review changes**. Välj **Approve** om allt ser korrekt ut och klicka på **Submit review**.

#### Merga en pull request – På GitHub

1. Gå till fliken **Conversation** efter godkänd granskning.
2. Använd merge-metoden **Create a merge commit**.
3. Klicka på **Merge pull request** och därefter **Confirm merge**.
4. Klicka på **Delete branch** om det är en färdig feature-branch. Radera inte `dev` eller `main`.

#### Radera en färdig feature-branch – Lokalt

När din feature-branch har mergats och gruppen är klar med etappen:

```bash
git switch dev
git pull
git branch -d <branch>
```

Ersätt `<branch>` med namnet på din färdiga feature-branch. Om Git inte tillåter radering, kontrollera att ändringarna verkligen har mergats innan du går vidare.

</details>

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

Samtliga tre semantiska element ska lämnas tomma. Lägg dem inuti `body`. Se till att elementens start- och sluttaggar ligger på separata rader och att det finns en tom rad mellan respektive element.

### Arbetsgång

**Lokalt:**

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git switch dev
git pull
```

2. Skapa en egen feature-branch. Byt ut `namn` mot ditt eget förnamn.

```bash
git branch feature/namn-html
git switch feature/namn-html
```

3. Skapa din HTML-fil enligt instruktionerna ovan.
4. Stagea och committa dina förändringar.

```bash
git add .
git commit -m "Skapar HTML-fil"
```

5. Pusha din feature-branch till GitHub.

```bash
git push -u origin feature/namn-html
```

**På GitHub:**

6. Skapa en pull request från din feature-branch till `dev`.
7. Låt en gruppmedlem granska och godkänna din pull request.
8. Merga din pull request till `dev`.

**Lokalt:**

När samtliga gruppmedlemmars pull requests har mergats ska alla växla tillbaka till `dev` och hämta den senaste versionen av projektet.

```bash
git switch dev
git pull
```

Radera därefter din färdiga feature-branch lokalt enligt instruktionerna i steg 3.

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

**Lokalt:**

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git switch dev
git pull
```

2. Skapa en ny feature-branch. Byt ut `namn` mot ditt eget förnamn.

```bash
git branch feature/namn-heading
git switch feature/namn-heading
```

3. Lägg till ditt `h1`-element i den gemensamt utvalda HTML-filen.
4. Stagea, committa och pusha dina förändringar.

```bash
git add .
git commit -m "Lägger till huvudrubrik"
git push -u origin feature/namn-heading
```

**På GitHub:**

5. Skapa en pull request till `dev`.

**OBS! Ingen får merga sin pull request förrän samtliga gruppmedlemmar har skapat sina pull requests.**

När alla är färdiga ska ni turas om att granska och merga era pull requests, en i taget.

Den första pull requesten bör kunna mergas utan problem. Därefter bör ni upptäcka att GitHub inte längre kan merga övriga pull requests automatiskt.

Ni har nu orsakat en merge-konflikt!

### Lös merge-konflikterna

**På GitHub:**

1. Öppna en pull request som innehåller en merge-konflikt.
2. Klicka på **Resolve conflicts** på GitHub.
3. Undersök vilka förändringar som orsakat konflikten.
4. Diskutera tillsammans vilken huvudrubrik ni vill behålla.
5. Redigera koden så att endast den önskade huvudrubriken återstår.
6. Se till att samtliga konfliktmarkeringar är borttagna.
7. Klicka på **Mark as resolved** och därefter **Commit merge**.
8. Granska och merga pull requesten.
9. Upprepa processen för eventuella återstående konflikter.

**Lokalt:**

När samtliga pull requests har mergats ska alla återigen uppdatera sin lokala `dev`.

```bash
git switch dev
git pull
```

Radera därefter din färdiga feature-branch lokalt enligt instruktionerna i steg 3.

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

**Lokalt:**

1. Kontrollera att ni befinner er på `dev` och har den senaste versionen av projektet.

```bash
git switch dev
git pull
```

2. Skapa varsin ny feature-branch med ett namn som beskriver ert respektive ansvarsområde.

Exempel på branchnamn:

- `feature/header`
- `feature/main`
- `feature/footer`

Exempel för personen som ansvarar för header:

```bash
git branch feature/header
git switch feature/header
```

3. Genomför din tilldelade uppgift.
4. Stagea, committa och pusha dina förändringar. Anpassa commit-meddelandet och branchnamnet efter din uppgift.

```bash
git add .
git commit -m "Lägger till innehåll i header"
git push -u origin feature/header
```

**På GitHub:**

5. Skapa en pull request till `dev`.

**Viktigt! Ni får endast göra förändringar inuti det element som ni har tilldelats. Undvik även att formatera om hela HTML-filen.**

Precis som i föregående etapp får ingen merga sin pull request förrän samtliga gruppmedlemmar har skapat sina pull requests.

När alla är färdiga ska ni turas om att granska och merga era pull requests.

**Lokalt:**

Uppdatera därefter era lokala `dev`-brancher.

```bash
git switch dev
git pull
```

Radera därefter din färdiga feature-branch lokalt enligt instruktionerna i steg 3.

### Förväntat resultat

Den gemensamma HTML-filen ska nu innehålla:

- En header med huvudrubrik och navigationsmeny.
- Ett main-element med underrubrik, paragraf och punktlista.
- En footer med gruppmedlemmarnas namn och copyrighttext.

Trots att ni har arbetat parallellt i samma HTML-fil bör ni denna gång inte ha fått några merge-konflikter, eftersom Git normalt kan kombinera ändringar som inte överlappar. Om en konflikt ändå uppstår, undersök varför och lös den tillsammans.

---

## Avslutning – Merga dev till main

Nu när samtliga tre etapper är genomförda är det dags att föra över ert färdiga arbete till `main`.

**På GitHub:**

1. Välj ut en person i gruppen som skapar en pull request från `dev` till `main`. Välj `main` som base och `dev` som compare.
2. Låt övriga gruppmedlemmar granska och godkänna pull requesten.
3. Merga pull requesten till `main` med **Create a merge commit**. Radera inte `dev`.

**Lokalt:**

Samtliga gruppmedlemmar växlar till `main` och hämtar den senaste versionen av projektet.

```bash
git switch main
git pull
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
