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
description: "Komplett studieplan, utvalda tentauppgifter, egna övningsuppgifter och simulerade KS2-prov för Område 7 (Grafteori) i CM1000."
---

# CM1000 Studieguide - Kap 07 Grafteori KS2

Den här guiden är ditt träningspaket för **Område 7 (Grafteori)** inför Kontrollskrivning 2 (KS2, 30/11) i CM1000 Diskret Matematik. Allt innehåll bygger på samtliga 39 grafteoriuppgifter över 53 skrivningar (HT2019–HT2025) och examinatorns besked inför HT2026.

> [!IMPORTANT] Examinatorns besked och vad som inte står på formelbladet
> 1. **Konkreta beräkningar på skriftlig KS2:** Examinatorn har meddelat att abstrakta "visa att"-bevis för godtyckliga grafer och träd ($7$ av $39$ uppgifter, $17{,}9\,\%$) hör till muntan och inte prövas på godkäntdelarna på skrivningarna. Kvar blir **$32$ av $39$ historiska uppgifter ($82{,}1\,\%$)** som bygger på konkreta algoritmer, givna grafer och räkneregler.
> 2. **Vad som står och saknas på HT26-formelbladet:** Det nya bladet (*"Formelsamling för KS1 i CM1000 HT26"*, som täcker kapitel 1–4, 7 och 8) har fyllt i flera luckor under *7 Grafteori*: nu står definitionerna av *promenad*, *väg/krets*, *stig/cykel*, *eulerkrets/eulersk*, *hamiltoncykel/hamiltonsk* och *sammanhängande*, tillsammans med *Eulers sats* ($\sum_{v \in V} \deg(v) = 2|E|$) och steg-för-steg-beskrivningar av **Dijkstras, Prims och Kruskals algoritmer**. Det som **fortfarande saknas på HT26-bladet** och måste kunnas utantill är: **träd** (sammanhängande, cykelfri graf med $n - 1$ kanter), **löv** (grad $1$), **enkel graf vs pseudograf** (maxgrad $n - 1$, ögla = $+2$, dubbelkanter), **$K_n$** ($|E(K_n)| = \frac{n(n-1)}{2}$), **$K_{m,n}$** ($m \cdot n$ kanter), **eulerkriteriet** (*sammanhängande + alla hörn har jämnt gradtal*), **eulerstig** (*exakt 2 hörn av udda grad*), samt **isomorfi**.
> 3. **Inga delpoäng och ingen miniräknare:** Du måste ha helt rätt logik och metod för godkänt, och ingen miniräknare är tillåten. I Dijkstras algoritm underkänns lösningar som bara ritar ut slutetiketter utan att visa alla kandidatetiketter i varje steg.

---

## 1. Studieplan & Optimal Inlärningsordning (4 Steg)

På ordinarie KS har **Dijkstras algoritm utgjort $5$ av $7$ uppgifter ($71{,}4\,\%$)**, inklusive den senaste KS2 (HT2025). Räknar man med **Minsta uppspännande träd** ($23{,}1\,\%$ totalt, $40{,}0\,\%$ på KS4-omtag) står algoritmuppgifterna för $10$ av $12$ KS-tillfällen ($83{,}3\,\%$). Vi tränar ändå i fyra steg från grundbegreppen upp till algoritmer och strukturfrågor:

```mermaid
flowchart LR
    S1["Steg 1: Grundbegrepp och Gradtal (12,8 %)"] --> S2["Steg 2: Dijkstras Algoritm (71,4 % på ord. KS)"]
    S2 --> S3["Steg 3: Minsta Uppspännande Träd (23,1 %)"]
    S3 --> S4["Steg 4: Euler, Hamilton och Isomorfi (23,1 %)"]
```

### Steg 1: Grundbegrepp, Gradtal & Handskakningslemmat ($12{,}8\,\%$ totalt)

- **Varför först:** Även om promenad, väg, krets, stig och cykel nu finns på HT26-bladet saknas fortfarande de viktigaste tentabegreppen (*träd*, *löv*, *enkel graf vs pseudograf*, $K_n$ och $K_{m,n}$) helt på bladet, och alla senare metoder bygger på dem.
- **Kärnverktyg att kunna utantill:**
  - **Handskakningslemmat ("Eulers sats" på bladet):** Summan av alla hörns gradtal är $\sum_{v \in V} \deg(v) = 2|E|$, alltså **alltid ett jämnt tal**. Därför måste **antalet hörn med udda gradtal alltid vara jämnt**.
  - **Enkel graf vs pseudograf:** I en **enkel graf** finns inga öglor och högst en kant mellan två olika hörn (så maxgraden i en enkel graf med $n$ hörn är $n - 1$). I en **pseudograf** är både **dubbelkanter** och **öglor** (loopar) tillåtna, där en ögla räknas som **$2$** i hörnens gradtal. Det gör fler gradtalssekvenser möjliga.
  - **Standardgrafer och träd:**
    - Den kompletta grafen $K_n$ har en kant mellan varje par av $n$ hörn, alltså $|E(K_n)| = \binom{n}{2} = \frac{n(n-1)}{2}$ kanter.
    - Den kompletta tvådelade grafen $K_{m,n}$ har $m + n$ hörn och $m \cdot n$ kanter mellan de två delarna.
    - Ett **träd** är en sammanhängande graf utan cykler och har alltid **$n - 1$ kanter** på $n$ hörn. Ett **löv** är ett hörn av grad $1$.

### Steg 2: Dijkstras Algoritm – Kortaste väg ($71{,}4\,\%$ av ordinarie KS)

- **Varför som steg 2:** Det här är den absolut vanligaste uppgiften på KS2/KS3 och en given poängplockare om du följer redovisningsreglerna till punkt och pricka.
- **Obligatoriska regler och lärarens skrivsätt (från HT26-bildspelet):**
  - **Start och stryk under:** Börja med `Steg 0: A(-,0)` och **stryk under** den valda (fasta) etiketten i varje steg (t.ex. `B(A,5)`). Visa **ALLA kandidatetiketter** i varje steg med föregångare och ackumulerad kostnad.
  - **Uppdatera kandidater:** Om du hittar en billigare väg till ett hörn som bara har en kandidatetikett (ännu inte fast), **tar du bort** den gamla dyrare kandidaten och behåller den billigare (som i bildspelet när `D(B,9)` stryks när `D(C,8)` dyker upp).
  - **Samtidiga val vid lika kostnad:** Om flera kandidathörn delar exakt samma lägsta kostnad väljs alla samtidigt i det steget (som i `HT2025 KS2 U7` och övningsfacit U5).
  - **Stoppvillkor och avläsning:** HT26-formelbladet och bildspelet stannar när **sluthörnet** får sin fasta etikett, medan vissa äldre KS-uppgifter ber att **alla hörn** ska få etiketter (läs uppgiftstexten noga). Läs sedan **vägen baklänges** via föregångarna (`I <- F <- E <- A`) och ange **både vägen och den totala kostnaden**.
  - **Obekanta kantvikter $w$:** Skriv varje cykelfri väg från start till mål som en summa av vikter, sätt summan lika med den önskade kostnaden och lös ekvationen.

### Steg 3: Minsta Uppspännande Träd – Kruskal & Prim ($23{,}1\,\%$ totalt, $40{,}0\,\%$ på KS4)

- **Varför som steg 3:** Nära besläktat med Dijkstra, men här optimerar du hela nätet i stället för en enskild väg. Målet är ett minsta uppspännande träd (MST, *minimum spanning tree*).
- **Kärnverktyg och lärarens skrivsätt:**
  - **Läs vilken algoritm som krävs (båda står beskrivna på HT26-bladet):**
    - Vid **Kruskals algoritm**, börja med `T(V, E)` där `E = {}`, **lista först alla kanter sorterade efter vikt**, och lägg till kanter i stigande vikt så länge ingen cykel bildas (stryk över kanter som skapar cykel) tills trädet `T` är sammanhängande ($n - 1$ kanter).
    - Vid **Prims algoritm**, börja i ett valfritt starthörn (`Steg 0: T({B}, {})`), skriv ut hur trädets hörnmängd och kantmängd växer i varje steg (`Steg 1: T({B, D}, {B-D})`, ...) med den billigaste kanten ut från nuvarande träd, tills samtliga hörn ingår i trädet.
    *(Alternativt går det lika bra att redovisa med numrerade delsteg och löpande delvikt som i tentafacit nedan, bara det syns i vilken ordning kanterna väljs eller hoppas över.)*
  - **Stoppvillkor ($n - 1$ kanter):** En graf med $n$ hörn är färdigspänd så fort du har valt **$n - 1$ kanter** utan cykel.
  - **Antalet olika MST:** Leta upp ställen där lika billiga kanter kan bytas ut mot varandra (ofta inom en cykel) och multiplicera antalet oberoende val med multiplikationsprincipen.
  - **Parametriserade vikter $m(x, y)$:** Bryt ut tvingade brokanter (kanter som inte ligger i någon cykel) och dela upp i fall beroende på när parametern är billigare än eller dyrare än de andra kanterna i sin cykel.

### Steg 4: Eulerska & Hamiltonska Grafer samt Isomorfi ($15{,}4\,\% + 7{,}7\,\%$)

- **Varför sist:** Dessa uppgifter dominerar på tentan och dyker regelbundet upp som kontrollfrågor eller delmoment på KS och Fx.
- **Kärnverktyg:**
  - **Eulersk graf och Eulerstig (alla kanter en gång):** En sammanhängande graf eller pseudograf har en **Eulerkrets** (är eulersk) $\iff$ **alla hörn har jämnt gradtal**. Om exakt två hörn har udda gradtal är grafen inte eulersk, men den har en öppen **Eulerstig** mellan de två udda hörnen (precis som i lärarens övningsfacit U7). Glöm aldrig att kontrollera att grafen verkligen är sammanhängande!
  - **Hamiltonsk graf (alla hörn en gång):** Visa att en graf *är* hamiltonsk genom att ange en **explicit Hamiltoncykel**. Visa att den *inte* är hamiltonsk genom ett **motsägelsebevis**: anta att en Hamiltoncykel finns, följ tvingade kanter från hörn av grad $2$ eller visa att en **skärpunkt** (ett hörn som binder ihop grafens båda sidor, som hörn $H$ i övningsfacit U7) skulle behöva passeras två gånger.
  - **Isomorfi:** Samma gradtalssekvens räcker **inte** för att visa isomorfi! För att visa att två grafer är isomorfa måste du ange en **explicit bijektion** mellan hörnen som bevarar alla kanter. För att motbevisa isomorfi pekar du ut en egenskap som skiljer graferna åt, som olika gradtalssekvens, olika antal trianglar eller om grafen hänger ihop.

---

## 2. Utvalda Verifierade Tentauppgifter (Steg 1–4)

Här är 6 äkta skrivningsuppgifter från CM1000-arkivet (HT2019–HT2025) som täcker alla fyra stegen. Försök lösa varje uppgift på papper först innan du öppnar facit.

---

### Uppgift 2.1 (`HT2019 KS4 U7`) — Steg 1: Gradtalssekvenser

**Uppgift:** Betrakta följande fyra talföljder:
$$
1, 2, 3 \qquad 1, 2, 3, 1 \qquad 1, 2, 3, 2, 1 \qquad 1, 1, 3, 2, 1
$$
**(a)** Två av dessa talföljder kan inte vara gradtalssekvensen för någon graf eller pseudograf. Vilka två är detta och varför?
**(b)** För de andra två talföljderna gäller att en kan representeras av ett träd och den andra av en pseudograf (men inte av en enkel graf). Rita ett sådant träd respektive en sådan pseudograf.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi börjar med att räkna antalet udda tal (och gradtalssumman) i varje sekvens:
1. `1, 2, 3`: summan är $1 + 2 + 3 = 6$ (jämnt, $2$ udda tal) $\implies$ $|E| = 6/2 = 3$ kanter på $3$ hörn.
   Kan den ritas som en **enkel graf**? Nej! En enkel graf med $3$ hörn har högst gradtal $3 - 1 = 2$, så grad $3$ är omöjlig utan dubbelkant eller ögla. Dessutom har ett träd på $3$ hörn alltid $3 - 1 = 2$ kanter, inte $3$. Som **pseudograf** fungerar det direkt: ta tre hörn $v_1, v_2, v_3$, sätt en enkel kant $v_1$–$v_3$ och en **dubbelkant** mellan $v_2$ och $v_3$. Då blir gradtalen $\deg(v_1) = 1$, $\deg(v_2) = 2$ och $\deg(v_3) = 3$.
2. `1, 2, 3, 1`: summan är $1 + 2 + 3 + 1 = 7$ (udda, $3$ udda tal) $\implies$ **omöjlig**!
3. `1, 2, 3, 2, 1`: summan är $1 + 2 + 3 + 2 + 1 = 9$ (udda, $3$ udda tal) $\implies$ **omöjlig**!
4. `1, 1, 3, 2, 1`: summan är $1 + 1 + 3 + 2 + 1 = 8$ (jämnt, $4$ udda tal) $\implies$ $|E| = 8/2 = 4$ kanter på $5$ hörn. Eftersom $|E| = n - 1 = 4$ kan det bli ett **träd** på hörn $v_1, \dots, v_5$: låt $v_3$ kopplas till $v_1$, $v_2$ och $v_4$, och koppla $v_4$ vidare till $v_5$ (`1-3, 2-3, 3-4, 4-5`). Grafen hänger ihop, saknar cykler och har gradtalen $1, 1, 3, 2, 1$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)** Enligt handskakningslemmat (Eulers sats) gäller $\sum_{v \in V} \deg(v) = 2|E|$, vilket alltid är ett jämnt tal (likvärdigt med att antalet hörn med udda gradtal är jämnt).
- Sekvensen `1, 2, 3, 1` har gradtalssumman $1 + 2 + 3 + 1 = 7$ (tre udda tal), vilket är udda.
- Sekvensen `1, 2, 3, 2, 1` har gradtalssumman $1 + 2 + 3 + 2 + 1 = 9$ (tre udda tal), vilket är udda.

Alltså kan varken `1, 2, 3, 1` eller `1, 2, 3, 2, 1` vara gradtalssekvensen för någon graf eller pseudograf.

**(b)**
- **Pseudograf för `1, 2, 3`:** Låt hörnen vara $v_1, v_2, v_3$ med en enkel kant $v_1$–$v_3$ och två parallella kanter (dubbelkant) mellan $v_2$ och $v_3$. Då blir $\deg(v_1) = 1$, $\deg(v_2) = 2$, $\deg(v_3) = 3$. *(Den kan inte vara enkel eller ett träd eftersom $3$ hörn i ett träd kräver $3 - 1 = 2$ kanter, medan $\frac{1+2+3}{2} = 3$ kanter krävs, och maxgrad i enkel $3$-hörnsgraf är $2$.)*
- **Träd för `1, 1, 3, 2, 1`:** Låt hörnen vara $1, 2, 3, 4, 5$ med kanterna `{1-3, 2-3, 3-4, 4-5}`. Grafen är sammanhängande med $5 - 1 = 4$ kanter (cykelfri, alltså ett träd) och gradtalen blir $1, 1, 3, 2, 1$.

**Svar:** **(a)** `1, 2, 3, 1` och `1, 2, 3, 2, 1`. **(b)** Pseudograf respektive träd enligt ovan.

#### Del 3: Vanliga fel & fällor

- **Att blanda ihop sekvenslängd med kantantal:** I `1, 2, 3` finns $3$ hörn och summan $6$ ger $(1+2+3)/2 = 3$ kanter (inte $2$ kanter som ett träd på $3$ hörn har).
- **Att glömma att en ögla räknas som grad $2$:** Om du ritar en pseudograf med en ögla i stället för dubbelkant på $v_3$ (`v3-v3`, `v3-v2`, `v2-v1`) får du också gradtalen `1, 2, 3`. Båda sätten ger full poäng.

</details>

---

### Uppgift 2.2 (`HT2024 KS3 U7`) — Steg 2: Dijkstras algoritm (8 hörn)

**Uppgift:** Använd Dijkstras algoritm för att finna den billigaste vägen från $A$ till $H$ i den viktade grafen med $8$ hörn ($A$–$H$) och $12$ kanter nedan. Redovisa samtliga kandidatetiketter i alla steg, och ange vägen samt dess kostnad.

**Grafens kanter:**
`A-B (3), A-C (12), A-D (12), B-D (9), B-E (1), C-F (2), D-E (8), D-F (2), D-G (2), E-G (5), F-H (3), G-H (8)`

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Titta noga på vad som händer med hörn `D` och hörn `H` under körningen:
- I steg 1 får `D` kandidatetiketten `D(A, 12)`. När vi går via `B(A, 3)` till `E(B, 4)` och vidare till `G(E, 9)` dyker kanten `G-D (2)` upp! Då blir kostnaden till `D` via `G` lika med $9 + 2 = 11 < 12$, så **`D(A, 12)` byts ut mot `D(G, 11)`** i steg 4!
- På samma sätt får `H` först kandidatetiketten `H(G, 17)` via `G`, men när `D` blir fast på `11` och ger `F(D, 13)` i steg 5, hittar vi `H(F, 13 + 3) = H(F, 16) < 17`, så **`H(G, 17)` byts ut mot `H(F, 16)`**.
- När `C(A, 12)` väljs i steg 5 ger kanten `C-F (2)` kostnaden $12 + 2 = 14$, vilket är dyrare än `F(D, 13)`, så `F(D, 13)` behålls.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Vi sätter startetiketten `A(-, 0)` som fast och redovisar i varje steg alla aktuella kandidatetiketter `(föregångare, kostnad)` samt den billigaste som görs fast (markerad med **fetstil**):

| Steg | Fast etikett vald | Alla kandidatetiketter vid stegets början |
| :---: | :--- | :--- |
| 0 | `A(-, 0)` | — |
| 1 | `B(A, 3)` | **`B(A, 3)`**, `C(A, 12)`, `D(A, 12)` |
| 2 | `E(B, 4)` | `C(A, 12)`, `D(A, 12)`, **`E(B, 4)`** |
| 3 | `G(E, 9)` | `C(A, 12)`, `D(A, 12)`, **`G(E, 9)`** |
| 4 | `D(G, 11)` | `C(A, 12)`, **`D(G, 11)`**, `H(G, 17)` *(obs: `D(A, 12)` ersätts av `D(G, 11)`)* |
| 5 | `C(A, 12)` | **`C(A, 12)`**, `F(D, 13)`, `H(G, 17)` |
| 6 | `F(D, 13)` | **`F(D, 13)`**, `H(G, 17)` *(`C` ger `F` kostnad $12+2=14 > 13$)* |
| 7 | `H(F, 16)` | **`H(F, 16)`** *(obs: `H(G, 17)` ersätts av `H(F, 16)`)* |

Samtliga hörn har nu fasta etiketter: `A(-, 0)`, `B(A, 3)`, `C(A, 12)`, `D(G, 11)`, `E(B, 4)`, `F(D, 13)`, `G(E, 9)`, `H(F, 16)`.

Vi läser av vägen baklänges från `H`:
$$
H \leftarrow F \leftarrow D \leftarrow G \leftarrow E \leftarrow B \leftarrow A
$$

**Svar:** Kortaste vägen är `A - B - E - G - D - F - H` med kostnaden **$16$**.

#### Del 3: Vanliga fel & fällor

- **Att behålla `D(A, 12)` av bara farten:** När du väl har lagt till `D(A, 12)` som kandidat måste du alltid pröva om nya vägar (`G -> D`) blir billigare än `12` så länge `D` inte är fast.
- **Att skriva av vägen framlänges ur föregångarna utan att vända på den:** Föregångarna pekar alltid bakåt mot start.

</details>

---

### Uppgift 2.3 (`HT2025 KS2 U7`) — Steg 2: Dijkstra med flera val samtidigt ($13$ hörn, senaste KS2)

**Uppgift:** Använd Dijkstras algoritm för att finna den billigaste vägen från $A$ till $X$ i grafen med $13$ hörn ($A$–$L$, $X$) och $24$ kanter nedan. Ange i alla steg samtliga kandidatetiketter. Alla hörn ska få etiketter och vägens kostnad ska anges.

**Grafens kanter:**
`A-B (1), A-C (6), A-D (1), B-D (4), B-E (9), C-D (4), C-F (2), D-F (7), D-G (10), E-G (7), E-H (1), F-G (6), F-I (4), G-H (6), G-J (9), H-J (4), H-K (6), I-J (3), I-L (4), J-K (1), J-L (7), J-X (8), K-X (5), L-X (6)`

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Den här uppgiften är den senaste KS2-uppgiften från HT2025 och är typisk för hur examinatorn testar att du verkligen behärskar algoritmen:
1. I **steg 1** har både `B` och `D` kostnaden `1`, så båda görs fasta **samtidigt**.
2. I **steg 2** ersätts `C(A, 6)` av `C(D, 1 + 4 = 5)`, och i **steg 3** ersätts `F(D, 8)` av `F(C, 5 + 2 = 7)`.
3. I **steg 5** har alla tre kvarvarande kandidater (`G`, `H` och `I`) exakt kostnaden **`11`**, så alla tre väljs **samtidigt**!
4. I **steg 7** får både `K(J, 15)` (ersätter `K(H, 17)`) och `L(I, 15)` kostnaden `15`, så båda väljs **samtidigt**, innan `X(K, 20)` avgör i steg 8 (bättre än `X(J, 22)` och `X(L, 21)`).

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Startetikett: `A(-, 0)` (fast). I varje steg väljs samtliga kandidater med lägsta kostnad (markerade med **fetstil**):

| Steg | Fasta etiketter som väljs | Alla kandidatetiketter vid stegets början |
| :---: | :--- | :--- |
| 0 | `A(-, 0)` | — |
| 1 | `B(A, 1)`, `D(A, 1)` | **`B(A, 1)`**, `C(A, 6)`, **`D(A, 1)`** |
| 2 | `C(D, 5)` | **`C(D, 5)`**, `E(B, 10)`, `F(D, 8)`, `G(D, 11)` |
| 3 | `F(C, 7)` | `E(B, 10)`, **`F(C, 7)`**, `G(D, 11)` |
| 4 | `E(B, 10)` | **`E(B, 10)`**, `G(D, 11)`, `I(F, 11)` |
| 5 | `G(D, 11)`, `H(E, 11)`, `I(F, 11)` | **`G(D, 11)`**, **`H(E, 11)`**, **`I(F, 11)`** |
| 6 | `J(I, 14)` | **`J(I, 14)`**, `K(H, 17)`, `L(I, 15)` |
| 7 | `K(J, 15)`, `L(I, 15)` | **`K(J, 15)`**, **`L(I, 15)`**, `X(J, 22)` |
| 8 | `X(K, 20)` | **`X(K, 20)`** |

Slutliga etiketter för samtliga $13$ hörn:
`A(-, 0)`, `B(A, 1)`, `C(D, 5)`, `D(A, 1)`, `E(B, 10)`, `F(C, 7)`, `G(D, 11)`, `H(E, 11)`, `I(F, 11)`, `J(I, 14)`, `K(J, 15)`, `L(I, 15)`, `X(K, 20)`.

Vi läser av vägen baklänges från `X`:
$$
X \leftarrow K \leftarrow J \leftarrow I \leftarrow F \leftarrow C \leftarrow D \leftarrow A
$$

**Svar:** Billigaste vägen är `A -> D -> C -> F -> I -> J -> K -> X` med kostnaden **$20$**.

#### Del 3: Vanliga fel & fällor

- **Att glömma jämföra `G(D, 11)` med `F-G (6)`:** Via `F` får `G` kostnad $7 + 6 = 13 > 11$, så `G(D, 11)` behålls.
- **Att stanna efter steg 7 eller slarva bort ett hörn:** Alla $13$ hörn måste ha fått sin fasta etikett, inklusive `G` och `L` som inte ligger på den slutliga vägen.

</details>

---

### Uppgift 2.4 (`HT2022 KS4 U7`) — Steg 3: Kruskals algoritm på 4×4-rutnät (16 hörn)

**Uppgift:** Finn ett minsta uppspännande träd till grafen med $16$ hörn ($A$–$O$, $Z$) och $22$ kanter nedan. Redovisa varje delsteg och ange trädets totala vikt.

**Grafens kanter:**
`A-B (1), B-C (2), C-D (5), A-E (1), E-I (4), I-M (2), B-F (3), J-N (1), C-G (3), K-O (8), D-H (6), H-L (4), L-Z (3), E-F (4), G-H (1), I-J (5), K-L (9), M-N (3), N-O (2), O-Z (2), F-K (1), G-J (2)`

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Med $n = 16$ hörn vet vi direkt att ett uppspännande träd måste innehålla exakt **$16 - 1 = 15$ kanter** utan cykler. Vi kör **Kruskals algoritm** genom att sortera alla kanter efter växande vikt:
- **Vikt 1 ($5$ kanter):** `A-B`, `A-E`, `F-K`, `G-H`, `J-N`. Ingen av dem skapar cykel $\implies$ alla $5$ tas med ($5$ kanter, delsumma $5$).
- **Vikt 2 ($5$ kanter):** `B-C`, `G-J`, `I-M`, `N-O`, `O-Z`. Ingen skapar cykel $\implies$ alla $5$ tas med ($10$ kanter, delsumma $15$).
- **Vikt 3 ($4$ kanter):** `B-F`, `C-G`, `L-Z`, `M-N`. Ingen skapar cykel! Nu sitter $15$ av de $16$ hörnen ihop i en enda komponent (bara `D` är ensamt kvar!), med $14$ kanter och delsumma $27$.
- **Vikt 4 ($3$ kanter):** `E-F`, `E-I` och `H-L`. Eftersom samtliga ändhörn redan ligger i samma sammanhängande komponent skapar alla tre cykler (`E-F` stänger `A-E-F-B-A`, `E-I` stänger `E-A-B-C-G-J-N-M-I-E` och `H-L` stänger `H-G-J-N-O-Z-L-H`). Alla tre hoppas över!
- **Vikt 5 ($2$ kanter):** `C-D (5)` kopplar in sista hörnet `D` utan cykel! Nu har vi $15$ kanter $\implies$ klart! (Kanten `I-J (5)` skapar cykel och behövs ändå inte.)

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Grafen har $n = 16$ hörn, så ett minsta uppspännande träd består av $16 - 1 = 15$ kanter. Med Kruskals algoritm läggs kanter till i växande vikt så länge ingen cykel bildas:

1. **Vikt $1$:** Lägg till `A-B (1)`, `A-E (1)`, `F-K (1)`, `G-H (1)`, `J-N (1)` ($5$ kanter, vikt $5$).
2. **Vikt $2$:** Lägg till `B-C (2)`, `G-J (2)`, `I-M (2)`, `N-O (2)`, `O-Z (2)` ($10$ kanter, vikt $15$).
3. **Vikt $3$:** Lägg till `B-F (3)`, `C-G (3)`, `L-Z (3)`, `M-N (3)` ($14$ kanter, vikt $27$).
4. **Vikt $4$:**
   - Hoppa över `E-F (4)` (bildar cykeln `A-E-F-B-A`).
   - Hoppa över `E-I (4)` (bildar cykel då `E` och `I` redan är förbundna via `E-A-B-C-G-J-N-M-I`).
   - Hoppa över `H-L (4)` (bildar cykel då `H` och `L` redan är förbundna via `H-G-J-N-O-Z-L`).
5. **Vikt $5$:** Lägg till `C-D (5)` (ansluter hörnet `D` utan cykel).

Nu har trädet $15$ kanter, så algoritmen avslutas.

**Total vikt:**
$$
5 \cdot 1 + 5 \cdot 2 + 4 \cdot 3 + 5 = 5 + 10 + 12 + 5 = 32
$$

**Svar:** Det minsta uppspännande trädet består av de $15$ kanterna ovan och har totalvikten **$32$**.

#### Del 3: Vanliga fel & fällor

- **Att råka ta med en vikt-4-kant i rutnätet:** Efter att vikt $1$–$3$ valts är det lätt att missa en lång cykel som `E-A-B-C-G-J-N-M-I`. Räkna alltid hur många kanter du har: du måste sluta vid $15$, och hörnet `D` (vars enda kanter har vikt $5$ och $6$) måste ändå med.

</details>

---

### Uppgift 2.5 (`HT2023 KS3 U7`) — Steg 3: Minsta uppspännande träd med parametrar $x, y$

**Uppgift:** Betrakta grafen med $8$ hörn ($L_1, L_2, L_3, L_4$ i en vänsterfyrkant och $R_1, R_2, R_3, R_4$ i en högerfyrkant) och $9$ kanter med vikterna:
`L1-L2 (3), L1-L3 (1), L2-L4 (x), L3-L4 (2), L2-R1 (4), R1-R2 (3), R1-R3 (y), R2-R4 (1), R3-R4 (2)`
där $x$ och $y$ är positiva heltal. Definiera funktionen $m(x, y)$ som vikten av ett minsta uppspännande träd i grafen. Finn $m(x, y)$ och ange dess värdemängd.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Grafen består av två fyrhörningar (4-cykler) som binds ihop av en enda **bro** `L2-R1 (4)`.
1. **Bron `L2-R1 (4)`** är enda vägen mellan vänstersidan och högersidan, så den ingår **alltid** i varje uppspännande träd (bidrar med $+4$).
2. **Vänstra 4-cykeln (`L1-L3-L4-L2`):** Den måste bidra med exakt $3$ kanter (att ta alla $4$ skapar en cykel, att ta färre än $3$ gör att allt på vänstersidan inte hänger ihop). De kända vikterna är $1$, $2$ och $3$, medan den fjärde är $x \ge 1$. Vi måste stryka den **dyraste** kanten i cykeln:
   - Om $x < 3$ (dvs. $x \in \{1, 2\}$) stryker vi kanten med vikt $3$ och behåller $1 + 2 + x = 3 + x$.
   - Om $x \ge 3$ stryker vi kanten $x$ (eller endera vid $x = 3$) och behåller $1 + 2 + 3 = 6$.
   - Kort sagt bidrar vänstercykeln med $\min(6, 3 + x)$.
3. **Högra 4-cykeln (`R1-R2-R4-R3`):** Helt symmetrisk! De kända kanterna har vikterna $1, 2, 3$ och den fjärde är $y \ge 1$, så högercykeln bidrar med $\min(6, 3 + y)$.

Summerar vi de tre delarna får vi $m(x, y) = 4 + \min(6, 3 + x) + \min(6, 3 + y)$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Grafen har $8$ hörn, så ett minsta uppspännande träd har $7$ kanter. Kanten `L2-R1` med vikt $4$ är en bro mellan de två delarna och måste därför alltid ingå.

För att spänna de två 4-cyklerna utan cykler måste exakt $3$ av $4$ kanter väljas ur vardera cykeln, dvs. den dyraste kanten i varje cykel tas bort:
- I vänstra cykeln har de fasta kanterna vikterna $1, 2, 3$. Minimala viktsumman är $1 + 2 + x = 3 + x$ då $x \in \{1, 2\}$, och $1 + 2 + 3 = 6$ då $x \ge 3$. (Vid $x = 3$ ger båda $6$.)
- I högra cykeln gäller analogt $3 + y$ då $y \in \{1, 2\}$, och $6$ då $y \ge 3$.

Vi får därför funktionen (för $x, y \in \mathbb{Z}_+$):
$$
m(x, y) = \begin{cases} 10 + x + y & \text{om } x \le 2 \text{ och } y \le 2, \\ 13 + x & \text{om } x \le 2 \text{ och } y \ge 3, \\ 13 + y & \text{om } x \ge 3 \text{ och } y \le 2, \\ 16 & \text{om } x \ge 3 \text{ och } y \ge 3. \end{cases}
$$

Eftersom $x, y \ge 1$ är heltal antar $m(x, y)$ följande värden:
- $x = y = 1 \implies 12$
- $(x, y) = (1, 2) \text{ eller } (2, 1) \implies 13$
- $x = y = 2 \text{ (eller } 1 \text{ och } \ge 3\text{)} \implies 14$
- $2 \text{ och } \ge 3 \implies 15$
- $x, y \ge 3 \implies 16$

**Svar:** $m(x, y)$ enligt falluppdelningen ovan; värdemängden är $\{12, 13, 14, 15, 16\}$.

#### Del 3: Vanliga fel & fällor

- **Att tro att $m(x, y)$ fortsätter växa när $x, y > 3$:** Så fort $x \ge 3$ väljer algoritmen kanten med vikt $3$ i stället för $x$, så vikten stannar vid $16$.
- **Att glömma att $x, y$ är positiva heltal ($\ge 1$):** Om $x = 0$ vore tillåtet skulle värdemängden gå lägre, men här startar $x, y$ på $1$.

</details>

---

### Uppgift 2.6 (`HT2023 Tentamen januari U7`) — Steg 4: Euler & Hamilton på tre pseudografer

**Uppgift:** Betrakta de tre pseudograferna $G_1, G_2, G_3$ nedan. En av dessa grafer är både Eulersk och Hamiltonsk, en är endast Hamiltonsk men inte Eulersk och en är endast Eulersk men inte Hamiltonsk. Ge en utredning som för varje graf fullständigt motiverar vad som gäller. Kanterna är märkta med bokstäver som ska användas i motiveringen.

- **$G_1$ ($6$ hörn, $10$ kanter `a–j`):** Hörn `{V, ÖV, ÖH, NV, NH, H}`. Kanter: `V-ÖV (a)`, `V-NV (b)`, `ÖV-NV (c)`, `ÖV-ÖH (d)`, `ÖV-ÖH (e)`, `NV-NH (f)`, `NV-NH (g)`, `ÖH-NH (h)`, `ÖH-H (i)`, `NH-H (j)`.
- **$G_2$ ($5$ hörn, $8$ kanter `a–h`):** Hörn `{V, ÖV, ÖH, NV, NH}`. Kanter: `V-ÖV (a)`, `V-NV (b)`, `ÖV-NV (c)`, `ÖV-ÖH (d)`, `ÖV-ÖH (e)`, `NV-NH (f)`, `NV-NH (g)`, `ÖH-NH (h)`.
- **$G_3$ ($5$ hörn, $7$ kanter `a–g`):** Hörn `{V, ÖV, ÖH, NV, NH}`. Kanter: `V-ÖV (a)`, `V-NV (b)`, `ÖV-NV (c)`, `ÖV-ÖH (d)`, `ÖV-ÖH (e)`, `NV-NH (f)`, `NV-NH (g)`.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Vi använder att en sammanhängande pseudograf är **eulersk** precis när **alla hörn har jämnt gradtal**, att den är **hamiltonsk** om vi kan ange en sluten cykel som besöker varje hörn exakt en gång, och att **avsaknad av Hamiltoncykel** visas med motsägelsebevis:

1. **$G_1$ (sammanhängande, $6$ hörn):**
   - Gradtal: `V: 2`, `H: 2`, `ÖV: 4`, `ÖH: 4`, `NV: 4`, `NH: 4` $\implies$ sekvens `2, 2, 4, 4, 4, 4`. Alla är jämna, så $G_1$ är **eulersk** (exempel på Eulerkrets: `a-d-i-j-f-g-h-e-c-b` med start och slut i `V`).
   - Hamiltoncykel: gå yttervarvet `V -(a)-> ÖV -(e)-> ÖH -(i)-> H -(j)-> NH -(f)-> NV -(b)-> V`, dvs. längs kanterna `a, e, i, j, f, b`. Alla $6$ hörn besöks exakt en gång $\implies$ $G_1$ är **hamiltonsk**.
   *(Notera att det gamla lösningsförslaget skriver `aeijfba` och helt enkelt upprepar startkanten `a` sist som slutmarkering, trots att själva cykeln består av de $6$ kanterna `a-e-i-j-f-b`.)*

2. **$G_2$ (sammanhängande, $5$ hörn):**
   - Gradtal: `V: 2`, `ÖH: 3`, `NH: 3`, `ÖV: 4`, `NV: 4` $\implies$ sekvens `2, 3, 3, 4, 4`. Eftersom `ÖH` och `NH` har udda grad ($3$) är $G_2$ **inte eulersk**.
   - Hamiltoncykel: `V -(a)-> ÖV -(e)-> ÖH -(h)-> NH -(f)-> NV -(b)-> V`, dvs. kanterna `a, e, h, f, b` (facit skriver `aehfba`). Alla $5$ hörn besöks $\implies$ $G_2$ är **hamiltonsk**.

3. **$G_3$ (sammanhängande, $5$ hörn):**
   - Gradtal: `V: 2`, `ÖH: 2`, `NH: 2`, `ÖV: 4`, `NV: 4` $\implies$ sekvens **`2, 2, 2, 4, 4`**. Alla fem gradtalen är jämna, så $G_3$ är **eulersk** (exempel på Eulerkrets: `a-d-e-c-f-g-b`). *(Obs: i det gamla tryckta facitet föll en tvåa bort så det stod `2, 2, 4, 4`, trots att $G_3$ har fem hörn. De riktiga gradtalen är `2, 2, 2, 4, 4`.)*
   - Varför är $G_3$ **inte hamiltonsk**? Titta på hörnet `ÖH` (övre högra hörnet). Det har grad $2$, men båda kanterna `d` och `e` går till **samma granne** `ÖV`! Om det fanns en Hamiltoncykel som besöker `ÖH`, måste den komma in i `ÖH` via en av kanterna `d, e` och lämna `ÖH` via den andra. Men då går cykeln `ÖV -> ÖH -> ÖV`, vilket besöker `ÖV` två gånger innan den nått de övriga $3$ hörnen! Det bryter mot regeln för en Hamiltoncykel.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

En sammanhängande pseudograf är eulersk precis då alla hörn har jämnt gradtal. Alla tre pseudograferna är sammanhängande, med gradtalen:
- $G_1$: $\deg(V)=2, \deg(H)=2, \deg(\text{ÖV})=\deg(\text{ÖH})=\deg(\text{NV})=\deg(\text{NH})=4$ (alla jämna).
- $G_2$: $\deg(V)=2, \deg(\text{ÖH})=\deg(\text{NH})=3, \deg(\text{ÖV})=\deg(\text{NV})=4$ (två udda).
- $G_3$: $\deg(V)=\deg(\text{ÖH})=\deg(\text{NH})=2, \deg(\text{ÖV})=\deg(\text{NV})=4$ (alla jämna).

Därmed är **$G_1$ och $G_3$ eulerska**, medan **$G_2$ inte är eulersk**.

För hamiltonskhet:
- **$G_1$ är hamiltonsk:** Kanten följer `a - e - i - j - f - b` (`V -> ÖV -> ÖH -> H -> NH -> NV -> V`), som besöker alla $6$ hörn exakt en gång.
- **$G_2$ är hamiltonsk:** Kanten följer `a - e - h - f - b` (`V -> ÖV -> ÖH -> NH -> NV -> V`), som besöker alla $5$ hörn exakt en gång.
- **$G_3$ är inte hamiltonsk:** Anta för motsägelse att $G_3$ har en Hamiltoncykel. Låt cykeln börja och sluta i `ÖH`. De enda kanterna intill `ÖH` är `d` och `e`, som båda går till `ÖV`. Om cykeln lämnar `ÖH` längs `d` till `ÖV`, måste den också komma tillbaka till `ÖH` längs `e` från `ÖV`. Då besöks `ÖV` två gånger (vid avgång och återkomst), eller så bildas redan en 2-hörnscykel som utelämnar `V, NV, NH`. Motsägelse $\implies$ ingen Hamiltoncykel finns.

**Svar:** $G_1$ är både eulersk och hamiltonsk, $G_2$ är endast hamiltonsk och $G_3$ är endast eulersk.

#### Del 3: Vanliga fel & fällor

- **Att glömma visa motsägelse för $G_3$:** På tentan räcker det inte att skriva "man ser att man fastnar i `ÖH`"; du måste anta att en Hamiltoncykel finns och visa att `ÖV` tvingas besökas två gånger.
- **Att bara kolla gradtal utan att nämna sammanhängande:** Eulerkriteriet kräver uttryckligen att grafen är sammanhängande (en icke-sammanhängande graf med enbart jämna gradtal är inte eulersk).

</details>

---

## 3. Egenskapade Övningsuppgifter (Steg 1–4)

Här är 4 nya övningsuppgifter, en för varje steg i studieplanen, konstruerade för att täcka exakt de moment där flest poäng tappas på KS2.

---

### Övningsuppgift 3.1 (Steg 1: Gradtalssekvenser och kanter i $K_n$)

**Uppgift:**
**(a)** Avgör för var och en av talföljderna $(4, 3, 2, 1)$, $(3, 2, 2, 2, 1)$ och $(4, 4, 3, 2, 2)$ om den kan vara gradtalssekvensen för (1) en **enkel graf** och (2) en **pseudograf**. Ge ett konkret exempel på en graf eller pseudograf för varje sekvens som fungerar, och motivera annars varför det är omöjligt.
**(b)** Hur många kanter har den kompletta grafen $K_8$, och hur många kanter måste tas bort ur $K_8$ för att få ett uppspännande träd?

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

- **(a) Test av gradtalssekvenserna:**
  1. $(4, 3, 2, 1)$: $n = 4$ hörn, summa $4 + 3 + 2 + 1 = 10$ (jämnt, $5$ kanter).
     - **Enkel graf?** **Nej!** I en enkel graf med $4$ hörn kan varje hörn ha kanter till högst de $3$ andra hörnen, så största möjliga gradtal är $4 - 1 = 3$. Grad $4$ är omöjlig utan ögla eller dubbelkant.
     - **Pseudograf?** **Ja!** Ta hörn $A, B, C, D$ med ögla `A-A` (bidrar med $2$ till graden för $A$) samt kanterna `A-B`, `A-C`, `B-C`, `B-D`. Kontrollera gradtalen: $\deg(A) = 2 + 1 + 1 = 4$, $\deg(B) = 3$, $\deg(C) = 2$, $\deg(D) = 1$.
  2. $(3, 2, 2, 2, 1)$: $n = 5$ hörn, summa $10$ (jämnt, $2$ udda tal, $5$ kanter).
     - **Enkel graf?** **Ja!** Låt hörnen vara $1, 2, 3, 4, 5$ med kanterna `1-2`, `1-3`, `1-4`, `2-3`, `4-5`. Då har $1$ grad $3$; $2, 3, 4$ grad $2$; och $5$ grad $1$.
     - **Pseudograf?** **Ja**, eftersom varje enkel graf också är en pseudograf.
  3. $(4, 4, 3, 2, 2)$: summan är $4 + 4 + 3 + 2 + 2 = 15$ (udda, $1$ udda tal).
     - Enligt handskakningslemmat är summan av gradtalen alltid $2|E|$ (jämnt), så denna sekvens är **helt omöjlig** för både enkla grafer och pseudografer.
- **(b) Kanter i $K_8$ och borttagning till träd:**
  - $K_8$ har $|E(K_8)| = \frac{8 \cdot 7}{2} = 28$ kanter.
  - Ett uppspännande träd på $8$ hörn har alltid $8 - 1 = 7$ kanter.
  - Antal kanter som måste tas bort: $28 - 7 = 21$ kanter.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)**
1. **$(4, 3, 2, 1)$:** Summan är $10 = 2 \cdot 5$. Kan **inte** vara en enkel graf eftersom maxgraden för en enkel graf med $4$ hörn är $4 - 1 = 3 < 4$. Kan vara en **pseudograf**, t.ex. med hörn $A, B, C, D$ och kanter `A-A` (ögla), `A-B`, `A-C`, `B-C`, `B-D` ($\deg = 4, 3, 2, 1$).
2. **$(3, 2, 2, 2, 1)$:** Summan är $10 = 2 \cdot 5$ (jämnt). Kan vara både enkel graf och pseudograf: exempel med hörn $1, \dots, 5$ och kanter `1-2, 1-3, 1-4, 2-3, 4-5` ger gradtalen $3, 2, 2, 2, 1$.
3. **$(4, 4, 3, 2, 2)$:** Summan är $4 + 4 + 3 + 2 + 2 = 15$ (udda). Enligt handskakningslemmat $\sum \deg(v) = 2|E|$ måste summan vara jämn, så sekvensen är **omöjlig** både som enkel graf och pseudograf.

**(b)** Den kompletta grafen $K_8$ har $\binom{8}{2} = \frac{8 \cdot 7}{2} = 28$ kanter. Ett uppspännande träd på $8$ hörn har $8 - 1 = 7$ kanter. Alltså måste $28 - 7 = 21$ kanter tas bort.

**Svar:** **(a)** Enkel graf: endast $(3, 2, 2, 2, 1)$. Pseudograf: $(4, 3, 2, 1)$ och $(3, 2, 2, 2, 1)$. **(b)** $K_8$ har $28$ kanter; $21$ kanter måste tas bort.

#### Del 3: Vanliga fel & fällor

- **Att räkna en ögla som bidrag $+1$ i stället för $+2$:** En ögla har båda sina ändar i samma hörn och räknas därför **två gånger** i hörnens gradtal.
- **Att glömma formeln $\frac{n(n-1)}{2}$ för $K_n$:** Den står inte på formelbladet, så dubbelkolla alltid för små $n$ ($K_3$ har $\frac{3 \cdot 2}{2} = 3$ kanter).

</details>

---

### Övningsuppgift 3.2 (Steg 2: Dijkstra med uppdaterade kandidatetiketter, 7 hörn)

**Uppgift:** Använd Dijkstras algoritm för att hitta den billigaste vägen från $A$ till $G$ i grafen med $7$ hörn ($A$–$G$) och $12$ kanter nedan. Redovisa samtliga kandidatetiketter i alla steg tills alla hörn fått fasta etiketter, och ange kortaste vägen samt dess kostnad.

**Grafens kanter:**
`A-B (4), A-C (2), B-C (1), B-D (5), B-E (10), C-D (8), C-F (3), D-E (2), D-G (6), E-G (2), F-D (1), F-G (9)`

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Den här grafen är byggd för att träna den klassiska Dijkstra-fällan där kandidatetiketter ersätts gång på gång:
- `B` får först `B(A, 4)`, men via `C(A, 2)` blir `B` billigare: `B(C, 2 + 1 = 3)`.
- `D` får först `D(C, 10)` i steg 2, byts sedan ut till `D(B, 8)` i steg 3, och byts ut en tredje gång till `D(F, 5 + 1 = 6)` i steg 4!
- `E` byts ut från `E(B, 13)` till `E(D, 8)`.
- `G` byts ut från `G(F, 14)` till `G(D, 12)` och slutligen till `G(E, 10)`!

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Startetikett: `A(-, 0)` (fast). I varje steg redovisas samtliga aktuella kandidatetiketter `(föregångare, kostnad)` innan den billigaste (i **fetstil**) görs fast:

| Steg | Fast etikett vald | Alla kandidatetiketter vid stegets början |
| :---: | :--- | :--- |
| 0 | `A(-, 0)` | — |
| 1 | `C(A, 2)` | `B(A, 4)`, **`C(A, 2)`** |
| 2 | `B(C, 3)` | **`B(C, 3)`**, `D(C, 10)`, `F(C, 5)` |
| 3 | `F(C, 5)` | `D(B, 8)`, `E(B, 13)`, **`F(C, 5)`** |
| 4 | `D(F, 6)` | **`D(F, 6)`**, `E(B, 13)`, `G(F, 14)` |
| 5 | `E(D, 8)` | **`E(D, 8)`**, `G(D, 12)` |
| 6 | `G(E, 10)` | **`G(E, 10)`** |

Slutliga fasta etiketter: `A(-, 0)`, `B(C, 3)`, `C(A, 2)`, `D(F, 6)`, `E(D, 8)`, `F(C, 5)`, `G(E, 10)`.

Avläsning baklänges från `G`:
$$
G \leftarrow E \leftarrow D \leftarrow F \leftarrow C \leftarrow A
$$

**Svar:** Kortaste vägen är `A -> C -> F -> D -> E -> G` med kostnaden **$10$**.

#### Del 3: Vanliga fel & fällor

- **Att hoppa direkt till grannen `E` från `B` och nöja sig med `E(B, 13)`:** Först när `D` får `6` uppdateras `E` till `6 + 2 = 8`, och därefter blir `G` lika med `8 + 2 = 10`.
- **Att glömma byta ut `G(F, 14)`:** I steg 5 har `G` redan minskats till `G(D, 12)` innan `E` sänker den ytterligare till `G(E, 10)`.

</details>

---

### Övningsuppgift 3.3 (Steg 3: Kruskal, Prim & antal MST, 6 hörn)

**Uppgift:** Betrakta grafen med $6$ hörn ($A$–$F$) och $9$ kanter nedan:
`A-B (2), A-C (4), B-C (2), B-D (3), C-D (3), C-E (5), D-E (1), D-F (4), E-F (4)`

**(a)** Bestäm ett minsta uppspännande träd med **Kruskals algoritm** (redovisa varje steg) och ange totalvikten.
**(b)** Bestäm ett minsta uppspännande träd med **Prims algoritm** med start i $A$ (redovisa varje steg).
**(c)** Hur många **olika** minsta uppspännande träd finns det totalt i grafen? Motivera med multiplikationsprincipen.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Här ser du skillnaden mellan Kruskal (plockar globalt billigaste kanten först, så `D-E (1)` kommer direkt) och Prim från `A` (växer bara från det valda trädet, så `A-B (2)` kommer först trots att `D-E (1)` är billigare i grafen!).
När du ska räkna **antalet olika minsta uppspännande träd** tittar du på var det finns **valmöjligheter mellan lika billiga kanter** efter att de tvingade kanterna `D-E (1)`, `A-B (2)` och `B-C (2)` är lagda:
1. Mellan `{A, B, C}` och `{D, E}` behövs en enda bro av vikt $3$. Här kan du välja antingen `B-D (3)` eller `C-D (3)` (**$2$ oberoende val**).
2. För att nå sista hörnet `F` behövs en enda kant av vikt $4$ från `{D, E}` till `F`. Här kan du välja antingen `D-F (4)` eller `E-F (4)` (**$2$ oberoende val**).
3. Enligt multiplikationsprincipen finns det alltså $2 \cdot 2 = 4$ olika minsta uppspännande träd (alla med vikt $12$). (Notera att `A-C (4)` alltid skapar cykeln `A-B-C-A` med de två vikt-2-kanterna, så den kan aldrig ingå.)

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Ett uppspännande träd på $6$ hörn har $6 - 1 = 5$ kanter.

**(a) Kruskals algoritm (stigande kantvikt):**
Sortera först alla kanter efter vikt: `1: D-E`; `2: A-B, B-C`; `3: B-D, C-D`; `4: A-C, D-F, E-F`; `5: C-E`. Starta med `E = {}`:
1. Lägg till `D-E (1)` (vikt $1$).
2. Lägg till `A-B (2)` (vikt $3$).
3. Lägg till `B-C (2)` (vikt $5$).
4. Lägg till `B-D (3)` (vikt $8$).
5. Hoppa över `C-D (3)` (skapar cykeln `B-C-D-B`).
6. Hoppa över `A-C (4)` (skapar cykeln `A-B-C-A`).
7. Lägg till `D-F (4)` (vikt $12$). Nu har trädet $5$ kanter $\implies$ klart! Totalvikt: **$12$**.

**(b) Prims algoritm med start i `A` (i bildspelets `T(V, E)`-skrivsätt):**
- `Steg 0: T({A}, {})`
- `Steg 1: T({A, B}, {AB})`: billigaste kant ut från `{A}` är `A-B (2)` (vikt $2$).
- `Steg 2: T({A, B, C}, {AB, BC})`: billigaste kant ut från `{A, B}` är `B-C (2)` (vikt $4$).
- `Steg 3: T({A, B, C, D}, {AB, BC, BD})`: billigaste kant ut är `B-D (3)` (eller `C-D (3)`) (vikt $7$).
- `Steg 4: T({A, B, C, D, E}, {AB, BC, BD, DE})`: billigaste kant ut är `D-E (1)` (vikt $8$).
- `Steg 5: T({A, B, C, D, E, F}, {AB, BC, BD, DE, DF})`: billigaste kant ut till `{F}` är `D-F (4)` (eller `E-F (4)`) (totalvikt **$12$**).

**(c) Antalet olika minsta uppspännande träd:**
Kanterna `D-E (1)`, `A-B (2)` och `B-C (2)` måste ingå i varje MST. Kvar behövs en kant av vikt $3$ mellan `{A, B, C}` och `{D, E}` (`B-D` eller `C-D`: $2$ val) samt en kant av vikt $4$ till `F` (`D-F` eller `E-F`: $2$ val). Enligt multiplikationsprincipen finns $2 \cdot 2 = 4$ olika MST.

**Svar:** **(a)** Vikt $12$ med t.ex. `{D-E, A-B, B-C, B-D, D-F}`. **(b)** Samma vikt $12$ i ordningen `A-B, B-C, B-D, D-E, D-F`. **(c)** $4$ olika minsta uppspännande träd.

#### Del 3: Vanliga fel & fällor

- **Att köra Kruskal när uppgiften säger Prim:** I Prim är `D-E (1)` inte ens nåbar förrän `D` ligger i trädet i steg 4!
- **Att tro att `A-C (4)` ger fler val i (c):** `A-C` ligger mellan två hörn som redan hänger ihop via billigare kanter (`A-B-C` kostar $2 + 2$), så `A-C` kan aldrig ingå i något MST.

</details>

---

### Övningsuppgift 3.4 (Steg 4: Euler, Hamilton & icke-isomorfa grafer)

**Uppgift:**
**(a)** Betrakta de två enkla graferna $H_1$ och $H_2$ på hörnmängden $\{1, 2, 3, 4, 5, 6\}$:
- $H_1$ har kanterna `{1-2, 2-3, 3-4, 4-5, 5-6, 6-1, 1-4}` (en $6$-cykel med kordan `1-4`).
- $H_2$ har kanterna `{1-2, 2-3, 1-3, 4-5, 5-6, 4-6, 3-4}` (två trianglar förenade av bron `3-4`).
Visa att $H_1$ och $H_2$ har exakt samma gradtalssekvens men ändå **inte** är isomorfa, och avgör om någon av dem är eulersk och/eller hamiltonsk.
**(b)** Betrakta timglasgrafen $H_3$ på $5$ hörn $\{1, 2, 3, 4, 5\}$ med kanterna `{1-2, 2-3, 1-3, 3-4, 4-5, 3-5}`. Visa att $H_3$ är **eulersk** men **inte hamiltonsk**.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

- **Del (a):** I både $H_1$ och $H_2$ har två hörn grad $3$ och fyra hörn grad $2$, så båda har gradtalssekvensen **`(3, 3, 2, 2, 2, 2)`**. Ändå är de helt olika grafer! Ett snabbt sätt att skilja dem åt är att räkna **trianglar** (3-cykler), eftersom en isomorfi alltid bevarar cykler: $H_1$ har $0$ trianglar (kordan `1-4` skapar två 4-cykler), medan $H_2$ har $2$ trianglar (`1-2-3` och `4-5-6`). Dessutom är $H_1$ hamiltonsk (yttervarvet `1-2-3-4-5-6-1`), medan $H_2$ inte är hamiltonsk eftersom varje cykel som korsar bron `3-4` in i triangeln `{4, 5, 6}` måste gå tillbaka över samma bro `3-4` för att nå triangeln `{1, 2, 3}` (vilket besöker `3` eller `4` två gånger eller använder samma kant två gånger). Ingen av dem är eulersk eftersom båda har två hörn av udda grad $3$.
- **Del (b):** I $H_3$ hänger hela grafen ihop och hörnet `3` har grad $4$ medan övriga fyra hörn (`1, 2, 4, 5`) har grad $2$ $\implies$ alla gradtal är jämna, så $H_3$ är **eulersk**. Däremot tvingas en Hamiltoncykel genom hörnen `1, 2` i vänstra triangeln gå `3 -> 1 -> 2 -> 3` (hörnen `1` och `2` har bara grad $2$), vilket sluter en cykel redan efter $3$ hörn så att `4` och `5` missas!

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)**
- **Gradtal:** I $H_1$ är $\deg(1)=\deg(4)=3$ och övriga hörn har grad $2$. I $H_2$ är $\deg(3)=\deg(4)=3$ och övriga hörn har grad $2$. Båda har alltså gradtalssekvensen $(3, 3, 2, 2, 2, 2)$.
- **Ej isomorfa:** En isomorfi bevarar cykler av längd $3$ (trianglar). I $H_2$ bildar `{1, 2, 3}` och `{4, 5, 6}` två trianglar, medan $H_1$ saknar trianglar (de kortaste cyklerna i $H_1$ har längd $4$ och $6$). Därför är $H_1$ och $H_2$ inte isomorfa.
- **Eulerskhet:** Varken $H_1$ eller $H_2$ är eulersk, eftersom båda har två hörn med udda gradtal ($3$).
- **Hamiltonskhet:** $H_1$ är hamiltonsk genom cykeln `1-2-3-4-5-6-1`. $H_2$ är **inte** hamiltonsk: varje cykel som innehåller både hörn ur `{1, 2, 3}` och `{4, 5, 6}` måste passera kanten `3-4` både in och ut, vilket är förbjudet i en cykel.

**(b)**
- **Eulersk:** $H_3$ är sammanhängande med gradtalen $\deg(3) = 4$ och $\deg(1)=\deg(2)=\deg(4)=\deg(5)=2$. Eftersom alla gradtal är jämna är $H_3$ eulersk (t.ex. `3-1-2-3-4-5-3`).
- **Inte hamiltonsk:** Anta för motsägelse att en Hamiltoncykel finns i $H_3$. Hörnen `1` och `2` har grad $2$ med enda grannar `{2, 3}` respektive `{1, 3}`, så båda kanterna vid `1` (`3-1` och `1-2`) och vid `2` (`1-2` och `2-3`) måste ingå i cykeln. Det tvingar fram delvägen `3-1-2-3`, som redan sluter en cykel utan att besöka `4` och `5`. Motsägelse $\implies$ ingen Hamiltoncykel finns.

**Svar:** **(a)** Samma gradtalssekvens $(3, 3, 2, 2, 2, 2)$ men ej isomorfa; ingen eulersk; $H_1$ hamiltonsk, $H_2$ ej hamiltonsk. **(b)** $H_3$ är eulersk men inte hamiltonsk.

#### Del 3: Vanliga fel & fällor

- **Att tro att "samma gradtalssekvens" betyder isomorfi:** Det är den vanligaste tankevurpan i isomorfifrågor. Visa alltid med en strukturell invariant (trianglar, brokanter, grannar till grad-3-hörnen) varför de skiljer sig åt.

</details>

---

## 4. 3 Simulerade KS2-prov för Område 7 (Mock KS2)

På KS2 har du cirka 20–25 minuter för Uppgift 7, inga andra hjälpmedel än formelbladet (kom ihåg att träd, $K_n$, $K_{m,n}$, pseudograf och eulerkriteriet fortfarande saknas på HT26-bladet), och hela resonemanget måste vara rätt. Träna med timer!

---

### Mock KS2 – Prov A (Standard KS: Dijkstra med 8 hörn och samtidiga val)

**Uppgift 7 (Godkänt på Område 7):**
Använd Dijkstras algoritm för att finna den billigaste vägen från $A$ till $X$ i den viktade grafen med $8$ hörn ($A$–$G$, $X$) och $15$ kanter nedan. Redovisa samtliga kandidatetiketter i varje steg tills alla hörn har fått fasta etiketter, och ange den billigaste vägen samt dess kostnad.

**Grafens kanter:**
`A-B (2), A-C (2), A-D (6), B-D (3), B-E (7), C-D (4), C-F (5), D-E (3), D-F (2), D-G (8), E-G (1), E-X (6), F-G (4), F-X (5), G-X (2)`

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Det här provet speglar upplägget från `HT2024 KS3 U7` och `HT2025 KS2 U7`:
1. I **steg 1** får både `B(A, 2)` och `C(A, 2)` samma lägsta kostnad `2` och görs fasta samtidigt.
2. När `B` och `C` blir fasta uppdateras `D(A, 6)` till `D(B, 2 + 3 = 5)` (billigare än `C-D` som ger `2 + 4 = 6`).
3. I **steg 2** blir `D(B, 5)` fast och öppnar `E(D, 8)`, `G(D, 13)` och `F(D, 5 + 2 = 7)`. Eftersom `F` redan hade `F(C, 2 + 5 = 7)` behålls `F(C, 7)` (eller byts till `F(D, 7)`, båda ger samma kostnad $7$; i vår tabell behåller vi `F(C, 7)` eftersom det inte är billigare att byta).
4. I **steg 4** sänks `G(D, 13)` till `G(F, 7 + 4 = 11)`, och när `E(D, 8)` görs fast i steg 5 sjunker `G` vidare till `G(E, 8 + 1 = 9)`!
5. Slutligen sänker `G(E, 9)` sluthörnet `X(F, 12)` till `X(G, 9 + 2 = 11)`.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Startetikett: `A(-, 0)` (fast). Alla kandidatetiketter `(föregångare, kostnad)` i respektive steg (valda fasta etiketter i **fetstil**):

| Steg | Fasta etiketter som väljs | Alla kandidatetiketter vid stegets början |
| :---: | :--- | :--- |
| 0 | `A(-, 0)` | — |
| 1 | `B(A, 2)`, `C(A, 2)` | **`B(A, 2)`**, **`C(A, 2)`**, `D(A, 6)` |
| 2 | `D(B, 5)` | **`D(B, 5)`**, `E(B, 9)`, `F(C, 7)` |
| 3 | `F(C, 7)` | `E(D, 8)`, **`F(C, 7)`**, `G(D, 13)` |
| 4 | `E(D, 8)` | **`E(D, 8)`**, `G(F, 11)`, `X(F, 12)` |
| 5 | `G(E, 9)` | **`G(E, 9)`**, `X(F, 12)` |
| 6 | `X(G, 11)` | **`X(G, 11)`** |

Fasta etiketter för alla $8$ hörn: `A(-, 0)`, `B(A, 2)`, `C(A, 2)`, `D(B, 5)`, `E(D, 8)`, `F(C, 7)`, `G(E, 9)`, `X(G, 11)`.

Vägen avläses baklänges från `X`:
$$
X \leftarrow G \leftarrow E \leftarrow D \leftarrow B \leftarrow A
$$

**Svar:** Kortaste vägen är `A -> B -> D -> E -> G -> X` med kostnaden **$11$**.

#### Del 3: Vanliga fel & fällor

- **Att glömma jämföra `E(B, 9)` mot `E(D, 8)` i steg 3:** När `D(B, 5)` blir fast ger `D-E (3)` summan $5 + 3 = 8 < 9$, så `E(B, 9)` måste uppdateras till `E(D, 8)`.
- **Att stanna när `X(F, 12)` först dyker upp som kandidat:** En kandidatetikett är inte slutgiltig förrän hörnet självt blir det billigaste valet i kön.

</details>

---

### Mock KS2 – Prov B (MST med parametervikt $w$ och antal MST, 6 hörn)

**Uppgift 7 (Godkänt på Område 7):**
Betrakta den sammanhängande grafen med $6$ hörn ($A$–$F$) och $8$ kanter:
`A-B (2), B-C (3), C-D (4), A-D (5), C-E (4), D-F (4), E-F (2)`
samt kanten `A-C` med positiv heltalsvikt $w \ge 1$.

**(a)** Ange ett minsta uppspännande träd med **Kruskals algoritm** då $w = 1$ (redovisa delstegen) samt trädets vikt.
**(b)** Bestäm det minsta uppspännande trädets vikt som funktion av $w \ge 1$.
**(c)** För vilket eller vilka värden på $w \ge 1$ har grafen **flest** olika minsta uppspännande träd, och hur många är de då? Motivera.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

Grafen består av två hopkopplade delar som möts i kanterna `C-D` och `A-D`:
- **Vänstra triangeln `A-B-C`:** Den har kanterna `A-B (2)`, `B-C (3)` och `A-C (w)`. Vi måste koppla ihop `{A, B, C}` med två kanter. Att gå via `A-D (5)` vidare till `C` ger kostnaden $5 + 4 = 9$, vilket alltid är dyrare än `A-B (2)` plus den billigaste av `A-C (w)` och `B-C (3)`. Alltså tas alltid `A-B (2)` med, samt den billigaste av `A-C (w)` och `B-C (3)`, vilket kostar $\min(w, 3)$.
- **Högra 4-cykeln `C-D-F-E`:** Den har kanterna `E-F (2)` samt tre kanter av vikt $4$: `C-D (4)`, `C-E (4)` och `D-F (4)`. För att spänna `{C, D, E, F}` utan att ta `A-D (5)` väljs alltid `E-F (2)` plus **två valfria av de tre vikt-$4$-kanterna**, dvs. $\binom{3}{2} = 3$ sätt, och alltid vikt $2 + 4 + 4 = 10$!
- **Specialfallet $w = 3$:** När $w = 3$ är `A-C (3)` och `B-C (3)` **lika billiga** ($2$ val i vänstra triangeln)! Kombinerat med de $3$ valen i högra fyrhörningen ger multiplikationsprincipen $2 \cdot 3 = 6$ olika MST! För alla andra $w \ne 3$ är valet i triangeln entydigt, så antalet MST är $1 \cdot 3 = 3$.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

Grafen har $6$ hörn, så varje uppspännande träd har $6 - 1 = 5$ kanter.

**(a)** Då $w = 1$ ger Kruskals algoritm i stigande kantvikt:
1. Lägg till `A-C (1)` (vikt $1$).
2. Lägg till `A-B (2)` och `E-F (2)` (vikt $5$).
3. Hoppa över `B-C (3)` (skapar cykeln `A-B-C-A`).
4. Lägg till `C-D (4)` och `C-E (4)` (vikt $13$). Nu har trädet $5$ kanter $\implies$ klart! Totalvikt: **$13$**.

**(b)** Eftersom `A-B (2)` och `E-F (2)` är billigast och inte bildar någon cykel ingår båda alltid.
- För att spänna `{A, B, C}` väljs utöver `A-B (2)` den billigare av `A-C (w)` och `B-C (3)` (vikt $\min(w, 3)$).
- För att spänna `{D, E, F}` och koppla ihop med `C` väljs utöver `E-F (2)` två av de tre kanterna med vikt $4$ (`C-D`, `C-E`, `D-F`), vilket alltid ger $4 + 4 = 8$. Kanten `A-D (5)` är dyrare än samtliga tre vikt-$4$-kanter och ger därför högre totalvikt om den ersätter någon av dem (och skapar en cykel om den läggs till utöver dem).

Totalvikten som funktion av $w \ge 1$ är därför $2 + \min(w, 3) + 2 + 8 = 12 + \min(w, 3)$:
$$
m(w) = \begin{cases} 13 & \text{om } w = 1, \\ 14 & \text{om } w = 2, \\ 15 & \text{om } w \ge 3. \end{cases}
$$

**(c)** För $w \ne 3$ finns exakt ett val i triangeln `A-B-C` (`A-B` + antingen `A-C` då $w \le 2$ eller `B-C` då $w \ge 4$) och $\binom{3}{2} = 3$ oberoende val i cykeln `C-D-F-E` (`E-F` + två av `{C-D, C-E, D-F}`), alltså $1 \cdot 3 = 3$ MST.
För **$w = 3$** har både `A-C` och `B-C` vikt $3$, vilket ger $2$ oberoende val i triangeln och totalt $2 \cdot 3 = 6$ olika MST.

**Svar:** **(a)** Vikt $13$ med t.ex. `{A-C, A-B, E-F, C-D, C-E}`. **(b)** $13$ ($w=1$), $14$ ($w=2$), $15$ ($w \ge 3$). **(c)** Flest vid $w = 3$, då det finns $6$ olika minsta uppspännande träd.

#### Del 3: Vanliga fel & fällor

- **Att glömma `E-F (2)`-cykelns $\binom{3}{2} = 3$ val:** Även i del (c) där $w \ne 3$ är antalet MST alltid $3$, inte $1$, eftersom vilken som helst av `C-D`, `C-E` eller `D-F` kan strykas i den högra cykeln.

</details>

---

### Mock KS2 – Prov C (Teori & Övning: Kryssfrågor, pseudograf & isomorfi)

**Uppgift 7 (Godkänt på Område 7):**
**(a)** Kryssa Sant eller Falskt för följande fyra påståenden. *(Inga motiveringar behöver skrivas i del a, men alla fyra måste vara rätt för godkänt.)*
1. Ett träd med $8$ hörn har alltid $7$ kanter.
2. Den kompletta grafen $K_4$ är eulersk.
3. En gradtalssekvens som inte kan bilda en enkel graf kan ibland bildas av en pseudograf med dubbelkanter eller öglor.
4. Om två enkla grafer har exakt samma gradtalssekvens måste de vara isomorfa.

**(b)** Förklara varför gradtalssekvensen $(4, 3, 2, 1)$ inte kan tillhöra en enkel graf, och ange ett explicit exempel (hörn och kanter) på en pseudograf med denna gradtalssekvens.
**(c)** Ange två enkla grafer med $6$ hörn som båda har gradtalssekvensen $(2, 2, 2, 2, 2, 2)$ men ändå **inte** är isomorfa, och motivera varför.

<details>
<summary><b>Lösningsförslag, minimal redovisning och fällor (Klicka för att öppna)</b></summary>

#### Del 1: Pedagogisk genomgång

- **Del (a):**
  1. **Sant:** Ett träd på $n$ hörn har alltid $n - 1$ kanter, alltså $8 - 1 = 7$.
  2. **Falskt:** I $K_4$ är alla $4$ hörn kopplade till de $3$ övriga, så varje hörn har grad $3$ (udda). Därför är $K_4$ inte eulersk.
  3. **Sant:** Just det här testas ofta (som i `HT2019 KS4 U7` med sekvensen `1, 2, 3`, eller med öglor i `(4, 3, 2, 1)`).
  4. **Falskt:** Att gradtalssekvenserna är lika krävs för isomorfi, men det **räcker inte ensamt**.
- **Del (b):** I en enkel graf med $4$ hörn kan ett hörn ha högst $4 - 1 = 3$ grannar, så grad $4$ är omöjlig. Som pseudograf däremot har summan $4 + 3 + 2 + 1 = 10$ plats för $5$ kanter, t.ex. med öglan `A-A` samt `A-B, A-C, B-C, B-D`.
- **Del (c):** En $6$-cykel $C_6$ (`1-2-3-4-5-6-1`) är **sammanhängande** och saknar trianglar, medan två separata trianglar $K_3 \cup K_3$ (`1-2-3-1` och `4-5-6-4`) är **icke-sammanhängande** (två komponenter) och har två trianglar. Båda har gradtalssekvensen $(2, 2, 2, 2, 2, 2)$ men kan inte vara isomorfa.

#### Del 2: Minimalistisk tentaredovisning (Minsta möjliga för full pott)

**(a)**
1. **Sant.**
2. **Falskt.**
3. **Sant.**
4. **Falskt.**

**(b)** En enkel graf med $n = 4$ hörn tillåter inga öglor eller dubbelkanter, så varje hörn kan ha grad högst $n - 1 = 3$. Därför är grad $4$ omöjlig i en enkel $4$-hörnsgraf.
För en pseudograf på hörnen $\{A, B, C, D\}$ ger kanterna `A-A` (ögla), `A-B`, `A-C`, `B-C` och `B-D` gradtalen $\deg(A) = 2 + 1 + 1 = 4$, $\deg(B) = 3$, $\deg(C) = 2$ och $\deg(D) = 1$, dvs. sekvensen $(4, 3, 2, 1)$.

**(c)** Låt $G_1$ vara en $6$-cykel med kanterna `{1-2, 2-3, 3-4, 4-5, 5-6, 6-1}`, och låt $G_2$ bestå av två disjunkta trianglar med kanterna `{1-2, 2-3, 1-3, 4-5, 5-6, 4-6}`.
Båda graferna är enkla med $6$ hörn där varje hörn har grad $2$, så båda har gradtalssekvensen $(2, 2, 2, 2, 2, 2)$. Däremot är $G_1$ sammanhängande medan $G_2$ har två skilda komponenter (dessutom har $G_2$ cykler av längd $3$, vilket $G_1$ saknar). En isomorfi bevarar sammanhang och cykellängder, så $G_1$ och $G_2$ är inte isomorfa.

**Svar:** **(a)** 1: Sant, 2: Falskt, 3: Sant, 4: Falskt. **(b)** Maxgrad $3$ omöjliggör enkel graf; pseudograf exempel ovan. **(c)** $C_6$ och $K_3 \cup K_3$ är icke-isomorfa med samma gradtalssekvens.

#### Del 3: Vanliga fel & fällor

- **Att tro att $K_4$ är eulersk för att $4$ är jämnt:** I $K_n$ har varje hörn grad $n - 1$, så $K_n$ är eulersk endast när $n$ är **udda** (t.ex. $K_3$ och $K_5$ har grad $2$ respektive $4$)!
- **Att glömma att en kryssfråga kräver 4 av 4 rätt:** På `HT2025 Fx2 U7` gav $3$ av $4$ rätt $0$ poäng på hela uppgiften. Kontrollera alltid ett konkret motexempel som $K_4$ eller $C_6$ vs $K_3 \cup K_3$ innan du kryssar i.

</details>
