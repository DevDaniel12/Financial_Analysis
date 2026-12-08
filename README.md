# Financial Risk Analysis — Power BI Project (`.pbip`)

Proyecto de análisis de riesgo financiero construido en formato **Power BI Project (`.pbip`)** con modelo semántico en **TMDL** y reporte en **PBIR/JSON**.

## Estructura del repositorio

```text
├── FinancialRisk.pbip                  # Archivo principal de proyecto Power BI
├── FinancialRisk.SemanticModel/        # Modelo semántico (TMDL) y definición
├── FinancialRisk.Report/               # Definición del reporte y visuales
└── sources/
    └── financial_risk_dataset.csv      # Dataset fuente (20,000 registros de préstamos)
```

## Modelo Semántico y KPIs

Tabla principal: `FinancialRisk` (23 columnas: perfil del solicitante, ingresos, `Credit_Score`, `Loan_Amount`, `Interest_Rate`, `Debt_to_Income_Ratio`, `Probability_of_Default`, `Default_Status`, fechas de inicio y fin).

Medidas DAX incluidas:
- **Portfolio KPIs**: `Total Loans`, `Total Loan Amount`, `Average Interest Rate %`
- **Risk KPIs**: `Defaulted Loans`, `Default Rate %`, `Average Credit Score`, `Average Debt to Income`, `Expected Loss Exposure`

## Cómo abrir el proyecto

1. Clona este repositorio.
2. Abre `FinancialRisk.pbip` con **Power BI Desktop**.
3. Si es necesario, actualiza la ruta del archivo `sources/financial_risk_dataset.csv` en Power Query y haz clic en **Refresh**.
