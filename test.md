
---

# 🎯 Waarom je geen oplossingen in je user story wilt stoppen

In *Inspired* benadrukt Marty Cagan dat product teams **empowered teams** moeten zijn: teams die zélf de beste oplossingen bedenken voor echte klantproblemen. Jouw taak als PO is dus om **het probleem en de context** scherp te maken, niet om de oplossing te dicteren.

---

# 🌱 De juiste focus van een goede user story

Een user story beschrijft:

1. **Voor wie** (persona / type gebruiker)
2. **Welk probleem / behoefte**
3. **Waarom dat belangrijk is (value)**

👉 Niet **hoe** je het moet oplossen.

---

# 🧩 Template in de geest van Marty Cagan

Gebruik bijvoorbeeld:

### **As a <type user>

I need <problem / need>
So that <value / outcome>.**

En voeg er altijd aan toe:

### **Problem Statement**

Wat precies het probleem is — probleem, niet oplossing.

### **Context**

Waarom dit probleem nu relevant is; data, signalen, observaties.

### **Constraints**

Alleen de beperkingen die *echt* nodig zijn (bijv. compliance, performance).
Niet: “gebruik een dropdown”.

### **Success Metrics (Outcome, niet output)**

Hoe weten we dat het werkt?

---

# 🆚 Voorbeeld: Slechte vs. goede user story

### ❌ Slechte user story (solution-driven)

> Als klant wil ik een dropdown met alle leveringsopties zodat ik een keuze kan maken.

— Probleem: *je dicteert de oplossing (“dropdown”).*

---

### ✔️ Goede user story (problem-driven)

**User Story**

> Als klant wil ik kunnen begrijpen welke leveringsopties beschikbaar zijn,
> zodat ik de voor mij beste keuze kan maken zonder verwarring of fouten.

**Problem Statement**

> Klanten verlaten de checkout omdat ze de opties niet begrijpen en twijfelen wat het verschil is.

**Context / Evidence**

* 18% van de supporttickets gaan over levertijden
* Checkout drop-off gestegen naar 12%
* Feedback: “Ik snap niet wat de verschillen zijn tussen opties A en B”

**Constraints**

* Moet voldoen aan carrierspecificaties
* Moet duidelijk zijn op mobiel

**Success Metrics (Outcome!)**

* -20% reductie in checkout drop-off
* +10% toename in gebruik van snelle opties
* Minder supporttickets

👉 Nu kan de developer/UX designer zélf bedenken: dropdown? cards? vergelijkingstabellen? iconen? iets anders?

---

# 🛠️ Praktische checklist om jezelf te controleren

Vraag jezelf bij elke user story:

### **1. Beschrijf ik een oplossing?**

→ ja? Herformuleer naar een probleem.

### **2. Is de true customer problem duidelijk beschreven?**

→ niet vaag; concreet, onderbouwd.

### **3. Kan de developer kiezen tussen meerdere oplossingen?**

→ zo niet: je zit nog op oplossingsniveau.

### **4. Heb ik de beoogde outcome benoemd (niet output)?**

→ output = “3 nieuwe schermen”
→ outcome = “minder fouten / sneller proces / hogere conversie”

---

# 🧭 Hoe je dit in je team kunt introduceren (tip uit *Inspired*)

Marty Cagan stelt voor om:

💡 **Probleem-discussies** te voeren i.p.v. oplossing-discussies
– Presenteren van het probleem → team bedenkt meerdere oplossingen → PO kiest samen met design/tech de beste.

💡 **Discovery** als vast onderdeel te maken
– Hypotheses bepalen
– Prototypes testen
– Kleine experimenten draaien

💡 **Decision log** bij te houden
– Waarom is deze oplossing gekozen?
– Welke alternatieven overwogen?

---





<html><head></head><body><p>Perfect — hier zijn <strong>punt 2, 3 en 4</strong> volledig uitgewerkt, concreet en toepasbaar. Je kunt dit letterlijk gebruiken als checklist of intern format.</p>
<hr>
<h1><strong>2️⃣ Is het echte klantprobleem duidelijk beschreven?</strong></h1>
<p>De kern van Marty Cagan’s aanpak: <em>“Fall in love with the problem, not the solution.”</em></p>
<p>Een goed probleem is:</p>
<h3>✔ <strong>Specifiek</strong></h3>
<p>Niet: “gebruikers kunnen het niet vinden”<br>
Wel: “48% van de gebruikers klikt langer dan 10s rond zonder de functie te vinden.”</p>
<h3>✔ <strong>Gebaseerd op evidence</strong></h3>
<p>Gebruik zoveel mogelijk:</p>
<ul>
<li>
<p>Data / analytics</p>
</li>
<li>
<p>Support tickets</p>
</li>
<li>
<p>User interviews / observaties</p>
</li>
<li>
<p>Business signalen</p>
</li>
<li>
<p>Experimentresultaten</p>
</li>
</ul>
<h3>✔ <strong>Relevant voor een echte gebruiker</strong></h3>
<p>Het probleem moet van een <em>persoonlijke behoefte</em> komen, niet van een interne wens zoals:<br>
“Business wil dat het sneller kan.”</p>
<h3>✔ <strong>Vrij van oplossingstaal</strong></h3>
<p>Niet: “Gebruikers hebben een overzicht nodig.”<br>
Wel: “Gebruikers weten nu niet wat hun status is, dus maken ze fouten.”</p>
<h3><strong>Mini-template (Problem Statement)</strong></h3>
<blockquote>
<p>Users struggle with ______, leading to ______.<br>
Evidence shows ______, which impacts ______.</p>
</blockquote>
<p><strong>Voorbeeld</strong></p>
<blockquote>
<p>Users struggle to understand the difference between shipping options, leading to confusion and drop-off.<br>
Evidence: 18% checkout abandonment + recurring feedback “Ik weet niet welke optie ik moet kiezen.”</p>
</blockquote>
<hr>
<h1><strong>3️⃣ Kan de developer kiezen tussen meerdere oplossingen?</strong></h1>
<p>Een sterke user story laat <strong>ruimte voor creativiteit</strong> en maakt meerdere oplossingroutes mogelijk.</p>
<p>👉 Als jij maar één mogelijke oplossing ziet, zit je al te ver in de oplossing.</p>
<h3>✔ Vragen om jezelf te stellen</h3>
<ul>
<li>
<p>Kan UX 3–5 mogelijke oplossingen bedenken?</p>
</li>
<li>
<p>Kan engineering meerdere technische ontwerpen voorstellen?</p>
</li>
<li>
<p>Is het probleem breed genoeg, maar scherp geformuleerd?</p>
</li>
<li>
<p>Is er geen enkele designvorm in de story gestopt? (bijv. geen dropdown, tabel, modaal, knopnaam, API-veld)</p>
</li>
</ul>
<h3><strong>Goed voorbeeld</strong></h3>
<p>Story:</p>
<blockquote>
<p>Als magazijnmedewerker wil ik snel zien welke orders aandacht nodig hebben, zodat ik mijn werk efficiënt kan prioriteren.</p>
</blockquote>
<p>Mogelijke oplossingen:</p>
<ul>
<li>
<p>Kleuren/labels</p>
</li>
<li>
<p>Filter “urgent first”</p>
</li>
<li>
<p>Extra callout bovenaan het dashboard</p>
</li>
<li>
<p>Pushnotificatie workflow</p>
</li>
<li>
<p>Automatische sortering</p>
</li>
<li>
<p>Slimme prioriteitsscore</p>
</li>
</ul>
<p>👉 De story beperkt niet, maar stuurt wél richting het juiste probleem.</p>
<hr>
<h1><strong>4️⃣ Outcome meten (niet output)</strong></h1>
<p>De valkuil:</p>
<ul>
<li>
<p>Output = dingen opleveren</p>
</li>
<li>
<p>Outcome = gedragsverandering bij gebruikers die waarde levert</p>
</li>
</ul>
<p>Marty Cagan stelt: <strong>teams moeten accountable zijn voor outcomes</strong>, niet voor features.</p>
<h3>✔ Goede outcomes hebben deze eigenschappen:</h3>
<ul>
<li>
<p><strong>Meetbaar</strong></p>
</li>
<li>
<p><strong>Gedragsgericht</strong> (user behavior, niet systeemgedrag)</p>
</li>
<li>
<p><strong>Value-based</strong> (bedrijf/klant)</p>
</li>
<li>
<p><strong>Geen absolute oplossingen</strong> (niet: “3 nieuwe schermen”)</p>
</li>
</ul>
<h3>Outcome voorbeelden</h3>

Slecht (output) | Goed (outcome)
-- | --
“Nieuwe filterknoppen bouwen.” | “+20% sneller de juiste order vinden.”
“Email notificatie toevoegen.” | “-15% gemiste deadlines.”
“Nieuwe wizard opleveren.” | “Foutpercentage in het onboardingproces -30%.”
“API uitbreiden.” | “Dataverwerkingstijd terug van 20s → <5s.”


<h3>✔ Mini-template (Success Metrics)</h3>
<blockquote>
<p>We know this is successful when:<br>
– &lt;metric 1&gt; improves from X to Y<br>
– &lt;metric 2&gt; decreases from X to Y<br>
–  shows positive movement</p>
</blockquote>
<p><strong>Voorbeeld</strong></p>
<blockquote>
<p>We know this is successful when:<br>
– checkout drop-off daalt van 12% → 9%<br>
– 50% minder supporttickets over levertijden<br>
– 80% van gebruikers maakt een bewuste keuze tussen opties</p>
</blockquote>
<hr>


Hier is een **kant-en-klare user story template**, volledig gebaseerd op de principes van Marty Cagan (*Inspired*, empowered teams, problem-first, outcome-driven).
Je kunt dit 1-op-1 als standaard gebruiken voor je team.

---

# ✅ **User Story Template (Inspired-by-Marty-Cagan)**

---

## **1. User Story (Problem-Focused)**

**As a** … (type gebruiker / persona)
**I need** … (behoefte / probleem)
**So that** … (waarde / uitkomst)

---

## **2. Problem Statement (Echte klantbehoefte)**

**What problem are we solving, and for whom?**

> Users struggle with ______, resulting in ______.
> This prevents them from ______.

**Evidence / Signals:**

* Data / analytics:
* Support tickets:
* User interview insights:
* Observed behavior:

*(Het moet voelbaar worden waarom dit probleem belangrijk is.)*

---

## **3. Desired Outcome (Meetbaar, geen output)**

**We know this is successful when:**

* KPI / metric 1 verandert van X → Y
* KPI / metric 2 verbetert met X%
* Leading indicator (optioneel): ______

*(Focus op gedrag van gebruikers, niet op features.)*

---

## **4. Constraints (alleen de noodzakelijke)**

**Must-have non-negotiables:**

* Compliance / legal
* Security
* Performance
* Technical constraints (indien echt nodig)

❌ *Geen oplossingen zoals “moet een dropdown zijn” of “gebruik kleuren groen/geel”.*

---

## **5. Open Exploration Space (ruimte voor meerdere oplossingen)**

**The team can explore solutions such as:**
(*Dit is optioneel, maar helpt om richting te geven zonder restrictie.*)

* Hypothese of oplossingsrichting 1
* Hypothese 2
* Hypothese 3

**But the solution is not fixed — discovery determines the best approach.**

---

## **6. Risks / Assumptions**

* We assume that users…
* Largest unknown is…
* Risk if we ship wrong solution:…

---

## **7. Discovery Tasks (voor empowered teams)**

*(Geen implementatietaken, alleen discovery)*

* Prototype maken
* User interview of test
* Data-analyse
* Technische verkenning / feasibility check
* Experiment in A/B test

---

# 🎯 **Complete voorbeeld ingevuld**

---

## **1. User Story**

As a customer
I need to clearly understand the differences between the available delivery options
So that I can make the best choice without confusion or hesitation.

---

## **2. Problem Statement**

Users struggle to understand what the various delivery options actually mean, causing confusion and drop-off.
This prevents them from completing their purchase.

**Evidence:**

* 18% checkout abandonment on shipping step
* 50+ recent support tickets: “Welke optie moet ik kiezen?”
* User test: 4/6 deelnemers snapt het verschil niet

---

## **3. Desired Outcome**

We know this is successful when:

* Checkout drop-off daalt 12% → <9%
* Supporttickets over levertijden dalen met 30%
* Minimaal 70% van gebruikers kan in tests binnen 5 seconden de juiste keuze toelichten

---

## **4. Constraints**

* Moet alle verplichte carrierinformatie bevatten
* Moet mobiel goed leesbaar zijn

---

## **5. Open Exploration Space**

The team may explore solutions such as:

* Visual comparison
* Highlighting fastest or cheapest option
* Explanation-on-hover / tap
* Simplified naming
  But the final solution will be determined via discovery.

---

## **6. Risks / Assumptions**

* Assumption: meeste frustratie komt door terminologie
* Risk: carrierinformatie is complex en moeilijk te versimpelen

---

## **7. Discovery Tasks**

* Prototype 2–3 varianten
* Usability test met 5 gebruikers
* Analyse van supporttickets categoriseren
* Feasibility check met carrier API

---

# Wil je dat ik dit template omzet naar:

✅ een printbare PDF
✅ een Confluence-template
✅ een Notion-template
✅ een JIRA-story format (met exact de velden)
?



Hier is een **klaar-voor-gebruik JIRA user story format**, volledig afgestemd op Marty Cagan’s principes én JIRA-conventies.
Je kunt dit direct als template in JIRA zetten (bijv. als Story Template, Issue Template of in Description Default).

---

# 🟦 **JIRA User Story Template (Inspired-by-Marty-Cagan)**

**📌 *Story Summary (Titel)*
<korte beschrijving van het klantprobleem, niet de oplossing>**

---

## **🧍‍♂️ User Story**

**As a** …
**I need** …
**So that** …

---

## **❗ Problem Statement (Customer Problem)**

**What problem are we solving, and for whom?**

> Users struggle with ______, resulting in ______.
> This impacts ______.

**Evidence / Signals:**

* Analytics:
* Support tickets:
* User interviews:
* Observed behavior:

---

## **🎯 Desired Outcome (Success Criteria / Acceptance Outcomes)**

**We know this is successful when:**

* Metric 1: X → Y
* Metric 2: +/– X%
* Leading indicator (opt): ______

*(Vermijd output zoals “UI aanpassen”, focus op gedrag van de gebruiker.)*

---

## **🚫 Constraints (Non-negotiables)**

* Compliance:
* Performance:
* Security:
* Tech limitations (alleen als écht nodig):

❌ *Geen oplossingstermen zoals dropdown, modaal, tabel, kleurcodes.*

---

## **🧪 Discovery (voor het team – geen implementatie)**

* Hypotheses to explore:
* Prototype(s):
* User tests:
* Data analyse:
* Technical feasibility check:

---

## **⚠️ Risks & Assumptions**

* Assumptions:
* Risks if we choose wrong solution:

---

## **📋 Acceptance Criteria (Outcome-Based, niet UI-based)**

**Given / When / Then (Gherkin)**
Gebruik alleen gedrag en resultaten, geen visuele of technische oplossingen:

```
Given <user met behoefte>
When <actie / situatie optreedt>
Then <gewenst gedrag/resultaat>
And <meetbaar effect>
```

Voorbeeld:

```
Given a customer at the delivery step
When they view the available delivery options
Then they can explain the difference between the options within 5 seconds
And they proceed without hesitation
```

---

## **📦 (Optioneel) Suggested Exploration Paths**

*(niet verplicht, alleen richtinggevend – géén oplossingen)*

* Could explore…
* Could validate…
* Could test…

---

# Wil je dat ik ook:

* een **Story Template** maak die je als *Issue Template* in JIRA kunt importeren (JSON)?
* dezelfde structuur omzet naar een **JIRA Epic Template**?
* voorbeeldstories mét dit format invul?

Laat maar weten!

