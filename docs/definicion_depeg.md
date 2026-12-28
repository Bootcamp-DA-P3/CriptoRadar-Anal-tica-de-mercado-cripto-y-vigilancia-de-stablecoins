# Definición formal de *depeg* · CriptoRadar

> **Estado:** borrador **v0.2** para aprobar en el Sprint 0 
> **Ubicación en el repo:** `docs/definicion_depeg.md`
> **Valida:** David (Product Owner)??

Los umbrales son **propuestas iniciales**. Se centralizarán en `config/depeg.yaml`  y se recalibrarán tras el análisis del peg (H4.1). Nunca se escriben a mano en el código.

---

## Qué cambia respecto a la v0.1

| Cambio | Motivo |
|---|---|
| La detección principal se hace sobre **datos diarios** de DefiLlama; el detalle horario pasa a ser opcional | DefiLlama es la fuente principal de stablecoins (Sprint 0) y entrega un precio por día |
| Parámetros separados para **diario** y **horario** | Exigir «2 observaciones» sobre datos diarios retrasaría la alerta un día |
| Variables del Isolation Forest redefinidas | DefiLlama no da volumen: se usa el cambio del circulante; el volumen queda para el detalle horario |
| Fuentes: DefiLlama principal; Binance y CoinGecko como contraste | Decisión de fuentes del Sprint 0 |
| Regla nueva: descartar la fila con fecha 1970 | Detectada en las pruebas del 17/12 |
| Campos de `depeg_alerts` en inglés | Coincidir con `schema.sql` |
| Registro de decisiones y de aprobación (sección 13) | Cerrar H1.4.2 con evidencia |

---

## 1. Propósito

Establecer, de forma única y verificable, **cuándo CriptoRadar considera que una stablecoin ha perdido su peg**, cómo se mide, cómo se clasifica y cómo se valida. Todo el equipo (ingesta, ML, Power BI, Streamlit) usa esta definición, para que una misma alerta signifique lo mismo en todas partes.

## 2. Conceptos y notación

| Término | Definición |
|---|---|
| **Peg** | Valor de referencia de la stablecoin. En el MVP: **1,00 USD** |
| **Precio observado** `P_t` | Precio de mercado de la stablecoin en la observación `t`, en USD |
| **Desviación** `d_t` | `d_t = (P_t − 1) / 1 × 100`, en %. Con signo: negativa = por debajo del peg |
| **Desviación absoluta** | `|d_t|`: es la que se compara con los umbrales |
| **Observación** | Un dato de precio. En el MVP es **un día**; en el detalle opcional, **una hora** |
| **Episodio de depeg** | Periodo continuo fuera del estado normal (sección 5) |

**Alcance del MVP:** solo stablecoins referenciadas al dólar. Las 6 monitorizadas y los casos de estudio están en `config/universo_activos.csv`.

## 3. Fuentes y granularidad

| Uso | Fuente | Granularidad | Observaciones |
|---|---|---|---|
| **Detección principal (MVP)** | DefiLlama, precios de stablecoins | **Diaria**, desde diciembre de 2020 | Sin volumen. **Descartar la primera fila (fecha 1970)** |
| Circulante (supply) | DefiLlama | Diaria | Variable de la capa 2 |
| Contraste y detalle (opcional) | Binance (velas de 1 h; histórico en Binance Vision) | Horaria | Cotiza contra USDT: es un **proxy** del peg. Plan B si DefiLlama falla |
| Contraste reciente (opcional) | CoinGecko (plan Demo) | Diaria y horaria, solo ~1 año | Atribución obligatoria |

**Regla:** el MVP debe funcionar **solo con datos diarios**. El detalle horario es una mejora para el backtesting de USDC 2023 y para la demo, nunca un requisito.

**Limitación a documentar en el informe:** con datos diarios, un depeg breve puede quedar suavizado. El detalle horario de Binance permite cuantificar cuánto.

## 4. Niveles de alerta (capa 1: umbrales)

| Nivel | Color | Condición sobre `|d_t|` | Significado |
|---|---|---|---|
| **Normal** | 🟢 Verde | `< 0,50 %` | Ruido de mercado |
| **Alerta** | 🟡 Amarillo | `≥ 0,50 %` y `< 1,00 %` | Desviación relevante, a vigilar |
| **Crítico** | 🔴 Rojo | `≥ 1,00 %` | Posible depeg en curso |

### Parámetros según la granularidad

| Parámetro | Clave en `depeg.yaml` | Diario (MVP) | Horario (opcional) |
|---|---|---|---|
| Umbral de alerta (%) | `umbral_alerta_pct` | 0,50 | 0,50 |
| Umbral crítico (%) | `umbral_critico_pct` | 1,00 | 1,00 |
| Umbral extremo (%): crítico inmediato | `umbral_extremo_pct` | 3,00 | 3,00 |
| Observaciones seguidas para Alerta | `n_persistencia_alerta` | **1** | 2 |
| Observaciones seguidas para Crítico (entre 1 % y 3 %) | `n_persistencia_critico` | **1** | 2 |
| Umbral de salida (%) | `umbral_salida_pct` | 0,25 | 0,25 |
| Observaciones seguidas para cerrar el episodio | `n_cierre` | **2** | 3 |
| Ventana de volatilidad | `ventana_vol` | **7 días** | 24 horas |
| Días sin recuperación para «colapso» | `dias_colapso` | 7 | 7 |

**Por qué `n_persistencia = 1` en diario:** cada observación diaria ya es un día completo. Pedir dos retrasaría la alerta un día entero. El control de falsas alarmas lo aporta la capa 2 y el backtesting (sección 8).

**Alerta con una sola observación:** si no hay segunda fuente disponible, la alerta nace con estado `pending_verification` y pasa a `ongoing` cuando la siguiente observación la confirma. Si la siguiente observación vuelve a la normalidad, se cierra y se anota como alerta breve.

> **Umbrales por stablecoin.** Las stablecoins respaldadas por cripto o sintéticas (DAI, USDe) pueden fluctuar más en condiciones normales que las respaldadas por fiat. Tras el EDA del peg (H4.1) se decidirá si los umbrales son comunes o específicos, por ejemplo calculados a partir de su desviación típica en periodos tranquilos.

## 5. Ciclo de vida de un episodio

Un episodio tiene **inicio, pico y fin**, no solo un instante.

- **Inicio:** primera observación que cumple Alerta o Crítico (con su regla de persistencia).
- **Fin (recuperación):** `|d_t| < 0,25 %` durante `n_cierre` observaciones seguidas. El umbral de salida es más estricto que el de entrada (histéresis) para que un episodio no «parpadee».
- **Atributos que se registran:** inicio y fin, **duración** (días en el MVP), desviación máxima y su fecha, nivel máximo, dirección (por debajo o por encima del peg) y estado (en curso o recuperado).

La **duración** importa tanto como el tamaño: un depeg prolongado es más preocupante que un pico breve.

### Severidad (a posteriori, sobre la desviación máxima)

| Severidad | Desviación máxima |
|---|---|
| Leve | 0,5 % – 1 % |
| Moderada | 1 % – 3 % |
| Severa | 3 % – 10 % |
| Colapso | > 10 % sin recuperación en `dias_colapso` días *(propuesta a validar)* |

## 6. Capa 2: detección de anomalías (Isolation Forest)

La capa 1 mide el *tamaño* de la desviación. La capa 2 detecta **comportamiento anómalo**, incluso antes de cruzar los umbrales.

**Variables del MVP (diarias, por stablecoin):**

| Variable | Descripción |
|---|---|
| `d_t` y `|d_t|` | Desviación con signo y en valor absoluto |
| `Δd_t` | Cambio respecto al día anterior |
| `vol_7d` | Desviación típica de `d_t` en los últimos 7 días |
| `Δsupply_t` | Cambio porcentual diario del circulante (una caída brusca es señal de retiradas masivas) |

**Variable opcional (solo con detalle horario de Binance):** z-score del volumen respecto a su media móvil.

**Reglas de uso:**
- Se entrena **por stablecoin** o por **grupo de mecanismo** (fiat, cripto, sintética) si su histórico es corto.
- **Historial mínimo:** 180 observaciones por stablecoin. Si no alcanza (por ejemplo, USDe o PYUSD al principio), se usa solo la capa 1 o el modelo del grupo.
- **Los eventos históricos (UST 2022, USDC 2023) no se usan para entrenar:** solo para validar. Para validar un evento, se entrena con datos **anteriores** a él y se excluyen las ventanas de otros eventos.
- `contamination` y el umbral de la puntuación son **configurables** y se recalibran (tarea del Administrador).
- Las variables se estandarizan y el escalador se guarda junto con el modelo.

## 7. Combinación de capas

| Capa 1 (umbral) | Capa 2 (anomalía) | Estado final | Acción |
|---|---|---|---|
| Normal | Normal | 🟢 Normal | Ninguna |
| Normal | **Anómalo** | 🟡 Vigilancia temprana | Aviso suave: comportamiento inusual, aún dentro del peg |
| Alerta | Normal | 🟡 Alerta | Alerta estándar |
| Alerta | **Anómalo** | 🟠 Alerta reforzada | Alerta de prioridad alta |
| Crítico | Cualquiera | 🔴 Crítico | Alerta crítica con explicación |

Si el semáforo resulta confuso para el usuario, puede simplificarse a tres estados (Normal, Vigilancia, Alerta). Decisión de Fran y Ray en el Sprint 3.

## 8. Validación (backtesting)

| Evento | Tipo | Qué debería ocurrir |
|---|---|---|
| **USDC, marzo de 2023** (SVB) | Depeg temporal por reservas | Alerta crítica, episodio de pocos días y recuperación |
| **UST, mayo de 2022** | Colapso algorítmico | Alerta crítica y episodio sin recuperación. **Solo si DefiLlama conserva su histórico** |
| *(Opcional)* **USDT, mayo de 2022** | Desviación moderada durante la caída de UST | Alerta o vigilancia, sin llegar a colapso |

> Las fechas y valores exactos deben **extraerse de los datos propios** y citarse con su fuente en el informe.

**Métricas y objetivos iniciales (propuesta):**

| Métrica | Objetivo |
|---|---|
| Recall de eventos | 100 % de los eventos de la tabla (si hay datos) |
| Retraso de detección | Alerta el mismo día en que el dato diario cruza el umbral (retraso máx. 1 día) |
| Falsas alarmas | **≤ 1 alerta amarilla o roja por stablecoin y mes** en periodos tranquilos |
| Duración del episodio | Comparada con la real |

**Limitación a documentar:** con pocos eventos reales, las métricas son orientativas y no permiten conclusiones estadísticas sólidas.

## 9. Casos que NO son depeg (errores de datos)

No se marca como depeg:
- Un precio atípico en **una sola fuente** que la otra no confirma.
- **La fila con fecha 1970** de DefiLlama y cualquier fecha futura o duplicada.
- Datos ausentes o con valores imposibles (`P_t ≤ 0` o `P_t > 2 $` sin confirmación). Se marcan `data_error`.
- Precio **congelado**: el mismo valor exacto durante 5 o más observaciones diarias seguidas.
- Desviaciones **por encima** del peg dentro del umbral normal. Las que superan el umbral sí se registran, con su dirección.

## 10. Modelo de datos asociado

Tabla `depeg_alerts` (debe coincidir con `sql/schema.sql`):

| Campo | Tipo | Descripción |
|---|---|---|
| `alert_id` | PK | Identificador |
| `stablecoin_id` | FK | Activo afectado |
| `episode_id` | entero | Agrupa las alertas del mismo episodio |
| `started_at` / `ended_at` | timestamp | Inicio y fin (fin nulo si está en curso) |
| `max_deviation_pct` | decimal | Desviación máxima con signo |
| `max_level` | texto | `alert` o `critical` |
| `direction` | texto | `below` o `above` |
| `severity` | texto | `mild`, `moderate`, `severe` o `collapse` (se fija al cerrar) |
| `anomaly_flag` / `anomaly_score` | bool / decimal | Resultado de la capa 2 |
| `source_confirmed` | bool | Si una segunda fuente coincide |
| `status` | texto | `ongoing`, `recovered`, `pending_verification` o `data_error` |
| `explanation` | texto | Explicación para el usuario |
| `config_version` | texto | Versión de `depeg.yaml` usada (trazabilidad) |

## 11. Recalibración y control de cambios

- Los umbrales se revisan **al cerrar cada sprint** durante el proyecto.
- Todo cambio de umbral se hace por **Pull Request** que modifique `config/depeg.yaml` y este documento, con la justificación y las métricas antes y después. 
- Se conserva un historial de versiones de la configuración.
- Tras un cambio relevante se reentrena el modelo y se repite el backtesting.

## 12. Aviso legal y lenguaje

CriptoRadar **informa y vigila**: una alerta indica que una stablecoin se ha desviado de su peg o muestra un comportamiento inusual. **No es una recomendación de inversión** ni predice precios.

- Los textos de las alertas no usan verbos como «compra», «vende» o «retira tus fondos».
- Las clasificaciones de riesgo (por ejemplo, activo de alta o baja varianza, o perfil de comportamiento) son **descriptivas del histórico**. No se generan carteras ni recomendaciones personalizadas.
- El aviso debe ser visible en **todas las páginas** de Power BI y Streamlit y en el informe.

## 13. Registro de decisiones y aprobación

### Decisiones para cerrar en H1.4.2

| Id | Decisión | Propuesta | Estado |
|---|---|---|---|
| D1 | Granularidad base del detector | Diaria (DefiLlama); horaria opcional | Pendiente |
| D2 | Umbrales iniciales | 0,50 % / 1,00 % / 3,00 % | Pendiente |
| D3 | Persistencia en datos diarios | 1 observación; cierre con 2 | Pendiente |
| D4 | Umbral de salida | 0,25 % | Pendiente |
| D5 | Variables de la capa 2 | `d_t`, `Δd_t`, `vol_7d`, `Δsupply_t` | Pendiente |
| D6 | Objetivo de falsas alarmas | ≤ 1 por stablecoin y mes | Pendiente |
| D7 | Eventos de validación | USDC 2023; UST 2022 si hay datos | Pendiente |
| D8 | Umbrales comunes o por stablecoin | Comunes ahora; revisar tras H4.1 | Pendiente |

### Aprobación

| Persona | Rol | Aprobado (sí / con cambios) | Fecha |
|---|---|---|---|
| Lena | Analista de datos | | |
| Tania | Analista de datos | | |
| Ray | Analista de datos | | |
| Franco | Analista de datos | | |
| David ??| Product Owner / cliente | | |

---

## Historial de versiones

| Versión | Fecha | Cambios | Autor |
|---|---|---|---|
| 0.1 | Sprint 0 | Borrador inicial (datos horarios) | Equipo |
| 0.2 | *(completar)* | Datos diarios, parámetros por granularidad, variables de la capa 2, registro de decisiones | *(completar)* |
