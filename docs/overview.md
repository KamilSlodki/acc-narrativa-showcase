# Acc-narrativa — visión completa

**Lectura: 5 minutos.**

## Qué es Acc-narrativa

Acc-narrativa es un **pipeline rule-based de extracción y validación de catalizadores narrativos** sobre mercados de equity US. Su propósito real **no es operar capital** — es producir señales rigurosamente validadas para análisis humano disciplinado.

Combina seis capas en una sola arquitectura coherente:

1. Ingestión multi-fuente (42 RSS feeds + APIs financieras + scraping respetuoso de IR pages).
2. Clasificación determinista en 18 tipos de evento (earnings, M&A, FDA, contracts, insider, etc.).
3. Evidence Layer con 6 gates de validación (entity / source / event / sanity / spam / weight).
4. Risk Layer con WatchPromoter + Kelly sizing + ExitMonitor.
5. Edge Evaluator con magnitude scorer + two-lane classification (precision vs home-run).
6. Output a 6 cápsulas Telegram diarias + audit log JSONL append-only.

## Por qué existe

Los operadores y analistas que observan eventos de mercado reciben centenares de noticias al día. Las soluciones del mercado fallan sistémicamente:

- **Terminales caros** pensados para mesas institucionales (Bloomberg, Reuters Eikon) con coste mensual prohibitivo para uso individual.
- **Agregadores de noticias** sin scoring específico de señal accionable ni clasificación estructurada del evento.
- **Bots opacos basados en LLM** que devuelven listas sin trazabilidad de por qué algo fue marcado. Imposible auditar, imposible debuggear cuando una alerta es falsa.

Acc-narrativa aborda esto con disciplina institucional aplicada al uso individual: cada decisión rule-based es explicable, cada regla es testeable, cada salida es reproducible.

## Cómo funciona

### 1. Ingestión multi-fuente con circuit breaker

42 fuentes RSS configuradas (GlobeNewswire, PRNewswire, SEC EDGAR, Yahoo Finance, Defense.gov, etc.) + APIs financieras (Finnhub para news + insider Form 4, SAM.gov para government contracts, Alphavantage para precios) + scraping respetuoso de IR pages con BeautifulSoup multi-stage. Cada provider tiene su circuit breaker individual (`<NAME>_DISABLED=1`).

### 2. Clasificación NLP determinista en 18 clases

El clasificador opera sobre el item ingestado con reglas explícitas: `required_keywords` que deben aparecer, `optional_keywords` que suman confianza, `exclusion_keywords` que bloquean, patterns regex para casos estructurados, y confidence scoring por evento. Las 18 clases cubren earnings_beat / earnings_miss / guidance_raise / guidance_cut / merger_acquisition / fda_approval / fda_rejection / insider_buy / insider_sell / buyback / dividend / contract_win / product_launch / partnership / leadership_change / legal_settlement / restructuring / analyst_action. Cero LLM en este paso.

### 3. Entity resolution multi-stage

Resolver de tickers con cuatro etapas en cascada de coste creciente:
- **Etapa 1**: extracción directa de tag exchange (`NASDAQ: AAPL`) o CIK SEC.
- **Etapa 2**: matching contra diccionario extendido de empresas + fuzzy matching.
- **Etapa 3**: full-text fetch selectivo (solo si tiene URL + evento + source tier alto, threshold de coste).
- **Etapa 4**: API lookup contra OpenFIGI / SEC EDGAR.

Stats tracking por etapa para tuning continuo. Tasa de no-ticker bajó de ~69% a <30% sin sacrificar precision.

### 4. Evidence Layer con 6 gates

Validación en cadena:
- **G1 Sanity check**: estructura mínima del item.
- **G2 Source reliability**: provenance buckets (regulatory, journalism, pr_distribution, crypto, syndicator, low_quality, blacklist) con pesos diferenciales.
- **G3 Editorial spam (R1/R2)**: 8+ patrones (lawsuit keywords, investor alerts, class action).
- **G4 Entity validation**: confianza del entity match (STRONG / MEDIUM / WEAK / NONE).
- **G5 Event anchor**: consistencia entre contenido y evento reclamado.
- **G6 Source weight aggregation**: cálculo final con pesos por bucket.

Output: `TRADE_CANDIDATE` / `WATCH` / `CURATE` / `REJECT` con `reject_reason` documentado para audit.

### 5. Risk Layer con tres componentes

- **P1 WatchPromoter**: tracking stateful de WATCH items, auto-promotion si llega follow-up news compatible con evidencia fuerte (ej. `partnership` followed by `merger_acquisition` upgrades).
- **P2 KellySizer**: half-Kelly position sizing con caps (max % portfolio, min % entry), liquidity-aware, warnings si N pequeño / hit-rate bajo / P5 muy negativo.
- **P3 ExitMonitor**: scan diario de open positions contra new adverse events (delisting, fraud, dilution, regulatory red flags). Horizon de 30 días.

### 6. Edge Evaluator con two-lane system

Validación de edge por combinación `(event_type × horizon)`:
- **Precision Lane**: hit_rate ≥ threshold, mean positivo, N ≥ minimum samples.
- **Home-Run Lane**: prob_gt_5pct lower bound ≥ threshold, P95 positivo, size_hint=small.

Wilson CI lower bound (conservador) evita inferir edge sobre muestras pequeñas. Window map por event_type (earnings a 1d/5d, contracts a 10d/20d/60d) evita mezclar dinámicas heterogéneas.

### 7. Output: 6 cápsulas Telegram diarias

- `01_alerts.md` — TRADE_CANDIDATE only, confidence alto, eventos tradeables.
- `02_narratives.md` — theme clustering top 5-8 narrativas del día.
- `03_catalysts.md` — ledger completo (TRADE + WATCH) con fuente.
- `04_crypto.md` — señales Bitcoin/Ethereum/Solana exchange-agnostic.
- `05_emphasis.md` — watchlist residual con mention count (marcada no-tradeable).
- `06_edge.md` — reglas Edge validadas por horizon.

Critic Worker rule-based pre-Telegram aplica 5 reglas adversariales determinísticas (fail-safe: WARN no bloquea, BLOCK requiere 2+ criterios).

## A quién va dirigido

- **Operadores y analistas individuales** que necesitan procesar volumen de noticias financieras con disciplina y trazabilidad.
- **Equipos técnicos** que evalúen referencia de arquitectura para pipelines event-driven con NLP rule-based.
- **Recruiters / hiring managers** de roles AI / data infra que valoren disciplina metodológica + arquitectura ML temporal + observabilidad.

## Qué lo diferencia

- **Cero LLM en pipeline operativo**: decisión arquitectónica explícita por trazabilidad regulatoria + estabilidad operativa + iteración rápida.
- **45 ADRs versionadas** documentando cada decisión estructural.
- **4 000+ funciones de test** (conteo estático) sobre evidence layer, risk layer, reporters, NLP, integración y validación de research.
- **Veredicto de rentabilidad pre-registrado**: 20 pruebas con hipótesis y umbral fijados de antemano; resultado publicado tal cual (sin ventaja propia) y una cifra favorable retirada tras auditarla.
- **Decision matrix de 4 carriles** (TRADE / WATCH / CURATE / REJECT) con double validation.
- **Golden master methodology** con κ-audit protocol + dedup 3-step + versionado.
- **Benchmark mandatory walk-forward** contra SPY/QQQ + 6 niveles (B0-B6) con cost-aware evaluation.
- **K8s deployment-ready** con manifests completos + HPA + Prometheus annotation.
- **Critic Worker rule-based** pre-emisión con 5 reglas adversariales.
- **Pipeline orchestration declarativa** via YAML recipe (no imperativo `run.py`).

## Estado del proyecto

- **Pipeline técnico operativo**: 6 capas, 4 000+ tests, 18 narrativas, 6 gates, 6 cápsulas, K8s deployment-ready.
- **NO-GO de capital allocation**: el benchmark M8 cerró en NO-GO y el veredicto de rentabilidad (2026-10-06, 20 pruebas) cerró la búsqueda de ventaja propia por una frontera pre-registrada.
- **Modo actual**: discovery / research metodológico. Las señales abren hipótesis, no deciden capital.
- **En curso**: registros forward sin capital para las pruebas aún abiertas del catálogo y validación del valor de veto del sistema.

## Equipo y respaldo

Acc-narrativa es desarrollado por **SatData Solutions**, marca profesional de un consultor / desarrollador B2B con experiencia en sistemas backend, NLP rule-based, automation y compliance metodológico aplicado a producción. El proyecto sigue un sistema operativo de ingeniería propio con auditorías cross-proyecto, gates pre-merge / pre-deploy y trazabilidad por ADR.

Más detalles: [solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com).
