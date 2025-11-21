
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



