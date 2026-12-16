---
tags:
  - tenta
  - CM1000
  - matematik
  - KTH
  - year2026
created: 2026-11-17
updated: 2026-11-26
description: "Statistisk tentaanalys och AI-kontext för Område 7 (Grafteori) och Område 8 (Kombinatorik) inför KS2 i CM1000 HT2019–HT2025 med uppgiftsfrekvenser, KS-historik, lärarens Canvas-direktiv och lösningsmallar."
---

# CM1000 Tentaanalys - Omrade 7 och 8 Statistik

Denna fil sammanfattar all empiri, uppgiftsstatistik, typfördelning och lösningskrav för **Område 7 (Grafteori)** och **Område 8 (Kombinatorik)** inför Kontrollskrivning 2 (KS2, 30/11) i kursen CM1000 Diskret Matematik vid KTH. Underlaget bygger på en verifierad genomgång av samtliga 53 skrivningar (83 filer) mellan läsåren **HT2019 och HT2025**, kombinerat med examinatorns avgränsningsdirektiv för godkäntdelen HT2026. Område 4 (Talteori) är utelämnat från den här genomgången eftersom det redan är avklarat.

---

## 1. Examinatorns avgränsningsdirektiv och KS2-ramverk (HT2026)

### 1.1 Verbatim Canvas-meddelande

> *"På äldre skrivningar testades ibland förmågan att visa abstrakta begrepp (t.ex. visa att om f är surjektiv och g är surjektiv så är f∘g surjekiv, eller visa att för alla mängder A,B och C så gäller (A∪B')∩C=(A-C')∪(C-B)). Dessa typer av uppgifter är nyttiga att förstå och kan absolut komma som uppgifter på muntan, men det är inget som jag har tänkt pröva er på för uppgifter tillhörande godkäntdelarna (så kapitel 1,2,3,4,7,8) på skrivningarna.*
> *Det som jag kommer pröva er på för godkäntdelarna på skrivningarna är mer konkreta beräkningar med givna mängder, funktioner och härledningar. Använd uppgifterna från övningen i onsdags för en indikation på vad jag menar."*

### 1.2 Hur KS2-historiken läses (KS3 HT2019–HT2024 + KS2 HT2025)

- **Områdesupplägg:** I år prövar KS2 (30/11) kapitel 4, 7 och 8. Under HT2019–HT2024 examinerades kapitel 7 och 8 på **KS3** (samt omtagsprov **KS4**), och flyttades till **KS2** först HT2025. Därför utgör de **6 ordinarie KS3-skrivningarna (HT2019–HT2024) + 1 KS2 (HT2025) = 7 ordinarie KS-tillfällen** (plus 5 KS4-omtag) den direkta historiska motsvarigheten till årets KS2.
- **Hjälpmedel på KS2:** Den nya formelsamlingen för HT26 (med rubriken *"Formelsamling för KS1 i CM1000 HT26"*, s. 1–4) innehåller nu avsnitt för kapitel 1–4, 7 och 8. Under kapitel 7 finns numera definitioner av promenad, väg, krets, stig, cykel, eulerkrets, hamiltoncykel och sammanhängande samt beskrivningar av Dijkstra, Prim och Kruskal, medan **träd, löv, enkel graf vs pseudograf, $K_n$, $K_{m,n}$, eulerkriteriet, eulerstig och isomorfi** fortfarande saknas. Under kapitel 8 finns fakultet, $P(n,k)$, $\binom{n}{k}$, multinomialtal, inklusion–exklusion, 2×2-tabellen för kulor i lådor, binomialsatsen och Pascals formel, medan multiplikations-/additionsprinciper samt lösningsknep (*komplement*, *luckmetoden*, *"lägg en i varje låda först"*) saknas. Ingen miniräknare är tillåten.
- **Bedömningsprincip:** Varje uppgift måste lösas **helt rätt** utan delpoäng för godkänt på området (*"dock bedöms inte lösningar som har slarvfel i sig som felaktiga om slarvfelet inte ändrar den logiska strukturen"*).

---

## 2. Område 7: Grafteori (Fullständig Statistik)

### 2.1 Översikt och Totalfördelning

- **Totalt antal uppgifter i korpus:** 39 uppgifter över 39 av 53 skrivningstillfällen (HT2019–HT2025; saknas endast på KS1 0/7, KS2 1/7 och Komplettering 0/1).
- **Andel av alla tentauppgifter:** $\approx 10{,}1\,\%$ av korpusens 388 uppgifter.

| Uppgiftstyp (Officiell klassning) | Totalt antal | Andel | Ordinarie KS (7 st) | KS4-omtag (5 st) | HT2024–HT2025 (10 st) | Skriftlig KS2 HT2026 Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Kortaste väg (Dijkstra)** | 13 | 33,3 % | **5 (71,4 %)** | 2 (40,0 %) | 3 (30,0 %) | **Absolut kärnfokus på KS** |
| **Uppspännande träd (Kruskal/Prim)** | 9 | 23,1 % | 1 (14,3 %) | 2 (40,0 %) | 1 (10,0 %) | **Hög (algoritm & kantvikter)** |
| **Euler och Hamilton** | 6 | 15,4 % | 0 (0,0 %) | 0 (0,0 %) | 3 (30,0 %) | **Hög på tenta / Medel på KS** |
| **Gradtal och handskakning** | 5 | 12,8 % | 0 (0,0 %) | 1 (20,0 %) | 1 (10,0 %) | **Medel (gradtalssekvenser)** |
| **Trädbevis** | 3 | 7,7 % | 0 (0,0 %) | 0 (0,0 %) | 1 (10,0 %) | Låg (abstrakta bevis till munta) |
| **Isomorfi och delgraf** | 3 | 7,7 % | 1 (14,3 %) | 0 (0,0 %) | 1 (10,0 %) | Medel (konkreta grafpar) |
| **Totalt** | **39** | **100,0 %** | **7 (100,0 %)** | **5 (100,0 %)** | **10 (100,0 %)** | — |

### 2.2 Fördelning per Provtyp (39 uppgifter)

- **Tentamen (ordinarie januari):** 7 st (7/7 sittningar)
- **Fx1-skrivning:** 7 st (7/7 sittningar)
- **KS3 (ordinarie KS HT2019–HT2024):** 6 st (6/6 sittningar)
- **Omtentamen (april + sept):** 6 st (6/6 sittningar)
- **Fx2-skrivning:** 6 st (6/6 sittningar)
- **KS4 (omtags-KS HT2019–HT2023):** 5 st (5/5 sittningar)
- **KS2 (ordinarie KS HT2025):** 1 st (1/7 sittningar)
- **Hemtenta (HT2019 april):** 1 st (1/1 sittning)

### 2.3 Historik på Ordinarie KS (7 st) och KS4-omtag (5 st) – Verbatim ur korpus

På ordinarie KS har **Dijkstras algoritm utgjort 5 av 7 uppgifter (71,4 %)**, och inklusive KS4-omtag utgör algoritmuppgifter (Dijkstra + Minsta uppspännande träd) **10 av 12 KS-uppgifter (83,3 %)**.

| Skrivnings-ID | Nivå | Typ | Uppgiften i korthet (verbatim ur källan) | Verifierat facit och metod ur källan |
| :--- | :--- | :--- | :--- | :--- |
| `HT2019 KS3 U7` | Ord. KS | Kortaste väg | Dijkstras algoritm: minimal väg från $A$ till $Z$, redovisa alla steg och alla kandidatetiketter, alla hörn ska ha etiketter, ange vägen och dess kostnad. Graf: 11 hörn ($A$–$Z$), 18 viktade kanter. | Väg $A \to B \to E \to F \to C \to H \to J \to Z$, kostnad 11 (avläses i $Z$:s etikett). Metod: Dijkstra steg för steg. |
| `HT2020 KS3 U7` | Ord. KS | Kortaste väg | Dijkstras algoritm: billigaste vägen från $A$ till $Z$, alla hörn får etiketter, redovisa alla kandidatetiketter. Graf: 11 hörn ($A$–$Z$), 20 viktade kanter. | Väg $A - B - D - F - G - J - Z$, kostnad 15. Metod: Dijkstra i 10 steg. |
| `HT2021 KS3 U7` | Ord. KS | Isomorfi och delgraf | Två grafer med 10 hörn vardera ($a$–$j$ och $a'$–$j'$). Ange en graf $G$ som är delgraf av båda och så stor som möjligt (varje gemensam delgraf är delgraf av $G$). Detaljerat resonemang räcker, inget formellt bevis. | Behåll alla hörn och ta bort minsta antal kanter ur båda tills de blir isomorfa; isomorfin $\phi$ anges explicit hörn för hörn. |
| `HT2022 KS3 U7` | Ord. KS | Kortaste väg | Dijkstras algoritm: billigaste vägen mellan $A$ och $Z$, driv tills alla hörn får etiketter, redovisa alla kandidatetiketter och den slutliga kostnaden. Graf: 16 hörn ($A$–$Z$, 4×4-rutnät), 22 viktade kanter. | Väg $A \to B \to C \to G \to J \to N \to O \to Z$, vikt 13. |
| `HT2023 KS3 U7` | Ord. KS | Uppspännande träd | Två fyrkanter förbundna med en kant (vikt 4); 8 hörn, 9 kanter, två kantvikter $x, y$ (positiva heltal). Definiera $m(x, y)$ som vikten av ett minsta uppspännande träd. Finn $m$ och ange dess värdemängd. | Värdemängd $\{12, 13, 14, 15, 16\}$. Metod: kanten med vikt 4 är tvingad; varje sidocykel bidrar med 6 om parametern $\geq 3$, annars $3 +$ parametern. |
| `HT2024 KS3 U7` | Ord. KS | Kortaste väg | Dijkstras algoritm: billigaste vägen från $A$ till $H$, redovisa samtliga kandidatetiketter i alla steg, ange vägens kostnad. Graf: 8 hörn ($A$–$H$), 12 viktade kanter. | Väg $A-B-E-G-D-F-H$, kostnad 16 (läses baklänges ur etiketterna). |
| `HT2025 KS2 U7` | Ord. KS | Kortaste väg | Dijkstras algoritm: billigaste vägen från $A$ till $X$, ange i alla steg samtliga kandidatetiketter, alla hörn får etiketter, ange kostnaden. Graf: 13 hörn ($A$–$L$, $X$), 24 viktade kanter. | Väg $A \to D \to C \to F \to I \to J \to K \to X$, kostnad 20. Flera etiketter kunde väljas samtidigt i stegen 1, 5 och 7. |
| `HT2019 KS4 U7` | Omtag | Gradtal & handskakning | Fyra sekvenser $1, 2, 3 \quad 1, 2, 3, 1 \quad 1, 2, 3, 2, 1 \quad 1, 1, 3, 2, 1.$ (a) Vilka två kan inte vara gradtalssekvenser till grafer/pseudografer och varför? (b) Rita trädet respektive pseudografen för de andra två. | (a) De två mittersta ($1,2,3,1$ och $1,2,3,2,1$) kan inte, eftersom de har ett udda antal udda tal (tre udda). (b) $1,2,3 \to$ pseudograf; $1,1,3,2,1 \to$ träd. |
| `HT2020 KS4 U7` | Omtag | Uppspännande träd | Finn ett minsta uppspännande träd och ange dess vikt. Graf: 11 hörn ($A$–$Z$), 20 viktade kanter (samma graf som KS3). | Minsta uppspännande träd med vikt 21. Metod: addera kanter i växande vikt utan att skapa cykler; trädet har $11 - 1 = 10$ kanter. |
| `HT2021 KS4 U7` | Omtag | Kortaste väg | Dijkstras algoritm: billigaste vägen från $A$ till $Z$, ange alla etiketter och alla kandidatetiketter i varje delsteg. Graf: 13 hörn ($A$–$L$, $Z$), 21 viktade kanter. | Väg $A \to C \to D \to G \to J \to L \to Z$, kostnad 13. Flera etiketter kunde väljas samtidigt i stegen 2, 3 och 5. |
| `HT2022 KS4 U7` | Omtag | Uppspännande träd | Finn ett minsta uppspännande träd, redovisa varje delsteg, ange trädets vikt. Graf: 16 hörn ($A$–$Z$, 4×4-rutnät), 22 viktade kanter (samma graf som KS3). | Minsta uppspännande träd med 15 kanter, vikt 32. Metod: addera kanter i växande vikt och undvik cykler (Kruskals typ). |
| `HT2023 KS4 U7` | Omtag | Kortaste väg | Dijkstras algoritm från $A$: driv tills alla hörn får etiketter, redovisa alla kandidatetiketter; ange en billigaste väg $A$–$Z$ och dess kostnad. Graf: 12 hörn ($A$–$K$, $Z$), 20 viktade kanter. | Väg $A \to B \to C \to D \to E \to G \to H \to Z$, kostnad 12. |

### 2.4 Partition av de 39 uppgifterna enligt Lärarens Direktiv

1. **Kvar på skriftlig KS2 / Godkäntdelen HT2026: Totalt 32 uppgifter (82,1 %)**
   - **13 Kortaste väg:** Samtliga 13 uppgifter är konkreta beräkningar med Dijkstras algoritm eller kantviktsbestämning.
   - **9 Uppspännande träd:** Samtliga 9 uppgifter är konkreta beräkningar med Kruskals/Prims algoritm eller kanträkning på $K_n$.
   - **4 Euler och Hamilton på konkreta grafer:** Undersökning av givna grafer med gradtalskontroll, explicit hamiltoncykel eller motexempel (`HT2020 Omtenta U7`, `HT2023 Tentamen U7`, `HT2024 Tentamen U7`, `HT2025 Fx2 U7`).
   - **3 Isomorfi och delgraf:** Konkret bijektionskonstruktion, icke-isomorfimotivering eller delgrafskonstruktion (`HT2021 KS3 U7`, `HT2021 Tentamen U7`, `HT2024 Fx1 U7`).
   - **2 Gradtal och handskakning (konkreta sekvenser):** Prövning av konkreta gradtalssekvenser och kantantal (`HT2019 KS4 U7`, `HT2023 Fx1 U7`).
   - **1 Trädmotexempel:** Motbevis av omvändningen "fler hörn än kanter $\implies$ cykelfri" med konkret 4-hörnsgraf (`HT2020 Tentamen U7`).
2. **Exkluderade från skriftlig KS2 (abstrakta bevis flyttade till Munta): Totalt 7 uppgifter (17,9 %)**
   - **2 Trädbevis för godtyckliga träd:** Bevis att varje träd med $\ge 2$ hörn har minst två löv (`HT2019 Fx1 U7`) respektive att ett hörn av grad 3 ger minst 3 löv (`HT2025 Omtenta U7`).
   - **3 Gradtalsbevis för godtyckliga grafer:** Bevis att dualgrafen har samma gradtalssumma (`HT2021 Fx1 U7`), att $2|E| \le |V|^2 - |V|$ (`HT2021 Omtenta U7`) och allmänt bevis i del (b) av `HT2025 Fx1 U7`.
   - **2 Abstrakta Euler/Hamilton-bevis:** Bevis att $\deg(v) = n-1 \implies$ hamiltonsk (`HT2023 Omtenta U7`) och allmänt cykelbevis i `HT2025 Tentamen U7`.
- **Kontrollsumma:** $32 + 7 = 39$ uppgifter (100,0 %).

---

## 3. Område 8: Kombinatorik (Fullständig Statistik)

### 3.1 Översikt och Totalfördelning

- **Totalt antal uppgifter i korpus:** 39 uppgifter över 39 av 53 skrivningstillfällen (HT2019–HT2025).
- **Andel av alla tentauppgifter:** $\approx 10{,}1\,\%$ av korpusens 388 uppgifter.

| Uppgiftstyp (Officiell klassning) | Totalt antal | Andel | Ordinarie KS (7 st) | KS4-omtag (5 st) | HT2024–HT2025 (10 st) | Skriftlig KS2 HT2026 Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Urval och räkneprinciper** | 9 | 23,1 % | **2 (28,6 %)** | 2 (40,0 %) | 2 (20,0 %) | **Kärnfokus (multiplikation/fall)** |
| **Inklusion och exklusion** | 7 | 17,9 % | 1 (14,3 %) | 0 (0,0 %) | **2 (20,0 %)** | **Kärnfokus (kom på KS2 & Tenta HT25!)** |
| **Anagram och omordning** | 6 | 15,4 % | **2 (28,6 %)** | 0 (0,0 %) | 2 (20,0 %) | **Kärnfokus (ord, luckmetoden)** |
| **Kulor i urnor och fördelning** | 6 | 15,4 % | 0 (0,0 %) | 2 (40,0 %) | 1 (10,0 %) | **Hög ($\binom{n+k-1}{k}$, minst 1 i varje)** |
| **Binomialidentitet och bevis** | 6 | 15,4 % | 0 (0,0 %) | 1 (20,0 %) | 1 (10,0 %) | Exkluderad (abstrakta bevis till munta) |
| **Binomialutveckling & konstantterm** | 5 | 12,8 % | **2 (28,6 %)** | 0 (0,0 %) | 2 (20,0 %) | **Hög (exponentekvation $k \in \mathbb{Z}$)** |
| **Totalt** | **39** | **100,0 %** | **7 (100,0 %)** | **5 (100,0 %)** | **10 (100,0 %)** | — |

### 3.2 Fördelning per Provtyp (39 uppgifter)

- **Tentamen (ordinarie januari):** 7 st (7/7 sittningar)
- **Fx1-skrivning:** 7 st (7/7 sittningar)
- **KS3 (ordinarie KS HT2019–HT2024):** 6 st (6/6 sittningar)
- **Omtentamen (april + sept):** 6 st (6/6 sittningar)
- **Fx2-skrivning:** 6 st (6/6 sittningar)
- **KS4 (omtags-KS HT2019–HT2023):** 5 st (5/5 sittningar)
- **KS2 (ordinarie KS HT2025):** 1 st (1/7 sittningar)
- **Hemtenta (HT2019 april):** 1 st (1/1 sittning)

### 3.3 Historik på Ordinarie KS (7 st) och KS4-omtag (5 st) – Verbatim ur korpus

På ordinarie KS är spridningen jämn mellan fyra konkreta beräkningstyper: **Urval (2)**, **Anagram (2)**, **Binomialutveckling/konstantterm (2)** och **Inklusion–exklusion (1, senast på HT2025 KS2)**.

| Skrivnings-ID | Nivå | Typ | Uppgiften i korthet (verbatim ur källan) | Verifierat facit och metod ur källan |
| :--- | :--- | :--- | :--- | :--- |
| `HT2019 KS3 U8` | Ord. KS | Anagram & omordning | Ordet STÅNGISEN: hur många sinsemellan olika bokstavsföljder kan bildas med bokstäverna i ordet? (Nio bokstäver, S och N förekommer två gånger.) | Svar: $9 \cdot 8 \cdot 7 \cdot 6 \cdot 5 \cdot 3 \cdot 2$. Placera de två S med $\binom{9}{2}$, de två N med $\binom{7}{2}$, sedan T, Å, G, I, E en i taget. |
| `HT2020 KS3 U8` | Ord. KS | Urval & räkneprinciper | Hur många representationer av ickenegativa heltal med fyra eller färre siffror finns där minst en siffra är 0 och representationen bara innehåller siffrorna 0, 1, 2 eller 3? (Rå uppräkning räcker inte, systematiskt resonemang krävs.) | Svar: 136. Falluppdelning efter antal siffror (1, 2, 3, 4); i varje fall räknas alla minus de utan nolla: $1 + 3 + 21 + 111 = 136$. |
| `HT2021 KS3 U8` | Ord. KS | Binomialutveckling | Betrakta $16 \left( x^{2} - \frac{1}{2x^{3}} \right)^{n}$. Ange ett heltal $n > 0$ för vilket konstanttermen i uttrycket är ett heltal skilt från noll. | Svar: $n = 5$. Binomialsatsen ger $x^{5k - 3n}$; konstantterm kräver $5k = 3n$. Med $n = 5, k = 3$ blir termen $\binom{5}{3} \cdot 2^2 = 40$. |
| `HT2022 KS3 U8` | Ord. KS | Urval & räkneprinciper | En samling med 5 män och 4 kvinnor. På hur många sätt kan man välja en styrelse av 5 personer där antalet kvinnor är större än antalet män? | Svar: 45. Två fall: 3 kvinnor + 2 män ($\binom{4}{3}\binom{5}{2} = 40$) eller 4 kvinnor + 1 man ($\binom{4}{4}\binom{5}{1} = 5$); $40 + 5 = 45$. |
| `HT2023 KS3 U8` | Ord. KS | Binomialutveckling | Studera binomialutvecklingen av $\left(\frac{x^{2}}{2} + \frac{2}{x^{3}}\right)^{17}$. (a) Finns någon konstantterm som inte är noll? Varför/varför inte? (b) Räkna ut koefficienten framför $x^{9}$. | (a) Nej, eftersom exponenten $5k - 51 = 0$ ger $k = 51/5 \notin \mathbb{Z}$. (b) $5k - 51 = 9 \implies k = 12$, koefficient $\frac{1}{128}\binom{17}{12}$. |
| `HT2024 KS3 U8` | Ord. KS | Anagram & omordning | På hur många sätt kan man bilda ett ord med precis fyra bokstäver av bokstäverna i PULVER och KOFTA, om minst en bokstav från varje ord måste ingå? | Svar: 7440. Tre fall (1+3, 2+2, 3+1): $\binom{6}{1}\binom{5}{3} + \binom{6}{2}\binom{5}{2} + \binom{6}{3}\binom{5}{1} = 310$ bokstavsval; ordnas på $4! = 24$ sätt; $310 \cdot 24 = 7440$. |
| `HT2025 KS2 U8` | Ord. KS | Inklusion & exklusion | Hur många av de jämna heltalen mellan 1 och 10000 är delbara med 3 eller 5? (10000 ingår.) | Svar: 2333. Jämna tal är $2k$ för $k \in \{1..5000\}$. $\lvert A \rvert = \lfloor 5000/3 \rfloor = 1666$, $\lvert B \rvert = \lfloor 5000/5 \rfloor = 1000$, $\lvert A \cap B \rvert = \lfloor 5000/15 \rfloor = 333$; $1666 + 1000 - 333 = 2333$. |
| `HT2019 KS4 U8` | Omtag | Binomialidentitet | Visa att för alla $n = 1, 2, \ldots$ gäller $\sum_{k=0}^{n} \left(\frac{2}{3}\right)^{k} \cdot \binom{n}{k} = \left(\frac{5}{3}\right)^{n}$. | Gäller. Binomialsatsen med $a = 1, b = 2/3$: $\left(1 + \frac{2}{3}\right)^n = \left(\frac{5}{3}\right)^n$. |
| `HT2020 KS4 U8` | Omtag | Urval & räkneprinciper | 5 studenter ska arbeta med problem $A$ och $B$; precis 4 ska arbeta med $A$ och precis 3 med $B$. En student får ta båda problemen eller inget. Hur många arbetsfördelningar finns? | Svar: 50. Välj de som arbetar med $A$ på $\binom{5}{4} = 5$ sätt och med $B$ på $\binom{5}{3} = 10$ sätt; $5 \cdot 10 = 50$. |
| `HT2021 KS4 U8` | Omtag | Kulor i urnor | Tre urnor; placera en gul kula, tre identiska blå och tre identiska röda kulor. Ingen urna får innehålla både blåa och röda kulor. | Svar: 540 (de blå/röda via inklusion–exklusion $12 + 12 - 6 = 18$; obs: facit räknar med 3 gula kulor och skriver $\binom{5}{2}=30$ istället för 10, så $30 \cdot 18 = 540$). |
| `HT2022 KS4 U8` | Omtag | Urval & räkneprinciper | På hur många sätt kan fyra olika sexsidiga tärningar kastas så att utfallet blir en stege ($1,2,3,4$, $2,3,4,5$ eller $3,4,5,6$)? | Svar: 72. Tre sorters stege, var och en kan ordnas på de 4 olika tärningarna på $4! = 24$ sätt; $3 \cdot 24 = 72$. |
| `HT2023 KS4 U8` | Omtag | Kulor i urnor | Tre urnor, 6 identiska blå och 3 identiska gula kulor; valfritt antal per urna. Varje urna ska ha minst en blå kula. | Svar: 100. Lägg först 1 blå i varje urna (1 sätt), fördela 3 kvarvarande blå på $\binom{3+3-1}{3} = 10$ sätt och 3 gula på $\binom{5}{3} = 10$ sätt; $1 \cdot 10 \cdot 10 = 100$. |

### 3.4 Partition av de 39 uppgifterna enligt Lärarens Direktiv

1. **Kvar på skriftlig KS2 / Godkäntdelen HT2026: Totalt 33 uppgifter (84,6 %)**
   - **9 Urval och räkneprinciper:** Konkreta kombinatoriska räkneproblem med multiplikationsprincipen, additionsprincipen och komplementräkning.
   - **7 Inklusion och exklusion:** Konkreta beräkningar av $|A \cup B|$ eller $|A \cup B \cup C|$ (delbarhet i $\{1..N\}$, delmängder, partitioner).
   - **6 Anagram och omordning:** Bokstavsföljder med upprepade tecken (multinomial/binomialval), förbjuden startsiffra 0, eller luckmetoden ("inga två A bredvid varandra").
   - **6 Kulor i urnor och fördelning:** Oordnat urval med återläggning $\binom{n+k-1}{k}$, ofta med knepet "lägg en i varje urna först".
   - **5 Binomialutveckling och konstantterm:** Konkret exponentekvation ur allmänna termen $\binom{n}{k} a^{n-k} b^k$ för att hitta konstantterm eller specifik koefficient.
2. **Exkluderade från skriftlig KS2 (abstrakta bevis flyttade till Munta): Totalt 6 uppgifter (15,4 %)**
   - **6 Binomialidentitet och bevis:** Allmänna summabevis och olikhetsbevis för godtyckliga $n$ (`HT2019 KS4 U8`, `HT2021 Fx1 U8`, `HT2021 Omtenta U8`, `HT2022 Fx2 U8`, `HT2023 Tentamen U8`, `HT2025 Fx1 U8`).
- **Kontrollsumma:** $33 + 6 = 39$ uppgifter (100,0 %).

---

## 4. Kravspecifikation för Tentaredovisning och Kritiska Fällor (Full Poäng)

### 4.1 Område 7: Grafteori

1. **Dijkstras algoritm (obligatoriska redovisningskrav och HT26-bildspelet):**
   - **Alla kandidatetiketter måste visas i varje steg:** Skriv både föregångare och ackumulerad kostnad (t.ex. `B(A, 5)` eller `(A, 4)`), börja med `Steg 0: A(-,0)` och **stryk under** den valda (fasta) etiketten i varje steg. Att bara rita ut slutliga etiketter på grafen underkänns.
   - **Driv tills sluthörnet (eller alla hörn) har fast etikett:** HT26-bladet och bildspelet avslutar när sluthörnet fått fast etikett, medan äldre KS-uppgifter ibland ber att alla hörn får etiketter (läs uppgiftstexten noga).
   - **Lika billiga kandidater:** Flera hörn kan få fast etikett i samma steg om de delar lägst kandidatkostnad (`HT2025 KS2 U7` och övningsfacit U5). Dyrare kandidater till samma hörn stryks när en billigare dyker upp innan hörnet blivit fast.
   - **Slutsvar:** Ange både **den billigaste vägen** (läses baklänges via föregångarna) och **den totala kostnaden**.
   - **Obekanta kantvikter:** Skriv varje cykelfri väg som en summa av kantvikter, sätt summorna lika med det önskade värdet och lös ekvationerna (`HT2020 Fx2 U7`, `HT2023 Fx2 U7`).
2. **Minsta uppspännande träd (MST, *minimum spanning tree*: Kruskal och Prim):**
   - **Kontrollera vilken algoritm som krävs (båda står på HT26-bladet):** Vid **Prims algoritm** (`HT2024 Fx2 U7`) måste trädet växa sammanhängande från ett starthörn, i bildspelets notation `Steg 0: T({B}, {})`, `Steg 1: T({B,D}, {BD})` osv.; vid **Kruskals algoritm** listas alla kanter först sorterade efter vikt och billigaste kant i hela grafen som inte bildar cykel väljs en i taget.
   - **Stoppvillkor:** Ett uppspännande träd i en graf med $n$ hörn har exakt **$n - 1$ kanter** (står ej uttryckligen på formelbladet!).
   - **Redovisa delstegen och totalvikten:** Lista i vilken ordning kanterna väljs och summera deras vikter. För att räkna **antalet olika MST**, identifiera var det finns lika billiga kanter att välja mellan och multiplicera antalet oberoende val (`HT2019 Tentamen U7`, `HT2022 Fx1 U7`).
3. **Euler, Hamilton, Gradtal, Isomorfi & Saknade Formler på Bladet:**
   - **Saknade definitioner på HT26-bladet:** Promenad, väg, krets, stig, cykel, eulerkrets, hamiltoncykel och sammanhängande finns nu på bladet, men följande saknas fortfarande: *träd* (sammanhängande, cykelfri graf med $n - 1$ kanter), *löv* (hörn av grad 1), *enkel graf* vs *pseudograf* (öglor räknas $+2$, dubbelkanter), *komplett graf* $K_n$ med $|E(K_n)| = \binom{n}{2} = \frac{n(n-1)}{2}$ kanter, samt *komplett bipartit graf* $K_{m,n}$ med $m \cdot n$ kanter.
   - **Eulersk graf och Eulerstig:** En sammanhängande (pseudo)graf är eulersk $\iff$ **alla hörn har jämnt gradtal**, medan exakt 2 hörn med udda gradtal ger en öppen **Eulerstig** (som i övningsfacit U7). Formelbladets "Eulers sats" är handskakningslemmat $\sum \deg(v) = 2|E|$, inte eulerkriteriet!
   - **Hamiltonsk graf:** Visa att den är hamiltonsk genom att ange en explicit cykel (t.ex. `a-b-c-d-a`). Visa att den **inte** är hamiltonsk med motsägelsebevis (följ tvingade kanter från hörn av grad 2 eller visa att en skärpunkt måste passeras två gånger, som hörn $H$ i övningsfacit U7).
   - **Handskakningslemmat:** Summan av alla gradtal är $\sum \deg(v) = 2|E|$ (alltid jämn). Antalet udda hörn måste därför alltid vara jämnt! Skilj på **enkel graf** (inga öglor eller dubbelkanter) och **pseudograf** (tillåter öglor och dubbelkanter).
   - **Isomorfi:** Samma gradtalssekvens räcker **inte** för att bevisa isomorfi, utan du måste ange en explicit bijektion mellan hörnen som bevarar alla kanter. Vid två grafpar (`HT2024 Fx1 U7`) måste båda paren utredas oberoende av varandra.

### 4.2 Område 8: Kombinatorik

1. **Förbjudna och otillräckliga metoder:**
   - **Venndiagram är förbjudna i lösningen:** Vid inklusion–exklusion får Venndiagram bara användas som privat kladd; lösningen måste skrivas med formeln $|A \cup B| = |A| + |B| - |A \cap B|$ eller tremängdsvarianten (`HT2020 Fx1 U8`, `HT2023 Omtenta U8`).
   - **Ingen rå uppräkning:** Du måste förklara det systematiska resonemanget (multiplikationsprincipen, additionsprincipen, falluppdelning) i ord.
2. **Svarsformat (Miniräknaruttryck vs Heltal):**
   - Läs kravet på svarsform! Vid stora tal ber uppgiften om ett uttryck med fakulteter/binomialtal, men ibland förbjuds $\binom{n}{k}$-notation och måste förenklas till en produkt av heltal (`HT2024 Fx1 U8`: ANANASSALLAD).
3. **Standardmetoder och luckor utöver HT26-formelbladet:**
   - **Komplementknepet ("alla minus de förbjudna"):** Vid "minst en..." eller "får inte börja med 0", räkna alla möjligheter och dra bort de förbjudna (`HT2020 Tentamen U8`, `HT2025 Tentamen U8`).
   - **Delbarhet i $\{1, \dots, N\}$:** Antalet tal delbara med $d$ är $\lfloor N/d \rfloor$. Om $\gcd(a, b) = 1$ är antalet delbara med både $a$ och $b$ lika med $\lfloor N/(ab) \rfloor$ (`HT2025 KS2 U8`).
   - **"En i varje urna först" & Identiska vs Olika objekt:** Formeln $\binom{n+k-1}{k}$ finns nu i 2×2-tabellen på HT26-bladet (s. 4), men knepet att först lägga 1 kula i varje urna ($1$ sätt) och sedan fördela de kvarvarande $k - n$ kulorna fritt med $\binom{n + (k-n) - 1}{k-n}$ står inte på bladet (`HT2023 KS4 U8`). Formeln gäller dessutom endast identiska kulor i särskiljbara urnor; skilj noga på om objekten/urnorna är unika eller identiska (`HT2024 Tentamen U8`).
   - **Luckmetoden ("inga två lika bredvid varandra"):** Ordna först alla övriga bokstäver; om det är $m$ stycken uppstår $m + 1$ luckor (inklusive ändarna). Välj sedan platser för de förbjudna bokstäverna bland luckorna med $\binom{m+1}{r}$ (`HT2024 Fx1 U8`).
   - **Konstantterm i binomialutveckling:** Skriv den allmänna termen $\binom{n}{k} a^{n-k} b^k$, samla alla $x$-potenser till en enda exponent $x^{E(k)}$, och lös $E(k) = 0$. För att termen ska finnas måste $k$ bli ett **heltal** med $0 \le k \le n$ (`HT2023 KS3 U8`, `HT2025 Fx2 U8`).

---

## 5. Taktisk Beslutsmatris och Representativa Mönsteruppgifter

```mermaid
flowchart TD
    A["KS2 Uppgift (Område 7 & 8)"] --> B{"Vilket område?"}

    B -->|Område 7: Grafteori| C{"Vilken uppgiftstyp?"}
    C -->|"Kortaste väg (71% av KS)"| D["Dijkstras algoritm: Visa ALLA kandidatetiketter i varje steg, läs väg baklänges + total kostnad."]
    C -->|Uppspännande träd| E["Kruskal/Prim: Kontrollera algoritmval, välj n-1 kanter utan cykel, ange delsteg + total vikt."]
    C -->|Euler / Hamilton / Gradtal| F["Euler: sammanhängande + jämna gradtal. Hamilton: visa cykel eller motsägelse via grad-2-hörn."]

    B -->|Område 8: Kombinatorik| G{"Vilken uppgiftstyp?"}
    G -->|"Inklusion–Exklusion (HT25 KS2)"| H["Skriv formeln explicit (ej Venndiagram!). Använd heltalsdivision N/d eller komplement."]
    G -->|Urval / Anagram / Kulor| I["Dela upp i disjunkta fall (addera) och oberoende steg (multiplicera). Luckmetod / 1-i-varje-först."]
    G -->|Binomialutveckling| J["Ställ upp allmän term, lös exponent = 0 (eller sökt potens) för heltal 0 <= k <= n."]
```

### 5.1 Verifierade Mönsteruppgifter för KS2-träning

| Område & Typ | Käll-ID i Tentaarkiv | Uppgiftsformulering ur källan | Pedagogiskt Syfte & Metod |
| :--- | :--- | :--- | :--- |
| **Område 7: Dijkstra (KS-standard)** | `HT2025 KS2 U7` | Billigaste vägen från $A$ till $X$, ange i alla steg samtliga kandidatetiketter, alla hörn får etiketter, ange kostnaden (13 hörn, 24 kanter). | Tränar fullständig redovisning av kandidatetiketter och att välja flera lika billiga hörn i samma steg (kostnad 20). |
| **Område 7: Uppspännande träd** | `HT2022 KS4 U7` | Finn ett minsta uppspännande träd i 4×4-rutnät (16 hörn, 22 kanter), redovisa varje delsteg och ange vikten. | Tränar Kruskals algoritm steg för steg tills $16-1=15$ kanter valts (vikt 32). |
| **Område 7: Träd med parametrar** | `HT2023 KS3 U7` | Två fyrkanter förbundna med kant av vikt 4; två kantvikter $x, y \in \mathbb{Z}_+$. Finn vikten $m(x, y)$ av ett MST och dess värdemängd. | Tränar fallanalys på obekanta kantvikter i cykler ($\{12, 13, 14, 15, 16\}$). |
| **Område 7: Euler & Hamilton** | `HT2024 Tentamen januari U7` | Två grafer (utvecklad tetraeder, 14 hörn; utvecklad kub, 6 hörn). Är graferna eulerska och/eller hamiltonska? Motivera. | Tränar gradtalskontroll för eulerskhet samt att ange explicit hamiltoncykel. |
| **Område 8: Inklusion–exklusion** | `HT2025 KS2 U8` | Hur många av de jämna heltalen mellan 1 och 10000 är delbara med 3 eller 5? | Senaste KS2-uppgiften! Tränar omformulering till $k \in \{1..5000\}$ och $\lfloor N/d \rfloor$ (ger 2333). |
| **Område 8: Anagram & Urval** | `HT2024 KS3 U8` | Bilda ett ord med 4 bokstäver ur PULVER (6) och KOFTA (5) med minst en bokstav från varje ord. | Tränar falluppdelning (1+3, 2+2, 3+1) kombinerat med ordning $4! = 24$ (ger 7440). |
| **Område 8: Binomial & konstantterm** | `HT2023 KS3 U8` | Utvecklingen av $\left(\frac{x^2}{2} + \frac{2}{x^3}\right)^{17}$: (a) Finns konstantterm? (b) Koefficienten framför $x^9$? | Tränar exponentekvationen $5k - 51 = 0$ (nej, $k \notin \mathbb{Z}$) och $5k - 51 = 9 \implies k = 12$. |
| **Område 8: Kulor i urnor** | `HT2023 KS4 U8` | Tre urnor, 6 identiska blå och 3 identiska gula kulor. Varje urna ska ha minst en blå kula. | Tränar "1 i varje urna först" + $\binom{n+k-1}{k}$ för oberoende färger ($1 \cdot 10 \cdot 10 = 100$). |

### 5.2 Träningspaket och Studieguider (KS2 HT2026)

För stegvis inlärningsordning, verifierade övningar med dolda facit, egenkonstruerade uppgifter och 6 simulerade KS2-prov (Prov A–C per område), se de tillhörande studieguiderna:
- [[CM1000 Studieguide - Kap 07 Grafteori KS2]]
- [[CM1000 Studieguide - Kap 08 Kombinatorik KS2]]

---

*Dokumentet är dubbelgranskat mot kursens officiella tentakorpus HT2019–HT2025 och Vault Standard.*
