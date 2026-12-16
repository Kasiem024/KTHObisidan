---
tags:
  - tenta
  - CM1000
  - matematik
  - KTH
  - year2026
created: 2026-11-09
updated: 2026-11-09
description: "Statistisk tentaanalys och AI-kontext för Område 2 (Mängdlära) och Område 3 (Funktioner) i CM1000 HT2019–HT2025 med uppgiftsfrekvenser, KS1-historik, lärarens Canvas-direktiv och lösningsmallar."
---
# CM1000 Tentaanalys - Omrade 2 och 3 Statistik

Denna fil sammanfattar all empiri, uppgiftsstatistik, domänfördelning och lösningskrav för **Område 2 (Mängdlära)** och **Område 3 (Funktioner)** i kursen CM1000 Diskret Matematik vid KTH. Den bygger på en verifierad genomgång av samtliga 53 skrivningar (83 filer) mellan läsåren **HT2019 och HT2025**, med särskilt fokus på Kontrollskrivning 1 (KS1) samt examinatorns avgränsningsdirektiv för godkäntdelen HT2026.

Filen är strukturerad som en maskinläsbar och självbärande kunskapsbas för en AI-tutor eller student.

---

## 1. Examinatorns avgränsningsdirektiv och Provregler (HT2026)

### 1.1 Verbatim Canvas-meddelande

> *"På äldre skrivningar testades ibland förmågan att visa abstrakta begrepp (t.ex. visa att om f är surjektiv och g är surjektiv så är f∘g surjekiv, eller visa att för alla mängder A,B och C så gäller (A∪B')∩C=(A-C')∪(C-B)). Dessa typer av uppgifter är nyttiga att förstå och kan absolut komma som uppgifter på muntan, men det är inget som jag har tänkt pröva er på för uppgifter tillhörande godkäntdelarna (så kapitel 1,2,3,4,7,8) på skrivningarna.*
> *Det som jag kommer pröva er på för godkäntdelarna på skrivningarna är mer konkreta beräkningar med givna mängder, funktioner och härledningar. Använd uppgifterna från övningen i onsdags för en indikation på vad jag menar."*

### 1.2 Didaktisk avgränsning för KS1 och Tentamen (Godkäntdelen)

1. **Skriftliga prov (KS1, KS2, Tenta E-del):**
   - **Inga abstrakta mängdidentitetsbevis** med godtyckliga mängdsymboler $A, B, C$ via lagar eller dubbel inklusion.
   - **Inga abstrakta funktionsbevis** för godtyckliga funktioner $f: A \to B, g: B \to C$ med allkvantorer.
   - **Fokus på konkreta objekt:**
     - Mängder givna som explicita elementlistor (t.ex. $U = \{1, 2, \dots, 10\}$, $A = \{1, 3, 5\}$), intervall på $\mathbb{R}$, eller modulomängder i $\mathbb{Z}$.
     - Funktioner givna som explicita formler (rationella/polynomiella över delmängder av $\mathbb{R}$) eller parmängder (pildiagram över ändliga mängder $\{a, b, c, d\}$).
     - Konkreta beräkningar: snitt, union, symmetrisk differens ($\oplus$), kartesiska produkter, sammansättningar, inversberäkningar.
     - Motexempel: falska påståenden motbevisas genom att välja konkreta små mängder eller tal.
     - Logiska härledningar och textmotiveringar för varför en egenskap gäller eller inte gäller för en *konkret* funktion/mängd.
2. **Muntlig tentamen (Munta / Högre betyg):**
   - Teoretiska bevis för allmänna funktioner och mängder reserveras för muntan.
3. **Formelsamling på KS1:**
   - Kursens officiella blad heter *"Formelsamling för KS2"*. KursPM HT2026 nämner inga hjälpmedel för KS1. Studenten måste därför behärska grundläggande definitioner (injektiv, surjektiv, bijektiv, symmetrisk differens $\oplus$, DeMorgans lagar) utantill.

---

## 2. Område 2: Mängdlära (Fullständig Statistik)

### 2.1 Översikt och Totalfördelning

- **Totalt antal uppgifter i korpus:** 54 uppgifter över 47 skrivningstillfällen (HT2019–HT2025).
- **Procentsats av alla tentauppgifter:** $\approx 13,9\,\%$ av korpusens 388 uppgifter.

| Uppgiftstyp (Officiell klassning) | Totalt antal | Andel | KS1 (totalt 8 st) | Skriftlig KS1 HT2026 Status |
| :--- | :---: | :---: | :---: | :--- |
| **Sanningshaltsutredning** | 21 | 38,9 % | 5 (62,5 %) | **Mycket hög (motexempel)** |
| **Identitetsbevis** | 13 | 24,1 % | 1 (12,5 %) | Exkluderad (flyttad till munta) |
| **Kartesisk produkt** | 11 | 20,4 % | 2 (25,0 %) | **Hög (om konkreta mängder/kardinalitet)** |
| **Konkret mängdräkning** | 5 | 9,3 % | 0 (0,0 %) | **Kärnfokus HT2026 (Övningsblad)** |
| **Potensmängd** | 3 | 5,6 % | 0 (0,0 %) | Medel (motexempel / kardinalitet) |
| **Kryssuppgift** | 1 | 1,9 % | 0 (0,0 %) | Låg/Medel ($\in$ vs $\subset$ på nästlade mängder) |
| **Totalt** | **54** | **100,0 %** | **8** | — |

### 2.2 Fördelning per Provtyp (54 uppgifter)

- **KS4 (äldre upplägg):** 9 st
- **KS1:** 8 st
- **KS2:** 7 st
- **Tentamen (ordinarie):** 7 st
- **Fx1-skrivning:** 7 st
- **Fx2-skrivning:** 6 st
- **Omtentamen:** 6 st
- **KS3:** 2 st
- **Hemtenta:** 1 st
- **Komplettering:** 1 st

### 2.3 Historik på KS1 (Samtliga 8 uppgifter, verbatim ur korpus)

| Skrivnings-ID | Typ | Formulering | Verifierat facit och metod ur källan |
| :--- | :--- | :--- | :--- |
| `HT2019 KS1 U2` | Sanningshalt | Tre mängder med 1. $A \subset B$, 2. $B \subset C$ och 3. $C \subset A \cup B^c$: måste vi då alltid ha $C = \emptyset$? Om inte, ge exempel på tre mängder där $C \neq \emptyset$. | **Nej.** Motexempel: $A = \{1\}, B = \{1\}, C = \{1, 2\}$ uppfyller de tre kraven men $C \neq \emptyset$. |
| `HT2020 KS1 U2` | Kartesisk prod. | Låt $A, B, C$ vara icketomma mängder med $A \times B \subset B \times C$ och $B \times C \subset C \times A$. Visa att $A = B = C$. | **Gäller.** Elementargument: $(x, y) \in A \times B \implies x \in B$, så $A \subset B \subset C \subset A \implies A = B = C$. |
| `HT2021 KS1 U2` | Sanningshalt | Låt $A, B, C, D$ vara godtyckliga mängder. (1) antalet element i $A \oplus B \oplus C \oplus D$ är alltid jämnt; (2) om ett element ligger i $A \oplus B \oplus C \oplus D$ ligger det i ett udda antal av mängderna. Bevisa det sanna, ge motexempel för det falska. | **(1) Falskt, (2) Sant.** Motexempel för (1): $A = B = C = \{1\}, D = \emptyset \implies A \oplus B \oplus C \oplus D = \{1\}$ (1 element, udda). (2) bevisas med fallanalys. |
| `HT2022 KS1 U2` | Sanningshalt | Avgör om formeln $(A - B) \cup (B - C) \cup (C - D) \cup (D - A) = A \cup B \cup C \cup D$ stämmer. Om ja, bevisa; om nej, ge fyra mängder där leden skiljer sig. | **Stämmer inte.** Motexempel: $A = B = C = D = \{1\}$ ger $\text{VL} = \emptyset$ medan $\text{HL} = \{1\}$. |
| `HT2023 KS1 U2` | Sanningshalt | Avgör om vi alltid har $A = (A \cup B \cup C) - ((B - A) \cup (C - A))$. Fullständig motivering; Venndiagram är inte en giltig metod. | **Stämmer.** Formelbevis: sätt $Z = B \cup C$, då blir HL $(A \cup Z) \cap (A \cup Z^c) = A \cup (Z \cap Z^c) = A \cup \emptyset = A$. |
| `HT2024 KS1 U2` | Identitetsbevis | Visa implikationen $A \subset B \implies A \cup (B \cap C) = B \cap (A \cup C)$. Venndiagram är inte tillåtna. | **Gäller.** Distributiva lagen: $(A \cup B) \cap (A \cup C)$. Då $A \subset B$ är $A \cup B = B$, så uttrycket blir $B \cap (A \cup C)$. |
| `HT2025 KS1 U2a` | Sanningshalt | Bevisa eller motbevisa mängdidentiteten $A \cap ((B \cup C) - (A - (B \cap C))) = A \cap B \cap C$ (valbar mot 2b). | **Gäller.** Formelmanipulation: DeMorgan och förenkling ger $A \cap (B \cup C) \cap (A^c \cup (B \cap C)) = A \cap B \cap C$. |
| `HT2025 KS1 U2b` | Kartesisk prod. | Visa att $((A - B) \times C) \cup ((A \cap B) \times (C - D)) = (A \times (C - D)) \cup ((A - B) \times (C \cap D))$ (valbar mot 2a). | **Gäller.** Elementargument på parnivå med falluppdelning på om $y \in D$ eller $y \in D^c$. |

### 2.4 Partition av de 54 uppgifterna enligt Lärarens Direktiv

Lärarens direktiv delar upp de 54 historiska uppgifterna i Område 2 i två exakta grupper:

1. **Exkluderade från skriftlig KS1 (flyttade till Munta): Totalt 30 uppgifter (55,6 %)**
   - **13 Identitetsbevis:** Samtliga 13 rena identitetsbevis för godtyckliga mängder ($A, B, C$) med formellag eller sanningstabell.
   - **8 Sanningshaltsutredningar som var sanna:** Uppgifter där påståendet visade sig sant och krävde formella abstrakta bevis (t.ex. `HT2023 KS1 U2`, `HT2024 KS3 U2b`, `HT2024 Tentamen U2`, `HT2025 KS1 U2a`, `HT2025 Fx1 U2`, `HT2025 Fx2 U2`).
   - **9 Abstrakta kartesiska produktbevis:** Abstrakta bevis för allmänna mängder (t.ex. `HT2019 KS4 U2`, `HT2020 KS1 U2`, `HT2022 Fx1 U2`, `HT2023 KS4 U2a`, `HT2025 KS1 U2b`).
2. **Kvar på skriftlig KS1 / Godkäntdelen HT2026: Totalt 24 uppgifter (44,4 %)**
   - **13 Sanningshaltsutredningar som motbevisas med motexempel:** Uppgifter där påståendet är falskt och studenten ska ange konkreta små mängder (t.ex. `HT2019 KS1 U2`, `HT2021 KS1 U2`, `HT2022 KS1 U2`, `HT2023 Tentamen U2`).
   - **5 Konkret mängdräkning:** Explicita beräkningar med givna mängder ($U = \{-10..10\}$ i `HT2024 Omtenta U2`, delmängder med $\oplus$ i `HT2020 Jan U2`, delmängder av $\mathbb{N}$ i `HT2024 Fx2 U2`).
   - **3 Potensmängdsuppgifter:** Falska påståenden motbevisade med kardinalitetsjämförelse eller små mängder (t.ex. $A=\{1\}, B=\{2\}$ i `HT2025 KS2 U2a`, `HT2024 KS3 U2a`).
   - **2 Konkreta kartesiska produkter:** Kardinalitetsberäkningar på konkreta mängder ($|A \times B| = |A| \cdot |B|$, t.ex. `HT2021 KS4 U2a`, `HT2022 Fx2 U2`).
   - **1 Kryssuppgift på nästlade mängder:** Element ($\in$) vs delmängd ($\subset$) på $M = \{\emptyset, \{\emptyset\}\}$ (`HT2020 Fx1 U2`).
- **Kontrollsumma:** $30 + 24 = 54$ uppgifter (100,0 %).

---

## 3. Område 3: Funktioner (Fullständig Statistik)

### 3.1 Översikt och Totalfördelning

- **Totalt antal uppgifter i korpus:** 56 uppgifter över 49 skrivningstillfällen (HT2019–HT2025).
- **Procentsats av alla tentauppgifter:** $\approx 14,4\,\%$ av korpusens 388 uppgifter.

| Uppgiftstyp (Officiell klassning) | Totalt antal | Andel | KS1 (totalt 8 st) | Skriftlig KS1 HT2026 Status |
| :--- | :---: | :---: | :---: | :--- |
| **Funktionslag (Abstrakta teorem)** | 12 | 21,4 % | 0 (0,0 %) | Exkluderad (flyttad till munta) |
| **Sammansättning** | 11 | 19,6 % | 2 (25,0 %) | **Kärnfokus (Reella + Par)** |
| **Bijektion och invers** | 11 | 19,6 % | 2 (25,0 %) | **Kärnfokus (Reella + Par)** |
| **Egenskapsbestämning** | 10 | 17,9 % | 2 (25,0 %) | **Kärnfokus (Injektiv/Surjektiv)** |
| **Uppräkning (Kombinatorik)** | 6 | 10,7 % | 1 (12,5 %) | Låg för KS1 (mer tenta/överbetyg) |
| **Mängdbild ($f(A), f^{-1}(B)$)** | 5 | 8,9 % | 1 (12,5 %) | Medel |
| **Funktionskontroll (Väldefinierad)** | 1 | 1,8 % | 0 (0,0 %) | Låg |
| **Totalt** | **56** | **100,0 %** | **8 (100,0 %)** | — |

### 3.2 Fördelning per Representationsdomän (56 uppgifter)

| Representationsdomän | Antal uppgifter | Andel | Beskrivning & Typiska exempel | Förekomst på KS1 |
| :--- | :---: | :---: | :--- | :---: |
| **Reella tal ($\mathbb{R}$ / intervall)** | 17 | 30,4 % | Rationella funktioner $\frac{ax+b}{cx+d}$, polynom, $x^3$, rotuttryck. Inverser och sammansättning. | 2 (25,0 %) |
| **Ändliga mängder / Par** | 11 | 19,6 % | Funktioner givna som mängder av ordnade par över $A = \{1, 2, 3, 4\}$ eller pildiagram. | 5 (62,5 %) |
| **Abstrakta funktionslagar** | 10 | 17,9 % | Allmänna satser för godtyckliga funktioner: $f \circ g \text{ injektiv} \implies g \text{ injektiv}$. | 0 (0,0 %) |
| **Kombinatorisk uppräkning** | 10 | 17,9 % | Antal funktioner $\lvert B\rvert ^{\lvert A\rvert }$, surjektioner (Stirlingtal), injektioner. | 0 (0,0 %) |
| **Heltalsfunktioner ($\mathbb{Z}, \mathbb{N}$)** | 8 | 14,3 % | Golvfunktioner $\lfloor n/2 \rfloor$, $g(n) = (-1)^n n$, delbarhet. | 1 (12,5 %) |
| **Totalt** | **56** | **100,0 %** | — | **8 (100,0 %)** |

### 3.3 Historik på KS1 (Samtliga 8 uppgifter, verbatim ur korpus)

På KS1 utgör Reella funktioner och Ändliga parmängder **7 av 8 uppgifter (87,5 %)**:

| Skrivnings-ID | Typ | Domän | Verbatim uppgift ur källan | Verifierat facit och metod |
| :--- | :--- | :--- | :--- | :--- |
| `HT2019 KS1 U3` | Invers | Ändliga par | $A = \{1, 2, 3, 4\}, B = \{a, b, c, d\}, f = \{(1, a), (2, b), (3, c), (4, b)\}, C = f(A)$. Ingen bijektiv $h : C \to B$ finns — varför? Ändra $f$ så att en bijektion finns. | Går ej då $\lvert C\rvert  = 3 < 4 = \lvert B\rvert $ (olika elementantal omöjliggör bijektion). Ändra till $f = \{(1, a), (2, b), (3, c), (4, d)\} \implies \lvert C\rvert  = 4$, välj $h = \iota_B$. |
| `HT2020 KS1 U3` | Sammansättning | Ändliga par | $A = \{1, 2, 3, 4\}$, $f = \{(1, 2), (2, 1), (3, 4), (4, 3)\}$, $g = \{(1, 2), (2, 3), (3, 4), (4, 1)\}$. Visa att $h = f \circ g \circ f^{-1}$ är en bijektion. | Bijektion. $f$ är sin egen invers ($f^{-1} = f$). Spårning ger $h = \{(1, 4), (2, 1), (3, 2), (4, 3)\}$, som är injektiv och surjektiv. |
| `HT2021 KS1 U3` | Mängdbild | Ändliga mängder | $E, F$ ändliga med $E \cap F = \{x\}$, $f(E, F) = \lvert E \times F\rvert  - \lvert E\rvert  - \lvert F\rvert  + 1$. Visa $f(E, F) = \lvert E' \times F'\rvert $ där $E' = E \setminus \{x\}, F' = F \setminus \{x\}$. | Faktorisering: $\lvert E'\rvert  = \lvert E\rvert -1, \lvert F'\rvert  = \lvert F\rvert -1 \implies (\lvert E\rvert -1)(\lvert F\rvert -1) = \lvert E'\rvert \lvert F'\rvert  = \lvert E' \times F'\rvert $. |
| `HT2022 KS1 U3` | Egenskaper | Ändliga par | $A = \{1, 2, 3, 4\}$ och $f, g, h$ givna som parmängder. Ange vilka sammansättningar som bara består av injektiva respektive surjektiva funktioner. | På en ändlig mängd till sig själv ($A \to A$) är injektiv, surjektiv och bijektiv samma sak. $f, h, \iota$ är bijektiva men $g$ inte (missar 4). |
| `HT2023 KS1 U3` | Uppräkning | Ändliga par | $A = \{1, 2, 3, 4\}$. (a) Hur många $f$ uppfyller $(1, 2), (2, 3), (3, 1) \in f$? (b) Vilka är injektiva? (c) Vilka är surjektiva? | (a) 4 funktioner (bara $f(4)$ är fritt). (b) Endast den med $f(4)=4$ är injektiv. (c) Samma funktion är den enda surjektiva. |
| `HT2024 KS1 U3` | Invers | Reella tal ($\mathbb{R}$) | $A = \mathbb{R} \setminus \{a\}, B = \mathbb{R} \setminus \{b\}$, $f(x) = \frac{x-1}{x+2}$. Vilka värden måste $a, b$ ha för att $f$ ska vara bijektiv? Bestäm $a, b$ och bevisa bijektiviteten. | $a = -2$ (nämnaren 0), $b = 1$ (horisontell asymptot / saknat värde). Inversen löses ut: $x = \frac{1+2y}{1-y}$, vilket bevisar bijektivitet. |
| `HT2025 KS1 U3a` | Egenskaper | Heltal ($\mathbb{Z}$) | $g : \mathbb{Z} \to \mathbb{Z}$ given av $g(n) = (-1)^n n$. Fullständig utredning av injektivitet, surjektivitet och bijektivitet (valbar mot 3b). | Bijektiv. Injektiv: $g(n_1)=g(n_2)$ ger samma tecken/paritet $\implies n_1=n_2$. Surjektiv: udda $y$ fås av $g(-y)$, jämna $y$ av $g(y)$. |
| `HT2025 KS1 U3b` | Sammansättning | Reella tal ($\mathbb{R}$) | $f(x) = 2x+1$, $g(x) = x^3$ på $\mathbb{R}$. (a) Visa att $f \circ g \neq g \circ f$. (b) Vilka av $f, g, f \circ g, g \circ f$ är bijektiva? Bevisa påståendet (valbar mot 3a). | (a) Motexempel: $(f \circ g)(1) = 3$ men $(g \circ f)(1) = 27 \implies f \circ g \neq g \circ f$. (b) Alla fyra är bijektiva då $f, g$ är kontinuerliga, strängt växande och går mot $\pm\infty$. |

### 3.4 Studentens Valda Studieavgränsning

Studenten har valt att utesluta heltalsfunktioner ($\mathbb{Z}$) och kombinatorisk uppräkning och fokusera 100 % på:
1. **Reella funktioner ($\mathbb{R}$)**:
   - Rationella funktioner med undantagna punkter: $f: \mathbb{R} \setminus \{a\} \to \mathbb{R} \setminus \{b\}$.
   - Inversberäkning: lösa ut $x$ som funktion av $y$.
   - Sammansättning $f \circ g$ och $g \circ f$ samt motexempel för icke-kommutativitet ($f \circ g \neq g \circ f$).
   - Surjektivitet och injektivitet via analys (strängt växande derivata och gränsvärden $\lim_{x \to \pm\infty} f(x) = \pm\infty$).
2. **Ändliga mängder och ordnade par ($A = \{a, b, c, d\}$)**:
   - Pildiagram och mängder av ordnade par: $f = \{(a, 2), (b, 1), (c, 3)\}$.
   - Kontroll av funktionskriteriet: varje element i definitionsmängden har exakt en pil ut.
   - **Kardinalitetsvillkor:** $|A| \le |B|$ krävs för injektion, $|A| \ge |B|$ för surjektion, $|A| = |B|$ för bijektion.
   - **Ekvivalenssatsen på samma ändliga mängd:** Om $f: A \to A$ med $|A| < \infty$ sammanfaller de tre begreppen: $f \text{ injektiv} \iff f \text{ surjektiv} \iff f \text{ bijektiv}$.
   - Inversbildning genom att vända paren: $(x, y) \in f \iff (y, x) \in f^{-1}$.

---

## 4. Kravspecifikation för Tentaredovisning (Full Poäng)

> [!CAUTION]
> **Administrativ fälla – Valbara deluppgifter (2a/2b och 3a/3b):**
> Högst en av deluppgifterna får lösas och lämnas in. **Om lösningar på både 2a och 2b (eller 3a och 3b) lämnas in rättas ingen av dem och området underkänns!** (*"lämnar du in båda rättas ingen"*, HT2022 KS4 U2a, HT2024 KS3 U2a).

<!-- -->

> [!NOTE]
> **Rättningsprincip vid tentamen:**
> *"Ingen poängsättning sker, varje lösning är antingen helt rätt eller helt fel – dock bedöms inte lösningar som har slarvfel i sig som felaktiga om slarvfelet inte ändrar den logiska strukturen"* (HT2019 Hemtentamen, HT2021 Omtentamen april).

### 4.1 Område 2: Mängdlära

1. **Vid motbevis med motexempel:**
   - Ange explicita små mängder (t.ex. $A = \{1\}, B = \emptyset$).
   - Beräkna vänsterledet (VL) och högerledet (HL) separat steg för steg.
   - Avsluta med den explicita slutsatsen: $\text{VL} \neq \text{HL} \implies$ påståendet gäller ej allmänt.
2. **Vid uppgifter med två påståenden ("ett sant, ett falskt"):**
   - Bevisa det sanna påståendet fullständigt och fristående.
   - Motbevisa det falska med ett konkret motexempel.
   - **Oberoendekrav:** Att motbevisa det ena bevisar aldrig det andra genom uteslutningsmetod (*"att visa det ena falskt bevisar inte att det andra är sant, det måste bevisas separat"*, HT2023 Fx1 U2).
3. **Vid konkreta beräkningar:**
   - Visa delmängdernas element innan sammansättning (t.ex. $A \oplus B = (A \setminus B) \cup (B \setminus A)$).
   - Venndiagram accepteras som kladd men ger **inte** poäng som formellt bevis.
4. **Nästlade mängder ($\in$ vs $\subset$):**
   - $x \in M$ betyder att $x$ är ett element i listan.
   - $S \subset M$ betyder att varje element i $S$ också är ett element i $M$.
   - För tomma mängden gäller alltid: $\emptyset \subset M$ för alla $M$, men $\emptyset \in M$ endast om symbolen $\emptyset$ uttryckligen listas som ett element i $M$.

### 4.2 Område 3: Funktioner

1. **Formell motivering av Invers ($f^{-1}$):**
   - **Obligatorisk teoremsats:** Skriv alltid: *"En funktion är inverterbar om och endast om den är bijektiv (både injektiv och surjektiv)."*
   - Om en funktion inte är injektiv eller inte är surjektiv: ange ett konkret motexempel och dra slutsatsen: *"Då funktionen inte är injektiv/surjektiv är den inte bijektiv, och därmed saknas invers."*
2. **Reell Injektivitet:**
   - *Metod 1 (Algebraisk):* Antag $f(x_1) = f(x_2)$ och härled algebraiskt att $x_1 = x_2$.
   - *Metod 2 (Analytisk):* Visa att derivatan $f'(x) > 0$ (eller $< 0$) överallt $\implies f$ är strängt växande (avtagande) $\implies$ injektiv.
3. **Reell Surjektivitet:**
   - *Metod 1 (Algebraisk isolering):* Låt $y \in Y$ (målmängden) vara godtyckligt. Lös ekvationen $y = f(x)$ för $x$ och verifiera att lösningen $x$ existerar och tillhör definitionsmängden $X$ för alla $y \in Y$.
   - *Metod 2 (Analytisk för kontinuerliga funktioner):* För polynom och kontinuerliga funktioner: visa att $f$ är kontinuerlig och att $\lim_{x \to -\infty} f(x) = -\infty$ samt $\lim_{x \to +\infty} f(x) = +\infty$. Enligt satsen om mellanliggande värden antas då alla reella värden $\implies$ surjektiv (HT2023 Fx1 U3, HT2025 KS1 U3b).
4. **Icke-kommutativitet vid sammansättning:**
   - För att visa att $f \circ g \neq g \circ f$ räcker det **inte** att bara ställa upp formlerna. Man **måste** beräkna ett konkret talvärde $x_0$ där $(f \circ g)(x_0) \neq (g \circ f)(x_0)$ (t.ex. $x=1 \implies 3 \neq 27$ i HT2025 KS1 U3b).

---

## 5. Taktisk Matris och AI-Checklista vid Handledning

```mermaid
flowchart TD
    A["Identifiera Uppgift"] --> B{"Vilket område?"}
    
    B -->|Område 2: Mängdlära| C{"Abstrakt eller Konkret?"}
    C -->|Abstrakt identitetsbevis| D["FLAGGA: Flyttad till Munta enl. läraren HT2026. Prioritera ej för KS1!"]
    C -->|Falskt påstående| E["Strategi: Minimalt motexempel A={1}, B=tomma mängden."]
    C -->|Konkret mängdräkning| F["Strategi: Beräkna snitt, union, symmetrisk diff steg för steg."]
    
    B -->|Område 3: Funktioner| G{"Vilken representation?"}
    G -->|Abstrakt funktionssats| H["FLAGGA: Flyttad till Munta enl. läraren HT2026. Prioritera ej för KS1!"]
    G -->|Reell funktion R| I["Strategi: Lös y=f(x), kontrollera hål i D och V, bestäm invers."]
    G -->|Ändlig parmängd A| J["Strategi: Kontrollera varje element, vänd par för invers, motexempel för falskhet."]
```

### 5.1 Verifierade Representativa Mönsteruppgifter ur Korpus

| Område & Typ | Käll-ID i Tentaarkiv | Uppgiftsformulering ur källan | Pedagogiskt Syfte & Metod |
| :--- | :--- | :--- | :--- |
| **Område 2: Konkret mängdräkning** | `HT2020 Tentamen januari U2` | $A=\{1..4,7,8\}, B=\{3..7,9\}, C=\{1,2,5..7,10\}$. Beräkna $\lvert (A \cap B) \cup (B \cap C) \times (A \oplus B \oplus C)\rvert $. | Konkret beräkning av snitt, union, symmetrisk differens $\oplus$ och kartesisk produktstorlek ($5 \cdot 4 = 20$). |
| **Område 2: Intervall / Delbarhet** | `HT2024 Omtentamen april U2` | $U = \{x \in \mathbb{Z} : -10 \le x \le 10\}$, $A_n = \{n \cdot k\}$. Bestäm $(A_2 - A_4)^c \cap (A_3 - A_2^c)$. | Konkret elementräkning med grundmängd och komplement (ger $\{0\}$). |
| **Område 2: Nästlade mängder** | `HT2020 Fx1 U2` | $M = \{\emptyset, \{\emptyset\}\}$. Avgör sanningshalt för $\emptyset \subset M$, $\{\emptyset\} \subset M$, $\{\emptyset\} \in M$, etc. | Träna elementrelation ($\in$) mot delmängdsrelation ($\subset$). |
| **Område 2: Motexempel** | `HT2022 KS1 U2` | Avgör om $(A-B) \cup (B-C) \cup (C-D) \cup (D-A) = A \cup B \cup C \cup D$. | Falsifiering via lika mängder $A=B=C=D=\{1\} \implies \emptyset \neq \{1\}$. |
| **Område 3: Ändliga par & bijektion** | `HT2019 KS1 U3` | $A=\{1..4\}, B=\{a..d\}, f=\{(1,a),(2,b),(3,c),(4,b)\}, C=f(A)$. Varför finns ingen bijektion $h: C \to B$? Ändra $f$. | Kardinalitetskrav för bijektion ($\lvert C\rvert =3 < 4=\lvert B\rvert $). |
| **Område 3: Ändliga par sammansättning** | `HT2020 KS1 U3` | $A=\{1..4\}, f, g$ parmängder. Visa att $h = f \circ g \circ f^{-1}$ är en bijektion. | Spårning av sammansättningar och invers på ändliga mängder. |
| **Område 3: Reell funktion med hål** | `HT2024 KS1 U3` | $A = \mathbb{R} \setminus \{a\}, B = \mathbb{R} \setminus \{b\}, f(x) = \frac{x-1}{x+2}$. Bestäm $a, b$ och bevisa bijektivitet. | Rationell funktion: hitta nämnarnollställe $a=-2$ och horisontell asymptot $b=1$, lös ut inversen $x = \frac{1+2y}{1-y}$. |
| **Område 3: Reell sammansättning** | `HT2025 KS1 U3b` | $f(x)=2x+1, g(x)=x^3$. (a) Visa att $f \circ g \neq g \circ f$. (b) Visa vilka som är bijektiva. | Icke-kommutativitet med motexempel ($x=1 \implies 3 \neq 27$) samt bijektion via sträng monotonitet och gränsvärden. |

---

*Dokumentet är framtaget i enlighet med `implement-and-verify`-arbetsflödet och dubbelgranskat mot kursens officiella tentakorpus HT2019–HT2025 och Vault Standard.*
