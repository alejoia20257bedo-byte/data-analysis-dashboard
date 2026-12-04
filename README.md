# Riwi Asistencia — Data Analysis Dashboard

An attendance and punctuality tracking dashboard built with **Google Sheets** and **Google Looker Studio** to monitor coder attendance, tardiness, and absences across Riwi clans.

---

## Live Resources

- **Looker Studio Dashboard:** [View Interactive Dashboard](https://datastudio.google.com/s/q_5S4oqDqHo)
- **Google Sheets Database:** [View Source Spreadsheet](https://docs.google.com/spreadsheets/d/1pEi80iEeOji3CKtdU2qb0ykxk9Il9_Mp-YWJzTm5aIg/edit?usp=sharing)

---

## Dashboard Overview

The Looker Studio report (`Riwi_Asistencia_-_Dashboard.pdf`) provides interactive filtering and visual analytics:

### Filters
- **Clan** (`Ubuntu`, `Tesla`, `Richie`, `Nakamoto`)
- **Estado** (`Presente`, `Tarde`, `Excusa`, `Ausente`)
- **Date Range**

### Key Performance Indicators (KPIs)
| Metric | Description |
| :--- | :--- |
| **% Asistencia** | Recorded attendances vs. scheduled sessions |
| **% Puntualidad** | On-time arrivals vs. total sessions |
| **Minutos Prom. Retraso** | Average minutes late across tardy sessions |
| **Total Ausencias** | Total recorded absences |

### Visualizations
- **Attendance Status Distribution (Donut Chart):** Overall breakdown by `Presente`, `Tarde`, `Excusa`, and `Ausente`.
- **Attendance by Clan (100% Stacked Bar Chart):** Status distribution compared across clans.
- **Daily Trend (Combo Chart):** Daily `% Asistencia` alongside `Total Ausencias` over time.
- **Coder Detail Table:** Per-coder breakdown showing `CoderID`, `Clan`, `Total Ausencias`, and `Minutos Prom. Retraso`.

---

## Data Model

The underlying workbook (`Riwi_Asistencia_BD__Ubunto_`) is organized into the following sheets:

| Sheet | Purpose | Key Columns |
| :--- | :--- | :--- |
| **Asistencias** | Core attendance log | `RegistroID`, `Fecha`, `SesionID`, `CoderID`, `Estado`, `HoraLlegada`, `MinutosTarde`, `Justificacion`, `Clan`, `DiaSemana`, `EsAsistencia` |
| **Coders** | Coder directory | `CoderID`, `Nombre ficticio`, `Clan`, `Cohorte`, `Jornada`, `Ruta`, `Estado` |
| **Clanes** | Clan & Team Lead mapping | `Clan`, `TL`, `Jornada` |
| **Sesiones** | Scheduled sessions | `SesionID`, `Fecha`, `Jornada`, `HoraInicio`, `Tipo` |
| **Catalogos** | Reference lookup values | `Estado Asistencia`, `Jornada`, `Ruta`, `Estado Coder` |
| **Form Responses 1** | Raw Google Form intake | `Timestamp`, `CoderID`, `Sesión`, `Estado`, `Hora de llegada`, `Justificación` |
| **KPIs** | Spreadsheet summary panel | `% Asistencia`, `% Puntualidad`, `Minutos Prom. Retraso` |

---

## Repository Structure

```text
.
├── README.md                              # Project documentation and live links
├── Riwi_Asistencia_-_Dashboard.pdf        # PDF snapshot of the Looker Studio dashboard
├── Riwi_Asistencia_BD__Ubunto_ (1).xlsx   # Excel export of the Google Sheets database
└── Riwi_Asistencia_BD__Ubunto_/           # HTML export of each spreadsheet tab
    ├── Asistencias.html
    ├── Catalogos.html
    ├── Clanes.html
    ├── Coders.html
    ├── Form Responses 1.html
    ├── KPIs.html
    ├── Sesiones.html
    └── resources/
        └── sheet.css
```
