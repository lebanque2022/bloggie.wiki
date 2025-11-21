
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

<html><head></head><body><p>Perfect — hier zijn <strong>alle drie de punten</strong> waar je om vroeg:</p>
<h1>✔️ 1) Analyse van jouw SAFe/PI-context + concrete verbeteringen</h1>
<h1>✔️ 2) Een “leaner &amp; modernere” PI Planning structuur die empowered teams ondersteunt (Marty Cagan–style)</h1>
<h1>✔️ 3) Een side-by-side vergelijking SAFe PI Planning vs. Cagan discovery-delivery</h1>
<p>Ik presenteer ze compact, concreet en toepasbaar.</p>
<hr>
<h1>🔎 <strong>1) Analyse van een typische SAFe/PI-context + verbeteringen</strong></h1>
<p>Veel organisaties ervaren dezelfde pijnpunten met PI Planning. Ik benoem ze én geef direct verbeteringen.</p>
<hr>
<h2><strong>Pijnpunt 1 — PI Planning voelt als een grote waterval-voorspellingsdag</strong></h2>
<p>Teams moeten op dag 1 al sprints kleuren, afhankelijkheden intekenen, commitments doen.</p>
<p>🔧 <strong>Verbetering:</strong></p>
<ul>
<li>
<p>Plan alleen <em>capaciteit en richting</em>, niet uitvoer.</p>
</li>
<li>
<p>Commit op <em>Outcome Objectives</em>, niet op Features.</p>
</li>
<li>
<p>Houd alle sprintplanning buiten PI Planning.</p>
</li>
</ul>
<hr>
<h2><strong>Pijnpunt 2 — Backlogs zijn te groot, te vaag of te solution-driven</strong></h2>
<p>Teams weten vaak niet <em>waarom</em> iets belangrijk is en krijgen solution-features voorgeschoteld.</p>
<p>🔧 <strong>Verbetering:</strong></p>
<ul>
<li>
<p>Werk met <strong>leaner, kleinere, probleem-gebaseerde features</strong>.</p>
</li>
<li>
<p>Voeg “Customer Problem”, “Evidence” en “Desired Outcome” toe aan elke feature.</p>
</li>
<li>
<p>Features met te onduidelijke problems: NIET plannen.</p>
</li>
</ul>
<hr>
<h2><strong>Pijnpunt 3 — PI Planning verstikt discovery</strong></h2>
<p>Veel organisaties bevriezen de PI: “We hebben het al gepland”.</p>
<p>🔧 <strong>Verbetering:</strong></p>
<ul>
<li>
<p>Start elke PI met 2 weken <strong>dual-track discovery</strong> voor belangrijke features.</p>
</li>
<li>
<p>Reserveer 10–20% capacity voor discovery <em>continu</em> binnen de PI.</p>
</li>
<li>
<p>Outcome = leidend, niet features.</p>
</li>
</ul>
<hr>
<h2><strong>Pijnpunt 4 — Afhankelijkheden leiden tot veel coördinatie en verlies van snelheid</strong></h2>
<p>SAFe worstelt hier altijd mee.</p>
<p>🔧 <strong>Verbetering:</strong></p>
<ul>
<li>
<p>Feature slicing zodat teams onafhankelijker werken.</p>
</li>
<li>
<p>Beperk aantal teams per value stream.</p>
</li>
<li>
<p>Shift naar team-owned components.</p>
</li>
<li>
<p>ART-lijntjes minimaliseren.</p>
</li>
</ul>
<hr>
<h2><strong>Pijnpunt 5 — PI Objectives lijken checklists van features</strong></h2>
<p>Teams schrijven: “Deliver story X, Y, Z”.</p>
<p>🔧 <strong>Verbetering:</strong></p>
<ul>
<li>
<p>Formuleer PI Objectives als <em>measurable outcomes</em>.<br>
Voorbeeld:<br>
❌ “Implement checkout filter.”<br>
✔️ “Users can find a product 20% faster.”</p>
</li>
</ul>
<hr>
<h1>🚀 <strong>Resultaat van bovenstaande verbeteringen</strong></h1>
<ul>
<li>
<p>PI Planning &gt; alignment moment</p>
</li>
<li>
<p>Teams &gt; empowered</p>
</li>
<li>
<p>Plannen &gt; rolling wave</p>
</li>
<li>
<p>SAFe blijft, maar voelt niet meer als waterval</p>
</li>
</ul>
<hr>
<h1>🧭 <strong>2) Lean &amp; Modern PI Planning (Cagan-style)</strong></h1>
<p>Hier is een praktische, lichtere versie van PI Planning die perfect past in SAFe, maar werkt zoals Marty Cagan het zou willen.</p>
<hr>
<h2><strong>🔹 Fase 0: Pre-PI Discovery (2–6 weken)</strong></h2>
<p>Tijdens de vorige PI:</p>
<ul>
<li>
<p>Product werkt aan probleemvalidatie</p>
</li>
<li>
<p>UX doet prototypes / experimenten</p>
</li>
<li>
<p>Tech onderzoekt haalbaarheid</p>
</li>
<li>
<p>Feature hypotheses worden aangescherpt</p>
</li>
<li>
<p>Outcome-metrics worden bepaald</p>
</li>
</ul>
<p>Resultaat: features zijn <em>probleem-gebaseerd</em>, niet solution-driven.</p>
<hr>
<h2><strong>🔹 Dag 1 ochtend — Business &amp; Product Alignment (max 2 uur)</strong></h2>
<ul>
<li>
<p>ART Vision</p>
</li>
<li>
<p>Roadmap</p>
</li>
<li>
<p>Top 5 customer problems</p>
</li>
<li>
<p>Data / evidence</p>
</li>
<li>
<p>Belangrijkste outcomes</p>
</li>
<li>
<p>Risks &amp; constraints</p>
</li>
</ul>
<p>Geen oplossing wordt nog genoemd.</p>
<hr>
<h2><strong>🔹 Dag 1 middag — Feature Breakout (lightweight)</strong></h2>
<p>Teams doen dit:</p>
<ul>
<li>
<p>Probleemspecificatie bespreken</p>
</li>
<li>
<p>Belangrijkste risico’s benoemen</p>
</li>
<li>
<p>Discovery-impact inschatten</p>
</li>
<li>
<p>Capaciteit bepalen</p>
</li>
<li>
<p>Mogelijke oplossingsrichtingen schetsen (geen commitments)</p>
</li>
</ul>
<hr>
<h2><strong>🔹 Dag 2 — Synchronisatie &amp; PI Objectives</strong></h2>
<p>Teams presenteren:</p>
<ul>
<li>
<p>De klantproblemen die ze oppakken</p>
</li>
<li>
<p>De desired outcomes</p>
</li>
<li>
<p>De belangrijkste assumptions / risico’s</p>
</li>
<li>
<p>Wat ze <em>willen leren</em> in de PI</p>
</li>
<li>
<p>Welke afhankelijkheden écht bestaan</p>
</li>
</ul>
<p>RTE en stakeholders reviewen.</p>
<p>Teams formuleren nu:</p>
<h3>✔️ <strong>Outcome-based PI Objectives</strong></h3>
<p>Geen features. Geen output. Alleen resultaten.</p>
<hr>
<h2><strong>🔹 Na PI Planning: Rolling-wave planning</strong></h2>
<p>Elke 1–2 weken:</p>
<ul>
<li>
<p>Discovery refinement</p>
</li>
<li>
<p>Prioriteit bijstellen</p>
</li>
<li>
<p>Results &amp; learning verwerken</p>
</li>
<li>
<p>Features slicing</p>
</li>
<li>
<p>Sprint-planning op teamniveau</p>
</li>
</ul>
<p>SAFe blijft intact, maar werkt modern en lean.</p>
<hr>
<h1>🔁 <strong>3) Side-by-side vergelijking: SAFe PI Planning vs. Cagan Discovery-Delivery</strong></h1>

Aspect | Klassieke SAFe | Marty Cagan (modern) | Combineerbaar?
-- | -- | -- | --
Doel | Plannen van features voor 10-12 weken | Customer problem solving | ✔ Ja → gebruik PI Planning voor alignment, niet detailplanning
Focus | Output & commitments | Outcomes & learning | ✔ Outcomes in PI Objectives
Planningsmoment | 2 dagen PI Planning | Continu discovery & planning | ✔ Rolling wave planning
Feature definitie | Vaak solution-driven | Probleem-gedreven | ✔ Gebruik problem statements
Discovery | Vaak vooraf of niet ingebakken | Continu, dual-track | ✔ 10–20% capacity reserveren
Teamrol | Afhankelijk van stakeholders | Empowered teams | ✔ Laat teams zelf oplossingen bepalen
Backlog items | Solution features, epics | Problem statements, hypotheses | ✔ Schrijf features als problemen
Feedback loops | Per PI, per sprint | Direct, doorlopend | ✔ Voer sneller testen in
Ritmes | PI, Iteration, ART sync | Continuous discovery | ✔ Beide parallel mogelijk


<hr>
<h1>🎯 <strong>Samenvatting</strong></h1>
<p>PI Planning is geen bottleneck <em>mits</em> je het gebruikt als:<br>
👉 Alignment-event<br>
👉 Niet als voorspel-event<br>
👉 Met continue discovery<br>
👉 Met problem-first features<br>
👉 Met outcome-based PI Objectives</p>
<p>En dan sluit SAFe prima aan op Marty Cagan’s “empowered teams”.</p>
<hr>


Hier is een **superpraktische, direct toepasbare PI Planning Checklist** voor Product Owners — volledig in lijn met SAFe én de principes van Marty Cagan (problem-first, outcome-driven, empowered teams).

Je kunt deze checklist gebruiken **voor, tijdens en na PI Planning**.
Hij is kort, concreet en ontworpen om bottlenecks te voorkomen.

---

# ✅ **PI PLANNING CHECKLIST (PO Edition — Lean & Cagan Inspired)**

---

# 🟦 **1. VOOR PI PLANNING (Preparation)**

### ✔ **Customer Problems scherp?**

* [ ] Elk feature begint met een ***klantprobleem***, niet een oplossing
* [ ] Probleem is concreet, onderbouwd met data/evidence
* [ ] Geen enkele feature bevat UI/technische oplossingen

### ✔ **Evidence & Insights verzameld?**

* [ ] Analytics en supportdata zijn geanalyseerd
* [ ] User feedback of interviews verwerkt
* [ ] Probleem is gevalideerd of op zijn minst aannemelijk gemaakt
* [ ] Grootste risico’s zijn benoemd

### ✔ **Feature goed voorbereid?**

* [ ] Feature is klein genoeg om binnen een PI op te leveren
* [ ] Feature bevat: Problem • Outcome • Evidence • Constraints
* [ ] Hypotheses zijn benoemd (wat willen we leren?)
* [ ] Afhankelijkheden zijn minimaal / helder

### ✔ **Outcome-metrics gedefinieerd?**

* [ ] Success criteria zijn gedragsveranderingen (outcomes)
* [ ] Niet afhankelijk van output (“story X done”)
* [ ] Metrics zijn meetbaar (X → Y)

---

# 🟦 **2. TIJDENS PI PLANNING (Alignment Event)**

### ✔ **Dag 1 — Business & Product Context**

* [ ] Helder uitgelegd *waarom* deze PI belangrijk is
* [ ] Klantproblemen staan centraal, niet oplossingen
* [ ] De topprioriteit-problemen zijn gecommuniceerd

### ✔ **Breakout met het team**

* [ ] Team begrijpt het klantprobleem
* [ ] Team bepaalt mogelijke oplossingsrichtingen (zelf!)
* [ ] Geen detailoplossingen geforceerd
* [ ] Nieuwe risico’s, vragen en aannames verzameld
* [ ] High-level capaciteit bepaald
* [ ] Afhankelijkheden besproken, maar NIET leidend gemaakt
* [ ] Team bepaalt zelf hoeveel zij op zich nemen

### ✔ **Draft PI Objectives (Outcome-based!)**

* [ ] Objectives zijn geformuleerd als resultaten, niet features
* [ ] Geen technische taal
* [ ] Geen expliciete oplossingstaal
* [ ] Een business owner kan de waarde begrijpen binnen 5 seconden

---

# 🟦 **3. DAG 2 — Final Alignment & Commitment**

### ✔ **Teams presenteren hun inzichten**

* [ ] Problem statement
* [ ] Waarom dit belangrijk is
* [ ] Verwachte outcomes
* [ ] Grootste risico’s / aannames
* [ ] Eventuele afhankelijkheden

### ✔ **Business & Product review**

* [ ] Objectives matchen business priorities
* [ ] Legacy commitments of politieke push worden voorkomen
* [ ] Verticaal (business) en horizontaal (teams) alignment bereikt

### ✔ **PI Objectives definitief**

* [ ] Geprioriteerd (stretch + committed)
* [ ] Outcome-based
* [ ] Begrijpelijk voor iedereen
* [ ] Geen lijst features
* [ ] Geen story-niveau detail

---

# 🟦 **4. NA PI PLANNING (Execution & Discovery)**

### ✔ **Rolling-wave planning start**

* [ ] Refinement elke week
* [ ] Continuous discovery ingeregeld
* [ ] Nieuwe inzichten kunnen objectives aanpassen (SAFE: allowed!)
* [ ] Story slicing gebeurt samen, niet door de PO alleen

### ✔ **Hyperfocus op Outcomes**

* [ ] Team meet de progressie op outcomes
* [ ] Output = middel, niet doel
* [ ] Experiments & prototypes toegestaan tijdens de PI
* [ ] Leren wordt actief verzameld en gedeeld

### ✔ **Inspect & Adapt voorbereiden**

* [ ] Wat hebben we geleerd?
* [ ] Welke features waren verkeerde aannames?
* [ ] Wat is de true customer impact geweest?

---

# ⭐ **BONUS — Anti-Pattern Checklist (voorkom deze!)**

* [ ] ❌ Features gevuld met oplossing (dropdown, modaal, API X)
* [ ] ❌ PI Objectives = lijstje stories
* [ ] ❌ Plannen alsof dit 12 weken bevroren staat
* [ ] ❌ Stakeholders bepalen *hoe* teams het moeten bouwen
* [ ] ❌ Geen discovery binnen de PI
* [ ] ❌ Afhankelijkheden bepalen de planning i.p.v. waarde
* [ ] ❌ Teams krijgen taken, geen problemen

---

# 🎁 Wil je deze checklist als:

* **printbare PDF**
* **A4 poster**
* **Confluence template**
* **JIRA checklist format**
* **PowerPoint slide / slide deck**

Laat maar weten — ik maak ‘m meteen voor je klaar.

Hier is de **JIRA-geschikte checklist** in exact het formaat dat JIRA ondersteunt (met `- [ ]` checkboxes).
Je kunt dit **direct kopiëren** in het *Description*-veld van een Issue Template, Story, Feature, PI Prep Ticket, of Confluence.

---

# 🟦 **📋 PI PLANNING CHECKLIST (PO – JIRA FORMAT)**

---

## **1. VOOR PI PLANNING — PREPARATION**

### **Customer Problem**

* [ ] Feature beschrijft een **klantprobleem**, geen oplossing
* [ ] Probleem is onderbouwd met data / bewijs
* [ ] Probleem is specifiek en helder geformuleerd

### **Evidence**

* [ ] Analytics gebruikt
* [ ] Supporttickets bekeken
* [ ] User feedback / interviews verwerkt
* [ ] Grootste risico’s en aannames benoemd

### **Feature Readiness**

* [ ] Feature is klein genoeg voor één PI
* [ ] Feature bevat: **Problem – Outcome – Evidence – Constraints**
* [ ] Hypotheses zijn geformuleerd
* [ ] Afhankelijkheden zijn minimaal en duidelijk

### **Desired Outcomes**

* [ ] Outcome-metrics (X → Y) gedefinieerd
* [ ] Outcome = gedrag van gebruiker, niet output
* [ ] Criteria meetbaar en realistisch

---

## **2. TIJDENS PI PLANNING — DAG 1**

### **Business & Product Context**

* [ ] Klantproblemen helder gepresenteerd
* [ ] Prioriteiten van business duidelijk
* [ ] Geen oplossingstaal in de briefing

### **Breakout met het Team**

* [ ] Team begrijpt het klantprobleem
* [ ] Team bedenkt mogelijke oplossingsrichtingen
* [ ] Geen detailplanning / geen sprintplanning
* [ ] Capaciteit bepaald
* [ ] Afhankelijkheden besproken, maar niet leidend
* [ ] Risico’s, vragen en aannames verzameld

### **Draft PI Objectives**

* [ ] Objectives zijn *outcome-based*
* [ ] Geen features of stories in objectives
* [ ] Duidelijk en begrijpelijk voor stakeholders

---

## **3. TIJDENS PI PLANNING — DAG 2**

### **Team Presentations**

* [ ] Problem statement
* [ ] Waarom dit probleem prioriteit heeft
* [ ] Desired outcomes
* [ ] Belangrijkste risico’s / aannames
* [ ] Afhankelijkheden besproken

### **Alignment & Commitment**

* [ ] Business stemt in met de gekozen problemen
* [ ] Doelen passen binnen de ART-prioriteiten
* [ ] Geen politieke “must-haves” toegevoegd

### **Final PI Objectives**

* [ ] Outcome-based
* [ ] Geprioriteerd (committed + stretch)
* [ ] Zonder solution/output taal
* [ ] Duidelijk voor niet-technische stakeholders

---

## **4. NA PI PLANNING — EXECUTION**

### **Rolling-Wave Planning**

* [ ] Wekelijkse refinement
* [ ] Continuous discovery ruimte (10–20%)
* [ ] Features worden ge-sliced zodra nieuwe info binnenkomt
* [ ] Objectives aanpassen bij nieuwe inzichten (allowed!)

### **Outcome Focus**

* [ ] Team meet voortgang op outcomes
* [ ] Experiments toegestaan binnen de PI
* [ ] Feedback wordt continu verwerkt

### **Inspect & Adapt**

* [ ] Wat hebben we geleerd?
* [ ] Impact gemeten?
* [ ] Verkeerde aannames gedocumenteerd?
* [ ] Verbeterpunten voor volgende PI

---

## **5. ANTI-PATTERN CHECK (BELANGRIJK!)**

* [ ] ❌ Features bevatten UI-oplossingen (dropdown, modaal, etc.)
* [ ] ❌ PI Objectives = lijst met features/stories
* [ ] ❌ Planning wordt gezien als “bevroren”
* [ ] ❌ Stakeholders bepalen *hoe* teams moeten bouwen
* [ ] ❌ Geen discovery binnen de PI
* [ ] ❌ Afhankelijkheden bepalen de planning i.p.v. waarde
* [ ] ❌ Teams krijgen taken i.p.v. problemen

---

Hier is een **Confluence-klare template** die je 1-op-1 kunt kopiëren in Confluence.
Hij gebruikt standaard Confluence-opmaak, headings, tables, en checkboxes die Confluence herkent (`[]` → echte checkboxes).

Je kunt dit gebruiken als:

* PI Planning Preparation Template
* PO Checklist
* Standaard Feature Template
* ART- of Team-level checklist

---

# 🟦 **📘 PI PLANNING CHECKLIST TEMPLATE (CONFLUENCE)**

*(Copy + Paste dit rechtstreeks in Confluence)*

---

# **PI Planning Checklist (PO – Lean & Cagan Inspired)**

---

## **1. VOOR PI PLANNING — Preparation**

### **Customer Problem**

* [ ] Feature beschrijft een **klantprobleem**, geen oplossing
* [ ] Probleem is duidelijk en concreet geformuleerd
* [ ] Probleem is onderbouwd met data / evidence

### **Evidence**

* [ ] Analytics geanalyseerd
* [ ] Supporttickets geclusterd en beoordeeld
* [ ] User feedback of interviewinzichten verwerkt
* [ ] Grootste risico’s en aannames benoemd

### **Feature Readiness**

* [ ] Feature past binnen één PI (grootte OK)
* [ ] Feature bevat: **Problem – Outcome – Evidence – Constraints**
* [ ] Hypotheses zijn bekend (wat willen we leren?)
* [ ] Afhankelijkheden minimaal en duidelijk

### **Desired Outcomes**

* [ ] Outcome-metrics gedefinieerd (X → Y)
* [ ] Metrics beschrijven gedrag van gebruikers, niet output
* [ ] Succescriteria zijn meetbaar en realistisch

---

## **2. TIJDENS PI PLANNING — Dag 1**

### **Business & Product Context**

* [ ] Klantproblemen duidelijk gepresenteerd
* [ ] Prioriteiten van de business afgestemd
* [ ] Geen oplossingen of UI/tech details gedeeld

### **Breakout met het Team**

* [ ] Team begrijpt het klantprobleem volledig
* [ ] Team bedenkt zelf mogelijke oplossingsrichtingen
* [ ] Geen detailplanning van sprints
* [ ] Capaciteit besproken
* [ ] Afhankelijkheden in kaart gebracht (maar niet leidend)
* [ ] Nieuwe risico’s, vragen en aannames verzameld

### **Draft PI Objectives**

* [ ] Objectives zijn **outcome-based**
* [ ] Geen lijst stories of features
* [ ] Objectives zijn begrijpelijk voor stakeholders

---

## **3. TIJDENS PI PLANNING — Dag 2**

### **Team Presentations**

* [ ] Problem statement gedeeld
* [ ] Waarom dit probleem prioriteit heeft is duidelijk
* [ ] Desired outcomes gepresenteerd
* [ ] Belangrijkste risico’s / aannames gedeeld
* [ ] Afhankelijkheden afgestemd

### **Alignment & Commitment**

* [ ] Stakeholders akkoord met prioriteiten
* [ ] Geen politieke “must-haves” toegevoegd
* [ ] Waarde van elk objective helder

### **Final PI Objectives**

* [ ] Outcome-based
* [ ] Geprioriteerd (committed & stretch)
* [ ] Zonder solution- of output-taal
* [ ] Duidelijk voor niet-technische stakeholders

---

## **4. NA PI PLANNING — Execution**

### **Rolling-Wave Planning**

* [ ] Wekelijkse refinement ingepland
* [ ] Continuous discovery (10–20%) beschikbaar
* [ ] Features worden kleiner gemaakt zodra nieuwe info komt
* [ ] Objectives kunnen worden aangepast bij nieuwe inzichten

### **Outcome Focus**

* [ ] Team meet voortgang op outcomes
* [ ] Experimenten toegestaan binnen de PI
* [ ] Feedback wordt continu verwerkt

### **Inspect & Adapt**

* [ ] Wat hebben we geleerd?
* [ ] Wat was de impact voor klanten?
* [ ] Verkeerde aannames gedocumenteerd?
* [ ] Verbeterpunten voor volgende PI

---

## **5. Anti-Pattern Check (Belangrijk!)**

* [ ] ❌ Features bevatten oplossingen (dropdowns, modals, UI elementen)
* [ ] ❌ PI Objectives zijn lijstjes werkitems
* [ ] ❌ PI Planning wordt als “bevroren sprintplanning” gebruikt
* [ ] ❌ Stakeholders bepalen de oplossing
* [ ] ❌ Discovery ontbreekt binnen de PI
* [ ] ❌ Afhankelijkheden bepalen de planning i.p.v. waarde
* [ ] ❌ Teams krijgen taken i.p.v. problemen

---

# 🎯 **Korte samenvatting die je als titel of intro kunt gebruiken:**

> Deze checklist helpt Product Owners om SAFe PI Planning leaner, impactvoller en meer “Marty Cagan inspired” te maken.
> Focus op klantproblemen, outcomes, discovery en empowered teams — niet op upfront oplossingen of voorspellingsplanning.

---

Het bepalen van **job size** (of **job size estimate**) voor een feature of epic is lastig omdat het *niet* bedoeld is als een exacte schatting, maar als een **relatieve maat voor inspanning + onzekerheid + risico**.
SAFe (en Marty Cagan ook) benadrukken allebei: *je hoeft niet te weten hoe lang het duurt — je moet weten hoe groot het ongeveer is*.

Hier is een aanpak die werkt in **elke ART**, lean, snel en zonder dat je in oplossingen schiet.

---

# 🎯 **1. Begrijp eerst: job size is niet hetzelfde als story points**

Job size voor features/epics is:

* Geen precieze schatting
* Geen som van stories
* Niet lineair
* Niet gegrond in detailniveau
* Absoluut **niet** bedoeld als planningstool

Job size = **grootte, complexiteit, en onzekerheid gecombineerd** in een *relatieve* score.

---

# 🧩 **2. Job size = 3 factoren**

Gebruik dit eenvoudige model:

## **A) Complexity (technisch + functioneel)**

* Hoeveel systemen raken we?
* Hoeveel afhankelijkheden?
* Niet alleen bouwen, maar testen, integreren, deployen.

## **B) Uncertainty / Ambiguity**

* Hoeveel weten we *niet*?
* Hoeveel discovery is nodig?
* Hoeveel aannames moeten nog worden gevalideerd?

## **C) Effort / Work Volume**

* Hoeveel werk lijkt er ongeveer te zitten?
* Hoeveel mensen en specialismes nodig?
* Hoeveel stappen / componenten?

👉 Job size is dus:
**Complexity × Uncertainty × Effort**

---

# 🎛️ **3. De beste manier: gebruik een vaste schaal**

De meeste ART’s werken goed met:

### **XS – S – M – L – XL**

of

### **1 – 2 – 3 – 5 – 8 (Fibonacci)**

Het gaat om **consistentie**, niet nauwkeurigheid.

---

# 🔍 **4. Hoe bepaal je die schaal? (Praktisch)**

Gebruik een **relative sizing workshop** (10–20 min per PI):

1. Print alle features / epics (virtueel = ok)
2. Leg ze willekeurig neer
3. Kies 1 referentie-feature die iedereen kent
4. Schaal de rest door te vragen:

### **“Is deze groter of kleiner dan onze referentie? En hoeveel?”**

Teams stemmen met:
👍 kleiner
✋ gelijk
👎 groter

Pas de positie aan. Herhaal.

Je bent klaar zodra:

* niemand sterk bezwaar heeft
* je job sizes per categorie kunt markeren

Dit is **extreem snel**, **team-driven** en **nauw genoeg**.

---

# 🛑 **5. Wat NIET doen (maar bijna iedereen fout doet)**

### ❌ Features opsplitsen in stories → story points optellen

→ Dit werkt niet: je maakt solution-sizing van iets dat nog discovery nodig heeft.

### ❌ Tijdschattingen (“2 weken werk”)

→ Je weet dit simpelweg niet; te veel onbekenden.

### ❌ Architect schat → team implementeert

→ Job size moet altijd een *teamgeschatte waarde* zijn.

### ❌ Feature-level commits doen op basis van job size

→ Job size zegt niets over deadlines, alleen over relatieve omvang.

---

# 🎯 **6. Hoe vaak update je job size?**

**Zodra discovery nieuwe info geeft.**
Job size is niet statisch.

Veel ART’s doen:

* Job size bij creation
* Job size bij feature refinement
* Final job size bij PI Planning

---

# 🧪 **7. Een eenvoudige job size scoring sheet**

Gebruik deze 3 vragen:

## **Complexiteit — 1 tot 3 punten**

* 1 = 1 systeem / 1 team
* 2 = meerdere systemen of integraties
* 3 = cross-ART of high complexity

## **Onzekerheid — 1 tot 3 punten**

* 1 = duidelijk, bekend domein
* 2 = gedeeltelijk discovery
* 3 = onbekend, aannames, risico’s

## **Effort — 1 tot 3 punten**

* 1 = klein volume werk
* 2 = gemiddeld volume
* 3 = groot volume

Totaalscore:

* **3–4 = S**
* **5–6 = M**
* **7–9 = L / XL**

Dit werkt verrassend goed in de praktijk.

---

# 💡 **Extra tip (Marty Cagan-style): slice op probleem, niet op oplossing**

Als job size te groot wordt → je hebt waarschijnlijk een **solution-based** feature.
Dan moet je slicen op:

* subset van gebruikers
* subset van workflows
* subset van use cases
* subset van varianten of segmenten
* eerste learning-opportunity

**Discovery-first slicing** maakt features kleiner én duidelijker.

---

# 👋 Wil je dat ik:

* een **Confluence Job Size Template** maak?
* een **JIRA Field + Automation** ontwerp voor job size scoring?
* job size voorbeelden uitwerken op basis van jouw eigen features?



