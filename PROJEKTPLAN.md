# PROJEKTPLAN – BUI eksamensprojekt (Wide World Importers)

> **Solo-projekt** · Aflevering af PDF på WiseFlow: **fredag 18/12/2026** · Mundtlig eksamen: **11.–12/1/2027** (20 min.)
> Kilder: `Documents/Project_description_v3.pdf`, `Documents/Exam info A26.pdf`, kursusslides og `Example BUI Project S20 - for inspiration.pdf`.
> Kildeoversigt og verificerede modeldata: [PROJECT_REFERENCE.md](PROJECT_REFERENCE.md).
> Git håndteres **manuelt** af mig (GitHub Desktop) – ingen automatiske commits/pushes.

---

## Status 14/12-2026 (nyeste – gælder frem for afsnittet nedenfor)

- **Rapport:** `Rapport\BUI_Report_WWI.docx` er den eneste rapportfil (billeder i `Rapport\img\`). Den er forkortet og sproget er ryddet; ca. 31 sider (målt i Word, før indholdsfortegnelsen er opdateret) og har 22 skærmbilleder. Navn og studienummer er udfyldt.
- **Billeder:** 2.1, 2.2, 3.1, 4.1, 4.2, 5.1, 5.2, 6.1–6.5, 7.1, 7.2, 8.1–8.7 og B.2 er indsat. 9.1, B.1 og B.3 er erstattet af ægte AI-log-uddrag (tekst); B.4 er nyt.
- **AI-log:** `AI-log\AI-log_PowerBI_sider.md` – uddrag fra den rigtige samtale (planlægning, de fem sider, spørgsmål, feedback). Skal ikke omskrives.
- **Model:** `Model.bim` er deployet (Puerto Rico i `Map State`).
- **Mangler:** opdatér indholdsfortegnelsen efter upload til Docs, eksportér PDF, gem begge Power BI-filer som `.pbix`, afklar valuta (`kr.`), commit i Git, slet det ekstra Docs-dokument "BUI_Report_WWI_med_billeder" på Drev (oprettet 12/12).

## Aktuel status og næste gang – 9/12-2026 (historisk)

**Færdigt og kontrolleret**
- Begge projekter ligger i `TabularModel\WWI_Tabular.slnx` og er deployet separat på `LENOVO-MG\TABULAR`: salgsmodellen som `WideWorldImportersTabular` og ordremodellen som `WWI_Transactional`.
- Salgsmodellen har fire hierarkier og en markeret datotabel. DAX-kontrol efter ordremodellens deploy: 228.265 salgslinjer, net sales 172.261.341,20 og profit 85.729.180,90. Sammenlignelig 2016-vækst er −1,35 % uden 29. februar.
- Ordremodellens fire tabeller, relationer og syv measures er deployet og testet mod SQL uden filtre, for 2015 og med produktfilter. De to ordretællinger er formateret som heltal. Se §3.10 for kontroltal og begrænsninger.
- Excel-arbejdsbogen `Excel\WWI_Sales_Analysis.xlsx` har en PivotTable over geografi pr. år med Total Net Sales, Total Profit og Profit Margin %. Totalerne matcher modellens kontroltal. Arbejdsbogen er forbundet til workspace-databasen `TabularKapitel8_Marcus Lykkegaard_…` for `WWI_Tabular`-projektet (databasenavnet står i projektets `.settings`-fil); den indeholder den model, der blev åbnet i projektet. Arkfanen hedder `Sales by Territory`. Diagram, slicere/tidslinje, calc-group/KPI-visninger og dashboard mangler stadig. Data for 2016 går kun til 31/5; valutaformatet `kr.` skal afklares.
- [Google Docs-rapporten](https://docs.google.com/document/d/1MHPu4mLLEJdzz4tq01v1OpOBEy6KQFZgeRbSzjIFZhQ/edit) er opdateret med ordremodellen, R7, bus matrix, den korrigerede sammenlignelige vækst samt verificerede implementeringsstatusser for Tabular, DAX, transaktionsmodellen og Excel. Excel-screenshotet fra `Rapport\img\sales-by-territory-pivot.png` er allerede indsat i rapporten; upload/indsættelse mangler ikke længere. Flere øvrige afsnit og screenshots mangler stadig.
- **9/12-2026:** `Sales KPI`, `Margin KPI` og calculation group'en `Time Calculation` (8 items, inkl. sammenlignelige PY/YoY %) er tilføjet i `TabularModel\WWI_Tabular\Model.bim`, deployet til `WideWorldImportersTabular` og **verificeret på serveren** (25 measures, 8 items; kontroltal 228.265 linjer, net sales 172.261.341,20, profit 85.729.180,90; sammenlignelig 2016 −1,35 % mod naiv −58,08 %; Sales KPI grøn 2014 og 2015, gul 2016, tom 2013; Margin KPI gul alle år). `QTD` giver ingen værdi for hele 2016, fordi sidste kvartal ikke har salg. Modellen er sat til `DiscourageImplicitMeasures`.
- **10/12-2026:** Power BI-rapporten er bygget som PBIP: `PowerBI\WWI_Tabular_Live.pbip` (live forbindelse til `WideWorldImportersTabular` på `LENOVO-MG\TABULAR`, via `WWI_Tabular_Live.SemanticModel\modelReference.json`). Fire sider med 30 visuals: 1 Overview (R1, R2), 2 Geography og salespeople (R3, R4), 3 Products (R5), 4 Customers (R6). Alle fire sider er åbnet i Power BI Desktop og viser data fra den deployede model (kontroltal: net sales 172,26 mio., profit 85,73 mio., margin 49,77 %, kendte 108,73 mio. og ukendte 63,53 mio.). **Ikke testet:** drill-down ved klik i hierarkierne, krydsfiltrering, slicer-valg. **Ikke lavet:** drill-through, tooltip-side, bookmarks, kort, ordremodel (R7, kræver eget rapport/forbindelse til `WWI_Transactional`), RANKX/top 10. KPI'erne vises som tabel (værdi, mål, status), fordi det native KPI-visual ikke viste data.
- **10/12-2026 (Overview, opdateret):** diagram, KPI-tabel og kontroltabel findes i tre niveauer (år, kvartal, måned); knapperne Year / Quarter / Month (bogmærker) skifter alle sammen, så tabellerne viser samme perioder som grafen (Q1–Q4, januar–december). Hver diagramversion har drill-pile (år › kvartal › måned; kvartal › måned). Alle tre niveauer og drill-pilene er set i Desktop. Skift med knapperne kræver Ctrl+klik i Desktop; selve bogmærke-skiftet er ikke testet af assistenten. Drill i diagrammet flytter ikke tabellernes niveau (Power BI kan ikke styre andre visuals' niveau); brug knapperne. Klik på en søjle filtrerer tabellerne til den periode. Kvartaler og måneder summeres på tværs af år; brug års-slicer for ét år.
- **10/12-2026 (5 sider):** siden "Geography and salespeople" er delt i `2 Geography (R3)` (kort med drill state › city, søjler pr. territorium, matrix på Geography-hierarkiet) og `3 Salespeople (R4)` (søjler og tabel pr. sælger). Products og Customers er nr. 4 og 5. **Kortet er ikke set tegnet:** Desktop viser "Map and filled map visuals are disabled" (File › Options and settings › Options › Global › Security › "Use Map and Filled map visuals"; Bing-baseret, skal slås til af brugeren). Hvis byer/stater ikke placeres rigtigt, kan kolonnernes dataCategory (Country, StateOrProvince, City) sættes i `Model.bim` og modellen deployes. Donut over territorier er fjernet fra geografisiden.
- **10/12-2026 (kort og design):** kort slået til i Desktop og kontrolleret: Geography-kortet tegnes, startniveau land (USA), drill land › stat › by. Land er tilføjet som første niveau, fordi stater (fx Georgia) ellers placeres forkert. Salespeople-siden er udbygget (5 nøgletal, 4 visuals, scorecard). Fælles design på alle 5 sider (lys baggrund, hvide afrundede visuals, større kortværdier). Overview: KPI-tabel bredere, Margin KPI Goal fjernet, kontroltabel højere. **`Model.bim` er ændret (ikke deployet):** `dataCategory` City/StateOrProvince/Country på `Dimension City`. Deploy for at forbedre kortets placering; derefter kan kortet starte på stat-niveau.
- **10/12-2026 (kort, fejlrettelse):** kortet viste forkerte prikker, fordi data er uren/tvetydig (Georgia = landet, `Massachusetts[E]`, `Puerto Rico (US Territory)`, bynavne i mange stater). `Dimension City` har fået beregnede kolonner `Map State` ("Georgia, United States") og `Map City` ("City, State, United States"), testet mod live-data (37.941 unikke steder = by+stat). Kortet bruger nu `Map State` › `Map City`. **Kræver deploy af `WWI_Tabular`** før kortet virker; derefter skal kortet kontrolleres (Alaska, Georgia, Puerto Rico).
- **10/12-2026 (rapporttekst indsat):** al tekst fra `Rapport\Rapport_tekst_til_indsaettelse.md` er indsat i Google Docs (kap. 2–10 og bilag A og B, nyt 7.1). Alle `[PLANNED FIGURE]`-markører er erstattet af figurtekster plus `[SCREENSHOT x.x – …]`-linjer (kursiv) med vejledning til program, model og side. Skærmbillederne mangler (brugeren indsætter dem). Den automatiske indholdsfortegnelse blev forurenet af en søg-og-erstat og **skal opdateres i Google Docs** (klik i indholdsfortegnelsen → opdater-ikonet). Kap. 4 (Power BI Import-model) er stadig ikke lavet; `[Name]` og studienummer på forsiden mangler.
- **10/12-2026 (Import-model, kap. 4):** `PowerBI\WWI_StarSchema_Import.pbip` er bygget som selvstændig, lille Import-model (Fact Sale + 5 dimensioner fra `WideWorldImportersDW`, 6 relationer, datotabel, beregnet kolonne `Price Band`, 5 measures, 1 rapportside). Data indlæst og kontrolleret (228.265 linjer, net sales 172.261.341,20, profit 85.729.180,90, 70.510 fakturaer). **Projektfilen indeholder ikke data:** åbn filen og klik **Refresh**, og gem evt. som `.pbix` (File → Save as) til aflevering. Kap. 4 er skrevet i rapporten; figur 4.1 (Model view) og 4.2 mangler skærmbilleder.
- SQL Server bruger et lokalt betroet certifikat, og Visual Studio-importen virker. Backups af begge SQL-databaser er verificeret med `RESTORE VERIFYONLY`; dette er ikke en fuld gendannelsestest. Certifikat og TCP-forbehold fremgår af §3.10.

**Start her næste gang**
1. Åbn solutionen og kontrollér, at SQL Server og Analysis Services kører. Lad den eksisterende certifikatopsætning være, medmindre der opstår en konkret fejl.
2. ~~Deploy KPI'er og `Time Calculation`~~ **Gjort og verificeret 9/12** (se status ovenfor). Tag screenshots af modellen med KPI'er og calculation group til rapporten, når du alligevel tager figurer.
3. Afklar valutaen (`kr.` er uafklaret), og tag derefter screenshots af den deployede model til rapporten.
4. **Verificér Power BI-rapporten** (`PowerBI\WWI_Tabular_Live.pbip`, åbnes i Power BI Desktop): tjek alle fire sider, klik gennem hierarkierne (drill-down), slicer og krydsfiltrering, og ret layout efter smag. Tag derefter screenshots af siderne til rapporten (kapitel 8). Ordremodellen (R7) kræver en egen rapport mod `WWI_Transactional`. Excel (diagram, slicere, KPI-/calc-group-ark) blokerer ikke.
5. Afklar derefter den lille Power BI Import-model (kapitel 4), partitions og eventuel RANKX-measure til top-kunder ud fra tid og opgavekrav. De er ikke implementeret og skal ikke beskrives som færdige.
6. Færdiggør rapportens manglende afsnit: kapitel 8 (Power BI), 9.3 (AI-refleksion), 10 (konklusion), bilag A/B og de planlagte figurer. Kontrollér tal og indholdsfortegnelse, og eksportér til PDF før aflevering (fredag 18/12).

Git-ændringer er ikke committet; brugeren håndterer Git manuelt.

---

## Mappestruktur (alt åbnes herfra)
```
BUI_EXAMPROJECT/
├─ PROJEKTPLAN.md
├─ Documents/                     kravspec, slides, eksempelprojekt
├─ TabularModel/
│  ├─ WWI_Tabular.slnx            ← åbn denne i Visual Studio
│  ├─ WWI_Tabular/                Model.bim, WWI_Tabular.smproj (deploy-DB = WideWorldImportersTabular)
│  └─ WWI_Transactional/          separat projekt (deploy-DB = WWI_Transactional)
├─ PowerBI/                       planlagte Power BI-filer
├─ Excel/                         WWI_Sales_Analysis.xlsx (påbegyndt)
├─ Rapport/
│  └─ img/                        screenshots til rapporten
└─ AI-log/                        prompts, chat-eksporter, screenshots (krav 6)
```
- Den aktive rapport skrives i Google Docs, som angivet ovenfor. Excel-arbejdsbogen findes lokalt; Power BI-filerne er fortsat planlagte.
- VS-projektet er kopieret fra `source\repos\TabularKapitel8` (uden `bin/obj/.vs`) og omdøbt til `WWI_Tabular`. Originalen er urørt og kan slettes, når du har bekræftet, at den nye virker.
- Modellen er **deployet som `WideWorldImportersTabular`** (1/12-2026) og verificeret: 228.265 salgsrækker, Net Sales = 172.261.341,20. Den gamle DB `TabularKapitel8` ligger stadig på serveren og kan slettes i SSMS.

---

## 0. Historisk status og fund (verificeret 1/12-2026 via Power BI MCP)

Tabellen er en historisk baseline; brug den aktuelle status ovenfor, ikke tabellens gamle handlingspunkter.

| Emne | Forventet | Faktisk på `localhost\TABULAR` | Handling |
|---|---|---|---|
| Deployet database | `WideWorldImportersTabular` | **Findes ikke.** Modellen ligger som **`TabularKapitel8`** | Beslut navn (se 0.1) |
| VS-projekt | `tabularproject` | Den rigtige model ligger i `source\repos\TabularKapitel8\TabularKapitel8\Model.bim`. Workspace-DB'en `Tabularproject_…` er **tom** (0 tabeller), og `TabularProject1\Model.bim` er tom (249 bytes) | Arbejd videre i `TabularKapitel8`-projektet |
| Stjerneskema | Fact Sale + 4 dim. | ✅ `Fact Sale` (228.265 rækker), `Dimension City/Customer/Date/Stock Item` | – |
| Relationer | 1:* | ✅ 4 aktive + 2 **inaktive** (`Delivery Date Key`→Date, `Bill To Customer Key`→Customer) | Bruges til `USERELATIONSHIP` |
| Date Table markeret | Ja | ❌ **Ikke markeret** i `Model.bim` (ingen `dataCategory: Time`) | Ret (Fase 1) |
| Surrogatnøgler skjult | Ja | ⚠️ Kun FK'er i faktatabellen er skjult. `Bill To Customer Key`, `Delivery Date Key`, `Salesperson Key`, `Sale Key`, `Lineage Key` og alle nøgler/`Valid From/To` i dimensionerne er synlige | Ret (Fase 1) |
| Measures | – | 9 stk. findes allerede (se 3.1) | Udbyg |
| Hierarkier / KPI'er / Calc. groups / Partitions | – | ❌ Ingen | Tilføj |
| Compatibility level | – | 1500 (understøtter calculation groups) | – |
| MCP-forbindelse | `localhost\TABULAR` | MCP afviser hostnavnet `lenovo-mg`; **`localhost\TABULAR` virker** | Brug `localhost\TABULAR` i MCP (eller sæt env-var `PBI_MODELING_MCP_ALLOWED_CONNECTION_HOSTS=lenovo-mg` og genstart MCP) |

### 0.1 Beslutning: databasenavn ✅
- Besluttet og udført: salgsprojektets deploy-database er sat til `WideWorldImportersTabular`, og modellen er deployet og processeret.

### 0.1a Opdatering 5/12-2026
- `Dimension Date[Date]` er markeret som datonøgle. `Total Quantity`, `Invoice Count` og `Avg Sales per Invoice` er tilføjet og deployet.
- `Dimension Employee` er tilføjet via den eksisterende datakilde, processeret med 213 rækker og deployet med en aktiv én-til-mange-relation fra `Employee Key` til `Fact Sale[Salesperson Key]`.
- DAX-kontrol efter deploy: 228.265 salgslinjer og net sales 172.261.341,20. For Archer Lamble stemmer 23.331 salgslinjer og 17.944.098,45 i net sales med SQL.
- `Salesperson Share %` er deployet og testet mod SQL for to sælgere med kalenderåret 2015 som filter; totalen omfatter alle medarbejdere inden for årets filter.
- `Geography`-hierarkiet er gemt og deployet med niveauerne `Sales Territory` → `State Province` → `City`; rækkefølgen er kontrolleret i serverens modelmetadata. Drill-down i Power BI er endnu ikke testet.
- `Calendar`-hierarkiet er deployet med `Calendar Year` → `Quarter` → `Month` → `Date`. `Quarter` er en beregnet kolonne, `Month` sorteres efter `Calendar Month Number`, og serverens metadata samt alle 12 måneders kvartaler er kontrolleret. Drill-down i Power BI er endnu ikke testet.
- `Customer Hierarchy` er deployet med `Buying Group` → `Customer`, og rækkefølgen er kontrolleret i serverens metadata. Drill-down er endnu ikke testet.
- `Product` er deployet med `Price Band` → `Color` → `Stock Item`. Rækkefølgen og prisgruppernes intervaller er kontrolleret på serveren; én `Unknown`-række med pris 0 er særskilt grupperet. Drill-down er endnu ikke testet.
- `Last Sale Date`, `Sales Comparable`, `Sales PY Comparable` og `YoY Growth % (Comparable)` er deployet. Sammenligningen udelader 29. februar efter brugerens valg. For 2016 er de sammenlignelige beløb 22.373.755,00 mod 22.679.145,45 i 2015: −1,35 %. Beløbene er kontrolleret mod SQL, også med Southeast-filter og ikke-sammenhængende månedsvalg.
- `Customer Type` og seks measures til kendte/ukendte kunder og sammenlignelig salgsændring er deployet. SQL bekræfter 143.968 kendte salgslinjer og 84.297 ukendte; de respektive salgsbeløb er 108.732.645,50 og 63.528.695,70. Salgsændringen i 2016 er −305.390,45 og stemmer med summen af territoriernes bidrag. `Unknown Sales Lines` er formateret som heltal; beløbsmeasures beholder `kr.` indtil valutaen er afklaret.
- Ny import via Get Data fejlede tidligere med en certifikatfejl; den eksisterende datakilde blev genbrugt. Se §3.10 for den senere certifikatløsning. Valutasymbol for salgsbeløb er fortsat uafklaret.

### 0.2 Data-indsigter der styrer designet
- Data dækker **1/1-2013 → 31/5-2016** (Date-dimensionen går til 31/12-2016). Almindelig YoY giver ca. **−58 %** for 2016. Samme kalenderdage i januar–maj, uden 29. februar, giver derimod **−1,35 %**. Medtages skuddagen, er den rå sammenligning ca. −0,2 %; det er ikke den valgte measure-definition.
- Profitmargin er meget stabil: **≈ 49,7–49,9 %** pr. år. Historisk vækst: **+9,2 % (2014)**, **+8,1 % (2015)** → realistisk KPI-mål = **+8 %**.
- **Ca. 37 % af salgslinjerne (84.297 rækker, 63,5 mio.) har kunden "Unknown"** (Customer Key 0). Alle kendte kunder tilhører enten *Tailspin Toys* eller *Wingtip Toys* (Category = Novelty Shop). → Datakvalitets-pointe + filter i visuals.
- Chiller-varer sælges kun i 2016 (≈ 5 % af salget).
- 9 Sales Territories (inkl. "External" og "N/A"); kun USA. Brand har kun 2 værdier → ikke egnet som hierarkiniveau.
- Gennemsnitlig leveringstid er 1 dag → leveringsanalyse er uinteressant; drop den som hovedanalyse.

---

## 1. Scope

### 1.1 Kravspecifikationen (v3) – hvad *skal* med
Projektet skal indeholde noget fra hver lektion:
1. Business requirement definition process
2. Den dimensionelle model og Power BI
3. Tabular modelling + DAX (dimensional **og transactional**)
4. Excel-visualiseringer af tabular-modellen (Pivot table)
5. Power BI-visualiseringer af tabular-modellen
6. Eksempler på brug af AI i BI-projektet + refleksioner

Rapport: forside (projektnavn, kursus, navn + studienr., dato), del 1 = forretningskrav/analyser/fakta/dimensioner/data mart-skema, del 2 = emner (kort teori → implementering med screenshots/kode). **Max 40 sider.** Til eksamen: PDF, VS-projekt, PBI-fil(er), AI-logs klar på computeren.

### 1.2 Hvad vi tager med fra eksempelprojektet (S20)
| Fra eksemplet | Vores version |
|---|---|
| Ikke-funktionelle krav + tabel: business process → analytics → facts → dimensions | Ja, men skrevet ud fra roller (CEO, Sales Manager, …) og koblet til konkrete measures/visuals (sporbarhed) |
| Stjerneskema (Sale) | Ja – `Fact.Sale` + City, Customer, Date, Stock Item (+ evt. Employee) |
| Power BI: slicers, bubble map, gauge, pie/donut, scatter | Ja – på tabular-modellen via Live Connection |
| "Override context" (% af total med `ALL`) | Ja |
| Time analytics (YTD, samme periode sidste år, vækst med VAR) | Ja + rullende 12 mdr., sammenlignelig YoY, calc group |
| Hierarkier (Date, City, Stock Item) | Ja – i tabular-modellen |
| KPI (status/trend) | Ja – som tabular-KPI (ikke MDX) |
| Partitions (før/efter et år) | Ja – 2 partitions på `Fact Sale` |
| `RELATED` / `LOOKUPVALUE` kolonner | Ja |
| Roles (sikkerhed) | *Nice-to-have* (1 simpel rolle) |

### 1.3 Hvad vi aktivt fravælger (solo-afgrænsning)
| Fravalgt | Begrundelse |
|---|---|
| Multidimensionel kube / MDX / SSDT-cube | Ikke i v3-kravene; tabular er kursets fokus. Nævnes kun teoretisk (tabular vs. multidimensional) |
| SSRS (paginated/mobile reports, web portal KPI'er) | Ikke i v3-kravene |
| SSIS / egen ETL og eget data mart i SSMS | `WideWorldImportersDW` er allerede et DW – vi bruger det direkte og dokumenterer datamart-skemaet |
| Yderligere DW-faktatabeller | Sale er obligatorisk. Ordreanalyse er implementeret i et separat transaktionelt tabular-projekt |
| Perspectives, translations, avanceret RLS, incremental refresh | Overkill for én person |
| Fabric / Copilot i Power BI Service | Ikke gratis; vi bruger VS Code + GitHub Copilot + Power BI MCP (kursets "free setup") |

### 1.4 Dimensionel og transaktionel tabular
Opgaven nævner “Tabular modelling + DAX (dimensional and transactional)” ([projektbeskrivelsen](./Documents/Project_description_v3.pdf), s. 5), men angiver ikke udtrykkeligt et obligatorisk antal projekter eller modeller. Kursusbogen, kapitel 7, s. 229–230 og 262–264 (PDF s. 238–239 og 271–273), viser en separat tabular-model på `WideWorldImporters`. Den separate ordremodel er gemt i samme solution, deployet og testet mod SQL.

`Fact.Sale` er obligatorisk; ordre- og transaktionsanalyse er valgfrit ifølge projektbeskrivelsen s. 4–5. OLTP-importen lykkedes efter lokal certifikatopsætning.

---

## 2. Forretningskrav (del 1 af rapporten)

### 2.1 Ikke-funktionelle krav (fra opgaven)
- NFR1: Se, analysere og overvåge salgsinformation med drill-down.
- NFR2: Multidimensionel analyse på salg (og evt. ordrer/transaktioner).
- NFR3: Hurtig navigation i data, så brugeren opdager nye "areas of concern".

### 2.2 Forretningsspørgsmål → measures → visuals (sporbarhedsmatrix)
| ID | Rolle | Spørgsmål | Measures / felter | Hvor |
|---|---|---|---|---|
| R1 | CEO | Hvordan udvikler omsætning og profit sig over tid – og når vi vækstmålet? | Total Net Sales, Total Profit, YoY Growth % (Comparable), Sales KPI | PBI side 1, Excel |
| R2 | Finance Manager | Er profitmarginen stabil, og hvor ligger den under målet? | Profit Margin %, Margin KPI, Profit YTD | PBI side 1 + 3 |
| R3 | Sales Manager | Hvilke salgsområder/stater driver salget, og hvor stor er deres andel? | Regional Sales Share %, Geography-hierarki | PBI side 2 |
| R4 | Sales Manager | Hvilke sælgere bidrager mest? *(kræver Dimension Employee)* | Salesperson Share % | PBI side 2 (valgfri) |
| R5 | Marketing / Produkt | Hvilke varer, prisbånd og farver giver mest profit? Hvor stor er chiller-andelen? | Total Profit, Price Band, Chiller Sales Share % | PBI side 3 |
| R6 | Marketing | Hvordan fordeler salget sig på buying groups og "Unknown"-kunder? Hvem er topkunderne? | Sales Known Customers, Customer Rank, Customer Type | PBI side 4 |
| R7 | Order Manager | Hvor godt opfylder vi ordrer, og hvor mange backorders har vi? | Picking Rate, Backorder Orders | Separat ordremodel; visning ikke lavet |

### 2.3 Bus matrix (til rapporten)
| Business process | Date | Customer | City | Stock Item | Employee |
|---|---|---|---|---|---|
| Sale (`Fact.Sale`, grain = én fakturalinje) | ✔ (Invoice/Delivery) | ✔ (Customer/Bill To) | ✔ | ✔ | ✔ (Salesperson) |
| Order (OLTP: `Sales.Orders`/`OrderLines`) | ✔ | ✔ | – | ✔ | – |

---

## 3. Tabular-model – tjekliste (Visual Studio 2022, `Model.bim`)

> **Arbejdsgang:** Åbn `TabularModel\WWI_Tabular.slnx` → åbn `Model.bim` → udfør punkterne → **Build → Deploy** → test i Excel/PBI.
> **Measures** indtastes i measure grid (under faktatabellen) i formatet `Navn:=udtryk`.
> **Kalkulerede kolonner:** vælg tabellen → *Add Column* → skriv `=udtryk` i formellinjen → omdøb kolonnen.
> Afsnittene nedenfor blander implementerede og planlagte DAX-udtryk. Se statusnoterne og den deployede model før et udtryk beskrives som implementeret.
> Anbefaling: læg measures i *Display Folders*: `1 Base`, `2 Calculate`, `3 Time Intelligence`, `4 KPI`.

### 3.1 Eksisterende measures (behold)
`Total Net Sales`, `Total Profit`, `Profit Margin %`, `Chiller Sales`, `Chiller Sales Share %`, `Sales Prior Year`, `YoY Sales Growth %`, `Sales YTD`, `Regional Sales Share %`.

### 3.2 Fase 1 – Rettelser/oprydning (≈ 1 time)
- [x] **Markér Date Table:** `Dimension Date[Date]` er markeret som datonøgle.
- [ ] **Sort by Column:** `Dimension Date[Month]` og `[Short Month]` → *Sort By Column* = `Calendar Month Number`.
- [ ] **Skjul tekniske kolonner** (højreklik → *Hide from Client Tools*):
  - `Fact Sale`: `Sale Key`, `Bill To Customer Key`, `Delivery Date Key`, `Salesperson Key`, `Lineage Key`
  - `Dimension City`: `City Key`, `WWI City ID`, `Valid From`, `Valid To`, `Lineage Key`
  - `Dimension Customer`: `Customer Key`, `WWI Customer ID`, `Valid From`, `Valid To`, `Lineage Key`
  - `Dimension Stock Item`: `Stock Item Key`, `WWI Stock Item ID`, `Valid From`, `Valid To`, `Lineage Key`
- [ ] **Valuta:** WWI er en amerikansk virksomhed → skift formatet på beløbs-measures fra `kr.` til **Currency, $ English (United States)**, 0 decimaler.
- [ ] **Blanke i stedet for 0:** ret 0-fallback'et i eksisterende procent-measures, så tomme perioder ikke vises som 0 % (ellers giver calc group'en −100 % for måneder uden data):
```dax
Profit Margin %:=DIVIDE([Total Profit], [Total Net Sales])
Chiller Sales Share %:=DIVIDE([Chiller Sales], [Total Net Sales])
Regional Sales Share %:=DIVIDE([Total Net Sales], CALCULATE([Total Net Sales], ALL('Dimension City')))
```

### 3.3 Fase 2 – Kalkulerede kolonner (row context, `RELATED`, `LOOKUPVALUE`, `SWITCH`)
| Tabel | Kolonnenavn | Udtryk |
|---|---|---|
| Dimension Date | `Quarter` | `="Q" & QUARTER('Dimension Date'[Date])` |
| Dimension Date | `Year Month` | `=FORMAT('Dimension Date'[Date], "YYYY-MM")` |
| Dimension Stock Item | `Price Band` | se nedenfor |
| Dimension Customer | `Customer Type` | `=IF('Dimension Customer'[Customer Key] = 0, "Unknown", "Known")` |
| Fact Sale | `Sales Territory` | `=RELATED('Dimension City'[Sales Territory])` *(RELATED – aktiv relation)* |
| Fact Sale | `Bill To Customer Name` | `=LOOKUPVALUE('Dimension Customer'[Customer], 'Dimension Customer'[Customer Key], 'Fact Sale'[Bill To Customer Key])` *(LOOKUPVALUE – relationen er inaktiv, så RELATED virker ikke)* |
| Fact Sale | `Line Profit Margin` | `=DIVIDE('Fact Sale'[Profit], 'Fact Sale'[Total Excluding Tax])` |

```dax
=SWITCH(
    TRUE(),
    ISBLANK('Dimension Stock Item'[Unit Price]) || 'Dimension Stock Item'[Unit Price] <= 0, "0 Unknown / non-positive",
    'Dimension Stock Item'[Unit Price] < 10,  "1 Low (<10)",
    'Dimension Stock Item'[Unit Price] < 50,  "2 Medium (10 to <50)",
    'Dimension Stock Item'[Unit Price] < 200, "3 High (50 to <200)",
    "4 Premium (200+)"
)
```
`Price Band` bygger på produktdimensionens `Unit Price`, ikke nødvendigvis den faktiske salgspris på faktalinjen.
Rapportpointe: kolonner beregnes ved processering og gemmes i hukommelsen; measures beregnes on-the-fly.

### 3.4 Fase 2 – Hierarkier (Diagram view → højreklik tabel → *Create Hierarchy*)
- [x] `Dimension Date` → **Calendar**: `Calendar Year` › `Quarter` › `Month` › `Date`
- [x] `Dimension City` → **Geography**: `Sales Territory` › `State Province` › `City`
- [x] `Dimension Customer` → **Customer Hierarchy**: `Buying Group` › `Customer`
- [x] `Dimension Stock Item` → **Product**: `Price Band` › `Color` › `Stock Item`

### 3.5 Fase 3 – Basis-measures (aggregering + iterator)
```dax
Total Sales Incl Tax:=SUM('Fact Sale'[Total Including Tax])
Total Quantity:=SUM('Fact Sale'[Quantity])
Invoice Count:=DISTINCTCOUNT('Fact Sale'[WWI Invoice ID])
Avg Sales per Invoice:=DIVIDE([Total Net Sales], [Invoice Count])
Gross Sales (SUMX):=SUMX('Fact Sale', 'Fact Sale'[Quantity] * 'Fact Sale'[Unit Price])
Customer Count:=CALCULATE(DISTINCTCOUNT('Fact Sale'[Customer Key]), 'Dimension Customer'[Customer Key] <> 0)
```
(`Gross Sales (SUMX)` = `Total Net Sales` – godt eksempel på iterator vs. SUM og på at kontrollere en beregning mod en kendt kilde.)

### 3.6 Fase 3 – `CALCULATE`, filterkontekst og relationer
```dax
Sales Known Customers:=CALCULATE([Total Net Sales], KEEPFILTERS('Dimension Customer'[Customer Key] <> 0))
Sales Tailspin Toys:=CALCULATE([Total Net Sales], 'Dimension Customer'[Buying Group] = "Tailspin Toys")
Sales Share of Total %:=DIVIDE([Total Net Sales], CALCULATE([Total Net Sales], ALL('Fact Sale')))
Sales Share of Selection %:=DIVIDE([Total Net Sales], CALCULATE([Total Net Sales], ALLSELECTED()))
Sales by Delivery Date:=CALCULATE([Total Net Sales], USERELATIONSHIP('Fact Sale'[Delivery Date Key], 'Dimension Date'[Date]))
Sales by Bill To Customer:=CALCULATE([Total Net Sales], USERELATIONSHIP('Fact Sale'[Bill To Customer Key], 'Dimension Customer'[Customer Key]))
Undelivered Lines:=CALCULATE(COUNTROWS('Fact Sale'), ISBLANK('Fact Sale'[Delivery Date Key]))
Customer Rank:=IF(HASONEVALUE('Dimension Customer'[Customer]), RANKX(ALLSELECTED('Dimension Customer'[Customer]), [Total Net Sales]))
```
Bemærk: "Unknown" bliver rang 1 → filtrér `Customer Type = "Known"` i topkunde-visuals.

Deployede kundemeasures og `Sales Change Comparable` findes i [Model.bim](./TabularModel/WWI_Tabular/Model.bim). Andelen af ukendte salgslinjer og andelen af net sales har forskellige nævnere; begge beregnes inden for den aktuelle filterkontekst. Den sammenlignelige salgsændring medtager positive og negative bidrag, også når én af perioderne er blank.

### 3.7 Fase 3 – Time Intelligence
```dax
Last Sale Date:=CALCULATE(MAX('Fact Sale'[Invoice Date Key]), REMOVEFILTERS())
Sales QTD:=TOTALQTD([Total Net Sales], 'Dimension Date'[Date])
Sales MTD:=TOTALMTD([Total Net Sales], 'Dimension Date'[Date])
Profit YTD:=TOTALYTD([Total Profit], 'Dimension Date'[Date])
Sales Previous Year (PREVIOUSYEAR):=CALCULATE([Total Net Sales], PREVIOUSYEAR('Dimension Date'[Date]))
Sales Previous Month:=CALCULATE([Total Net Sales], PREVIOUSMONTH('Dimension Date'[Date]))
MoM Growth %:=VAR PM = [Sales Previous Month] RETURN IF(NOT ISBLANK(PM), DIVIDE([Total Net Sales] - PM, PM))
```
Sammenlignelige perioder er implementeret i [Model.bim](./TabularModel/WWI_Tabular/Model.bim): `Sales Comparable`, `Sales PY Comparable` og `YoY Growth % (Comparable)`. De bevarer ikke-datofiltre, fjerner datoer efter den fælles sidste salgsdato, udelader 29. februar og medtager kun datoer, der findes i kalenderen året før. `Last Sale Date` ignorerer almindelige rapportfiltre, men ikke sikkerhedsfiltre.

2013 har ingen sammenlignelig periode i kalenderen og giver blank. Et total uden årsfilter sammenligner derfor summen af 2014–2016 med deres tilsvarende perioder året før, ikke hele datasættet med hele foregående år. Et enkelt 29. februar eller juni 2016 giver blank; ikke-sammenhængende datovalg er understøttet. Et område uden salg giver ikke automatisk en vækst på 0 %.

Følgende er **planlagte, endnu ikke validerede** measures; `Sales PY YTD` bruger ikke nødvendigvis den valgte skuddagspolitik:
```dax
Sales PY YTD:=
VAR LastSaleDate = [Last Sale Date]
VAR YtdDates = FILTER(DATESYTD('Dimension Date'[Date]), 'Dimension Date'[Date] <= LastSaleDate)
RETURN CALCULATE([Total Net Sales], SAMEPERIODLASTYEAR(YtdDates))

Sales Rolling 12M:=
VAR LastSaleDate = [Last Sale Date]
VAR FirstVisibleDate = MIN('Dimension Date'[Date])
VAR LastVisibleDate = MIN(MAX('Dimension Date'[Date]), LastSaleDate)
RETURN
    IF(
        NOT ISBLANK(FirstVisibleDate) && FirstVisibleDate <= LastSaleDate,
        CALCULATE([Total Net Sales], DATESINPERIOD('Dimension Date'[Date], LastVisibleDate, -12, MONTH))
    )
```
Testresultater: 2014 = +9,24 %, 2015 = +8,14 %, 2016 naiv = ca. −58,1 % vs. **sammenlignelig = −1,35 %** uden skuddag. For Southeast er 2016 −0,44 %. Tallene for januar–maj 2015 og 2016, Southeast og januar + marts er afstemt mod SQL.

### 3.8 Fase 4 – KPI'er og Calculation Group
**Target-measure:**
```dax
Sales Target:=[Sales PY Comparable] * 1.08
Margin Target:=0.50
```
- [x] **KPI 1 – Sales KPI** (9/12-2026, deployet og verificeret): værdi `Sales Comparable`, mål `Sales PY Comparable × 1.08`, status grøn ≥ 100 %, gul ≥ 90 %, rød < 90 % af målet (ændret fra de oprindelige 95 %).
- [x] **KPI 2 – Margin KPI** (deployet og verificeret): værdi `Profit Margin %`, mål 50 %, grøn ≥ 50 %, gul ≥ 49 %, rød < 49 %.

**Calculation group** (9/12-2026, deployet og verificeret): navn `Time Calculation` med kolonnen `Time Calculation` og otte items: Current, YTD, QTD, Prior Year, YoY, YoY %, Prior Year (Comparable) og YoY % (Comparable). De sammenlignelige items bruger samme datoregler som `Sales PY Comparable`. Den tidligere skitse nedenfor er historisk.
- [x] Calculation items oprettet (se `Model.bim`).

| Item | Expression |
|---|---|
| Current (0) | `SELECTEDMEASURE()` |
| YTD (1) | `CALCULATE(SELECTEDMEASURE(), DATESYTD('Dimension Date'[Date]))` |
| QTD (2) | `CALCULATE(SELECTEDMEASURE(), DATESQTD('Dimension Date'[Date]))` |
| PY (3) | `CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR('Dimension Date'[Date]))` |
| YoY (4) | se nedenfor |
| YoY % (5) | se nedenfor + **Format String Expression** = `"0.0%"` |

```dax
-- YoY
VAR Cur = SELECTEDMEASURE()
VAR PY = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR('Dimension Date'[Date]))
RETURN IF(NOT ISBLANK(Cur) && NOT ISBLANK(PY), Cur - PY)

-- YoY %
VAR Cur = SELECTEDMEASURE()
VAR PY = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR('Dimension Date'[Date]))
RETURN IF(NOT ISBLANK(Cur) && NOT ISBLANK(PY), DIVIDE(Cur - PY, PY))
```
⚠️ Når en calculation group tilføjes, sætter VS `DiscourageImplicitMeasures = true` → numeriske kolonner kan ikke længere trækkes direkte ind som auto-sum i Excel/PBI. Derfor skal alle analyser bruge eksplicitte measures (det gør vi). God eksamenspointe.

### 3.9 Fase 4 – Partitions, (valgfri) rolle og (valgfri) Employee-dimension
- [ ] **Partitions** (*Extensions → Table → Partitions…* på `Fact Sale`): kopiér den eksisterende partition, så der er to:
  - `Sale 2013-2014`:
    ```m
    let
        Source = #"SQL/localhost\TABULAR;WideWorldImportersDW",
        Fact_Sale = Source{[Schema="Fact",Item="Sale"]}[Data],
        Filtered = Table.SelectRows(Fact_Sale, each [Invoice Date Key] < #date(2015, 1, 1))
    in
        Filtered
    ```
  - `Sale 2015-2016`: samme, men `each [Invoice Date Key] >= #date(2015, 1, 1)`
  - Slet den oprindelige partition, *Process Table*, og kontroller at `COUNTROWS('Fact Sale')` stadig = **228.265**.
- [ ] *(Nice-to-have)* **Rolle** `Southeast Sales Manager` (Read) med row filter på `Dimension City`: `='Dimension City'[Sales Territory] = "Southeast"`. Test via *Analyze in Excel* → *Role*.
- [x] *(Giver R4)* **Dimension Employee:** `Dimension.Employee` er tilføjet til modeldefinitionen med den eksisterende datakilde og relation `Fact Sale[Salesperson Key]` → `Dimension Employee[Employee Key]`. Nøglerne i medarbejderdimensionen er skjult.
- [x] Implementér og validér measure:
  ```dax
  Salesperson Share %:=DIVIDE([Total Net Sales], CALCULATE([Total Net Sales], ALL('Dimension Employee')))
  ```
  *(Valideret mod SQL for to sælgere i 2015.)*

### 3.10 Transaktionelle data – separat projekt
- [x] `WWI_Transactional` er oprettet med compatibility level 1500 og deployet til `LENOVO-MG\TABULAR` / `WWI_Transactional`. Den dimensionelle salgsmodel er fortsat deployet separat.
- [x] Importér `Sales.Orders`, `Sales.OrderLines`, `Sales.Customers` og `Warehouse.StockItems`. Alle kildekolonner blev importeret; relationerne Customer→Orders, Orders→OrderLines og StockItems→OrderLines er oprettet.
- [x] Opret og test `Total Orders`, `Backorder Orders`, `Order Lines`, `Ordered Quantity`, `Picked Quantity`, `Picking Rate` og `Orders by Product`. `Orders by Product` bruger ordrelinjer og reagerer på produktfiltre, mens `Total Orders` bruger ordrehoveder.
- [x] Ret visningsformatet for `Total Orders` og `Backorder Orders` fra valuta til heltal og deploy igen; serverens format er kontrolleret.
- Det lokale SQL-certifikat er eksplicit betroet og anvendes af SQL Server; en krypteret forbindelse med certifikatkontrol og importen fra Visual Studio er testet. En særskilt TCP-test lykkedes ikke; testen af SQL-forbindelsen brugte shared memory. Certifikatet udløber 5/12-2027. Nye SQL-backups af begge kildedatabaser er kontrolleret med `RESTORE VERIFYONLY`, ikke en fuld gendannelsestest.
- SQL-kontrol uden filtre: 73.595 ordrer, 231.412 ordrelinjer, 9.310.904 bestilte enheder, 8.950.628 plukkede enheder, picking rate 96,13 % og 7.538 ordrer med `BackorderOrderID`. For 2015: 23.329 ordrer, 2.873.250 bestilte, 2.726.528 plukkede, picking rate 94,89 % og 2.488 backorders.
- `Picking Rate %` handler om plukning fra lager, ikke dokumenteret levering. `BackorderOrderID` betyder ifølge SQL-kildens kolonnebeskrivelse, at ordren selv er en restordre og peger på den oprindelige ordre. Restordrer kan gentage mængder fra tidligere ordrer; hverken ordremængde eller ordreværdi må ukritisk fremstilles som faktureret salg.
- DAX stemmer med SQL uden filtre og for 2015. Produktfiltre er kontrolleret mod SQL for chiller- og ikke-chiller-varer. Den eksisterende salgsmodel returnerer fortsat 228.265 salgslinjer, net sales 172.261.341,20 og profit 85.729.180,90.
- Rapportpointe: sammenlign de operationelle kildetabeller og deres relationer med den eksisterende DW-baserede salgsmodel.

### 3.11 Definition of Done for modellen
- [ ] Deploy uden fejl; `Process Full` OK.
- [ ] Alle measures giver samme tal som kontrol-SQL i SSMS for ét år (fx 2015: Net Sales = 53.991.490,45, Profit = 26.957.600,65).
- [ ] Testet i Excel PivotTable med Calendar-hierarki og calc group.
- [ ] Screenshots taget løbende til rapporten (`Rapport/img/`).

---

## 4. Excel (Pivot) – plan
- [x] Arbejdsbog gemt som `Excel\WWI_Sales_Analysis.xlsx`; PivotTable bruger Geography i rækker, Calendar Year i kolonner og Total Net Sales, Total Profit samt Profit Margin % som værdier. Total Net Sales = 172.261.341,20. Arkfanen hedder `Sales by Territory`.
- [x] PivotTable-screenshot gemt i `Rapport\img\sales-by-territory-pivot.png`.
- [x] PivotTable-screenshot indsat i Google Docs-rapporten.
- [x] PivotTable bruger workspace-databasen for `WWI_Tabular` (`TabularKapitel8_Marcus Lykkegaard_…`), som indeholder den aktuelle model; totalerne er kontrolleret.
- [ ] Afklar beløbsvalutaen; Excel viser aktuelt `kr.`.
- [ ] Tilføj et passende diagram og slicer(e) til geografianalysen; hold marginprocent adskilt fra beløbsskalaen.
- [ ] **Ark 1 "Salg over tid":** PivotTable rækker = Calendar-hierarki, værdier = Total Net Sales, Profit Margin %, YoY Growth % (Comparable); PivotChart (søjle + linje); **Timeline** på Date; slicer på Sales Territory.
- [ ] **Ark 2 "Calc group":** rækker = Customer Hierarchy, kolonner = `Time Calculation` (Current/YTD/PY/YoY %), værdi = Total Net Sales.
- [ ] **Ark 3 "KPI":** vis Sales KPI og Margin KPI (Value/Goal/Status) pr. år/kvartal.
- [x] Ordredelen i Excel (10/12-2026): fanen `Order fulfilment` i `Excel\WWI_Sales_Analysis.xlsx` har fire PivotTables og et PivotChart mod `WWI_Transactional` (samlet, chiller/tørvarer, top 10 produkter efter bestilt mængde, diagramdata). Tallene stemmer med kontroltallene (73.595 ordrer, 7.538 backorders, 231.412 linjer, 9.310.904/8.950.628 enheder, 96,13 %). Dækker R7 uden en ekstra Power BI-rapport. Ingen slicer (pivoterne har separate caches). Sikkerhedskopi af filen før ændringen ligger i sessionsmappen.
- [ ] Lille "Excel dashboard": slicers forbundet til flere pivots (*Report Connections*), skjul feltknapper.

---

## 5. Power BI – plan

### 5.1 To filer (dækker to lektioner)
| Fil | Forbindelse | Formål (krav) | Omfang |
|---|---|---|---|
| `PowerBI/WWI_StarSchema_Import.pbix` | **Import** direkte fra `WideWorldImportersDW` (SQL) | "Dimensional model and Power BI": relationer bygget i PBI, en kalkuleret kolonne + et par measures i PBI | 1–2 sider (lille) |
| `PowerBI/WWI_Tabular_Live.pbip` | **Live Connection** til tabular-modellen | "Power BI visualizations of a tabular model" – hoveddashboardet | 5 synlige sider; ekstra drillthrough/tooltip er valgfrit |

Eksamenspointe: med Live Connection kan man **kun lave report-level measures** i PBI – ikke kalkulerede kolonner, relationer eller Power Query. Derfor findes Import-filen til at vise PBI-modellering.

### 5.2 Opsætningsguide – Power BI Desktop Live Connection
1. Power BI Desktop → *Get data → Analysis Services*.
2. Server: `localhost\TABULAR` · Database: `WideWorldImportersTabular` · vælg **Connect live** → OK → vælg `Model`.
3. Kontrollér nederst til højre: *"Connected live to the Analysis Services database"*.
4. *File → Options → Preview features*: slå **Power BI Project (.pbip) save option** og **PBIR-format** til → *File → Save as* → `PowerBI/WWI_Tabular_Live.pbip`. (Kursusråd: gem som projektfil, så Copilot kan arbejde med visuals; **skift ikke filnavn undervejs**.)

### 5.3 Hvordan vi bruger AI/MCP (realistisk arbejdsdeling)
- **Power BI MCP (`powerbi-authoring`)** forbinder til `localhost\TABULAR` og bruges til at: læse modellen, **teste/validere DAX** med forespørgsler, finde indsigter til tekst og titler, og dokumentere modellen. (Measures skrives fortsat i VS/`Model.bim` – ændringer direkte på serveren overskrives ved næste deploy.)
- **Visuals:** MCP-serveren arbejder på semantiske modeller, ikke rapportlayout. Du bygger selv rapportens visuals i Power BI Desktop; AI kan hjælpe med konkrete opsætningstrin, DAX-validering og fejlfinding.
- For Import-filen kan MCP forbinde til Desktops lokale instans (*ListLocalInstances*) og oprette measures/relationer direkte.
- Alle prompts/svar logges (se afsnit 7).

### 5.4 Sider og visuals (Live-filen)
**Fortælling:** Hvordan går salget → hvor kommer det fra → hvilke produkter driver det → hvilke kunder kan vi identificere → hvad forklarer udviklingen? Fem synlige sider bygges manuelt i Desktop med Live Connection. En ekstra skjult drillthrough- eller tooltip-side er valgfri; detaljevisning kan også ligge på en af de fem sider.

**Fælles design:** 16:9 og ensartet grid; mørk navy `#101827` som baggrund og lyse flader `#F7F9FC`; blå `#2563EB`, grøn `#087F5B` for positiv udvikling, rød `#C43D3D` for negativ og amber `#B86E00` for advarsler. Brug ikke farve som eneste signal: vis også tegn, labels og værdier. Samme navigation og synkroniserede år-/territory-slicers på alle sider. Én tydelig hovedvisualisering pr. side, læsbare tabeller og plads mellem elementerne. Vis altid valgt periode og enhed.

**Datagrundlag:** Fakturaer går til 31/5-2016. Januar–maj 2015 = 22.679.145,45; 2016 = 22.633.175,55 inklusive 29. februar, ca. −0,2 %. Det deployede sammenlignelige measure udelader skuddagen og viser 22.373.755,00 for 2016, dvs. −1,35 %. Sammenlign ikke hele 2015 med et ufuldstændigt 2016 som om begge var helår. Det nuværende valutaformat `kr.` skal afklares.

#### Side 1 – Executive Pulse
**Spørgsmål:** Hvordan performer salget, og sammenligner vi de rigtige perioder? **Krav:** R1, R2. **Bruger:** CEO/Finance.

- Øverst: cards med `Total Net Sales`, `Total Profit`, `Profit Margin %` og **Comparable YoY %**.
- Stort line chart: dato/måned på X; aktuelt salg og sammenligneligt sidste år på Y. Kalenderhierarki giver drill-down år → kvartal → måned.
- Mindre målvisual: margin mod 50 % som projektvalgt mål, fx bar chart med reference line. Vis sidste fakturadato og en tydelig advarsel ved ufuldstændigt år.
- Matrix: år → måned med salg, profit, margin og sammenlignelig YoY. Års- og territory-slicers filtrerer siden.
- **Tabular:** salg, profit, margin og de sammenlignelige measures er deployet; periodeberegningerne er kontrolleret mod SQL. Kalenderhierarkiets drill-down skal stadig testes.
- **Screenshot:** hele siden med 2016 valgt, sammenlignelig vækst og datoadvarsel synlige.

#### Side 2 – Territory Explorer
**Spørgsmål:** Hvilke områder skaber salg, og hvor skal vi undersøge nærmere? **Krav:** R3 og R4, når sælgere er implementeret. **Bruger:** Sales Manager.

- Azure Maps med stat/by og land som lokation og `Total Net Sales` som boblestørrelse. Geografisk placering og ukendte områder skal kontrolleres; brug bar chart og matrix alene, hvis kortvisualet er blokeret.
- Horisontal territory-leaderboard: `Sales Territory` og `Total Net Sales`.
- Drill-down-matrix: territory → state → city med salg, profit, margin og andel af en tydeligt defineret total.
- Small multiples: måned på X, salg på Y, opdelt pr. territory; klik på et område for at filtrere de øvrige visuals.
- **Tabular:** geografihierarkiet er deployet og kontrolleret i serverens metadata; drill-down og regional andel under forskellige filtre skal stadig testes. Employee-dimension, relation og `Salesperson Share %` er deployet og valideret; sælger-ranking skal stadig laves og testes.
- **Valideret:** Southeast havde ca. 38,27 mio. i net sales for hele datasættet; angiv altid den valgte periode.
- **Screenshot:** vælg én territory, så kort, leaderboard og matrix viser samme filterkontekst.

#### Side 3 – Product Profit Lab
**Spørgsmål:** Hvilke produkter skaber profit, og hvor stor er chiller-nichen? **Krav:** R5. **Bruger:** Marketing/produkt.

- Stort scatter/bubble chart: `Stock Item` som detalje, `Total Net Sales` på X, `Profit Margin %` på Y og `Total Profit` som boblestørrelse. Tooltip: produkt, salg, profit, margin og antal.
- Top 10 bar chart med produkter rangeret efter `Total Profit`.
- 100 % stacked bar med chiller/dry og salg, plus matrix med produkt, farve, antal, salg, profit og margin.
- Slicers for år, farve og chiller; klik på en boble for at filtrere produktmatricen.
- **Tabular:** produkt, farve, `Is Chiller Stock`, salg, profit, margin, chiller-measures, `Total Quantity` og `Price Band` findes.
- **Valideret:** chiller forekommer kun i 2016; chiller-salg er ca. 1,14 mio. ud af 22,63 mio. i 2016, ca. 5,0 %. Vis periode tydeligt.
- **Screenshot:** scatter med valgt vare, Top 10 og 2016-filter.

#### Side 4 – Customer Intelligence & Trust
**Spørgsmål:** Hvad ved vi om kunderne, og hvor stort er det, vi ikke ved? **Krav:** R6. **Bruger:** Marketing Manager.

- Cards: known sales, unknown sales og unknown sales-line %. Angiv altid, om andelen måler **salgslinjer** eller **net sales**.
- Stacked column/area chart med known vs. unknown over tid; Top 10 kendte kunder efter salg med Unknown udelukket; buying-group → customer-matrix med salg, profit og margin.
- Klik på en buying group for at filtrere kundelisten. Valgt kundes trend kan vises på siden, alternativt på en separat drillthrough-side.
- **Tabular:** customer/buying group, `Customer Type`, known/unknown sales, ukendte salgslinjer og andele er deployet og kontrolleret; ranking er valgfri.
- **Valideret:** 84.297 af 228.265 salgslinjer er Unknown, ca. 36,9 %; 63.528.695,70 af 172.261.341,20 i net sales er også ca. 36,9 %. Nævnerne er forskellige selv om procentsatserne ligner hinanden.
- **Screenshot:** known/unknown-linjer og net sales samt topkundeliste uden Unknown.

#### Side 5 – Growth Drivers
**Spørgsmål:** Hvilke områder, kunder og produkter bidrager til ændringen i salget? **Krav:** R1, R3, R5, NFR3.

- Waterfall: `Sales Territory` som kategori og **Sales Change Comparable** som værdi, for at vise positive og negative områdesbidrag.
- Decomposition tree: analysér salg eller sammenlignelig ændring; forklar med territory, buying group, produkt/farve. Brug det til at opdage mulige forklaringer, ikke til at påstå kausalitet.
- Driver-matrix: territory → produkt med aktuelt sammenligneligt salg, sammenligneligt sidste års salg, ændring og ændring %. Vælg 2016, klik et territory-bidrag, og undersøg dimensioner og tal.
- **Tabular:** sammenlignelig aktuel/periode sidste år og difference er deployet og testet. Områdernes bidrag summerer til totalen for 2016; kontrollér også de valgte filtre i visualet. Kald ikke visualet en start-til-slut-bridge, medmindre start- og slutværdier faktisk indgår korrekt.
- **Screenshot:** 2016 vs. samme periode i 2015 med valgt territory, waterfall og udvidet decomposition tree.

**Begrænsning R7:** Den separate ordremodel er implementeret og testet, men har endnu ingen rapportvisning. Picking rate er ikke dokumentation for levering eller en entydigt defineret fill rate. Leveringstid er ikke en erstatning: 227.981 salgslinjer har én dag mellem faktura og levering, 284 mangler leveringsdato (SQL-kontrol 2/12).

**Anbefalet rækkefølge:** 1 → 2 → 3 → 4 → 5. Test measures mod SQL og under flere filterkombinationer, især 2016, før visuals og screenshots færdiggøres. Gem screenshots i `Rapport/img/` og tilføj figurtekst med filtre, periode og verificeret indsigt.

**Dokumentation og inspiration:** [Microsoft: visualvalg](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-overview), [live connection](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-analysis-services-tabular-data), [small multiples](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-small-multiples), [scatter/bubble](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-scatter), [decomposition tree](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-decomposition-tree), [drillthrough](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-drillthrough) og [themes](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-report-themes).

### 5.5 Import-filen (lille)
- Hent `Fact.Sale`, `Dimension.Date`, `Dimension.City`, `Dimension.Customer`, `Dimension.Stock Item` fra SQL (Import).
- Opret relationerne i *Model view* (screenshot af stjerneskemaet = data mart-diagram til rapporten).
- 1 kalkuleret kolonne (fx `Price Band`) + 2–3 measures i PBI, 1 side med et par visuals.
- Rapportpointe: Import vs. Live vs. DirectQuery (hvornår bruges hvad).

---

## 6. Tidsplan (fra 1/12 til aflevering 18/12)
| Periode | Fase | Leverance |
|---|---|---|
| Tir 1/12 – ons 2/12 | 0–1 | DB-navn afklaret, Date table markeret, oprydning, formater |
| Ons 2/12 – fre 4/12 | 2–4 | Kolonner, hierarkier, alle measures, KPI'er, calc group, partitions deployet |
| Lør 5/12 – søn 6/12 | 5 | Transaktionel model + evt. Employee-dimension |
| Man 7/12 – tir 8/12 | Excel | 3 pivot-ark + dashboard |
| Ons 9/12 – lør 12/12 | Power BI | Import-fil + Live-fil (5 sider; drillthrough/tooltip valgfrit) |
| Løbende, færdig 16/12 | Rapport | Afsnit skrives efter hver fase; 16–17/12 korrektur, PDF |
| **Fre 18/12** | Aflevering | PDF på WiseFlow |
| Jan 2027 | Eksamen | Øv eksamensspørgsmål (Exam info A26), demo-gennemløb |

---

## 7. AI-dokumentation (krav 6)
- Gem GitHub Copilot-chatlogs (eksport fra VS Code) + screenshots i `AI-log/` med dato.
- Før en kort log pr. session: *prompt → hvad AI foreslog → hvad jeg validerede/ændrede → refleksion*.
- Allerede nu dokumenterbart: AI fandt via MCP at DB-navnet ikke matchede, at Date table ikke var markeret, at 2016 er et halvt år (misvisende YoY), og at 37 % af salget har ukendt kunde – og alle DAX-measures blev testet mod serveren før brug.
- Refleksionstemaer (Session 10/12): AI som mentor vs. "illusion of understanding", human in the loop, validering (matcher tal en betroet kilde?), sikkerhed (MCP-adgang til lokale filer/servere, host-allowlist), omkostning/tokens, hallucinationer, "AI-ready semantic models" (klare navne, beskrivelser).

---

## 8. Disposition for rapporten (max 40 sider)
| # | Afsnit | Indhold | Sider |
|---|---|---|---|
| – | Forside | Projektnavn, *Business Intelligence (BUI)*, navn + studienr., dato | 1 |
| – | Indholdsfortegnelse | | 1 |
| 1 | Introduktion | WWI-casen, BI-processen, OLTP vs. DW, afgrænsning (solo) | 2 |
| **Del 1** | | | |
| 2 | Forretningskrav | Metode (interview/roller), NFR'er, forretningsspørgsmål R1–R7, business process, bus matrix | 4 |
| 3 | Dimensionel model | Stjerneskema (diagram), grain, fakta (additive measures), dimensioner, SCD (Valid From/To), role-playing date, data mart-skema | 3 |
| **Del 2** | | | |
| 4 | Stjerneskema i Power BI (Import) | Kort teori, relationer i PBI, kalkuleret kolonne, visuals | 2 |
| 5 | Tabular-model (SSAS) | Tabular vs. multidimensional, VertiPaq, Import vs. DirectQuery, datakilde/import, deploy/process, relationer (aktive/inaktive), hierarkier, partitions, (rolle) | 5 |
| 6 | DAX | Row vs. filter context, kalkulerede kolonner (RELATED/LOOKUPVALUE/SWITCH), aggregater & iteratorer, CALCULATE/ALL/ALLSELECTED/USERELATIONSHIP, time intelligence (inkl. sammenlignelig YoY), KPI'er, calculation group; implementeret transaktionel ordremodel | 7 |
| 7 | Excel | Forbindelse, PivotTable/-Chart, hierarkier, slicers/timeline, KPI, calc group | 3 |
| 8 | Power BI på tabular-modellen | Live Connection, sider/visuals pr. krav, interaktivitet, drillthrough/tooltip, storytelling, fund/indsigter | 6 |
| 9 | AI i BI-projektet | Setup (VS Code + Copilot + Power BI MCP), eksempler (prompts/resultater/screenshots), refleksion: fordele/ulemper, do's & don'ts, human in the loop, test/validering | 4 |
| 10 | Konklusion | Opfyldelse af krav, læring, videre arbejde | 1 |
| – | Bilag | Komplet DAX-liste, AI-log-uddrag | – |

Rapporten skrives på engelsk i [Google Docs](https://docs.google.com/document/d/1MHPu4mLLEJdzz4tq01v1OpOBEy6KQFZgeRbSzjIFZhQ/edit). Kapitel 2–7 er skrevet; kapitel 5–7 har fuld tekst (teori, udført arbejde, DAX-uddrag fra Model.bim og senere brug), og fremtidigt arbejde er tydeligt markeret. Kapitel 8 (Power BI), 9.3 (AI-refleksion), 10 (konklusion), bilag A/B og de planlagte figurer mangler stadig. Kontrollér indholdsfortegnelse, figurer og indhold før PDF-eksport. Hvert afsnit følger skabelonen: **kort teori → implementering → screenshot/kode → begrundelse/indsigt**.

---

## 9. Samlet tjekliste
- [x] Projektet samlet i `BUI_EXAMPROJECT` (TabularModel, PowerBI, Excel, Rapport, AI-log)
- [x] 0.1 Databasenavn afklaret og redeployet som `WideWorldImportersTabular`
- [x] Rapport-skabelon `Rapport/BUI_Report_WWI.docx` oprettet
- [ ] 3.2 Rettelser (Date table, skjulte kolonner, $-format, DIVIDE uden 0)
- [ ] 3.3 Kalkulerede kolonner (7)
- [x] 3.4 Hierarkier (4; drill-down i Power BI mangler at blive testet)
- [ ] 3.5–3.7 Measures (basis, CALCULATE, time intelligence)
- [x] 3.8 KPI'er (2) + calculation group
- [ ] 3.9 Partitions (+ evt. rolle, Employee)
- [x] 3.10 Transaktionel model
- [ ] 4 Excel-ark
- [ ] 5.5 PBI Import-fil
- [ ] 5.2–5.4 PBI Live-fil (5 sider; drillthrough/tooltip valgfrit)
- [ ] 7 AI-log løbende
- [ ] 8 Rapport → PDF → WiseFlow 18/12

