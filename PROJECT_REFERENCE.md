# Project reference – BUI / Wide World Importers

This is the project’s **source map and verified-facts index**. Use it before giving implementation advice or editing project files. It is not a replacement for the assignment or the detailed [project plan](PROJEKTPLAN.md).

## 1. Which source to trust

If sources disagree, use this order:

1. **Assignment requirements:** [Project_description_v3.pdf](Documents/Project_description_v3.pdf)
2. **Exam format and likely questions:** [Exam info A26.pdf](Documents/Exam%20info%20A26.pdf)
3. **Course material** in `Documents/` for the relevant topic.
4. **Example project:** [Example BUI Project S20 - for inspiration.pdf](Documents/Example%20BUI%20Project%20S20%20-%20for%20inspiration.pdf) – inspiration only; it is not the current assignment.
5. **Project plan and this reference:** useful working documents, but they do not override the assignment or current model.
6. **AI suggestions:** proposals only until checked against the assignment, model metadata, and query results.

The assignment includes “Tabular modelling + DAX (dimensional and transactional)” ([project description](Documents/Project_description_v3.pdf), p. 5), but does not state that two separate Visual Studio projects are mandatory. The course textbook, Chapter 7, pp. 229–230 and 262–264 (PDF pp. 238–239 and 271–273), demonstrates a separate tabular project built from the `WideWorldImporters` transactional database. The separate `WWI_Transactional` order model has been deployed and its measures checked against SQL; see [the project plan](PROJEKTPLAN.md#310-transaktionelle-data--separat-projekt) for scope and limitations.

## 2. Where to look

| Need | First place to check | What it is useful for |
|---|---|---|
| Course overview and learning context | [Session 1 - BUI - course Introduction.pdf](Documents/Session%201%20-%20BUI%20-%20course%20Introduction.pdf) | Course introduction and overall context |
| Mandatory project scope, WWI case, mandatory `FactSale`, expected report, required topics | [Project_description_v3.pdf](Documents/Project_description_v3.pdf), especially pp. 2–8 | Highest-priority project requirements; keep implementation solo-sized |
| Submission date, oral exam format and discussion topics | [Exam info A26.pdf](Documents/Exam%20info%20A26.pdf), pp. 3–10 | Submission: 18 Dec 2026; oral exam: 11–12 Jan 2027; exam preparation |
| Business requirements / selecting facts and dimensions | [Requirements in a BI context.pdf](Documents/Requirements%20in%20a%20BI%20context.pdf) | Requirement elicitation, business process, analysis-to-dimension mapping |
| BI and OLTP vs. data warehouse concepts | [Business Intelligence.pdf](Documents/Business%20Intelligence.pdf) | BI process, purpose of data marts, OLTP/OLAP concepts |
| Dimensional modelling / star schema | [Dimensional modelling.pdf](Documents/Dimensional%20modelling.pdf), then [Project_description_v3.pdf](Documents/Project_description_v3.pdf) | Fact grain, facts, dimensions and schema design |
| SSAS Tabular setup and storage modes | [Tabular model.pdf](Documents/Tabular%20model.pdf), [Analysis services.pdf](Documents/Analysis%20services.pdf) | Tabular architecture, Import vs. DirectQuery, deployment concepts |
| DAX, context, CALCULATE, time intelligence, calculation groups, KPI | [Tabular models and DAX.pdf](Documents/Tabular%20models%20and%20DAX.pdf) | Course-aligned DAX patterns and calculation-group/KPI concepts |
| Excel PivotTables connected to SSAS | [Tabular models Excel and PowerBI.pdf](Documents/Tabular%20models%20Excel%20and%20PowerBI.pdf) | PivotTables, hierarchies, slicers/timelines, Live vs. Import |
| Power BI visuals, navigation and storytelling | [More on PowerBI.pdf](Documents/More%20on%20PowerBI.pdf), [PowerBI fundamentals.pdf](Documents/PowerBI%20fundamentals.pdf), [Digital Storytelling with Power BI - examples.pbix](Documents/Digital%20Storytelling%20with%20Power%20BI%20-%20examples.pbix) | Visual selection, drill-through, tooltips and report navigation |
| AI use in BI and reflection | [CoPilot & PowerBI.pdf](Documents/CoPilot%20%26%20PowerBI.pdf), [Session 10.pdf](Documents/Session%2010.pdf), [session 12.pdf](Documents/session%2012.pdf) | AI/MCP use, prompt strategy, human validation, risks and reflection |
| AI-assisted data analysis | [How to use AI for data analysis without losing thinking skills.pdf](Documents/How%20to%20use%20AI%20for%20data%20analysis%20without%20losing%20thinking%20skills.pdf) | Supporting reflection; text extraction was poor, so inspect pages visually if citing |
| Database / source concepts | [Understanding a business database.pdf](Documents/Understanding%20a%20business%20database.pdf) | Background for understanding the WWI operational database |
| Broad technical reference | [Steven Hughes – Hands-On SQL Server 2019 Analysis Services…](Documents/Steven%20Hughes%20-%20Hands-On%20SQL%20Server%202019%20Analysis%20Services_%20Design%20and%20query%20tabular%20and%20multi-dimensional%20models%20using%20Microsoft%27s%20SQL%20Server%20%282020%2C%20Packt%20Publishing%29%20-%20Book.li%20%281%29.pdf) | Optional reference book; use only for a specific technical question, not as the assignment authority |

### Example-project boundary

The S20 report is useful for its **structure and selected ideas**: requirements table, star schema, slicers, map, gauge, pie/donut, scatter, `ALL` for share of total, time analysis, hierarchies, KPI and partitions. Do not copy its multidimensional cube/MDX, SSRS, SSIS, roles, or broad multi-fact scope as project requirements. The current v3 assignment and solo scope take precedence.

## 3. Verified project and model facts

Last checked against the local files and SSAS through the Power BI Modeling MCP server on **1 December 2026**. Recheck if the model, deployment, or workspace changes.

### Workspace layout

- [Project plan](PROJEKTPLAN.md): implementation checklist, detailed DAX candidates, Power BI/Excel plan and report outline.
- [TabularModel/WWI_Tabular.slnx](TabularModel/WWI_Tabular.slnx): solution to open in Visual Studio.
- [TabularModel/WWI_Tabular/Model.bim](TabularModel/WWI_Tabular/Model.bim): source model to inspect/edit.
- [TabularModel/WWI_Tabular/WWI_Tabular.smproj](TabularModel/WWI_Tabular/WWI_Tabular.smproj): deploy settings; target database is `WideWorldImportersTabular`.
- `PowerBI/`, `Excel/`, `Rapport/`, `Rapport/img/`, `AI-log/`: deliverable and evidence locations.

The copied Visual Studio project builds. It was deployed to `localhost\TABULAR` as `WideWorldImportersTabular`, and a query confirmed it is processed and returns data. The old `TabularKapitel8` database and original project under `source\repos` have not been deleted.

### Semantic model

- Tables: `Fact Sale`, `Dimension Date`, `Dimension City`, `Dimension Customer`, `Dimension Stock Item`.
- Fact grain: one sales/invoice line.
- Fact rows: **228,265**; total net sales (`Total Excluding Tax`): **172,261,341.20**; total profit: **85,729,180.90**.
- Active one-to-many dimension relationships: City, Customer, Stock Item, and Invoice Date.
- Inactive relationships: Delivery Date and Bill To Customer. Use `USERELATIONSHIP` for measures that need these roles.
- Nine existing measures: `Total Net Sales`, `Total Profit`, `Profit Margin %`, `Chiller Sales`, `Chiller Sales Share %`, `Sales Prior Year`, `YoY Sales Growth %`, `Sales YTD`, `Regional Sales Share %`.
- `Dimension Date[Date]` spans 1 Jan 2013–31 Dec 2016; invoice facts span 1 Jan 2013–31 May 2016. Do not interpret 2016 as a complete year.
- There are 84,297 fact rows with the Unknown customer key (about 37% of lines). Treat this as a data-quality finding and exclude Unknown from top-known-customer analysis where appropriate.
- The source model does not currently have the Date table marked as a date table, calculation groups, KPI objects, partitions, or hierarchies. Recheck before making edits.
- The deployed model’s currency format currently says `kr.` although WWI is US-based. Decide and document the intended display currency before changing formats.

### MCP and Power BI connection notes

- The MCP server rejected `localhost\TABULAR` because the host is not on its allowlist. It connected successfully using `localhost\TABULAR`.
- The host allowlist can be configured with `PBI_MODELING_MCP_ALLOWED_CONNECTION_HOSTS`, then the MCP server must be restarted.
- This restriction concerns the MCP connection; Power BI Desktop/Excel can still use the server name `localhost\TABULAR`.
- Prefer read-only MCP operations when inspecting. Validate proposed DAX against the deployed model before adding it to `Model.bim`.

## 4. Advice and implementation guardrails

- Check the exact rubric before expanding scope. `Fact.Sale` is mandatory; extra fact tables, SSRS, SSIS and multidimensional/MDX work are not needed unless the instructor explicitly asks.
- Use verified metadata, not guesses, for table/column names. For the transactional model, inspect the OLTP schema after importing tables before writing DAX.
- Distinguish **existing**, **tested**, **proposed**, and **not yet verified** model objects in answers and in the report.
- Treat user-facing claims about sales trends as filter- and date-range-dependent. In particular, distinguish full-year YoY from comparable-period YoY for 2016.
- Keep evidence as screenshots/query results in `Rapport/img/` and AI interactions in `AI-log/`; validate numbers against the data source/model.
- Do not automatically commit or push. The user handles Git manually in GitHub Desktop.
- Use [PROJEKTPLAN.md](PROJEKTPLAN.md) for the current next actions. Keep this file as the source index and verified-facts summary; avoid duplicating the full project plan here.
