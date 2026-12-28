# CriptoRadar · Visión del producto

**v0.1 · Sprint 0** 

> **CriptoRadar avisa cuando una stablecoin deja de valer lo que dice valer, y te explica por qué. Además resume el riesgo de los principales criptoactivos de un vistazo, sin necesidad de programar.**

## El problema
Quien usa stablecoins como «dólar digital» da por hecho que valen siempre 1 $. Cuando se desvían (UST en 2022, USDC en marzo de 2023) la pérdida es inmediata, y la información está dispersa y llega en un lenguaje técnico. Las herramientas habituales muestran precios, pero pocas miden el riesgo y lo explican con claridad.

## Para quién
- **Usuario:** analista o persona interesada en el mercado. Consulta precios, volatilidad y correlaciones, ve qué stablecoins se han desviado de su peg y lee una explicación breve de cada alerta.
- **Administrador (el equipo):** mantiene la ingesta programada, las claves y los límites de las APIs, recalibra el umbral de depeg y reentrena el detector.

## Qué es el MVP
Datos por API → **base de datos propia** → análisis y modelos → **Streamlit** (usuario final) y **Power BI** (stakeholders).

- **10 criptoactivos y 6 stablecoins:** retornos, volatilidad, correlaciones y clusters por comportamiento.
- **Detector de depegs en dos capas:** umbral sobre la desviación del peg e Isolation Forest para comportamientos anómalos, con severidad y duración de cada episodio.
- **Índice de riesgo 0-100** por stablecoin y **alertas con explicación** en español.
- **Reproducción histórica** del depeg de USDC de marzo de 2023 como demostración.

## Qué nos diferencia
1. **Vigila riesgo, no predice precios.**
2. **Explica en lenguaje claro** cada alerta.
3. **Se valida con eventos reales** (backtesting), con sus limitaciones a la vista.
4. **Datos abiertos y reproducible** de punta a punta.

## Lo que NO es
No predice precios, no da señales de compra o venta y **no recomienda inversiones**. El aviso es visible en todas las páginas.

## Cómo sabremos que funciona
- Detecta el depeg de USDC de 2023 (y el de UST de 2022 si hay datos) con **como máximo una falsa alarma al mes por stablecoin** en periodos tranquilos.
- El pipeline se ejecuta solo y deja registro de los fallos.
- Una persona no técnica entiende el estado de una stablecoin **en 30 segundos**.
- Dashboards, app e informe entregados el **25 de enero**.

## Límites que asumimos
Datos diarios que pueden suavizar picos breves; precios de Binance medidos contra USDT (un *proxy*); `yfinance` no es una API oficial; pocos eventos reales de depeg, así que las métricas son orientativas.

## Calendario
Sprint 0 (15-23 dic) · Sprint 1 (28 dic-4 ene) · Sprint 2 (5-11 ene) · Sprint 3 (12-18 ene) · Sprint 4 (19-25 ene)
