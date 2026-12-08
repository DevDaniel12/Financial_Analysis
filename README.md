# Sales & Profitability Overview — Power BI Project (`.pbip`)

Proyecto de análisis de ventas y rentabilidad construido en formato **Power BI Project (`.pbip`)** con modelo semántico en **TMDL** y reporte en **PBIR/JSON**.

![Sales & Profitability Overview](assets/dashboard_overview.jpg)

## Estructura del repositorio

```text
├── assets/
│   └── dashboard_overview.jpg          # Captura de pantalla del dashboard
└── Dashboard_PBIP/
    ├── Dashboard_analitics.pbip        # Archivo principal de proyecto Power BI
    ├── Dashboard.SemanticModel/        # Modelo semántico (TMDL) y definición
    ├── Dashboard.Report/               # Definición del reporte y visuales (PBIR)
    └── Resources/                      # Datasets fuente (CSV, Excel, SQLite DB)
```

## Vista general del Dashboard

- **KPIs principales**: `Total Revenue`, `Total Profit`, `Profit Margin %`, `Total Orders`, `Revenue YoY %`.
- **Tendencia mensual**: `Monthly Revenue & Profit Trend` por mes.
- **Análisis regional**: `Revenue by Region` (`East`, `North`, `South`, `West`).
- **Distribución y detalle por categoría**: `Revenue Share by Category` y `Category Performance Summary` (`Accessories`, `Computers`, `Displays`, `Networking`).
- **Filtros interactivos**: `Year` y `Region`.

## Cómo abrir el proyecto

1. Clona este repositorio.
2. Abre `Dashboard_PBIP/Dashboard_analitics.pbip` con **Power BI Desktop**.
3. Si es necesario, actualiza las rutas de origen en Power Query apuntando a `Dashboard_PBIP/Resources/` y haz clic en **Refresh**.
