# CriptoRadar

Analítica de mercado cripto y vigilancia de stablecoins con datos abiertos.

> **Estado:** Sprint 0 (preparación) en cierre y Sprint 1 en marcha. Este README describe lo que existe hoy y lo que está planificado. Se actualizará al cerrar cada sprint.

## Objetivo

CriptoRadar busca vigilar el mercado de criptoactivos, medir su riesgo y detectar cuándo una stablecoin se aleja de su valor de referencia (*depeg*). No pretende predecir precios.

El proyecto combina dos frentes principales:

- **Mercado cripto:** precios, volatilidad y correlaciones entre activos.
- **Stablecoins:** seguimiento de la paridad y detección de anomalías.

El análisis de datos *on-chain* en BigQuery es opcional y solo se abordará si queda tiempo.

## Qué hay hecho

- Repositorio con flujo de ramas, revisión por *pull request* y estructura de carpetas.
- Tablero de trabajo con el [backlog del proyecto](docs/backlog_criptoradar.pdf) y [Definition of Ready y Definition of Done](docs/Definition%20of%20Ready%20and%20of%20Done.md).
- Entorno de desarrollo con `requirements.txt` y `.env.example`.
- Prueba de las fuentes de datos en un [notebook](notebooks/00_prueba_fuentes.ipynb), con su [informe de límites, cobertura y decisión de uso](docs/informe_fuentes_sprint0.csv).
- Primera versión de la base de datos (ver [Base de datos](#base-de-datos)).

En revisión: la lista de activos a monitorizar, la definición de *depeg*, la visión del producto y el alcance del MVP.

## Instalación

### Requisitos

- [Git](https://git-scm.com/)
- [Python](https://www.python.org/downloads/) 3.12 o superior
- [Visual Studio Code](https://code.visualstudio.com/) con las extensiones **Python** y **Jupyter**

### 1. Clonar el repositorio

```bash
git clone https://github.com/Bootcamp-DA-P3/CriptoRadar-Anal-tica-de-mercado-cripto-y-vigilancia-de-stablecoins.git criptoradar
cd criptoradar
git switch dev
```

### 2. Crear y activar el entorno virtual

En macOS o Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

En Windows (PowerShell):

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Con el entorno activo, la terminal muestra `(.venv)` al principio de la línea.

Si PowerShell bloquea la activación, se debe ejecutar antes `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`. El cambio solo afecta a esa ventana.

### 3. Instalar las dependencias

```bash
python -m pip install -r requirements.txt
```

### 4. Crear el archivo `.env`

En macOS o Linux:

```bash
cp .env.example .env
```

En Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

El archivo incluye la variable `COINGECKO_API_KEY`, prevista para la ingesta. No hace falta completarla para ejecutar el notebook de prueba.

> El archivo `.env` está excluido en `.gitignore`. Nunca se deben subir claves ni contraseñas al repositorio.

## Ejecución

Por ahora, lo que se puede ejecutar es el notebook de prueba de fuentes, que consulta DefiLlama, CoinGecko y Yahoo Finance. Necesita conexión a internet.

1. Abrir la carpeta `criptoradar` en Visual Studio Code.
2. Abrir `notebooks/00_prueba_fuentes.ipynb`.
3. Pulsar **Select Kernel** y elegir el entorno `.venv`.
4. Pulsar **Run All**.

La última celda vuelve a generar `docs/informe_fuentes_sprint0.csv`. Si una consulta a CoinGecko devuelve el código 429, se ha superado el límite de llamadas: hay que esperar un minuto y repetir la celda.

## Estructura del repositorio

| Carpeta | Uso | Estado |
|---|---|---|
| `docs/` | Documentación del proyecto | Con contenido |
| `notebooks/` | Pruebas y análisis exploratorio | Con contenido |
| `src/ingestion/` | Descarga de datos desde las APIs | Pendiente |
| `src/db/` | Conexión e inicialización de la base de datos | Pendiente |
| `src/analysis/` | Cálculos y análisis | Pendiente |
| `src/ml/` | Modelos de *machine learning* | Pendiente |
| `src/pipeline/` | Ejecución programada | Pendiente |
| `sql/` | Esquema y consultas SQL | Pendiente |
| `app/` | Aplicación Streamlit | Pendiente |
| `powerbi/` | Cuadros de mando | Pendiente |
| `tests/` | Pruebas | Pendiente |
| `data/` | Datos locales; `data/raw/` y `data/processed/` no se suben al repositorio | Pendiente |

## Fuentes de datos

| Fuente | Uso |
|---|---|
| [Yahoo Finance](https://finance.yahoo.com/) (`yfinance`) | Histórico diario de precios y volumen |
| [DefiLlama](https://defillama.com/stablecoins) | Precio y oferta circulante de las stablecoins |
| [CoinGecko](https://www.coingecko.com/) | Apoyo: capitalización y precio actual |
| [Binance](https://www.binance.com/) | Alternativa a Yahoo Finance y detalle horario |

`yfinance` no es una API oficial de Yahoo y puede dejar de funcionar.

## Base de datos

Hay una primera versión en PostgreSQL, alojada en Supabase, con datos diarios de 10 activos. La lista definitiva de activos está en revisión.

| Tabla | Contenido | Fuente |
|---|---|---|
| `activos` | Catálogo de criptomonedas y stablecoins | – |
| `precios_diarios` | Precios y volumen diarios | Yahoo Finance |
| `stablecoin_precios` | Precio diario de las stablecoins | DefiLlama |
| `stablecoin_oferta` | Oferta circulante de las stablecoins | DefiLlama |
| `tipo_cambio_eurusd` | Tipo de cambio entre euro y dólar | Yahoo Finance |

La carga inicial es única: todavía no hay actualización automática. El archivo SQL y los datos de acceso se comparten dentro del equipo y no están en este repositorio.

## Qué se va a hacer

Planificación prevista. Puede ajustarse al inicio de cada sprint.

### Sprint 1 · 28 de diciembre al 4 de enero

- Se completará la base de datos y se desarrollará la ingesta desde Yahoo Finance, DefiLlama y CoinGecko.
- Se escribirán las consultas SQL de explotación.
- Se hará el primer análisis de retornos y volatilidad.
- Se prepararán los KPIs en Excel y la conexión con Power BI.
- Se iniciará el informe del proyecto.

### Sprint 2 · 5 al 11 de enero

- Se incorporarán datos horarios de Binance y controles de calidad.
- Se estudiarán las correlaciones y se agruparán los activos por comportamiento con KMeans.
- Se analizará la paridad de las stablecoins y se creará un primer detector de *depegs* por umbral.
- Se construirán el cuadro de mando de mercado en Power BI y la base de la aplicación Streamlit.

### Sprint 3 · 12 al 18 de enero

- Se entrenará un modelo Isolation Forest para detectar anomalías.
- Se evaluará el detector con eventos históricos.
- Se definirá un índice de riesgo de 0 a 100 por stablecoin.
- Se construirán el cuadro de mando de riesgo y el pipeline programado.

### Sprint 4 · 19 al 25 de enero

- Se completará la aplicación Streamlit con un monitor de stablecoins, alertas explicadas y un panel de mercado.
- Se añadirá la reproducción histórica de un *depeg* y, si hay tiempo, se publicará la aplicación.
- Se terminarán la guía del administrador, el informe técnico, la documentación y la presentación final.

## Aviso legal

Proyecto educativo. CriptoRadar informa y vigila; no ofrece recomendaciones de inversión.

## Licencia

Distribuido bajo la [licencia MIT](LICENSE).
