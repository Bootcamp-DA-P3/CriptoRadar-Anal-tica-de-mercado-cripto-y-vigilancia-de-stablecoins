# Alcance del MVP · CriptoRadar

> **Estado:** borrador v0.1 para aprobar en el Sprint 0
> **Ubicación en el repo:** `docs/alcance_mvp.md` · **Datos de apoyo:** `config/universo_activos.csv`
> **Equipo:** Lena, Tania, Ray, Franco · **Product Owner y cliente:** David Villalba??

## 1. Objetivo del MVP

Una plataforma que ingiere datos de mercado y de stablecoins por API, los guarda en una base de datos propia y los presenta en Power BI (stakeholders) y Streamlit (usuario final) para **vigilar el mercado, medir el riesgo y detectar depegs**, con una explicación breve de cada alerta. **No predice precios ni recomienda inversiones.**

## 2. Qué entra y qué no

| Dentro del MVP (obligatorio) | Opcional si sobra tiempo | Fuera de alcance (trabajo futuro) |
|---|---|---|
| Ingesta por API a base de datos propia | Ampliar de 10 a 15 activos | Predicción de precios o señales de compra y venta |
| EDA: retornos, volatilidad, picos, correlaciones | PCA | Carteras o recomendaciones personalizadas |
| Clustering de activos y de stablecoins (KMeans) | Detalle horario de Binance en la demo | Alertas por Telegram o correo |
| Detección de depegs en dos capas (umbral + Isolation Forest) | Reproducción histórica (marzo de 2023) | API de riesgo para terceros |
| Índice de riesgo 0-100 por stablecoin | Despliegue público de la app | Datos on-chain a gran escala (BigQuery) |
| Pipeline programado y guía del administrador | | Otras monedas de referencia (euro, oro) |
| Power BI + Streamlit + KPIs en Excel + informe | | |

## 3. Universo de datos (tarea H1.4.1)

La tabla completa de equivalencias de nombres (CoinGecko ↔ Yahoo Finance ↔ Binance ↔ DefiLlama) está en `config/universo_activos.csv`. Es la tabla resumen del Sprint 0.

### 3.1 Criptoactivos: 10 en el MVP

| Símbolo | Nombre | Por qué está |
|---|---|---|
| BTC | Bitcoin | Referencia del mercado y base de la beta |
| ETH | Ethereum | Segunda referencia; donde vive la mayor parte de las stablecoins |
| BNB | BNB | Token de exchange: comportamiento distinto al de las redes puras |
| XRP | XRP | Perfil de pagos; histórico largo |
| SOL | Solana | Alta varianza: perfil «arriesgado» |
| ADA | Cardano | Red intermedia con histórico de ciclos alcista y bajista |
| DOGE | Dogecoin | Varianza y picos extremos |
| TRX | TRON | Red muy usada para mover stablecoins; menor volatilidad |
| AVAX | Avalanche | Diversidad en el clustering |
| LINK | Chainlink | Categoría DeFi distinta a las redes |

**Criterios de selección**:
1. **Capitalización alta**, excluyendo stablecoins y versiones envueltas o «staked» (duplicarían a BTC y ETH en las correlaciones).
2. **Historial suficiente:** existían antes de mayo de 2022, para cubrir ciclos y eventos.
3. **Diversidad de categorías y de varianza**, para que PCA y clustering tengan algo que separar.
4. **Disponibles en las tres fuentes** (CoinGecko, Yahoo Finance y Binance), para que el plan B funcione.

**Aviso:** el ranking exacto cambia. Antes de congelar la lista, comprobad el top por capitalización en `/coins/markets` de CoinGecko y fijad la **fecha de congelación** en este documento. En una captura de mediados de diciembre de 2025, TRX, DOGE y ADA aparecían entre los diez primeros, junto con BTC, ETH y SOL, pero no se ha podido confirmar el orden actual. AVAX y LINK pueden quedar fuera del top 10; se mantienen por diversidad (criterio 3).

### 3.2 Stablecoins: 6 monitorizadas + casos de estudio

| Símbolo | Mecanismo | Por qué está |
|---|---|---|
| USDT | Respaldo en fiat | Mayor stablecoin; desviación moderada en mayo de 2022 |
| USDC | Respaldo en fiat | **Caso central del backtesting** (marzo de 2023) |
| DAI | Respaldo en cripto | Afectada por USDC en marzo de 2023 |
| USDe | Sintética | Mecanismo distinto: aporta diversidad al clustering. Histórico corto |
| FDUSD | Respaldo en fiat | Ligeramente fuera del peg (0,995) en una prueba preliminar del 17/12 (por reconfirmar) |
| PYUSD | Respaldo en fiat | Emisor tradicional frente a emisores cripto. Histórico corto |

**Casos de estudio** (no se monitorizan de forma continua; se usan para demostrar):
- **Histórico:** UST (mayo de 2022), solo si DefiLlama conserva su serie.
- **Demo actual:** cgUSD, apxUSD y USDA, que en una prueba preliminar del 17/12 aparecían fuera del peg. Reconfirmadlo con una consulta nueva y comprobad que siguen así el día de la demo.

**Sugerencia:** DefiLlama entrega los precios de **todas** las stablecoins en una sola llamada. Guardadlas todas en la base de datos, y marcad como «monitorizadas» solo las 6 del núcleo. Os cuesta casi nada y deja la puerta abierta a más casos de demo.

## 4. Fuentes por función (decidido en el Sprint 0)

| Fuente | Rol | Para qué |
|---|---|---|
| Yahoo Finance (`yfinance`) | **Principal** | OHLCV y volumen de los activos, con años de histórico |
| DefiLlama | **Principal** | Precio diario del peg, circulante y mecanismo de las stablecoins |
| Binance | **Plan B** y detalle horario | OHLCV oficial; histórico en Binance Vision |
| CoinGecko | Apoyo | Elegir activos por capitalización, metadatos y contraste (1 año) |
| GeckoTerminal | Fuera | Solo ~6 meses de histórico |
| BigQuery | Opcional | Lo primero que se recorta |

**Riesgo conocido:** `yfinance` no es una API oficial y Yahoo puede bloquear la descarga automatizada. Mencionadlo en el informe, y probad el cambio a Binance **antes** del Sprint 3, no cuando falle el pipeline.

## 5. Modelos del MVP

| Modelo | Uso | Prioridad |
|---|---|---|
| Isolation Forest | Anomalías y depegs de stablecoins | Obligatorio |
| KMeans | Clusters de activos y de stablecoins | Obligatorio |
| PCA | Reducir variables; ver qué activos se parecen | Recomendado (cabe en H3.3 y H3.4) |
| Clasificador sí/no de riesgo | Etiquetar riesgo | **Replantear** (ver punto 3 de la sección 7) |

## 6. Entregables y criterios de éxito

| Entregable | Criterio de éxito |
|---|---|
| Pipeline de ingesta | Se ejecuta solo, registra fallos y no duplica datos al relanzarse |
| Base de datos | Compartida por los 4, con el esquema acordado |
| Detector de depegs | Detecta USDC 2023 (y UST 2022 si hay datos) con ≤ 1 falsa alarma al mes por stablecoin en periodos tranquilos |
| Power BI | Dashboard de mercado y dashboard de riesgo de stablecoins |
| Streamlit | Monitor semáforo con alertas explicadas |
| Informe | Metodología, resultados, backtesting y limitaciones, incluidas las de las fuentes |

## 7. Decisiones abiertas: para llevar a PO o David???

| Nº | Pregunta | Propuesta del equipo |
|---|---|---|
| 1 | ¿10 activos o 15? El backlog dice «unos 15» y la reunión del 15/12 dijo «unos 10» | **10 en el MVP** y 5 como ampliación opcional |
| 2 | ¿Datos diarios de DefiLlama como base del detector, con el detalle horario solo opcional? | Sí: el MVP debe funcionar solo con datos diarios |
| 3 | La reunión mencionó «carteras de riesgo alto o bajo según el perfil inversor» y un clasificador sí/no de riesgo. ¿Cómo encaja con el requisito de no recomendar inversiones? | Reformular como **perfil de riesgo del activo** (alto, medio o bajo, descriptivo) sin carteras ni recomendaciones personalizadas |
| 4 | ¿BigQuery es obligatorio o puede recortarse? | Recortable; queda como trabajo futuro si no hay tiempo |
| 5 | Umbrales iniciales 0,5 % / 1 % / 3 % con datos diarios y objetivo de ≤ 1 falsa alarma al mes | Aprobar como punto de partida, a recalibrar |
| 6 | El Sprint 1 cae entre el 22/12 y el 4/01. ¿Se reduce su alcance? | Sí: reducir a lo esencial (ver sección 8) |

## 8. Riesgos y supuestos

| Riesgo | Mitigación |
|---|---|
| Datos diarios que suavizan un depeg breve | Detalle horario de Binance para cuantificarlo |
| Pocos eventos reales de depeg | Métricas orientativas; documentarlo con honestidad |
| `yfinance` bloqueado | Plan B con Binance, probado antes del Sprint 3 |
| Ampliar el alcance con ideas de la reunión | Todo lo nuevo pasa por el Product Owner y entra a cambio de quitar algo |
| Datos descargados con términos de uso restrictivos | Revisarlos antes de cualquier uso comercial |

## 9. Aprobación

| Persona | Rol | Aprobado | Fecha |
|---|---|---|---|
| Lena | Analista de datos | | |
| Tania | Analista de datos | | |
| Ray | Analista de datos | | |
| Franco | Analista de datos | | |
| David?? | Product Owner / cliente | | |

**Fecha de congelación de la lista de activos:** ____ / ____ / ______
