---
tags:
  - studieguide
  - tenta
  - CM1000
  - matematik
  - KTH
  - year2026
created: 2026-11-17
updated: 2026-11-26
description: "Komplett studieplan, utvalda tentauppgifter, egna övningsuppgifter och simulerade KS2-prov för Område 8 (Kombinatorik) i CM1000."
---

# CM1000 Studieguide - Kap 08 Kombinatorik KS2

Den här guiden är ditt kompletta träningspaket för **Område 8 (Kombinatorik)** inför Kontrollskrivning 2 (KS2, 30/11) i CM1000 Diskret Matematik. Allt innehåll bygger på en genomgång av samtliga 39 kombinatorikuppgifter på 53 skrivningar (HT2019–HT2025) och examinatorns besked på Canvas inför HT2026.

> [!IMPORTANT] Examinatorns besked och vad som inte står på formelbladet
> 1. **Inga abstrakta bevis på skriftlig KS2:** Examinatorn har meddelat att abstrakta "visa att"-bevis för godtyckliga $n$ (alla 6 uppgifter av typen *Binomialidentitet och bevis*, $15{,}4\,\%$) hör till muntan och inte prövas på godkäntdelarna på skrivningarna. Kvar blir **33 av 39 historiska uppgifter ($84{,}6\,\%$)** fördelade över fem konkreta beräkningstyper som alla roterar jämnt på KS.
> 2. **Vad som står och saknas på HT26-formelbladet (s. 4):** Det nya bladet (*"Formelsamling för KS1 i CM1000 HT26"*, som täcker kapitel 1–4, 7 och 8) ger formlerna för fakultet, $P(n,k)$, $\binom{n}{k}$, **multinomialtal** $\binom{n}{k_1, k_2, \dots, k_m}$, inklusion–exklusion (2 och 3 mängder), hela **2×2-tabellen för urval / kulor i lådor** ($n^k$, $P(n,k)$, $\binom{n+k-1}{k}$, $\binom{n}{k}$), binomialsatsen och Pascals formel. Bladet saknar **fortfarande** namngivna regler för **multiplikationsprincipen**, **additionsprincipen**, **komplementknepet**, **luckmetoden**, **heltalsdivision $\lfloor N/d \rfloor$ / $\operatorname{lcm}$** och knepet **"lägg en i varje låda/urna först"**.
> 3. **Två hårda redovisningsregler:** **Venndiagram är förbjudna i den inlämnade lösningen** (får bara ritas på kladdpapper), och **rå uppräkning utan systematiskt resonemang ger 0 poäng**.

---

## 1. Studieplan & Optimal Inlärningsordning (5 Steg)

Till skillnad från grafteorin (där en enda algoritm dominerar KS) sprids kombinatorikuppgifterna på ordinarie KS helt jämnt mellan de fem konkreta uppgiftstyperna: **Urval ($28{,}6\,\%$)**, **Anagram ($28{,}6\,\%$)**, **Binomialutveckling ($28{,}6\,\%$)** och **Inklusion–exklusion ($14{,}3\,\%$, senast på HT2025 KS2)**, medan **Kulor i urnor ($40{,}0\,\%$ på KS4)** är en återkommande favorit på omtags-KS och tenta. Vi läser dem i den ordning där varje steg ger verktygen som behövs i nästa:

```mermaid
flowchart LR
    S1["Steg 1: Räkneprinciper & Urval (23,1 %)"] --> S2["Steg 2: Inklusion & Exklusion (17,9 %)"]
    S2 --> S3["Steg 3: Anagram & Luckmetoden (15,4 %)"]
    S3 --> S4["Steg 4: Kulor i Urnor (15,4 %)"]
    S4 --> S5["Steg 5: Binomialutveckling (12,8 %)"]
```

### Steg 1: Räkneprinciper, Urval & Komplementknepet ($23{,}1\,\%$ totalt, $28{,}6\,\%$ på KS)

- **Varför först:** Alla andra kombinatorikuppgifter bygger på att du kan dela upp ett problem i steg eller fall och välja rätt grundformel.
- **Kärnverktyg:**
  - **Multiplikationsprincipen:** När ett val görs i flera **oberoende steg efter varandra** multiplicerar du antalet val i varje steg.
  - **Additionsprincipen:** När du delar upp i **disjunkta fall** (fall som utesluter varandra) räknar du varje fall för sig och adderar dem.
  - **Ordning eller inte ($\binom{n}{k}$ vs $P(n,k)$):** Spelar ordningen ingen roll (välja en kommitté eller en delmängd) använder du $\binom{n}{k} = \frac{n!}{k!(n-k)!}$. Spelar ordningen roll (välja en kod eller placera ut olika personer på numrerade platser) använder du $P(n,k) = \frac{n!}{(n-k)!}$ eller $n!$.
  - **Komplementknepet ("alla minus de förbjudna"):** När uppgiften innehåller villkor som *"minst en..."*, *"inte alla av samma färg"* eller *"får inte börja med 0"*, räknar du **alla möjliga utfall minus de förbjudna utfallen**.

### Steg 2: Inklusion och Exklusion ($17{,}9\,\%$ totalt – kom på både KS2 och Tenta HT2025!)

- **Varför som steg 2:** Det här var uppgiften på **senaste KS2 (HT2025 KS2 U8)** och på **senaste ordinarie tentan (HT2025 Tentamen U8)**. Den bygger direkt vidare på komplementknepet när de förbjudna fallen överlappar varandra.
- **Kärnverktyg:**
  - **Formeln (Venndiagram förbjudna i lösningen!):** För två mängder gäller
    $$
    |A \cup B| = |A| + |B| - |A \cap B|
    $$
    och för tre mängder gäller
    $$
    |A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|
    $$
  - **Delbarhet via heltalsdivision:** Antalet heltal i $\{1, 2, \dots, N\}$ som är delbara med $d$ är heltalsdelen $\lfloor N/d \rfloor$.
  - **Snitt av delbarhet:** Ett tal är delbart med både $a$ och $b$ precis när det är delbart med $\operatorname{lcm}(a,b)$. När $\gcd(a,b) = 1$ (relativt prima) är $\operatorname{lcm}(a,b) = a \cdot b$, så snittet har storlek $\lfloor N/(ab) \rfloor$.

### Steg 3: Anagram, Omordning & Luckmetoden ($15{,}4\,\%$ totalt, $28{,}6\,\%$ på KS)

- **Varför som steg 3:** När du behärskar urval med $\binom{n}{k}$ kan du lösa alla ord- och sifferproblem genom att välja platser för en bokstavssort i taget eller räkna direkt med multinomialtal.
- **Kärnverktyg:**
  - **Ord med upprepade bokstäver:** Om ett ord har $n$ bokstäver där en bokstav förekommer $k_1$ gånger och en annan $k_2$ gånger, väljer du först platser för första sorten på $\binom{n}{k_1}$ sätt, sedan för andra sorten bland de kvarvarande på $\binom{n-k_1}{k_2}$ sätt, eller skriver direkt med HT26-bladets **multinomialtal**: $\binom{n}{k_1, k_2, \dots, k_r} = \frac{n!}{k_1! k_2! \cdots k_r!}$ (som i lärarens facit till `TALLTITA`).
  - **Tal som inte får börja med 0:** Räkna alla omordningar av siffrorna och dra bort de omordningar där första siffran är låst till $0$.
  - **Luckmetoden ("inga två lika bredvid varandra"):** Om inga två `A` får stå intill varandra, ordna först **alla övriga $m$ bokstäver**. Runt och mellan dem uppstår exakt **$m + 1$ luckor** (`_ X _ X _ ... _ X _`). Välj sedan vilka luckor som ska få varsitt `A` på $\binom{m+1}{r}$ sätt och multiplicera.
  - **Kombinerat urval + ordning:** Om du först ska välja ut $k$ olika bokstäver från två ord och sedan bilda ett ord av dem, dela först upp i disjunkta fall för **vilka bokstäver som väljs** (addera fallen) och multiplicera sedan summan med **$k!$** för att ordna dem.

### Steg 4: Kulor i Urnor & Fördelning ($15{,}4\,\%$ totalt, $40{,}0\,\%$ på KS4)

- **Varför som steg 4:** Urnproblemen kräver att du håller isär **identiska** och **olika** objekt och kombinerar oberoende steg per färg.
- **Kärnverktyg:**
  - **Identiska kulor i olika urnor (oordnat val med återläggning):** Formeln står i 2×2-tabellen på HT26-formelbladet (s. 4, raden *med återläggning* och kolumnen *oordnat (identiska kulor)*). Antalet sätt att placera $k$ **identiska** kulor i $n$ **olika** urnor (utan begränsning) är
    $$
    \binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1}
    $$
  - **Knepet "lägg en i varje urna först":** Om varje urna måste innehålla **minst en** kula av en viss färg (och kulorna i den färgen är identiska), lägger du först 1 kula i varje av de $n$ urnorna. Det kan göras på **exakt $1$ sätt** eftersom kulorna är identiska! Därefter fördelar du de kvarvarande $k - n$ kulorna fritt i de $n$ urnorna med formeln ovan.
  - **Flera färger:** Behandla varje färg som ett eget steg och multiplicera antalen enligt multiplikationsprincipen.
  - **Skillnaden mellan identiska och unika objekt:** Om det i stället är $k$ **olika personer** som väljer mellan $n$ olika båtar/urnor har varje person $n$ val (eller väljs som delmängder med vanliga binomialtal $\binom{k}{r}$). Formeln $\binom{n+k-1}{k}$ får **aldrig** användas på unika personer!

### Steg 5: Binomialutveckling & Konstantterm ($12{,}8\,\%$ totalt, $28{,}6\,\%$ på KS)

- **Varför sist:** Det här är en ren algebraisk användning av binomialsatsen som är helt fristående från räkneprinciperna och ger snabba, säkra poäng.
- **Kärnverktyg:**
  - **Allmänna termen i binomialsatsen:** I utvecklingen av $(a + b)^n = \sum_{k=0}^n \binom{n}{k} a^{n-k} b^k$ har term nummer $k$ (för heltal $0 \le k \le n$) utseendet
    $$
    T_k = \binom{n}{k} a^{n-k} b^k
    $$
  - **Samla $x$-potensen till $x^{E(k)}$:** Skriv om $\frac{1}{x^m} = x^{-m}$ och $\sqrt{x} = x^{1/2}$. Bryt ut alla konstanter och tecken framför $x$, och samla alla $x$-faktorer till en enda potens $x^{E(k)}$.
  - **Lösa exponentekvationen:**
    - För **konstantterm** (oberoende av $x$): sätt $E(k) = 0$.
    - För koefficienten framför **$x^m$**: sätt $E(k) = m$.
  - **Heltalskravet:** En sådan term finns **endast om** ekvationen ger ett **heltal $k$** som uppfyller $0 \le k \le n$. Om $k$ blir ett bråk (t.ex. $k = 51/5$) finns ingen sådan term!

---

## 2. Utvalda Verifierade Tentauppgifter (Steg 1–5)

Här är 8 äkta skrivningsuppgifter hämtade direkt ur CM1000-arkivet (HT2022–HT2025) som täcker alla 5 stegen. Försök lösa uppgiften själv på papper innan du fäller ut lösningsförslaget.

---

### Uppgift 2.1 (`HT2022 KS3 U8`) — Steg 1: Urval med falluppdelning

**Uppgift:** Betrakta en samling med $5$ män och $4$ kvinnor. På hur många sätt kan man välja en styrelse bestående av $5$ personer ur denna samling om man kräver att antalet kvinnor i styrelsen är större än antalet män i styrelsen?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi ska välja ut en oordnad grupp på $5$ personer (en styrelse har inga specifika poster här, så ordningen spelar ingen roll $\implies$ vi använder binomialtal $\binom{n}{k}$).

Villkoret är att **antalet kvinnor $>$ antalet män** bland de $5$ valda. Eftersom totala antalet i styrelsen är $5$, betyder "fler kvinnor än män" att det måste vara minst $3$ kvinnor:
- **Fall 1 (3 kvinnor och 2 män):** Vi väljer $3$ av de $4$ kvinnorna på $\binom{4}{3}$ sätt och $2$ av de $5$ männen på $\binom{5}{2}$ sätt. Enligt multiplikationsprincipen ger detta $\binom{4}{3} \cdot \binom{5}{2} = 4 \cdot 10 = 40$ styrelser.
- **Fall 2 (4 kvinnor och 1 man):** Vi väljer alla $4$ kvinnorna på $\binom{4}{4}$ sätt och $1$ av de $5$ männen på $\binom{5}{1}$ sätt. Enligt multiplikationsprincipen ger detta $\binom{4}{4} \cdot \binom{5}{1} = 1 \cdot 5 = 5$ styrelser.
- **Fall 3 (5 kvinnor och 0 män):** Går inte, eftersom det bara finns $4$ kvinnor totalt i samlingen!

Eftersom Fall 1 och Fall 2 utesluter varandra (disjunkta fall) lägger vi ihop dem med additionsprincipen: $40 + 5 = 45$ sätt.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

För att en styrelse med $5$ personer ska ha fler kvinnor än män krävs minst $3$ kvinnor. Eftersom det totalt finns $4$ kvinnor uppstår två disjunkta fall:

- **Fall 1 ($3$ kvinnor och $2$ män):** Kan enligt multiplikationsprincipen väljas på
  $$
  \binom{4}{3}\binom{5}{2} = 4 \cdot \frac{5 \cdot 4}{2 \cdot 1} = 4 \cdot 10 = 40 \text{ sätt.}
  $$
- **Fall 2 ($4$ kvinnor och $1$ man):** Kan enligt multiplikationsprincipen väljas på
  $$
  \binom{4}{4}\binom{5}{1} = 1 \cdot 5 = 5 \text{ sätt.}
  $$
(Fallet med $5$ kvinnor är omöjligt då det endast finns $4$ kvinnor.)

Enligt additionsprincipen är det totala antalet styrelser $40 + 5 = 45$.

**Svar:** $45$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att glömma nämna varför 5 kvinnor inte räknas:** Skriv en kort parentes om att det bara finns $4$ kvinnor så att examinatorn ser att du inte glömt fallet $5+0$.
- **Att multiplicera fallen i stället för att addera dem:** Man väljer *antingen* Fall 1 *eller* Fall 2 (additionsprincipen), men *inom* varje fall väljer man både kvinnor *och* män (multiplikationsprincipen).
- **Dubbelräkning via "välj 3 kvinnor först, sedan 2 valfria av resten":** Om du räknar $\binom{4}{3} \cdot \binom{6}{2} = 4 \cdot 15 = 60$ räknar du varje styrelse med $4$ kvinnor fyra gånger! Dela alltid upp i exakta antal per kategori.

</details>

---

### Uppgift 2.2 (`HT2023 Fx2 U8`) — Steg 1: Urval med komplementknepet

**Uppgift:** En urna innehåller $5$ blå, $4$ gula och $3$ röda kulor. På hur många sätt kan man välja två olikfärgade kulor (utan återläggning)? Alla kulor ses som olika, så svaret "$3$ sätt" är fel.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Totalt finns det $5 + 4 + 3 = 12$ olika kulor i urnan. Vi ska plocka ut ett oordnat par ($2$ kulor) som har **olika färg**.
Du kan räkna detta på två lika bra sätt:
1. **Med komplementknepet (snabbast vid många färger):** Räkna **alla** möjliga par ur de $12$ kulorna, vilket är $\binom{12}{2} = \frac{12 \cdot 11}{2} = 66$. Dra sedan bort de **förbjudna paren** där båda kulorna har **samma färg**:
   - Två blå: $\binom{5}{2} = 10$
   - Två gula: $\binom{4}{2} = 6$
   - Två röda: $\binom{3}{2} = 3$
   Antalet tillåtna par blir $66 - 10 - 6 - 3 = 47$.
2. **Med direkt falluppdelning:** Addera de tre tillåtna färgkombinationerna:
   - Blå + gul: $5 \cdot 4 = 20$
   - Blå + röd: $5 \cdot 3 = 15$
   - Gul + röd: $4 \cdot 3 = 12$
   Summan blir $20 + 15 + 12 = 47$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Totalt finns $5 + 4 + 3 = 12$ olika kulor, vilket ger $\binom{12}{2} = \frac{12 \cdot 11}{2} = 66$ möjliga par av kulor totalt.

Vi räknar antalet förbjudna par (där båda kulorna har samma färg):
- Två blå kulor: $\binom{5}{2} = 10$ sätt.
- Två gula kulor: $\binom{4}{2} = 6$ sätt.
- Två röda kulor: $\binom{3}{2} = 3$ sätt.

Enligt additionsprincipen finns $10 + 6 + 3 = 19$ enfärgade par. Med komplementprincipen blir antalet par med två olikfärgade kulor:
$$
66 - 19 = 47
$$

**Svar:** $47$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att ta hänsyn till ordningen ($12 \cdot 11$ istället för $\binom{12}{2}$):** Att "välja två kulor" utan att nämna första och andra dragningen betyder ett oordnat val. Om du räknar ordnade par måste du dela med $2$ på slutet.
- **Att blanda ihop identiska och olika kulor:** Uppgiften påpekar uttryckligen att alla kulor ses som olika (t.ex. numrerade $B_1, \dots, B_5$).

</details>

---

### Uppgift 2.3 (`HT2025 KS2 U8`) — Steg 2: Inklusion–exklusion med delbarhet

**Uppgift:** Hur många av de jämna heltalen mellan $1$ och $10\,000$ är delbara med $3$ eller $5$? ($10\,000$ ingår.)

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Detta var kombinatorikuppgiften på **senaste KS2 (HT2025)**!
Vi tittar bara på de **jämna** heltalen i $\{1, 2, \dots, 10\,000\}$. Ett jämnt tal i detta intervall kan skrivas som $2k$ där $k \in \{1, 2, \dots, 5000\}$ (eftersom $2 \cdot 5000 = 10\,000$).
Alternativt kan vi tänka direkt i $\{1, \dots, 10\,000\}$: att ett tal är jämnt *och* delbart med $3$ betyder att det är delbart med $\operatorname{lcm}(2,3) = 6$, och jämnt *och* delbart med $5$ betyder delbart med $\operatorname{lcm}(2,5) = 10$.

Det enklaste är att arbeta med $k \in \Omega = \{1, 2, \dots, 5000\}$: eftersom $\gcd(2, 3) = 1$ och $\gcd(2, 5) = 1$, är $2k$ delbart med $3$ precis när $k$ är delbart med $3$, och delbart med $5$ precis när $k$ är delbart med $5$.
Låt:
- $A = \{k \in \{1, \dots, 5000\} : 3 \mid k\}$
- $B = \{k \in \{1, \dots, 5000\} : 5 \mid k\}$

Då är snittet $A \cap B = \{k \in \{1, \dots, 5000\} : 15 \mid k\}$ eftersom $\gcd(3, 5) = 1$. Med heltalsdivision får vi:
- $|A| = \lfloor 5000 / 3 \rfloor = 1666$ (eftersom $3 \cdot 1666 = 4998$)
- $|B| = \lfloor 5000 / 5 \rfloor = 1000$
- $|A \cap B| = \lfloor 5000 / 15 \rfloor = 333$ (eftersom $15 \cdot 333 = 4995$)

Principen om inklusion och exklusion ger $|A \cup B| = 1666 + 1000 - 333 = 2333$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

De jämna heltalen i $\{1, 2, \dots, 10\,000\}$ kan skrivas som $2k$ där $k \in \{1, 2, \dots, 5000\}$. Eftersom $\gcd(2, 3) = 1$ och $\gcd(2, 5) = 1$ är $2k$ delbart med $3$ respektive $5$ precis då $k$ är delbart med $3$ respektive $5$.

Inför mängderna i grundmängden $\{1, 2, \dots, 5000\}$:
- $A = \{k : 3 \mid k\}$, vilket ger $|A| = \lfloor 5000/3 \rfloor = 1666$.
- $B = \{k : 5 \mid k\}$, vilket ger $|B| = \lfloor 5000/5 \rfloor = 1000$.
- $A \cap B = \{k : 15 \mid k\}$ (då $\gcd(3, 5) = 1$), vilket ger $|A \cap B| = \lfloor 5000/15 \rfloor = 333$.

Enligt principen om inklusion och exklusion är det sökta antalet:
$$
|A \cup B| = |A| + |B| - |A \cap B| = 1666 + 1000 - 333 = 2333
$$

**Svar:** $2333$.

#### Del 3: Vanliga fel & fällor

- **Att missa ordet "jämna" i uppgiftstexten:** Om man räknar på alla $10\,000$ tal ($3333 + 2000 - 666 = 4667$) har man glömt kravet på att talen ska vara jämna.
- **Att rita ett Venndiagram som enda förklaring:** Venndiagram ger avdrag eller underkänt om inte formeln $|A \cup B| = |A| + |B| - |A \cap B|$ skrivs ut med tydligt definierade mängder $A$ och $B$.
- **Avrundning uppåt istället för heltalsdivision nedåt:** $5000 / 3 = 1666{,}67$, men det finns bara $1666$ hela multiplar av $3$ upp till $5000$ ($3 \cdot 1667 = 5001 > 5000$). Avrunda alltid **nedåt** med $\lfloor N/d \rfloor$.

</details>

---

### Uppgift 2.4 (`HT2025 Tentamen U8`) — Steg 2: Inklusion–exklusion på delmängder

**Uppgift:** Hur många delmängder av $A = \{1, 2, \dots, 10\}$ innehåller minst ett udda tal och minst ett jämnt tal?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

I mängden $A = \{1, 2, \dots, 10\}$ finns det $10$ element: $5$ udda tal ($\{1, 3, 5, 7, 9\}$) och $5$ jämna tal ($\{2, 4, 6, 8, 10\}$).
Totalt har en mängd med $10$ element $2^{10} = 1024$ delmängder (eftersom varje element kan vara med eller inte med på $2$ sätt).

Vi vill räkna de delmängder som har **minst ett udda OCH minst ett jämnt tal**. Vi använder komplementknepet tillsammans med inklusion–exklusion!
Vad är förbjudet? En delmängd är förbjuden om den **saknar udda tal** ELLER **saknar jämna tal**:
- Låt $U_0$ vara delmängderna som **saknar udda tal** (de kan bara innehålla element ur de $5$ jämna talen): $|U_0| = 2^5 = 32$.
- Låt $J_0$ vara delmängderna som **saknar jämna tal** (de kan bara innehålla element ur de $5$ udda talen): $|J_0| = 2^5 = 32$.
- Vad är snittet $U_0 \cap J_0$? Det är delmängder som saknar *både* udda och jämna tal, alltså bara den tomma mängden $\emptyset$. Därmed är $|U_0 \cap J_0| = 2^0 = 1$.

Enligt inklusion–exklusion är antalet förbjudna delmängder:
$$
|U_0 \cup J_0| = |U_0| + |J_0| - |U_0 \cap J_0| = 32 + 32 - 1 = 63
$$
Då är antalet tillåtna delmängder $1024 - 63 = 961$.
*(Kontroll: Man kan också välja en icke-tom delmängd av de udda på $(2^5 - 1) = 31$ sätt och en icke-tom delmängd av de jämna på $(2^5 - 1) = 31$ sätt, vilket ger $31 \cdot 31 = 961$.)*

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Mängden $A = \{1, 2, \dots, 10\}$ har $5$ udda och $5$ jämna tal, och totalt finns $2^{10} = 1024$ delmängder av $A$.

Låt $E_1$ vara mängden av delmängder utan udda tal (endast jämna tal kan ingå) och $E_2$ vara mängden av delmängder utan jämna tal (endast udda tal kan ingå). Då gäller:
- $|E_1| = 2^5 = 32$
- $|E_2| = 2^5 = 32$
- $|E_1 \cap E_2| = |\{\emptyset\}| = 1$ (delmängden som saknar både udda och jämna tal är tomma mängden).

Enligt principen om inklusion och exklusion är antalet delmängder som saknar udda eller jämna tal:
$$
|E_1 \cup E_2| = |E_1| + |E_2| - |E_1 \cap E_2| = 32 + 32 - 1 = 63
$$
Med komplementprincipen blir antalet delmängder med minst ett udda och minst ett jämnt tal:
$$
1024 - 63 = 961
$$

**Svar:** $961$.

#### Del 3: Vanliga fel & fällor

- **Att glömma den tomma mängden $\emptyset$ ($1024 - 32 - 32 = 960$):** Den tomma mängden $\emptyset$ saknar både udda och jämna tal, så den ligger i både $E_1$ och $E_2$. Om du drar bort $32$ två gånger har du dragit bort $\emptyset$ två gånger och måste lägga tillbaka $+1$.

</details>

---

### Uppgift 2.5 (`HT2024 KS3 U8`) — Steg 3: Kombinerat urval och omordning (Anagram)

**Uppgift:** På hur många sätt kan man bilda ett ord med precis fyra bokstäver av bokstäverna i `PULVER` och `KOFTA`, om minst en bokstav från varje ord måste ingå? (Ord i matematisk mening, `ABC` och `ACB` är olika.)

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Först kontrollerar vi bokstäverna i de två orden:
- `PULVER` har $6$ bokstäver: `P, U, L, V, E, R`.
- `KOFTA` har $5$ bokstäver: `K, O, F, T, A`.
Notera att **alla $11$ bokstäverna är helt olika**! Ingen bokstav förekommer i båda orden eller upprepas.

Vi delar upp processen i två steg:
1. **Steg A (Välj ut vilka 4 bokstäver som ska vara med):** Eftersom minst en bokstav från `PULVER` (6 st) och minst en från `KOFTA` (5 st) måste ingå i de 4 valda bokstäverna, delar vi upp i tre disjunkta fall efter hur många som tas från `PULVER` respektive `KOFTA`:
   - **Fall 1 (1 från PULVER, 3 från KOFTA):** $\binom{6}{1} \cdot \binom{5}{3} = 6 \cdot 10 = 60$ bokstavsuppsättningar.
   - **Fall 2 (2 från PULVER, 2 från KOFTA):** $\binom{6}{2} \cdot \binom{5}{2} = 15 \cdot 10 = 150$ bokstavsuppsättningar.
   - **Fall 3 (3 från PULVER, 1 från KOFTA):** $\binom{6}{3} \cdot \binom{5}{1} = 20 \cdot 5 = 100$ bokstavsuppsättningar.
   Enligt additionsprincipen finns det $60 + 150 + 100 = 310$ sätt att välja ut de 4 bokstäverna.
   *(Alternativt med komplement: alla val $\binom{11}{4} = 330$ minus bara PULVER $\binom{6}{4} = 15$ minus bara KOFTA $\binom{5}{4} = 5$, vilket ger $330 - 15 - 5 = 310$.)*
2. **Steg B (Ordna de 4 valda bokstäverna till ett ord):** Eftersom alla 4 valda bokstäver är olika kan de placeras i ordning på $4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$ sätt.

Enligt multiplikationsprincipen blir totala antalet ord $310 \cdot 24 = 7440$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Orden `PULVER` ($6$ bokstäver) och `KOFTA` ($5$ bokstäver) består av sammanlagt $11$ sinsemellan olika bokstäver. Vi väljer först en oordnad delmängd på $4$ bokstäver med minst en från varje ord, vilket ger tre disjunkta fall:

- **$1$ från PULVER, $3$ från KOFTA:** $\binom{6}{1}\binom{5}{3} = 6 \cdot 10 = 60$ sätt.
- **$2$ från PULVER, $2$ från KOFTA:** $\binom{6}{2}\binom{5}{2} = 15 \cdot 10 = 150$ sätt.
- **$3$ från PULVER, $1$ från KOFTA:** $\binom{6}{3}\binom{5}{1} = 20 \cdot 5 = 100$ sätt.

Enligt additionsprincipen kan bokstavsuppsättningen väljas på $60 + 150 + 100 = 310$ sätt.
Varje uppsättning av $4$ olika bokstäver kan sedan ordnas till ett ord på $4! = 24$ sätt. Enligt multiplikationsprincipen är totala antalet ord:
$$
310 \cdot 24 = 7440
$$

**Svar:** $7440$ ord.

#### Del 3: Vanliga fel & fällor

- **Att glömma multiplicera med $4! = 24$:** Om man stannar vid $310$ har man bara räknat oordnade bokstavsmängder, inte ord.
- **Dubbelräkning genom att "välja 1 från PULVER ($6$ sätt), 1 från KOFTA ($5$ sätt) och 2 av de 9 kvarvarande ($\binom{9}{2} = 36$)":** Detta är den vanligaste fällan! Om du räknar $6 \cdot 5 \cdot \binom{9}{2} \cdot 24$ kommer ett ord som innehåller två bokstäver från `PULVER` (säg `P` och `U`) att räknas två gånger: en gång när `P` väljs först och `U` bland "de 9 kvarvarande", och en gång när `U` väljs först och `P` bland "de 9 kvarvarande". Använd alltid disjunkta fall ($1+3$, $2+2$, $3+1$) eller komplement!

</details>

---

### Uppgift 2.6 (`HT2024 Fx1 U8`) — Steg 3: Anagram med luckmetoden

**Uppgift:** Hur många ord kan bildas av bokstäverna i `ANANASSALLAD` om inga två `A` får stå bredvid varandra? (`5 A`, `2 N`, `2 S`, `2 L`, `1 D`.) Svaret ska anges som ett förenklat taluttryck (eller heltal), inte med binomialkoefficienter.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Ordet `ANANASSALLAD` har $12$ bokstäver:
- $5$ st `A`
- $7$ övriga bokstäver: `2 N`, `2 S`, `2 L`, `1 D`.

För att inga två `A` ska hamna bredvid varandra använder vi **luckmetoden**:
1. **Steg 1 (Ordna de 7 övriga bokstäverna först):** Vi placerar ut de $7$ bokstäverna (`N, N, S, S, L, L, D`). Vi väljer $2$ platser av $7$ för `N` på $\binom{7}{2}$ sätt, $2$ av $5$ för `S` på $\binom{5}{2}$ sätt, $2$ av $3$ för `L` på $\binom{3}{2}$ sätt och $1$ av $1$ för `D` på $\binom{1}{1}$ sätt:
   $$
   \binom{7}{2}\binom{5}{2}\binom{3}{2}\binom{1}{1} = \frac{7!}{2!\,2!\,2!\,1!} = \frac{5040}{8} = 630 \text{ sätt.}
   $$
2. **Steg 2 (Placera ut A i luckorna):** När de $7$ bokstäverna står på rad finns det **$8$ luckor** (en framför första bokstaven, sex mellan bokstäverna, och en efter sista bokstaven):
   $$
   \text{\_ } X \text{ \_ } X \text{ \_ } X \text{ \_ } X \text{ \_ } X \text{ \_ } X \text{ \_ } X \text{ \_}
   $$
   För att inga två `A` ska stå bredvid varandra får vi lägga **högst ett `A` i varje lucka**. Vi ska alltså välja $5$ av dessa $8$ luckor till våra $5$ identiska `A`. Det kan göras på:
   $$
   \binom{8}{5} = \frac{8 \cdot 7 \cdot 6}{3 \cdot 2 \cdot 1} = 8 \cdot 7 = 56 \text{ sätt.}
   $$
3. **Steg 3 (Multiplicera):** Enligt multiplikationsprincipen blir totala antalet ord $630 \cdot 56 = 35\,280$ (eller som produkt av heltal: $7 \cdot 6 \cdot 5 \cdot 3 \cdot 8 \cdot 7$).

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Ordet består av $5$ st `A` samt $7$ övriga bokstäver (`2 N`, `2 S`, `2 L`, `1 D`).

1. **Ordna de $7$ övriga bokstäverna:** Vi väljer platser för `N`, `S`, `L` och `D` i tur och ordning, vilket enligt multiplikationsprincipen kan göras på
   $$
   \binom{7}{2}\binom{5}{2}\binom{3}{2}\binom{1}{1} = \frac{7!}{2!\,2!\,2!\,1!} = 7 \cdot 6 \cdot 5 \cdot 3 = 630 \text{ sätt.}
   $$
2. **Placera de $5$ st `A` i luckorna:** Mellan och på sidorna om de $7$ utplacerade bokstäverna finns $7 + 1 = 8$ luckor. Inga två `A` står bredvid varandra precis då vi lägger högst ett `A` per lucka, dvs. väljer $5$ av de $8$ luckorna:
   $$
   \binom{8}{5} = \frac{8 \cdot 7 \cdot 6}{3 \cdot 2 \cdot 1} = 8 \cdot 7 = 56 \text{ sätt.}
   $$

Enligt multiplikationsprincipen är det totala antalet ord:
$$
630 \cdot 56 = 35\,280
$$

**Svar:** $35\,280$ (alternativt $7 \cdot 6 \cdot 5 \cdot 3 \cdot 8 \cdot 7$).

#### Del 3: Vanliga fel & fällor

- **Att räkna 6 eller 7 luckor istället för 8:** Runt $m$ utplacerade bokstäver finns alltid **$m + 1$ luckor** eftersom ändplatserna längst till vänster och längst till höger också är tillåtna!
- **Att multiplicera med $5!$ när `A`:na placeras ut:** Alla $5$ `A` är identiska, så när du valt vilka $5$ luckor som ska ha ett `A` finns det bara $1$ sätt att lägga dit dem.
- **Att lämna kvar $\binom{8}{5}$ i svaret när uppgiften förbjuder binomialkoefficienter:** Läs alltid slutet av uppgiftstexten! Här krävdes ett taluttryck utan $\binom{n}{k}$.

</details>

---

### Uppgift 2.7 (`HT2023 KS4 U8`) — Steg 4: Identiska kulor i urnor ("minst en i varje")

**Uppgift:** Tre urnor, $6$ identiska blå och $3$ identiska gula kulor; valfritt antal per urna. På hur många sätt kan alla $9$ kulor fördelas om varje urna ska ha minst en blå kula?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi har $n = 3$ olika urnor ($U_1, U_2, U_3$) och två färger av identiska kulor: $6$ blå och $3$ gula. Eftersom placeringen av blå och gula kulor inte påverkar varandra delar vi upp i oberoende steg:
1. **Steg 1 (Kravet "minst en blå kula i varje urna"):** Vi lägger först $1$ blå kula i var och en av de $3$ urnorna. Eftersom de blå kulorna är identiska kan detta göras på **exakt $1$ sätt**.
2. **Steg 2 (Fördela de $6 - 3 = 3$ kvarvarande blå kulorna fritt):** Nu har vi $k = 3$ identiska blå kulor kvar som ska placeras i $n = 3$ urnor utan restriktioner (oordnat val med återläggning). Formeln $\binom{n+k-1}{k}$ ger:
   $$
   \binom{3 + 3 - 1}{3} = \binom{5}{3} = \frac{5 \cdot 4}{2 \cdot 1} = 10 \text{ sätt.}
   $$
3. **Steg 3 (Fördela de $3$ identiska gula kulorna fritt):** För de gula kulorna finns inget krav på minst en per urna. Vi fördelar $k = 3$ identiska gula kulor i $n = 3$ urnor med samma formel:
   $$
   \binom{3 + 3 - 1}{3} = \binom{5}{3} = 10 \text{ sätt.}
   $$

Enligt multiplikationsprincipen blir totala antalet fördelningar $1 \cdot 10 \cdot 10 = 100$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Vi fördelar de blå och de gula kulorna i tre oberoende steg:

1. **Lägg en blå kula i varje urna:** Eftersom de blå kulorna är identiska kan detta göras på $1$ sätt. Kvar finns $6 - 3 = 3$ blå kulor.
2. **Fördela de $3$ kvarvarande identiska blå kulorna fritt i $n = 3$ urnor:** Detta är ett oordnat urval med återläggning ($k = 3, n = 3$), vilket ger
   $$
   \binom{3 + 3 - 1}{3} = \binom{5}{3} = 10 \text{ sätt.}
   $$
3. **Fördela de $3$ identiska gula kulorna fritt i $n = 3$ urnor:** På samma sätt ($k = 3, n = 3$) fås
   $$
   \binom{3 + 3 - 1}{3} = \binom{5}{3} = 10 \text{ sätt.}
   $$

Enligt multiplikationsprincipen är totala antalet fördelningar $1 \cdot 10 \cdot 10 = 100$.

**Svar:** $100$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att blanda ihop $n$ (urnor) och $k$ (kulor) i $\binom{n+k-1}{k}$:** Om du har $n$ urnor och $k$ kulor är antalet "skiljeväggar" alltid $n - 1$, så binomialtalet är $\binom{n+k-1}{k} = \binom{n+k-1}{n-1}$. Här är $n = 3$ och $k = 3$, men om $n \neq k$ blir det fel om du byter plats på dem i nämnaren!
- **Att räkna $3^3 = 27$ som om kulorna vore olika:** $3^3$ gäller när $3$ *unika* kulor väljer urna, men här är kulorna av samma färg identiska.

</details>

---

### Uppgift 2.8 (`HT2023 KS3 U8`) — Steg 5: Binomialutveckling & konstantterm

**Uppgift:** Studera binomialutvecklingen av $\left(\frac{x^{2}}{2} + \frac{2}{x^{3}}\right)^{17}$.
**(a)** Finns någon konstantterm som inte är noll? Varför / varför inte?
**(b)** Räkna ut koefficienten framför $x^{9}$ (får anges med binomialkoefficienter).

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Enligt binomialsatsen $(a + b)^n = \sum_{k=0}^n \binom{n}{k} a^k b^{n-k}$ (eller $\sum_{k=0}^n \binom{n}{k} a^{n-k} b^k$, båda ger exakt samma termer!) skriver vi upp den allmänna termen i utvecklingen av $\left(\frac{x^2}{2} + \frac{2}{x^3}\right)^{17}$:
$$
T_k = \binom{17}{k} \left(\frac{x^2}{2}\right)^k \left(\frac{2}{x^3}\right)^{17-k} \quad \text{för } k \in \{0, 1, \dots, 17\}.
$$
Vi separerar konstanterna (tvåpotenserna) och $x$-potenserna:
- **Konstantfaktor:** $\binom{17}{k} \cdot 2^{-k} \cdot 2^{17-k} = \binom{17}{k} 2^{17 - 2k}$.
- **$x$-potens:** $(x^2)^k \cdot (x^{-3})^{17-k} = x^{2k - 3(17-k)} = x^{2k - 51 + 3k} = x^{5k - 51}$.

Den allmänna termen är alltså:
$$
T_k = \binom{17}{k} 2^{17-2k} x^{5k - 51}
$$

Nu kan vi svara direkt på både (a) och (b):
- **(a) Konstantterm ($x^0$):** Vi sätter exponenten lika med $0$:
  $$
  5k - 51 = 0 \iff k = \frac{51}{5}
  $$
  Eftersom $51/5$ **inte är ett heltal** (och $k$ måste vara ett heltal i $\{0, 1, \dots, 17\}$) finns det **ingen** konstantterm!
- **(b) Koefficienten framför $x^9$:** Vi sätter exponenten lika med $9$:
  $$
  5k - 51 = 9 \iff 5k = 60 \iff k = 12
  $$
  Eftersom $k = 12$ är ett heltal med $0 \le 12 \le 17$ finns termen! Vi sätter in $k = 12$ i konstantfaktorn:
  $$
  \binom{17}{12} \cdot 2^{17 - 2(12)} = \binom{17}{12} \cdot 2^{-7} = \frac{1}{128}\binom{17}{12}
  $$

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Enligt binomialsatsen ges utvecklingen av:
$$
\left(\frac{x^{2}}{2} + \frac{2}{x^{3}}\right)^{17} = \sum_{k=0}^{17} \binom{17}{k} \left(\frac{x^2}{2}\right)^k \left(\frac{2}{x^3}\right)^{17-k} = \sum_{k=0}^{17} \binom{17}{k} 2^{17-2k} x^{5k-51}
$$

**(a)** En konstantterm svarar mot att $x$-exponenten är $0$:
$$
5k - 51 = 0 \iff k = \frac{51}{5} \notin \mathbb{Z}
$$
Eftersom summationsindexet $k$ måste vara ett heltal ($0 \le k \le 17$) saknas konstantterm.

**(b)** För termen med $x^9$ krävs:
$$
5k - 51 = 9 \iff 5k = 60 \iff k = 12 \in \{0, 1, \dots, 17\}
$$
Insättning av $k = 12$ ger koefficienten framför $x^9$:
$$
\binom{17}{12} 2^{17 - 24} = \binom{17}{12} 2^{-7} = \frac{1}{128}\binom{17}{12}
$$

**Svar:** **(a)** Nej, ingen konstantterm finns då $5k - 51 = 0$ saknar heltalslösning. **(b)** $\frac{1}{128}\binom{17}{12}$ (eller $\frac{1}{128}\binom{17}{5}$).

#### Del 3: Vanliga fel & fällor

- **Att glömma konstantfaktorerna $\frac{1}{2}$ och $2$ när exponenten tas fram:** Många glömmer att $(x^2/2)^k$ även ger faktorn $2^{-k}$ i koefficienten och svarar bara $\binom{17}{12}$.
- **Slutsats utan motivering i (a):** Det räcker inte att svara "Nej", utan du måste visa ekvationen $5k - 51 = 0$ (eller $51 - 5k = 0$ om du bytt roll på termerna) och påpeka att $k$ inte blir ett heltal.

</details>

---

## 3. Egenskapade Övningsuppgifter (5 st, en per steg)

Dessa 5 uppgifter är nykonstruerade specifikt för att träna varje steg i studieplanen på exakt KS2-nivå.

---

### Övningsuppgift 3.1 (Steg 1: Urval med falluppdelning & komplement)

**Uppgift:** En forskningsgrupp består av $6$ datavetare och $5$ matematiker. Man ska bilda en arbetsgrupp på $4$ personer.
**(a)** På hur många sätt kan arbetsgruppen väljas om den måste innehålla **fler matematiker än datavetare**?
**(b)** På hur många sätt kan arbetsgruppen väljas om den måste innehålla **minst en datavetare och minst en matematiker**?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi väljer en oordnad grupp på $4$ personer ur totalt $6 + 5 = 11$ personer.
- **I (a)** betyder "fler matematiker än datavetare" bland $4$ personer att antalet matematiker måste vara $3$ eller $4$ ($2$ mot $2$ är lika många, inte fler!):
  - **Fall 1 ($3$ matematiker, $1$ datavetare):** $\binom{5}{3}\binom{6}{1} = 10 \cdot 6 = 60$.
  - **Fall 2 ($4$ matematiker, $0$ datavetare):** $\binom{5}{4}\binom{6}{0} = 5 \cdot 1 = 5$.
  Summan blir $60 + 5 = 65$ sätt.
- **I (b)** använder vi komplementknepet: totala antalet grupper om $4$ personer är $\binom{11}{4} = \frac{11 \cdot 10 \cdot 9 \cdot 8}{4 \cdot 3 \cdot 2 \cdot 1} = 330$.
  De förbjudna grupperna är de som har **enbart datavetare** ($\binom{6}{4} = 15$ st) eller **enbart matematiker** ($\binom{5}{4} = 5$ st). Dessa två förbjudna fall är disjunkta, så antalet tillåtna grupper är $330 - 15 - 5 = 310$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)** För att en grupp om $4$ personer ska ha fler matematiker än datavetare krävs $3$ eller $4$ matematiker (två disjunkta fall):
- **$3$ matematiker och $1$ datavetare:** $\binom{5}{3}\binom{6}{1} = 10 \cdot 6 = 60$ sätt.
- **$4$ matematiker och $0$ datavetare:** $\binom{5}{4}\binom{6}{0} = 5 \cdot 1 = 5$ sätt.
Enligt additionsprincipen finns $60 + 5 = 65$ sådana grupper.

**(b)** Totalt antal grupper med $4$ personer ur de $11$ är $\binom{11}{4} = \frac{11 \cdot 10 \cdot 9 \cdot 8}{24} = 330$.
De förbjudna grupperna består av enbart datavetare ($\binom{6}{4} = 15$ sätt) eller enbart matematiker ($\binom{5}{4} = 5$ sätt).
Med komplementprincipen fås $330 - 15 - 5 = 310$ grupper.

**Svar:** **(a)** $65$ sätt. **(b)** $310$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att räkna med fallet 2 matematiker + 2 datavetare i (a):** "Fler än" ($>$) är en strikt olikhet, så $2 = 2$ duger inte.
- **Att glömma fallet med 4 matematiker och 0 datavetare i (a):** I del (a) finns inget krav på att minst en datavetare ska vara med!

</details>

---

### Övningsuppgift 3.2 (Steg 2: Inklusion–exklusion med delbarhet)

**Uppgift:** Hur många heltal i mängden $\Omega = \{1, 2, 3, \dots, 6000\}$ är delbara med $4$ eller $6$, men **inte** delbara med $5$? (Venndiagram får inte användas i lösningen.)

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Här finns två klassiska fällor som vi måste se upp med:
1. **$4$ och $6$ är inte relativt prima!** Ett tal är delbart med både $4$ och $6$ precis när det är delbart med $\operatorname{lcm}(4, 6) = 12$ (inte $4 \cdot 6 = 24$!).
2. **Villkoret "men inte delbara med 5":** Om $A$ är multiplar av $4$, $B$ multiplar av $6$ och $C$ multiplar av $5$ i $\Omega = \{1, \dots, 6000\}$, söker vi antalet element i $(A \cup B) \setminus C$.
Vi räknar först $|A \cup B|$ med inklusion–exklusion:
$$
|A \cup B| = |A| + |B| - |A \cap B| = \lfloor 6000/4 \rfloor + \lfloor 6000/6 \rfloor - \lfloor 6000/12 \rfloor = 1500 + 1000 - 500 = 2000
$$
Nu ska vi dra bort de tal i $A \cup B$ som också ligger i $C$ (dvs. är delbara med $5$). Eftersom $5$ är relativt prima med både $4$, $6$ och $12$, är exakt $\frac{1}{5}$ av talen i varje delmängd delbara med $5$! Formellt är $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$ där:
- $A \cap C = \{\text{delbara med } \operatorname{lcm}(4,5)=20\} \implies |A \cap C| = 6000/20 = 300$.
- $B \cap C = \{\text{delbara med } \operatorname{lcm}(6,5)=30\} \implies |B \cap C| = 6000/30 = 200$.
- $A \cap B \cap C = \{\text{delbara med } \operatorname{lcm}(12,5)=60\} \implies |A \cap B \cap C| = 6000/60 = 100$.

Enligt inklusion–exklusion är $|(A \cup B) \cap C| = 300 + 200 - 100 = 400$.
Alltså är antalet sökta tal $|A \cup B| - |(A \cup B) \cap C| = 2000 - 400 = 1600$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Inför i $\Omega = \{1, 2, \dots, 6000\}$ mängderna $A = \{x \in \Omega : 4 \mid x\}$, $B = \{x \in \Omega : 6 \mid x\}$ och $C = \{x \in \Omega : 5 \mid x\}$. Vi söker $|(A \cup B) \setminus C| = |A \cup B| - |(A \cap C) \cup (B \cap C)|$.

Eftersom $\operatorname{lcm}(4, 6) = 12$ består $A \cap B$ av alla multiplar av $12$. Inklusion och exklusion ger:
$$
|A \cup B| = |A| + |B| - |A \cap B| = \frac{6000}{4} + \frac{6000}{6} - \frac{6000}{12} = 1500 + 1000 - 500 = 2000
$$

För snittet med $C$ gäller $\operatorname{lcm}(4,5) = 20$, $\operatorname{lcm}(6,5) = 30$ och $\operatorname{lcm}(12,5) = 60$. Inklusion och exklusion ger:
$$
|(A \cap C) \cup (B \cap C)| = |A \cap C| + |B \cap C| - |A \cap B \cap C| = \frac{6000}{20} + \frac{6000}{30} - \frac{6000}{60} = 300 + 200 - 100 = 400
$$

Det sökta antalet är därmed $2000 - 400 = 1600$.

**Svar:** $1600$.

#### Del 3: Vanliga fel & fällor

- **Att räkna $A \cap B$ som delbara med $4 \cdot 6 = 24$:** Produkten $a \cdot b$ gäller **endast** när $\gcd(a, b) = 1$! Eftersom $\gcd(4, 6) = 2$ är $\operatorname{lcm}(4, 6) = \frac{4 \cdot 6}{2} = 12$ (t.ex. är $12$ delbart med både $4$ och $6$).

</details>

---

### Övningsuppgift 3.3 (Steg 3: Anagram med luckmetoden)

**Uppgift:** Hur många olika ord (bokstavsföljder) kan bildas av alla bokstäver i ordet `STATISTIK` om **inga två `T` får stå bredvid varandra**? Ange svaret som ett heltal.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi räknar först bokstäverna i `STATISTIK` ($9$ bokstäver totalt):
- `T`: $3$ st (de som inte får stå bredvid varandra)
- Övriga $6$ bokstäver: `S` ($2$ st), `I` ($2$ st), `A` ($1$ st), `K` ($1$ st).

Vi använder **luckmetoden** i två steg:
1. **Steg 1 (Ordna de $6$ övriga bokstäverna `S, S, I, I, A, K`):**
   Vi väljer $2$ platser av $6$ för `S` ($\binom{6}{2} = 15$), $2$ platser av $4$ för `I` ($\binom{4}{2} = 6$), $1$ plats av $2$ för `A` ($2$) och $1$ plats för `K` ($1$):
   $$
   \binom{6}{2}\binom{4}{2}\cdot 2 \cdot 1 = 15 \cdot 6 \cdot 2 = 180 \text{ sätt.}
   $$
2. **Steg 2 (Placera de $3$ st `T` i luckorna):**
   Mellan och runt de $6$ utplacerade bokstäverna finns det $6 + 1 = 7$ luckor: `_ X _ X _ X _ X _ X _ X _`.
   Vi väljer $3$ av dessa $7$ luckor för våra $3$ identiska `T`:
   $$
   \binom{7}{3} = \frac{7 \cdot 6 \cdot 5}{3 \cdot 2 \cdot 1} = 35 \text{ sätt.}
   $$

Enligt multiplikationsprincipen finns det $180 \cdot 35 = 6300$ sådana ord.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Ordet `STATISTIK` har $9$ bokstäver: $3$ st `T` samt $6$ övriga bokstäver (`2 S`, `2 I`, `1 A`, `1 K`).

1. **Ordna de $6$ övriga bokstäverna:** Placera `S`, `I`, `A` och `K` i steg:
   $$
   \binom{6}{2}\binom{4}{2}\binom{2}{1}\binom{1}{1} = 15 \cdot 6 \cdot 2 \cdot 1 = 180 \text{ sätt.}
   $$
2. **Placera de $3$ st `T` i luckorna:** De $6$ bokstäverna skapar $6 + 1 = 7$ luckor. För att inga två `T` ska stå intill varandra väljer vi $3$ av dessa $7$ luckor på
   $$
   \binom{7}{3} = \frac{7 \cdot 6 \cdot 5}{3 \cdot 2 \cdot 1} = 35 \text{ sätt.}
   $$

Enligt multiplikationsprincipen är antalet ord $180 \cdot 35 = 6300$.

**Svar:** $6300$.

#### Del 3: Vanliga fel & fällor

- **Att försöka använda komplementknepet ("alla minus de där T står ihop"):** Vid $3$ st `T` blir komplementet krångligt eftersom antingen *exakt två* `T` eller *alla tre* `T` kan stå ihop (inklusion–exklusion krävs). Luckmetoden löser det direkt i ett enda svep!

</details>

---

### Övningsuppgift 3.4 (Steg 4: Identiska kulor i urnor med "minst en i varje")

**Uppgift:** Fyra olika urnor ($U_1, U_2, U_3, U_4$) ska fyllas med $9$ identiska röda kulor och $2$ identiska vita kulor (alla $11$ kulor ska placeras ut). På hur många sätt kan detta göras om **varje urna måste innehålla minst två röda kulor**?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi har $n = 4$ olika urnor och två färger som fördelas oberoende av varandra:
1. **Röda kulor ($9$ identiska, minst $2$ i varje av de $4$ urnorna):**
   Vi generaliserar knepet "lägg i varje urna först": vi lägger först **$2$ röda kulor i varje urna** (totalt $4 \cdot 2 = 8$ röda kulor). Eftersom de röda kulorna är identiska kan detta göras på **$1$ sätt**.
   Kvar att fördela fritt är $9 - 8 = 1$ röd kula i $n = 4$ urnor:
   $$
   \binom{4 + 1 - 1}{1} = \binom{4}{1} = 4 \text{ sätt.}
   $$
2. **Vita kulor ($2$ identiska, inga krav):**
   Vi fördelar $k = 2$ identiska vita kulor fritt i $n = 4$ urnor med formeln $\binom{n+k-1}{k}$:
   $$
   \binom{4 + 2 - 1}{2} = \binom{5}{2} = \frac{5 \cdot 4}{2 \cdot 1} = 10 \text{ sätt.}
   $$

Enligt multiplikationsprincipen blir totala antalet sätt $1 \cdot 4 \cdot 10 = 40$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Vi fördelar de röda och vita kulorna i oberoende steg mellan de $n = 4$ urnorna:

1. **Röda kulor:** Lägg först $2$ röda kulor i var och en av de $4$ urnorna ($1$ sätt då kulorna är identiska). Kvar finns $9 - 8 = 1$ röd kula, som kan placeras i någon av de $4$ urnorna på $\binom{4+1-1}{1} = 4$ sätt.
2. **Vita kulor:** De $k = 2$ identiska vita kulorna fördelas fritt i de $n = 4$ urnorna (oordnat val med återläggning) på
   $$
   \binom{4 + 2 - 1}{2} = \binom{5}{2} = 10 \text{ sätt.}
   $$

Enligt multiplikationsprincipen är det totala antalet fördelningar $1 \cdot 4 \cdot 10 = 40$.

**Svar:** $40$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att byta plats på $n = 4$ och $k = 2$ för de vita kulorna:** Med $n = 4$ urnor och $k = 2$ kulor är formeln $\binom{4+2-1}{2} = \binom{5}{2} = 10$, inte $\binom{5}{4} = 5$.

</details>

---

### Övningsuppgift 3.5 (Steg 5: Binomialutveckling med konstantterm & koefficient)

**Uppgift:** Betrakta binomialutvecklingen av $\left(2x^{3} - \frac{1}{x^{2}}\right)^{15}$.
**(a)** Bestäm konstanttermen i utvecklingen (får anges med binomialkoefficienter och potenser).
**(b)** Finns det någon term i utvecklingen som innehåller $x^{12}$? Motivera ditt svar.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi ställer upp den allmänna termen i $\left(2x^3 - x^{-2}\right)^{15}$ enligt binomialsatsen:
$$
T_k = \binom{15}{k} (2x^3)^{15-k} (-x^{-2})^k = \binom{15}{k} 2^{15-k} (-1)^k x^{3(15-k) - 2k} = \binom{15}{k} (-1)^k 2^{15-k} x^{45 - 5k}
$$
där $k \in \{0, 1, \dots, 15\}$.

- **(a) Konstanttermen ($x^0$):** Vi löser exponentekvationen $45 - 5k = 0 \iff 5k = 45 \iff k = 9$.
  Eftersom $k = 9 \in \{0, 1, \dots, 15\}$ finns konstanttermen! Vi sätter in $k = 9$ i koefficienten:
  $$
  \binom{15}{9} (-1)^9 2^{15-9} = -\binom{15}{9} \cdot 2^6 = -64\binom{15}{9}
  $$
- **(b) Term med $x^{12}$:** Vi löser $45 - 5k = 12 \iff 5k = 33 \iff k = \frac{33}{5}$.
  Eftersom $33/5$ inte är ett heltal finns det **ingen** term med $x^{12}$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Enligt binomialsatsen är den allmänna termen i utvecklingen (för heltal $0 \le k \le 15$):
$$
T_k = \binom{15}{k} (2x^3)^{15-k} \left(-x^{-2}\right)^k = \binom{15}{k} (-1)^k 2^{15-k} x^{45 - 5k}
$$

**(a)** Konstanttermen fås då $x$-exponenten är $0$:
$$
45 - 5k = 0 \iff k = 9 \in \{0, 1, \dots, 15\}
$$
Insättning av $k = 9$ ger konstanttermen:
$$
\binom{15}{9} (-1)^9 2^{15-9} = -2^6 \binom{15}{9} = -64\binom{15}{9}
$$

**(b)** En term med $x^{12}$ kräver att:
$$
45 - 5k = 12 \iff 5k = 33 \iff k = \frac{33}{5} \notin \mathbb{Z}
$$
Eftersom $k$ måste vara ett heltal finns ingen term med $x^{12}$.

**Svar:** **(a)** $-64\binom{15}{9}$ (eller $-64\binom{15}{6}$). **(b)** Nej, eftersom $45 - 5k = 12$ saknar heltalslösning.

#### Del 3: Vanliga fel & fällor

- **Att glömma minustecknet $(-1)^k$:** Eftersom det står $-\frac{1}{x^2}$ i parentesen får udda $k$ (som $k = 9$) ett minustecken framför termen!

</details>

---

## 4. 3 Simulerade KS2-prov för Område 8 (Mock KS2)

På KS2 har du cirka 20–25 minuter på dig för Uppgift 8, inga hjälpmedel utom formelbladet är tillåtna, och du måste ha **helt rätt resonemang** för godkänt. Sätt en timer på 20 minuter per prov!

---

### Mock KS2 – Prov A (I exakt stil med `HT2025 KS2 U8`: Inklusion–Exklusion & Delbarhet)

**Uppgift 8 (Godkänt på Område 8):**
Hur många av de **udda** heltalen mellan $1$ och $9000$ är delbara med $3$ eller $5$? ($1$ och $9000$ ingår i intervallet. Venndiagram får inte användas i lösningen.)

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

I intervallet $\{1, 2, \dots, 9000\}$ finns det $9000$ tal, varav hälften ($4500$ st) är jämna och hälften ($4500$ st) är udda.
Hur räknar man enklast de **udda** talen i $\Omega = \{1, 2, \dots, 9000\}$ som är delbara med $d$ (när $d$ själv är ett udda tal som $3$, $5$ eller $15$)?
- Ett sätt är att räkna **alla** multiplar av $d$ i $\{1, \dots, 9000\}$ och dra bort de **jämna** multiplerna av $d$ (dvs. multiplerna av $2d$)!
- Ett annat (ännu snabbare!) sätt är att först räkna alla tal i $\{1, \dots, 9000\}$ som är delbara med $3$ eller $5$, och sedan notera att exakt hälften av dem är jämna och hälften är udda (eftersom $9000$ är delbart med både $2 \cdot 3 = 6$, $2 \cdot 5 = 10$ och $2 \cdot 15 = 30$).

Låt oss visa den bergsäkra mängdmetoden som direkt ger antalet udda multiplar:
I $\Omega = \{1, 2, \dots, 9000\}$ finns det:
- Multiplar av $3$: $9000/3 = 3000$ st, varav de jämna är multiplar av $6$: $9000/6 = 1500$ st. Alltså finns det $3000 - 1500 = 1500$ udda multiplar av $3$.
- Multiplar av $5$: $9000/5 = 1800$ st, varav de jämna är multiplar av $10$: $9000/10 = 900$ st. Alltså finns det $1800 - 900 = 900$ udda multiplar av $5$.
- Multiplar av både $3$ och $5$ (dvs. av $15$, eftersom $\gcd(3,5)=1$): $9000/15 = 600$ st, varav de jämna är multiplar av $30$: $9000/30 = 300$ st. Alltså finns det $600 - 300 = 300$ udda multiplar av $15$.

Nu använder vi inklusion och exklusion på mängden av udda tal:
$$
|A \cup B| = |A| + |B| - |A \cap B| = 1500 + 900 - 300 = 2100
$$

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Låt $U$ vara mängden av alla udda heltal i $\{1, 2, \dots, 9000\}$, och inför delmängderna:
- $A = \{x \in U : 3 \mid x\}$
- $B = \{x \in U : 5 \mid x\}$

Ett tal i $\{1, \dots, 9000\}$ är en udda multipel av ett udda tal $d$ precis då det är delbart med $d$ men inte med $2d$:
- $|A| = \frac{9000}{3} - \frac{9000}{6} = 3000 - 1500 = 1500$
- $|B| = \frac{9000}{5} - \frac{9000}{10} = 1800 - 900 = 900$
- Eftersom $\gcd(3, 5) = 1$ består $A \cap B$ av de udda tal som är delbara med $3 \cdot 5 = 15$:
  $$
  |A \cap B| = \frac{9000}{15} - \frac{9000}{30} = 600 - 300 = 300
  $$

Enligt principen om inklusion och exklusion är antalet sökta tal:
$$
|A \cup B| = |A| + |B| - |A \cap B| = 1500 + 900 - 300 = 2100
$$

**Svar:** $2100$.

#### Del 3: Vanliga fel & fällor

- **Att skriva udda tal som $2k$ istället för $2k-1$:** För jämna tal (`HT2025 KS2 U8`) kan man bryta ut faktorn $2$ och räkna på $k \in \{1, \dots, 4500\}$, men udda tal har formen $2k - 1$. Därför är det mycket säkrare att räkna "multiplar av $d$ minus multiplar av $2d$"!

</details>

---

### Mock KS2 – Prov B (I stil med `HT2024 KS3 U8`: Kombinerat Urval & Anagram med villkor)

**Uppgift 8 (Godkänt på Område 8):**
På hur många sätt kan man bilda ett ord med precis **fem** bokstäver av bokstäverna i `SKOGEN` ($6$ bokstäver) och `BLAD` ($4$ bokstäver), om **minst två bokstäver från `SKOGEN` och minst en bokstav från `BLAD`** måste ingå? (Ord i matematisk mening, `ABCDE` och `ABDCE` är olika. Svaret får anges som ett heltal eller en produkt av heltal.)

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi kontrollerar först att `SKOGEN` ($6$ bokstäver: `S, K, O, G, E, N`) och `BLAD` ($4$ bokstäver: `B, L, A, D`) har $10$ helt olika bokstäver utan överlapp.
Vi ska bilda ett ord med $5$ bokstäver där:
- Antalet bokstäver från `SKOGEN` är $\ge 2$
- Antalet bokstäver från `BLAD` är $\ge 1$.

Vi delar upp processen i två steg:
1. **Steg 1 (Välj en oordnad uppsättning av 5 bokstäver):**
   Hur många bokstäver kan vi ta från `SKOGEN` respektive `BLAD` så att summan blir $5$? Vi får tre disjunkta fall:
   - **Fall 1 ($2$ från SKOGEN, $3$ från BLAD):** $\binom{6}{2}\binom{4}{3} = 15 \cdot 4 = 60$ sätt.
   - **Fall 2 ($3$ från SKOGEN, $2$ från BLAD):** $\binom{6}{3}\binom{4}{2} = 20 \cdot 6 = 120$ sätt.
   - **Fall 3 ($4$ från SKOGEN, $1$ från BLAD):** $\binom{6}{4}\binom{4}{1} = 15 \cdot 4 = 60$ sätt.
   *(Fallen $1+4$ och $5+0$ är förbjudna eftersom det krävs minst $2$ från `SKOGEN` och minst $1$ från `BLAD`.)*
   Enligt additionsprincipen finns det $60 + 120 + 60 = 240$ sätt att välja de $5$ bokstäverna.
2. **Steg 2 (Ordna de 5 olika bokstäverna till ett ord):**
   De $5$ valda bokstäverna är alla olika och kan ordnas på $5! = 120$ sätt.

Enligt multiplikationsprincipen blir totala antalet ord $240 \cdot 120 = 28\,800$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Orden `SKOGEN` ($6$ bokstäver) och `BLAD` ($4$ bokstäver) består av $10$ sinsemellan olika bokstäver.

**Steg 1 (Välj $5$ bokstäver):** Kravet på minst $2$ bokstäver från `SKOGEN` och minst $1$ från `BLAD` ger tre disjunkta fall:
- **$2$ från SKOGEN, $3$ från BLAD:** $\binom{6}{2}\binom{4}{3} = 15 \cdot 4 = 60$ sätt.
- **$3$ från SKOGEN, $2$ från BLAD:** $\binom{6}{3}\binom{4}{2} = 20 \cdot 6 = 120$ sätt.
- **$4$ från SKOGEN, $1$ från BLAD:** $\binom{6}{4}\binom{4}{1} = 15 \cdot 4 = 60$ sätt.

Enligt additionsprincipen kan de $5$ bokstäverna väljas på $60 + 120 + 60 = 240$ sätt.

**Steg 2 (Ordna bokstäverna):** Varje val av $5$ olika bokstäver kan ordnas på $5! = 120$ sätt. Enligt multiplikationsprincipen är det totala antalet ord:
$$
240 \cdot 120 = 28\,800
$$

**Svar:** $28\,800$ ord (eller $240 \cdot 5!$).

#### Del 3: Vanliga fel & fällor

- **Att råka ta med fallet 1 från SKOGEN + 4 från BLAD:** Läs villkoren noga, eftersom det här krävdes *minst två* från det första ordet.

</details>

---

### Mock KS2 – Prov C (I stil med `HT2023 KS3/KS4 U8`: Binomialutveckling & Kulor i urnor)

**Uppgift 8 (Godkänt på Område 8):**
**(a)** Studera binomialutvecklingen av $\left(\frac{x^{3}}{3} + \frac{3}{x^{2}}\right)^{14}$. Finns det någon konstantterm som inte är noll? Räkna även ut koefficienten framför $x^{12}$ (får anges med binomialkoefficienter och potenser).
**(b)** På hur många sätt kan $7$ identiska gröna kulor och $4$ identiska svarta kulor fördelas i $3$ olika urnor ($U_1, U_2, U_3$) om varje urna måste innehålla **minst en grön och minst en svart kula**?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

- **Del (a):** Enligt binomialsatsen är den allmänna termen i $\left(\frac{x^3}{3} + \frac{3}{x^2}\right)^{14}$:
  $$
  T_k = \binom{14}{k} \left(\frac{x^3}{3}\right)^k \left(\frac{3}{x^2}\right)^{14-k} = \binom{14}{k} 3^{14-2k} x^{3k - 2(14-k)} = \binom{14}{k} 3^{14-2k} x^{5k - 28}
  $$
  för $k \in \{0, 1, \dots, 14\}$.
  - **Konstantterm ($x^0$):** $5k - 28 = 0 \iff k = 28/5 \notin \mathbb{Z}$. Alltså finns **ingen** konstantterm!
  - **Koefficient framför $x^{12}$:** $5k - 28 = 12 \iff 5k = 40 \iff k = 8 \in \{0, \dots, 14\}$. Vi sätter in $k = 8$ och får koefficienten $\binom{14}{8} 3^{14 - 16} = \binom{14}{8} 3^{-2} = \frac{1}{9}\binom{14}{8}$.
- **Del (b):** Vi har $n = 3$ olika urnor:
  - **Gröna kulor ($7$ identiska, minst $1$ i varje urna):** Lägg först $1$ grön i varje urna ($1$ sätt). Fördela de kvarvarande $7 - 3 = 4$ gröna kulorna fritt i $n = 3$ urnor:
    $$
    \binom{3 + 4 - 1}{4} = \binom{6}{4} = \frac{6 \cdot 5}{2 \cdot 1} = 15 \text{ sätt.}
    $$
  - **Svarta kulor ($4$ identiska, minst $1$ i varje urna):** Lägg först $1$ svart i varje urna ($1$ sätt). Fördela den kvarvarande $4 - 3 = 1$ svarta kulan fritt i $n = 3$ urnor:
    $$
    \binom{3 + 1 - 1}{1} = \binom{3}{1} = 3 \text{ sätt.}
    $$
  Multiplikationsprincipen ger $15 \cdot 3 = 45$ sätt.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)** Enligt binomialsatsen ges den allmänna termen (för heltal $0 \le k \le 14$) av:
$$
T_k = \binom{14}{k} \left(\frac{x^3}{3}\right)^k \left(\frac{3}{x^2}\right)^{14-k} = \binom{14}{k} 3^{14-2k} x^{5k - 28}
$$
- **Konstantterm:** Kräver exponent $5k - 28 = 0 \iff k = \frac{28}{5} \notin \mathbb{Z}$. Eftersom $k$ måste vara ett heltal finns ingen konstantterm.
- **Koefficienten framför $x^{12}$:** Kräver $5k - 28 = 12 \iff 5k = 40 \iff k = 8$. Insättning av $k = 8$ ger koefficienten:
  $$
  \binom{14}{8} 3^{14 - 16} = \frac{1}{9}\binom{14}{8}
  $$

**(b)** Vi fördelar de gröna och svarta kulorna i oberoende steg mellan de $n = 3$ urnorna:
1. **Gröna kulor:** Lägg först $1$ grön kula i varje urna ($1$ sätt). Fördela de $7 - 3 = 4$ kvarvarande identiska gröna kulorna fritt på $\binom{3 + 4 - 1}{4} = \binom{6}{4} = 15$ sätt.
2. **Svarta kulor:** Lägg först $1$ svart kula i varje urna ($1$ sätt). Fördela den $4 - 3 = 1$ kvarvarande svarta kulan fritt på $\binom{3 + 1 - 1}{1} = \binom{3}{1} = 3$ sätt.

Enligt multiplikationsprincipen kan kulorna fördelas på $15 \cdot 3 = 45$ sätt.

**Svar:** **(a)** Ingen konstantterm finns; koefficienten framför $x^{12}$ är $\frac{1}{9}\binom{14}{8}$. **(b)** $45$ sätt.

#### Del 3: Vanliga fel & fällor

- **Att glömma dra bort de $3$ utlagda kulorna från både gröna och svarta i (b):** Om kravet gäller *båda* färgerna måste du lägga ut $3$ gröna och $3$ svarta kulor först.

</details>
