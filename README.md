# Terminal Cuantitativa
### Desarrollo de un Sistema Automatizado para el Análisis Técnico y Evaluación de Estrategias de Inversión

## 1. Descripción del proyecto

Terminal Cuantitativa es una aplicación desarrollada en Python que permite realizar análisis técnico de activos financieros, generar señales de inversión y evaluar el desempeño histórico de distintas estrategias mediante herramientas de backtesting.

El sistema integra indicadores técnicos, estrategias individuales y combinadas, análisis gráfico y un escáner automatizado de mercado.

## 2. Objetivos

- Calcular y visualizar indicadores técnicos del mercado financiero.
- Generar señales de compra, venta y neutralidad.
- Evaluar estrategias de inversión mediante backtesting.
- Comparar el desempeño de las estrategias contra una referencia Buy & Hold.
- Automatizar el análisis de activos mediante GitHub Actions.

## 3. Tecnologías utilizadas

- **Python:** lenguaje principal de desarrollo.
- **Pandas y NumPy:** procesamiento y análisis de datos.
- **yfinance:** obtención de información histórica de activos financieros.
- **Streamlit:** desarrollo de la interfaz interactiva.
- **Plotly:** visualización de datos y gráficos.
- **GitHub Actions:** automatización de ejecuciones programadas.

## 4. Estructura del proyecto

```text
SistemaModuloVI/
│
├── .github/
│   └── workflows/
│       └── scanner.yml
│
├── data/
│   ├── latest_market_scan.json
│   └── signals_log.csv
│
├── src/
│   ├── indicators.py
│   ├── strategies.py
│   ├── backtester.py
│   └── scanner.py
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 5. Instalación y configuración

Clonar el repositorio:

```bash
git clone https://github.com/Alanismtz01/SistemaModuloVI.git
cd SistemaModuloVI
```

Crear un entorno virtual:

```bash
python -m venv venv
```

Activar el entorno virtual en Windows:

```bash
venv\Scripts\activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

## 6. Ejecución de la aplicación

Para iniciar la terminal cuantitativa, ejecutar:

```bash
streamlit run app.py
```

La aplicación se abrirá en el navegador y permitirá acceder a sus módulos de análisis.

## 7. Módulos principales

- **Análisis Gráfico:** visualización del comportamiento histórico de los activos e indicadores técnicos.
- **Desglose Técnico:** consulta de señales generadas por los indicadores y estrategias.
- **Evaluación y Backtesting:** comparación del rendimiento histórico de estrategias de inversión frente a Buy & Hold.

## 8. Automatización

El proyecto incorpora un flujo de trabajo de GitHub Actions mediante el archivo `scanner.yml`, diseñado para ejecutar el escáner de mercado de manera programada y también permitir ejecuciones manuales.

Los resultados se almacenan en:

- `data/latest_market_scan.json`
- `data/signals_log.csv`

## 9. Evaluación de estrategias

El módulo de backtesting permite analizar métricas de desempeño como:

- Rendimiento total (Total Return).
- Volatilidad anualizada (Annualized Volatility).
- Caída máxima (Max Drawdown).
- Ratio de Sharpe (Sharpe Ratio).

Estas métricas permiten evaluar el comportamiento histórico de las estrategias y compararlo con una inversión de referencia Buy & Hold.

## 10. Repositorio y aplicación

**Repositorio GitHub:**  
https://github.com/Alanismtz01/SistemaModuloVI

**Aplicación desplegada en Streamlit Cloud:**  
https://sistemamodulovi-3kck9cqurmmzode9ddlqqs.streamlit.app/