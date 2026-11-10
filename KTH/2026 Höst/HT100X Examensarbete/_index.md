---
title: "HT100X Examensarbete"
tags:
  - index
  - HT100X
  - programmering
  - KTH
  - year2026
description: "Kursindex för HT100X Examensarbete: examensarbetets scope, tidsplan, formkrav, AI-regler och var kursmaterialet ligger."
---
# 📚 HT100X Examensarbete

> [!info] Var arbetet faktiskt sker
> Sedan **2026-10-31** är `C:\Users\ekasalm\labtools\exjobb` den **auktoritativa mappen** för
> examensarbetet, inte det här vaultet. Den håller den godkända ansökan, LaTeX-rapporten,
> litteraturkorpusen och den dagliga projektstatusen. Det här vaultet behålls som kursmaterial och
> som publicerad studieanteckning — fakta här får gärna läsas, men **skriv in nya uppgifter om
> arbetet i `exjobb/`**, där `AGENTS.md` är ytterdörren. Informationen flödar vault → `exjobb/`,
> aldrig tillbaka: `exjobb/` innehåller Ericsson-internt material som inte hör hemma i ett publikt
> repo.

**Läser du det här som AI-assistent?** Den här filen är **sammanfattningen** — kursfakta,
examensarbetets scope, hela tidsplanen med datum, formkraven på rapporten och reglerna för generativ
AI. Läser du bara den här kan du svara på det mesta. Två filer till ger dig allt, och tillsammans är
de tre ca 34 kB:

1. `Filer/Eget arbete/Thesis proposal - approved scope and research questions (2026-09-23).md` —
   arbetets detaljer: komponenterna som ska valideras, utvärderingsansatsen per frågeställning,
   veckoplanen och vad som prioriteras om tiden inte räcker.
2. `Filer/Canvas/_AI-GUIDE.md` — vilket av kursens 36 dokument som svarar på vilken kursfråga,
   betygskriterierna, seminariematerialet och de sex exempelrapporterna.
3. `Filer/_AI-GUIDE.md` är vägvisaren om du kommit in via `Filer/` i stället för hit.

> [!info] Kursinformation
> - **Kurskod:** HT100X · **Omfattning:** 15 hp, 10 veckors heltid · **Betyg:** P/F
> - **Termin:** 2026 Höst · Period 2 (start 2026-10-26) · **Redovisning:** 2027-02-01
> - **Program:** Teknik och Ekonomi, inriktning datateknik (TITEH-TIDA)
> - **Examinator:** Anders Lindström (`anderslm@kth.se`)
> - **Handledare på KTH:** Nathaniel Taylor
> - **Handledare på Ericsson:** Atheer Salim, Furat Shamurad
> - **Rapportspråk:** engelska
> - **KTH kursplan:** <https://www.kth.se/student/kurser/kurs/HT100X>
> - **Särskild behörighet:** minst **150 hp** ur programmets utbildningsplan, bestående av
>   helt avslutade kurser, samt kurser som anses relevanta för examensarbetet. Om
>   uppgiftsförslaget är godkänt innan slutet av period 1 under den sjätte terminen gäller
>   minst **135 hp**, och för HT2026 finns en dispens på **142,5 hp** på samma villkor.
> - **Ämnestagg för kursens noter:** `programmering`

## 🎯 Examensarbetet

**En skalbar simuleringsarkitektur för geografiskt distribuerad infrastruktur för likströmssajter**
(*A Scalable Simulation Architecture for Geographically Distributed DC Power Site Infrastructure*),
utfört på **Ericsson AB** tillsammans med Simon Erik Ulin. Förslaget lämnades in 2026-09-23 och är
**godkänt**.

Arbetet bygger vidare på Ericssons befintliga fysikbaserade simulator — en digital tvilling av en
DC-kraftsajt — och delas i tre spår: **(1)** beteendemässig korrekthet mot en verklig nod,
**(2)** parallellisering och synkronisering av en stor flotta, **(3)** modelldetalj mot skalbarhet med
minst två nivåer av modellkomplexitet. Därtill en ekonomisk frågeställning: kostnad per simulerad
sajt-timme jämfört med fysisk provning. **Utanför scope:** elektrokemi, orkestreringslagret ovanför
sajterna, att återuppfinna grundmotorn, och externa dataflöden (väder, temperatur, elpris).

Det godkända förslaget och en engelsk sammanfattning av scopet ligger i `Filer/Eget arbete/`.

## ⚠️ Generativ AI

> [!warning] Reglerna gäller från första dagen
> - Rapportens text ska vara **skriven av dig**, utifrån egna kunskaper. Språkmodeller får
>   endast användas för **språklig förbättring av text du själv skrivit**.
> - Generativ AI får **inte** användas för den nya tekniska lösningen eller arbetets
>   huvudmål, och **inte** för att ta fram uppgiften. Stödverktyg för sekundära moment
>   (t.ex. testbädd) *kan* tillåtas.
> - All användning måste **godkännas i förväg** av handledare, och redovisas **explicit i
>   rapporten**. Du ansvarar fullt ut för att verifierad genererad kod är korrekt.
> - Odeklarerad eller otillåten användning kan anmälas som **vilseledande vid examination**
>   och leda till underkännande.
> - Det är **förbjudet** att ladda upp andra studenters rapporter till externa
>   språkmodeller — gäller även kamratgranskning och opposition.
>
> Källa: `Filer/Canvas/AI-optimerad Markdown/01 Kursinfo och regler/Canvas - Regler för
> generativ AI i examensarbetet (2026-08-26).md`. Ta upp din planerade
> AI-användning med Anders Lindström **innan** arbetet börjar.

## 🗓️ Tidsplan och obligatoriska moment

Datumen nedan är hämtade ur `Filer/Canvas/03 Seminarier och tidsplan/Viktiga datum -
seminarier och inlämningar period 2 HT2026.pptx` och kursens Kursbeskrivning-sida
(2026-10-30). Hela processen beskrivs i `Filer/Canvas/01 Kursinfo och regler/Detaljplan -
process, krav och bedömning steg för steg (2026-06-16).pdf`.

| # | Moment | Krav | Datum |
| --- | --- | --- | --- |
| 1 | Söka uppgift | Rekommenderat i par om två, på uppdrag av företag eller forskargrupp | klart |
| 2 | Förstudie | Krävs alltid, för att kartlägga kunskapsläget | klart |
| 3 | Förslag godkänt | Blankett till Anders Lindström; examinator registrerar kursen | **godkänt**, inlämnat 2026-09-23 |
| 4 | Seminarium 1 | Introduktion till examensarbetet och vetenskaplig metod, på plats (T53) | **26/10** 13–15 |
| 5 | Seminarium 2 | Referenshantering och informationssökning med KTHB, på plats (T67) — **skapa Zotero-konto i förväg** | **27/10** 13–15 |
| 6 | Seminarium 3 | Tekniskt och vetenskapligt rapportskrivande med CAS, på plats (T64) — läs de två exempelrapporterna i förväg | **3/11** 13–16 |
| 7 | Handledning | Löpande, **minst en gång i veckan** | löpande |
| 8 | Avstämning 1 | Träff med handledare: problemformulering och mål | ca 1 vecka in |
| 9 | Avstämning 2 | Träff med handledare: teori och bakgrund | ca 2 veckor in |
| 10 | Inlämning gensvar | Rapport till gensvarsseminariet — bör ha skrivit kapitel 1–3 | **27/11** |
| 11 | Seminarium 4 | Gensvarsgenomgång med CAS, Projektrum 1 | **2/12** 13–16 |
| 12 | Individuell handledning | Från CAS | december |
| 13 | Återkoppling | På arbete och rapport från handledaren | dec/jan |
| 14 | Steg 1: handledare | Inlämning till handledare; räkna med **flera revideringar** | **11/1 2027** |
| 15 | Steg 2: examinator | Handledaren överlämnar rapporten till examinator | **18/1 2027** |
| 16 | Muntlig redovisning | 15 min presentation + 5 min opponent + 5 min publik, på plats | **1/2 2027** |
| 17 | Opposition | Kamratgranskning av annan students rapport, samma dag | **1/2 2027** |
| 18 | Publicering | DiVA + tryck hos US-AB (KTH betalar 5 ex) | därefter |

Seminarium 1–4 är **obligatoriska och på plats**.

> [!tip] Formkrav på rapporten
> - **Max 60 sidor** totalt (försättsblad till sista sida), **max 40 sidor** huvudkapitel
>   (inledning till och med slutsats). Fler sidor kräver handledarens godkännande.
> - Måste följa kursens **mall** för struktur och grafisk profil
>   (`Filer/Canvas/04 Rapportskrivning och mallar/Rapportmall - KTH examensarbete grundnivå 15 hp (2026).docx`).
> - Referenssystem: **Vancouver**.
> - Skriven på god svenska eller engelska, med referenser till aktuell forskning och en
>   diskussion om teknikens samhälleliga, miljömässiga och mänskliga konsekvenser.

## 📋 Var saker ligger

**Pekar du en AI mot kursen? Börja i `Filer/_AI-GUIDE.md`.** Den säger vilken mapp som innehåller vad,
vad arbetets scope är, och vad som inte går att läsa. Detaljkartan över kursmaterialet ligger i
`Filer/Canvas/_AI-GUIDE.md`.

| Mapp | Innehåll |
| --- | --- |
| `Filer/Eget arbete/` | Det godkända uppgiftsförslaget (PDF + Markdown) och en engelsk sammanfattning av scopet |
| `Filer/Canvas/` | Kursmaterialet från Canvas: 36 dokument i åtta numrerade mappar i processordning (`01 Kursinfo och regler` … `08 Publicering och tryck`), med en AI-optimerad Markdown-version av varje under `AI-optimerad Markdown/` med samma mappstruktur och samma filnamn |
| `Filer/Källor/` | Litteraturstudiens källor — kärnurvalet och några extra — som PDF, med AI-optimerad Markdown under `AI-optimerad Markdown/`. Den auktoritativa kopian ligger i `exjobb/Källor/`, där `_AI-GUIDE.md` är kartan |
| `Anteckningar/`, `Begrepp/`, `Föreläsningar/` | Tomma så här långt — Dataview-frågorna nedan returnerar därför ingenting ännu |

Hela `Filer/` är **gitignorerad** och ligger avsiktligt utanför git och den publicerade sidan:
mappen innehåller andra studenters examensrapporter, KTH-personals kontaktuppgifter,
upphovsrättsskyddade artiklar och två personnummer. Det redigerbara `.docx`-originalet av förslaget
ligger utanför vaultet, i `G:\My Drive\KTH\2026 Höst\HT100X Examensarbete\`.

## 🔗 Länkar

- [[Atlas/2026 MOC|2026 MOC]]

## 📅 Seminarier & föreläsningar

```dataview
LIST
FROM "KTH/2026 Höst/HT100X Examensarbete"
WHERE contains(tags, "föreläsning") OR contains(tags, "lektion") OR contains(tags, "seminarium")
SORT file.name ASC
```

## 🧠 Begrepp

```dataview
LIST
FROM "KTH/2026 Höst/HT100X Examensarbete" OR #HT100X
WHERE contains(tags, "begrepp")
SORT file.name ASC
```

## 📝 Anteckningar, studieguider & tenta

```dataview
LIST
FROM "KTH/2026 Höst/HT100X Examensarbete"
WHERE contains(tags, "studieguide") OR contains(tags, "tenta") OR contains(tags, "seminarium") OR contains(tags, "övrigt")
SORT file.name ASC
```

## 🧪 Labb, projekt & övningar

```dataview
LIST
FROM "KTH/2026 Höst/HT100X Examensarbete"
WHERE contains(tags, "labb") OR contains(tags, "övning")
SORT file.name ASC
```

## 🗂️ Alla anteckningar i kursen

```dataview
LIST
FROM "KTH/2026 Höst/HT100X Examensarbete"
WHERE file.name != this.file.name
SORT file.folder ASC, file.name ASC
```
