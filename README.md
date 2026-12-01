# BUI Exam Project – Wide World Importers

Solo project for the Business Intelligence course. The work explores WWI sales using an SSAS
Tabular model, DAX, Excel PivotTables and Power BI. The final report is based on the course
requirements in version 3.

## Project map

- [`PROJEKTPLAN.md`](PROJEKTPLAN.md) – scope, implementation checklist and deliverables.
- [`PROJECT_REFERENCE.md`](PROJECT_REFERENCE.md) – source index and verified model facts.
- [`TabularModel/`](TabularModel/) – Visual Studio / SSAS Tabular project.
- [`PowerBI/`](PowerBI/) – Power BI project files (prefer PBIP source).
- [`Excel/`](Excel/) – Excel analysis files.
- [`Rapport/`](Rapport/) – working report and selected evidence.
- [`AI-log/`](AI-log/) – curated AI-use documentation.

## Local setup

The model was developed for SQL Server / SSAS Tabular. The local project uses the `TABULAR`
instance; update the deployment target and data-source connection for your own machine before
deploying. The DW source database is `WideWorldImportersDW`; the optional transactional model
uses `WideWorldImporters`.

The reference PDFs, example report, example PBIX, and course book are not included in this
repository. They remain in the local `Documents/` folder and are excluded by `.gitignore`.
Do not publish course materials or other third-party content without permission.

## Sharing and data

This repository is public. Review report text, screenshots, AI logs, and any new files for
personal information, credentials, local paths, or data that should not be public before
committing. Power BI `.pbix` and Excel `.xlsx` files are ignored by default because they can
embed data; prefer source formats and share binaries only after reviewing them.
