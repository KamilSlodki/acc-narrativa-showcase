# Acc-narrativa — Event-Driven Narrative Signal Pipeline

**Pipeline rule-based de extracción y validación de catalizadores narrativos sobre mercados de equity US: clasificador determinista de 18 tipos de evento + 6 gates de validación de evidencia (Entity / Source / Event / Gate / Sanity / Spam) + Risk Layer con Kelly sizing y exit monitoring + orquestación Prefect + deployment-ready Kubernetes. Diseñado con disciplina institucional: 45 ADRs versionadas, 4 000+ tests, suite de validación con golden master + benchmark mandatory. En modo discovery / research metodológico; NO emite recomendaciones de capital hasta cierre del milestone de validación.**

[![Status](https://img.shields.io/badge/status-research%20mode%20%C2%B7%20veredicto%20pre--registrado%20cerrado-yellow.svg)](#estado)
[![Approach](https://img.shields.io/badge/approach-rule--based%20%C2%B7%20explicable-blue.svg)](#por-qué-rule-based-y-no-llm)
[![Role](https://img.shields.io/badge/role-AI%20Systems%20Engineer%20%C2%B7%20NLP%2FSignals-blueviolet.svg)](#contacto)
[![Engineering Doctrine](https://img.shields.io/badge/engineering%20doctrine-5%20protocols%20%C2%B7%2060%2B%20files-9cf.svg)](#sistema-operativo-de-ingeniería-aplicado)
[![ADRs](https://img.shields.io/badge/ADRs-45%20versionadas-orange.svg)](#decisiones-arquitectónicas-seleccionadas)
[![Tests](https://img.shields.io/badge/tests-4000%2B-success.svg)](#madurez-técnica)
[![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20Prefect%20%7C%20spaCy%20%7C%20K8s-informational.svg)](#stack-técnico)

> **Para founding / staff AI roles** — pipeline rule-based de signals narrativos sobre equity US con clasificador determinista de 18 tipos de evento, 6 gates de validación de evidencia (Entity / Source / Event / Gate / Sanity / Spam), Risk Layer con Kelly sizing y exit monitoring, orquestación Prefect + Kubernetes con HPA, 45 ADRs versionadas, 4 000+ tests, golden master + benchmark mandatory + κ-audit + walk-forward, y un veredicto de rentabilidad pre-registrado y cerrado tras 20 pruebas (sin ventaja propia demostrable; ver [Estado](#estado)). Explicabilidad como invariante (cero LLM en pipeline de decisión).

<table>
<tr>
<td align="center" width="33%"><sub>METODOLOGÍA + DOCTRINA</sub><br/><b>45 ADRs · 4 000+ tests</b><br/><sub>20 pruebas pre-registradas · veredicto cerrado</sub></td>
<td align="center" width="33%"><sub>CLASIFICACIÓN + VALIDACIÓN</sub><br/><b>18 event classes · 6 gates</b><br/><sub>rule-based explicable · cero LLM en pipeline</sub></td>
<td align="center" width="33%"><sub>DEPLOY-READY</sub><br/><b>42 RSS sources · K8s + HPA</b><br/><sub>Prometheus instrumentado · health probes</sub></td>
</tr>
</table>

---

## El problema

Los analistas que operan sobre eventos de mercado (M&A, earnings, contratos gubernamentales, aprobaciones regulatorias) reciben **cientos de noticias al día** desde múltiples fuentes heterogéneas. Filtrar manualmente para distinguir un catalizador accionable de ruido es fatigoso y propenso a sesgo. Las soluciones del mercado fallan sistémicamente en estas dimensiones:

| Antipatrón sistémico de la industria | Patrón aplicado en Acc-narrativa |
|---|---|
| Modelos LLM opacos que no explican por qué un evento fue marcado → cero trazabilidad regulatoria | **Rule-based explicable**: cada decisión tiene la regla que la disparó documentada |
| Clasificador único binario (relevante / no) → pierde estructura del evento | **18 clases de evento** (earnings_beat, m&a, fda_approval, insider_buy, contract_award, etc.) con confidence scoring por clase |
| Sin entity resolution robusta → 60-70% de noticias caen como `no_ticker_assigned` | **Resolución multi-stage** (CIK direct → diccionario extendido → fuzzy matching → full-text fetch selectivo + APIs) |
| Sin source provenance → un PR distributor y SEC EDGAR pesan igual | **7 buckets de procedencia** (regulatory, journalism, pr_distribution, crypto, syndicator, low_quality, blacklist) con pesos diferenciales |
| Sistema reactivo puro → entra cuando el precio ya se movió | **Pre-event calendar layer**: anticipa con position_modifier reducido en ventanas previas a earnings / IR events conocidos |
| Una única métrica de edge (hit_rate) → over-filtering de outlier-hunters | **Two-lane system**: Precision Lane (consistent small wins) vs Home-Run Lane (occasional large) con Wilson CI lower bound |
| Validación con random K-fold sobre series temporales → leakage garantizado | **Golden master methodology** con κ-audit protocol + 3-step dedup + walk-forward benchmark mandatory |
| Sin liquidity gate → señales sobre microcaps con spreads > edge | **Liquidity filter configurable**: market cap, daily volume, spread, dollar-volume mínimos por horizon |

---

## La solución arquitectónica

Acc-narrativa es un pipeline de seis capas con responsabilidades estrictamente separadas, cada capa testeable de forma independiente:

1. **Ingestion**: feedparser sobre 42 fuentes RSS (GlobeNewswire, PRNewswire, SEC EDGAR, Yahoo Finance, Defense.gov, etc.) + APIs (Finnhub news + insider Form 4, SAM.gov government contracts, Alphavantage precios) + scraping respetuoso de IR pages con BeautifulSoup multi-stage selector.

2. **NLP Classification**: clasificador determinista de 18 tipos de evento con `required_keywords` / `optional_keywords` / `exclusion_keywords` + patterns regex + confidence scoring por evento. Cero LLM en el pipeline.

3. **Evidence Layer (Block 0 + 6 gates)**: Sanity check → Source reliability (7 buckets de procedencia con pesos diferenciados) → Editorial spam (R1/R2) → Entity resolution (multi-stage CIK → dictionary → fuzzy → full-text) → Event anchor (consistency between content and claimed event) → Source weight aggregation. Output: `TRADE_CANDIDATE` / `WATCH` / `REJECT` con `reject_reason` documentado.

4. **Risk Layer (P1-P3)**: WatchPromoter (auto-upgrade WATCH→TRADE en follow-up) + KellySizer (half-Kelly con caps + liquidity-aware) + ExitMonitor (stop-loss, profit-taking, news-triggered exits con horizon 30 días).

5. **Edge Evaluator**: validación por (event_type × horizon) con magnitude scorer + two-lane classification + window map por evento (earnings 1d/5d, contracts 10d/20d/60d). Reglas Wilson CI lower bound para evitar inferir edge sobre muestras pequeñas.

6. **Output**: 6 cápsulas Telegram diarias (`01_alerts` TRADE_CANDIDATE only, `02_narratives` theme clustering, `03_catalysts` ledger completo, `04_crypto` señales exchange-agnostic, `05_emphasis` watchlist residual marcada no-tradeable, `06_edge` reglas M6 validadas) + audit log JSONL append-only + storage en `artifacts/daily/YYYY-MM-DD/`.

---

## Pipeline en acción

```mermaid
flowchart LR
    SOURCES[42 RSS sources<br/>+ APIs<br/>+ IR pages]
    INGEST[Ingest Layer<br/>feedparser + BeautifulSoup<br/>respectful pacing]
    NLP[NLP Classification<br/>18 event classes<br/>rule-based]
    EVIDENCE[Evidence Layer<br/>6 gates validation]
    DECISION{Decision<br/>TRADE / WATCH / REJECT}
    RISK[Risk Layer<br/>P1 WatchPromoter<br/>P2 KellySizer<br/>P3 ExitMonitor]
    EDGE[Edge Evaluator<br/>magnitude scorer<br/>two-lane system]
    OUTPUT[6 Telegram Capsules<br/>+ audit log JSONL]

    SOURCES --> INGEST --> NLP --> EVIDENCE --> DECISION
    DECISION -->|TRADE| RISK
    DECISION -->|WATCH| RISK
    DECISION -->|REJECT| OUTPUT
    RISK --> EDGE --> OUTPUT

    style EVIDENCE fill:#fee,stroke:#c00
    style RISK fill:#ffe,stroke:#cc0
    style EDGE fill:#eef,stroke:#06c
```

---

## Arquitectura — notación C4

### Nivel 1 — Contexto

```mermaid
flowchart TB
    subgraph ext["External Systems"]
        RSS["42 RSS sources<br/>GlobeNewswire · PRNewswire<br/>SEC EDGAR · Yahoo Finance<br/>Defense.gov · etc."]
        APIS["News/Data APIs<br/>(Finnhub · SAM.gov<br/>Alphavantage · Newsdata)"]
        IR["IR Pages<br/>(HTML scraping)"]
        TG["Telegram Bot API<br/>(6 daily capsules)"]
    end

    subgraph actors["Actors"]
        OWNER["Owner / Researcher<br/>(discovery mode · no auto-trade)"]
        AUDITOR["Auditor / Reviewer<br/>(post-mortem + benchmark)"]
    end

    ACC["Acc-narrativa<br/>Event-driven signal pipeline<br/>rule-based · 18 event classes"]

    OWNER -->|"trigger run · review capsules"| ACC
    AUDITOR -->|"replay · benchmark vs SPY/QQQ"| ACC

    RSS -->|"feed XML"| ACC
    APIS -->|"REST/JSON"| ACC
    IR -->|"HTML public pages"| ACC
    ACC -->|"6 capsule files +<br/>alert messages"| TG

    classDef system fill:#2962FF,stroke:#1E88E5,color:white
    classDef external fill:#00C853,stroke:#00E676,color:white
    classDef actor fill:#757575,stroke:#9E9E9E,color:white
    class ACC system
    class RSS,APIS,IR,TG external
    class OWNER,AUDITOR actor
```

### Nivel 2 — Contenedores

```mermaid
flowchart TB
    subgraph boundary["Acc-narrativa Pipeline"]
        subgraph ingest_tier["Ingest Tier"]
            RSS_FETCH["RSS Fetcher<br/>feedparser + circuit breaker"]
            API_FETCH["API Fetchers<br/>Finnhub · SAM.gov · etc"]
            HTML_SCRAPE["IR Page Scraper<br/>BeautifulSoup multi-stage"]
        end

        subgraph nlp_tier["NLP Tier"]
            CLASSIFIER["18-class Event Classifier<br/>rule-based · confidence scoring"]
            ENTITY["Entity Resolver<br/>multi-stage CIK → dictionary<br/>→ fuzzy → full-text → APIs"]
        end

        subgraph evidence_tier["Evidence Layer (6 gates)"]
            G1["Sanity check"]
            G2["Source reliability<br/>(7 buckets)"]
            G3["Editorial spam R1/R2"]
            G4["Entity validation"]
            G5["Event anchor"]
            G6["Source weight aggregation"]
            DECISION["Decision Engine<br/>TRADE / WATCH / CURATE / REJECT"]
        end

        subgraph risk_tier["Risk Layer (P1-P3)"]
            P1["WatchPromoter<br/>auto-upgrade on follow-up"]
            P2["KellySizer<br/>half-Kelly + liquidity-aware"]
            P3["ExitMonitor<br/>stops + news-triggered exits"]
        end

        subgraph edge_tier["Edge Evaluator"]
            MAGNITUDE["Magnitude Scorer<br/>Wilson CI lower bound"]
            TWO_LANE["Two-Lane Classifier<br/>Precision · Home-Run"]
            CALENDAR["Pre-Event Calendar<br/>position_modifier"]
        end

        subgraph output_tier["Output & Storage"]
            CRITIC["Critic Worker<br/>5 rules pre-Telegram"]
            CAPSULES["6 Daily Capsules<br/>alerts · narratives · catalysts<br/>crypto · emphasis · edge"]
            AUDIT[("Audit Log JSONL<br/>append-only")]
            ARTIFACTS[("Artifacts<br/>daily/YYYY-MM-DD/")]
        end

        subgraph obs_tier["Observability"]
            METRICS["Prometheus metrics<br/>signals_total · trade_pnl<br/>active_positions · etc."]
            HEALTH["FastAPI<br/>/health · /ready · /metrics"]
            ALERTS["Telegram health-check<br/>HEALTHY · DEGRADED · FAILED"]
        end
    end

    subgraph external["External"]
        SOURCES["RSS + APIs + IR"]
        TG["Telegram"]
    end

    SOURCES --> RSS_FETCH
    SOURCES --> API_FETCH
    SOURCES --> HTML_SCRAPE
    RSS_FETCH --> CLASSIFIER
    API_FETCH --> CLASSIFIER
    HTML_SCRAPE --> CLASSIFIER
    CLASSIFIER --> ENTITY
    ENTITY --> G1 --> G2 --> G3 --> G4 --> G5 --> G6 --> DECISION
    DECISION -->|TRADE/WATCH| P1
    P1 --> P2 --> P3
    P3 --> MAGNITUDE
    MAGNITUDE --> TWO_LANE
    TWO_LANE --> CALENDAR
    CALENDAR --> CRITIC
    DECISION -->|REJECT| AUDIT
    CRITIC --> CAPSULES
    CAPSULES --> TG
    CRITIC --> AUDIT
    DECISION --> ARTIFACTS
    P3 --> METRICS
    METRICS --> HEALTH
    HEALTH --> ALERTS

    classDef ingest fill:#FF6D00,stroke:#FF9100,color:white
    classDef nlp fill:#7C4DFF,stroke:#651FFF,color:white
    classDef evidence fill:#D32F2F,stroke:#B71C1C,color:white
    classDef risk fill:#FBC02D,stroke:#F57F17,color:black
    classDef edge fill:#2962FF,stroke:#1E88E5,color:white
    classDef output fill:#388E3C,stroke:#1B5E20,color:white
    classDef obs fill:#00BFA5,stroke:#1DE9B6,color:white
    classDef external fill:#757575,stroke:#9E9E9E,color:white

    class RSS_FETCH,API_FETCH,HTML_SCRAPE ingest
    class CLASSIFIER,ENTITY nlp
    class G1,G2,G3,G4,G5,G6,DECISION evidence
    class P1,P2,P3 risk
    class MAGNITUDE,TWO_LANE,CALENDAR edge
    class CRITIC,CAPSULES,AUDIT,ARTIFACTS output
    class METRICS,HEALTH,ALERTS obs
    class SOURCES,TG external
```

**Detalles arquitectónicos**:

- **Pipeline de 6 capas con responsabilidades aisladas** → cada capa testable independientemente. Si la NLP falla, el Evidence Layer no procesa basura; si el Risk Layer falla, la pipeline no emite señales.
- **Critic Worker rule-based pre-Telegram** (ADR-063) — 5 reglas adversariales determinísticas detectan drifts antes de notificación al usuario. Fail-safe: WARN no bloquea, BLOCK requiere 2+ criterios.
- **Pipeline orchestration via YAML recipe** (ADR-064) — recipe declarativa con versionado + loader, sustituye al imperativo `run.py`. Audit trail explícito.
- **Entity resolution multi-stage** (ADR-056) — 4 etapas con coste marginal escalonado. Tasa de no-ticker bajó de 69% a <30% sin sacrificar precision.
- **Two-lane system** (ADR-061) — separa Precision Lane (hit_rate alto, mean+ positive) de Home-Run Lane (P95 alto, prob>5% lower bound), evitando over-filtering uniforme.

---

## Stack técnico

| Capa | Tecnología | Notas |
|------|------------|-------|
| Lenguaje | Python 3.11+ | Async + Pydantic v2 |
| API server | FastAPI 0.115 + Uvicorn 0.30 | Endpoints /health · /ready · /metrics + dashboard mode |
| Orquestación | Prefect 3.0 | Workflow declarativo, cron diario configurable |
| NLP | spaCy 3.7 + scikit-learn 1.5 + hmmlearn 0.3 | Cero LLM en pipeline |
| Data | Pandas 2.2 + Polars 1.6 + PyArrow 17 | Dual engine para perf |
| HTTP | Requests 2.32 + httpx 0.27 + tenacity 8.5 | Retry + circuit breaker |
| RSS / scraping | feedparser 6.0 + BeautifulSoup 4 + lxml 5 | 42 fuentes con failover |
| Notificaciones | python-telegram-bot 21 | 6 cápsulas diarias |
| State / persistence | SQLite (dev) + PostgreSQL (prod) + Alembic | File-based artifacts diarios JSONL + MD |
| Observabilidad | prometheus-client 0.21 | 8+ métricas custom + K8s scraping annotation |
| Tests | pytest 8.3 | **4 000+ funciones de test** (conteo estático) |
| Containerización | Docker multi-stage + docker-compose | 3 servicios: app · scheduler · test |
| Deploy | Kubernetes manifests + HPA | requests 250m CPU / 512Mi RAM · HPA 2-10 réplicas |
| CI/CD | GitHub Actions + pre-commit hooks + detect-secrets | ci.yml + daily-pipeline.yml |

---

## Decisiones arquitectónicas seleccionadas

45 ADRs versionadas en el proyecto privado. Siete que ejemplifican el criterio aplicado:

| ADR | Decisión | Por qué importa |
|---|---|---|
| **ADR-052** | Trading Decision Matrix con 4 carriles (TRADE_CANDIDATE / WATCH / CURATE / REJECT) + double validation (Evidence Layer + Edge validation) | Distingue precisamente entre "emitir señal" y "ejecutar". Patrón sistémico transferible a cualquier bot de decisión: dos puertas independientes (entity + historical) previenen falsos positivos. |
| **ADR-053** | Risk Layer con P1-P3 (WatchPromoter + KellySizer half-Kelly + ExitMonitor 30d horizon) | Cierra el ciclo señal→ejecución. Watch promotion permite escalar evidencia sin forzar decisión inmediata. Kelly aplicado a trading de catalysts con caps explícitos. Exit monitoring stateful. |
| **ADR-058** | Extended horizons (1d/5d/10d/20d/40d/60d) + LiquidityFilter configurable (market cap, daily volume, spread, dollar-volume mínimos) | Problema real: backtest a 1d/10d pero hold real 1-3 meses. Edge en microcaps sin liquidity gate = academic. Patrón aplicable a equity/crypto/futures. |
| **ADR-063** | Critic Worker rule-based pre-Telegram con 5 reglas determinísticas (R-CRIT-1 a R-CRIT-5) | Patrón adversarial sin LLM. Cierra loop entre generación (pipeline) y consumo (usuario). Fail-safe explícito: WARN no bloquea, BLOCK requiere 2+ criterios. Cada rule es función pura testeable. |
| **ADR-064** | Pipeline orchestration via YAML recipe (`conf/pipeline.yaml`) + loader Python en vez de imperativo `run.py` | Audit trail / versionado explícito. Declaration over imperative. Migración futura a Prefect/DAG facilitada. Patrón replicable. |
| **ADR-VAL-GOLDEN-V1** | Golden Master Dataset Methodology con κ-audit protocol (Cohen's κ > 0.75 sobre 30 items) + 3-step dedup (URL hash, content hash, tuple conflict-flag) + versionado | Ciencia reproducible. Formaliza "validación de labels" sin mano de obra infinita. κ > 0.75 es estándar de la industria. Patrón generalizable a cualquier ML temporal con etiquetado humano. |
| **ADR-VAL-BENCHMARK-MANDATORY** | 6 benchmarks (B0=cash, B1=SPY, B2=QQQ, B3=bot-only, B4=bot+Sentinel, B5=full, B6=full+cost-gate) + walk-forward 12m + decision matrix de 4 escenarios | Responde "¿el sistema aporta α sobre pasivo?" de forma honesta. Cost-aware, walk-forward, multi-layer ablation. Metodología financiera estándar (Bailey-López de Prado). |

(Las 19 ADRs restantes cubren security hardening, CI/CD, source provenance, IR scraping, pre-event calendar, two-lane magnitude scorer, ticker resolution, emphasis classification, inline citations & tagging, etc. No se publican individualmente para preservar IP — algunas contienen thresholds calibrados — pero la metodología es replicable.)

---

## Retos técnicos resueltos

Ocho retos técnicos / arquitectónicos resueltos durante el proyecto. Estructura fija **Síntoma → Causa raíz → Fix → Lección**.

<details open>
<summary><b>1. Clasificación NLP de items watchlist sin cobertura (ADR-062)</b></summary>

- **Síntoma**: items del stream emphasis (watchlist del usuario) nunca pasaban por el clasificador de eventos. Un catalizador real de M&A en una empresa observada aparecía con `confidence=0.0, event_type=null`, ocultándose.
- **Causa raíz**: arquitectura asimétrica — el pipeline principal ejecutaba `EventDetector` pero el reporter de emphasis construía items **bypassing** el clasificador. Decisión histórica: "emphasis = observabilidad pura". Incorrecta para watchlist activa del usuario.
- **Fix**: instanciar `EventDetector` también dentro de `EmphasisReporter`, clasificar in-place, emitir `promoted.jsonl` con umbral configurable. Separación clara: cápsula legible no-tradeable vs feed máquina con evidencia completa.
- **Lección**: arquitecturas asimétricas que tratan a la watchlist del usuario como "menos importante" generan atajos de incoherencia. Unificar el pipeline de detección; escalonar después en scoring.

</details>

<details>
<summary><b>2. Tasa no-ticker del 69% por resolución mono-stage (ADR-056)</b></summary>

- **Síntoma**: ~69% de items rechazados como `no_ticker_assigned` en análisis representativo. Causas: snippets RSS cortos sin tag de exchange, nombres de empresa sin patrón canónico, falta de mapeos CIK→ticker. Catalizadores válidos descartados upstream.
- **Causa raíz**: resolver mono-stage — extrae tag exchange directo o CIK, si falla → rechaza. Sin fallback a diccionario extendido, fuzzy matching, scraping de full-text o APIs (OpenFIGI / SEC EDGAR).
- **Fix**: pipeline de 4 etapas con coste marginal escalonado: (1) resolución directa, (2) diccionario extendido de empresas + fuzzy matching, (3) full-text fetch selectivo con threshold de coste, (4) API lookup. Stats tracking por etapa para tuning continuo.
- **Lección**: tasas de rechazo upstream > 60% indican arquitectura de fallback insuficiente. El coste marginal de etapas adicionales (diccionario en cache, fuzzy, HTTP selectivo) es mínimo comparado con el valor de recuperar recall sin sacrificar precision.

</details>

<details>
<summary><b>3. Sistema reactivo puro sin anticipación de calendarios conocidos (ADR-055)</b></summary>

- **Síntoma**: el pipeline genera señales **después** de que el catalizador ocurra. Earnings anunciado → noticia → procesamiento → signal. El precio ya se movió en afterhours antes de que la señal llegue.
- **Causa raíz**: no existe módulo de calendario de eventos pre-anunciados (earnings dates, investor days, guidance windows). El sistema solo reacciona, no anticipa.
- **Fix**: nuevo módulo `EventCalendar` que carga eventos conocidos (SEC 10-Q/10-K, IR pages, manual entries). Genera `PreEventSignal` con `position_modifier` decreciente según proximidad. Integración con `KellySizer` para escalar posición por `position_modifier`. Separación clara entre **reactive mode** (Evidence Layer + Edge) y **anticipation mode** (calendar + modified Kelly).
- **Lección**: trading systems sin pre-event layer pierden edge en eventos conocidos. Dicotomía importante: anticipation ≠ prediction. El calendario es confirmable externamente (SEC filings); anticipation es timing-aware, no price-predictive.

</details>

<details>
<summary><b>4. Single-lane edge enmascarando heterogeneidad precision vs home-run (ADR-061)</b></summary>

- **Síntoma**: Edge Evaluator calculaba métricas agregadas (hit_rate, mean) pero no exportaba P95 ni probabilidades de movimientos grandes. Eventos con hit_rate marginal pero P95 alto (outlier-hunters) se filtraban porque aplicaba gates de precision uniformemente.
- **Causa raíz**: modelo de métricas incompleto (solo hit_rate, mean, p5) + sistema single-lane. No distinguía entre estrategias de consistent small wins vs occasional home-runs. Sin Wilson CI lower bound para tamaños pequeños.
- **Fix**: magnitude metrics expandidas (`prob_gt_5pct_lb`, `prob_gt_10pct_lb`, `mean_top_decile`) con Wilson lower bound conservador. Two-lane classification: Precision Lane (hit_rate alto, mean+ positivo, N suficiente) vs Home-Run Lane (prob>5% LB alta, P95+ positivo, size_hint=small). Window map por event_type para no mezclar dinámicas (earnings a 1d/5d, contracts a 10d/20d/60d).
- **Lección**: optimizar una métrica única sobre regímenes heterogéneos causa over-filtering. Multi-lane + conservative lower bounds (Wilson CI) separa estrategias sin sacrificar recall de outliers.

</details>

<details>
<summary><b>5. Falsas extracciones de headlines genéricos en IR scrapers (ADR-054)</b></summary>

- **Síntoma**: la cápsula de emphasis mostraba "Latest news | <Company> Inc." en lugar de headlines reales de press releases. Las IR pages usan estructuras HTML heterogéneas con titulares genéricos como link text ("Read more", "View press release") separados del headline real en sibling elements.
- **Causa raíz**: regex simple + extracción de texto de `<a>` sin contexto de contenedor. Sin CSS selector sofistication para identificar article containers ni blocklist de títulos genéricos.
- **Fix**: scraper sofisticado con BeautifulSoup. CSS selector multi-etapa (article containers tipo `article.press-release`, `div.news-item`, etc.). Dentro de contenedores, busca headlines en `h1-h4`, `.title`, `.headline`. Blocklist de 30+ términos genéricos. Validación: longitud mínima, URL patterns esperables. Fallback graceful si BeautifulSoup no disponible.
- **Lección**: parsers de HTML user-generated content requieren multi-etapa: (1) identificar contenedores, (2) buscar dentro, (3) validar contra genéricos, (4) fallback. Extracción naive de texto = basura garantizada.

</details>

<details>
<summary><b>6. Falta de framework BUY vs WATCH vs CURATE (decisión ambigua) (ADR-052)</b></summary>

- **Síntoma**: el sistema detectaba eventos y generaba alertas pero sin matriz explícita de cuándo ejecutar vs monitorear vs ignorar. Evidence Layer producía TRADE_CANDIDATE/WATCH/REJECT pero sin regla unificada de ejecución. Los WATCH sin ticker se iban al vacío.
- **Causa raíz**: ausencia de matriz de decisión. Múltiples fuentes generaban catalysts pero sin framework unificado que conectara Evidence Layer → Edge Validation → Decision Output.
- **Fix**: Trading Decision Matrix explícito de 4 carriles. TRADE_CANDIDATE + trade-enabled segment en Edge → BUY (double validation). TRADE_CANDIDATE sin edge → MONITOR. WATCH (weak entity) → esperar follow-up con evidencia fuerte (48h). WATCH_NO_TICKER → CURATE (discovery, no trading). REJECT → ignore. Signal lanes con archivos de salida separados. SelectiveEnricher activado para upgradear weak→strong evidence con full-text.
- **Lección**: trading systems sin decisión matrix explícita degradan en tuberías inconsistentes. Separación clara de lanes (trade/watch/curate/reject) previene atajos de sobre-simplificación ("si hay alerta, ejecuta").

</details>

<details>
<summary><b>7. Risk layer incompleto: watch promotion, sizing, exit monitoring (ADR-053)</b></summary>

- **Síntoma**: el sistema generaba WATCH items cuando la noticia era weak evidence pero no había mecanismo para "promover" WATCH a TRADE_CANDIDATE cuando follow-up news llegaba con evidencia fuerte. Sin position sizing (¿cuánto?) ni exit signals (¿cuándo vender?).
- **Causa raíz**: arquitectura de tres capas (Evidence → Edge → Report) sin capa de riesgo integradora. Evidence Layer hacía binario (TRADE vs WATCH) pero riesgo requiere: (1) escalada temporal (watch→trade), (2) tamaño (Kelly), (3) monitoreo (exit).
- **Fix**: Risk Layer con tres componentes. **P1 WatchPromoter**: stateful tracking, auto-promote si compatible follow-up con strong evidence (partnership → m&a, guidance_raise → earnings_beat). Persistencia en JSON. **P2 KellySizer**: Kelly Criterion con caps (max %, min %, half-Kelly default). Warnings si N pequeño, hit-rate bajo o P5 muy negativo. **P3 ExitMonitor**: scan diario de open positions vs new adverse events.
- **Lección**: trading systems sin risk layer operan binario (on/off). Watch promotion permite escalar evidencia sin forzar decisión inmediata. Position sizing separado de detection previene sobre-apalancamiento. Exit monitoring cierra el loop de monitoreo.

</details>

<details>
<summary><b>8. Liquidity gate ausente: edge erosionado por spreads en microcaps (ADR-058)</b></summary>

- **Síntoma**: el Edge Evaluator validaba hit_rate sobre catalysts sin considerar liquidez. Catalysts detectados sobre large-caps (líquidos) y microcaps (bid-ask 50+ bps) tenían el mismo peso. Edge nominal de 1% en microcap se erosionaba completamente con slippage + costes.
- **Causa raíz**: Returns Calculator y Edge Evaluator asumían liquidez uniforme. No existía filtro de microcaps, spreads, volumen. Time horizons limitados a 1d/5d/10d, sin swing trading 20d-60d que requieren mayor liquidez.
- **Fix**: extended horizons (1d, 5d, 10d, 20d, 40d, 60d) + `LiquidityFilter` configurable con perfiles (Conservative / Moderate / Aggressive) — criterios: min daily volume, min market cap, max spread bps, min shares/day. Filter ejecuta pre-Edge validation. `CatalystReturn` expandido con returns multi-horizon, exit prices, avg dollar volume. KellySizer intenta todos los horizons aceptables.
- **Lección**: edge sin liquidity gate = academic. Spreads y slippage marginales en large-caps son catastróficos en microcaps. Extended horizons revelan que swing trading requiere liquidez mayor que day trading; filtros deben ajustar por horizon.

</details>

<details>
<summary><b>9. Veredicto pre-registrado de rentabilidad: 20 pruebas, sin ventaja propia, y una cifra favorable retirada (2026-10)</b></summary>

- **Síntoma / contexto**: un pipeline técnicamente completo no demuestra que sus señales ganen dinero. El riesgo real era seguir probando variantes hasta que alguna saliera bien por azar.
- **Causa raíz**: sin hipótesis, muestra y umbral fijados de antemano, cada prueba nueva es una oportunidad más de sobreajuste, y un resultado favorable aislado no es distinguible de ruido.
- **Fix**: catálogo de 20 pruebas con hipótesis, N y veredicto por prueba (benchmark contra SPY/QQQ, walk-forward fuera de muestra, contrafactuales, placebo emparejado, event studies por familia, registros forward), todas netas de un umbral de costes declarado. Una ADR fijó antes de la última prueba que un resultado negativo cerraba la búsqueda; salió negativo y se cerró. El único resultado favorable (un factor público de momentum) se auditó aparte: la cifra de cabecera estaba inflada por un tramo sin historial contabilizado en liquidez y por concentración sectorial del universo elegido a posteriori, y se retiró.
- **Lección**: el entregable de un sistema de research no es una señal que funcione, es un veredicto que se pueda defender. Pre-registrar la frontera de parada y auditar con el mismo rigor los resultados favorables que los desfavorables es lo que evita publicar una ventaja que no existe.

</details>

---

## Por qué rule-based y no LLM

Decisión arquitectónica explícita y declarada en `CLAUDE.md` del proyecto (INV-AN-04 del manifest Central):

- **Trazabilidad regulatoria**: cada decisión es explicable y auditable. Cualquier alerta puede reproducirse mostrando la regla disparada y los inputs.
- **Estabilidad operativa**: cero deriva de modelo, cero retraining, cero impacto de degradación silenciosa.
- **Coste cero de inferencia**: ejecutable en hardware mínimo (250m CPU / 512Mi RAM).
- **Iteración rápida**: cambiar una regla es un commit testeable, no un experimento ML con backtest.
- **Debug determinista**: dado el mismo input, mismo output. Reproduce trivial.

El ML / LLM puede ser una capa adicional cuando la cobertura rule-based llegue a su techo. Hoy no es el cuello de botella; el cuello es la **calidad del golden set y la disciplina metodológica de validación**.

---

## Escala y operación

| Dimensión | Valor actual | Notas |
|---|---|---|
| **Fuentes RSS configuradas** | 42 | GlobeNewswire, PRNewswire, SEC EDGAR, Yahoo Finance, Defense.gov, etc. |
| **Watchlist (sectorial)** | ~60 tickers US large-cap | Tech / Defense / Healthcare / Finance / Transport / Energy + dynamic discovery |
| **Frecuencia** | Diaria configurable (cron 06:15 UTC) | Cron del workflow desactivado; ejecución bajo demanda (corridas manuales registradas) |
| **Cápsulas Telegram emitidas** | 6 por run | alerts · narratives · catalysts · crypto · emphasis · edge |
| **Infraestructura K8s** | requests 250m CPU / 512Mi RAM · limits 1000m / 2Gi | HPA 2-10 réplicas · scraping Prometheus anotado |
| **Tests** | **4 000+ funciones de test** | pytest 8.3 · conteo estático sobre el repositorio privado · evidence layer, risk layer, reporters, NLP, integración y validación de research |
| **ADRs versionadas** | 45 | Serie numerada + ADR-VAL-* + ADR-OPS-* + ADRs de pre-registro por prueba |
| **Database** | SQLite (dev) · PostgreSQL (prod) | Alembic migrations |
| **Storage operacional** | `artifacts/daily/YYYY-MM-DD/` JSONL + Markdown | Sin DB externa para artefactos diarios |
| **Observabilidad** | Prometheus + `/health` + `/ready` + `/metrics` + Telegram alerts | HEALTHY · DEGRADED · FAILED · UNKNOWN |
| **CI/CD** | GitHub Actions (`ci.yml` + `daily-pipeline.yml`) + pre-commit hooks + detect-secrets | ruff · lint · tests críticos |

---

## Estado

| Componente | Estado |
|---|---|
| Ingest RSS multi-fuente | Producción técnica · 42 sources con circuit breaker |
| Clasificador 18 narrativas | Producción técnica · rule-based determinista |
| Evidence Layer 6 gates | Producción técnica · validado por test suite |
| Risk Layer P1-P3 | Producción técnica · WatchPromoter + Kelly + ExitMonitor |
| Edge Evaluator | Producción técnica · two-lane + magnitude scorer |
| 6 Telegram capsules | Producción técnica · emisión bajo demanda |
| K8s deployment | Templates completos · no deployed actualmente |
| **Capital allocation** | **NO-GO**. El benchmark M8 cerró en NO-GO y el veredicto de rentabilidad (2026-10-06, 20 pruebas) cerró la búsqueda de ventaja propia por una frontera fijada antes de ver el resultado |
| **Veredicto de rentabilidad** | Comprar por narrativa o catalizador positivo: refutado con potencia estadística. Lo que se sostiene es un factor público de momentum (no es ventaja propia) y el valor de veto del sistema (candidato, no validado) |
| Modo operativo actual | **Discovery / research metodológico** · señales abren hipótesis, NO deciden capital |

---

## Roadmap

**Completado**

- [x] Pipeline 6 capas operativo técnicamente.
- [x] 18-class event classifier rule-based.
- [x] 6 gates de Evidence Layer.
- [x] Risk Layer P1-P3 (WatchPromoter + Kelly + Exit).
- [x] Edge Evaluator con magnitude scorer + two-lane.
- [x] Pre-event calendar layer.
- [x] 6 cápsulas Telegram diarias.
- [x] 45 ADRs versionadas.
- [x] 4 000+ funciones de test.
- [x] Benchmark M8 contra SPY/QQQ ejecutado: NO-GO.
- [x] Catálogo de 20 pruebas de rentabilidad con hipótesis, tamaño de muestra y umbral declarados de antemano; veredicto cerrado el 2026-10-06.
- [x] Auditoría posterior del único resultado favorable: la cifra de cabecera resultó inflada por dos artefactos de medida y se retiró (2026-10-19).
- [x] K8s deployment manifests + HPA.
- [x] Observabilidad Prometheus + health probes.
- [x] CI/CD GitHub Actions + pre-commit + detect-secrets.
- [x] Pipeline orchestration via YAML recipe.
- [x] Critic Worker rule-based pre-Telegram.

**En curso (seguimiento forward, sin capital)**

- [ ] Registros forward que siguen acumulando muestra para las pruebas aún abiertas del catálogo.
- [ ] Validar o descartar el valor de veto (lo que el sistema rechaza) con más de un régimen de mercado.

**Roadmap condicional (solo si alguna prueba abierta supera su umbral pre-registrado)**

- [ ] Sentinel layer adicional sobre señales emitidas.
- [ ] Métricas Prometheus + alerting visual dashboard.
- [ ] Soporte para más tipos de evento (currently 18 → target 25+).
- [ ] Multi-tenant readiness (currently single-user).

---

## Compliance y honestidad operacional

- **Estado regulatorio**: research mode · no operación con capital · no servicio a terceros · sin obligaciones MiFID aplicables al sistema actual.
- **Veredicto publicado tal cual salió**: el benchmark M8 cerró en NO-GO y el catálogo de 20 pruebas (2026-10-06) concluyó que el sistema no tiene ventaja propia demostrable con estos datos. La frontera de parada estaba escrita en una ADR antes de ejecutar la última prueba; se cumplió y la búsqueda se cerró. Sistema en modo research.
- **Retirada de una cifra propia**: el único resultado favorable del catálogo (un factor público de momentum) se auditó después. Su cifra de cabecera estaba inflada por un tramo sin historial suficiente contabilizado en liquidez y por concentración sectorial del universo elegido a posteriori. Se corrigió en el propio documento de veredicto.
- **Posiciones del owner en tracking research**: cualquier posición personal del owner como trader se mantiene en tracking research manual separado, **NO** corresponde a recomendaciones del bot. El bot abre hipótesis; el owner aplica filtro triple antes de cualquier decisión.
- **No automatización de trading**: cero conexión con brokers. Pipeline emite cápsulas Telegram para revisión humana.
- **Scraping respetuoso**: rate limiting + delays + compliance con robots.txt. 42 fuentes RSS son feeds públicos.
- **Cero LLM en pipeline**: decisión arquitectónica explícita (INV-AN-04). Toda lógica de decisión es rule-based y reproducible.
- **Audit trail completo**: cada señal emitida o descartada queda registrada con `reject_reason` o `accept_reason` en log JSONL append-only.
- **Secrets management**: redacting formatter automático en logs · `.env` siempre fuera de git · pre-commit hooks con detect-secrets baseline.

---

## Documentación

- [docs/overview.md](docs/overview.md) — visión completa, lectura 5 min.
- [docs/architecture.md](docs/architecture.md) — arquitectura detallada por capas.
- [docs/methodology.md](docs/methodology.md) — metodología de validación (golden master + benchmark mandatory + κ-audit).
- [docs/metrics.md](docs/metrics.md) — madurez técnica + SLOs en investigación.

---

## Lo que este repositorio NO ofrece

- **No es un servicio comercial de señales**. No acepta capital de terceros, no emite recomendaciones de inversión.
- **No publica thresholds calibrados** del scoring, ni la watchlist literal del owner, ni la metodología fina del tuning (parámetros propietarios).
- **No usa LLM** en el pipeline operativo (decisión deliberada).
- **No es asesoramiento financiero**. Es un framework metodológico de extracción y validación de catalizadores narrativos.
- **No emite recomendaciones de trading**: las cápsulas son inputs para análisis humano disciplinado, no decisores de capital.

---

## Sobre el patrón aplicado

Acc-narrativa documenta el patrón "**event-driven signal pipeline rule-based con validación disciplinada**" aplicable a otros dominios:

- **Regulatory monitoring**: detección de eventos regulatorios en SEC/CNMV/FDA con clasificación + entity resolution + gates de evidencia.
- **Supply chain disruption alerts**: monitoreo de events sobre proveedores con anti-bot mitigation + dedup + governance.
- **Compliance event detection**: AML/CFT, sanciones, KYC events con audit trail completo.
- **News monitoring con NLP rule-based**: cualquier dominio donde la trazabilidad regulatoria > performance ML.

Los retos técnicos resueltos (clasificación de items watchlist, entity resolution multi-stage, pre-event calendar, two-lane edge, IR scraping multi-stage, decision matrix explícito, risk layer integrado, liquidity gate) son **horizontales**.

---

## Madurez técnica

- **45 ADRs versionadas** documentando decisiones estructurales con alternativas evaluadas y consecuencias.
- **4 000+ funciones de test** (pytest 8.3, conteo estático) sobre evidence layer, risk layer, reporters, NLP, integración y validación de research.
- **Veredicto de rentabilidad pre-registrado y cerrado** (20 pruebas): sin ventaja propia demostrable; la cifra favorable inflada se retiró tras auditarla.
- **Pre-commit hooks** activos con detect-secrets baseline.
- **CI/CD GitHub Actions** con linting + tests + smoke tests.
- **Observabilidad real**: Prometheus instrumentado en código + endpoints `/health` `/ready` `/metrics` + K8s scraping annotation + Telegram health-check automático con severidades.
- **K8s deployment ready**: manifests completos (Deployment, HPA, PVC, ConfigMap, Ingress, Secrets template) con requests/limits explícitos.
- **arc42 + C4 architecture documentation** completa en el repositorio privado.
- **Disciplina de validación**: golden master methodology + benchmark mandatory + κ-audit + walk-forward.

---

## Sistema operativo de ingeniería aplicado

Este proyecto sigue un sistema operativo de ingeniería propio del autor, replicado y mejorado cross-proyecto a lo largo de múltiples proyectos del ecosistema. La documentación es activo de primera clase, no afterthought.

**5 protocolos doctrinales activos**:

- **Automation Engineering Protocol** — stage-gate horizontal de cambio: change-spec → guard layer → release train → rollback playbook.
- **Prompt Engineering Protocol** — diseño modular de prompts con estructura fija (required / optional / exclusion keywords + patterns regex + confidence scoring + anti-echo + whitelist validator + schema JSON validation).
- **Post-Development Verification Protocol** — 4 niveles de verificación tras cada cambio: estática + integración + canarios E2E con datos sintéticos + observabilidad diaria.
- **Post-Development Gates** — 94 gates pre-merge / pre-deploy / post-deploy con checklist bloqueante.
- **Frozen Zones & Regression Prevention** — distinción explícita CONFIG (estable) vs HEALTH (móvil), auditoría holística periódica, mapa de zonas frozen para prevenir regresión cross-pieza.

**Disciplina cross-proyecto**:

- Cada decisión estructural se documenta como ADR versionada con contexto + alternativas evaluadas + consecuencias + plan de rollout.
- Cada cambio significativo pasa por `verify-findings` adversarial (auditoría con segundo agente independiente, ratio de ruido objetivo < 15%).
- Documentación arc42 + C4 (Context + Container) + runbooks operativos + postmortems formales. Detalle completo del protocolo en [`docs/documentation-protocol.md`](docs/documentation-protocol.md).
- Engineering-playbook propio con **60+ archivos doctrinales cross-proyecto**, evolucionado iterativamente desde incidentes reales.

*Detalles operativos completos del playbook bajo acuerdo de confidencialidad.*

---

## Contacto

**SatData Solutions** — Valencia, España

- Email: solutions.satdata@gmail.com
- LinkedIn: [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/)
- Portfolio: [satdata-portfolio](https://github.com/KamilSlodki/satdata-portfolio)

> Conversaciones técnicas sobre event-driven signal pipelines, rule-based NLP con disciplina institucional, validación metodológica con golden master + benchmark mandatory, y arquitecturas de decisión multi-capa bajo NDA. No se aceptan consultas de trading automatizado ni señales de capital allocation.

---

## Nota sobre este repositorio

Este repositorio es la **vitrina técnica pública** de Acc-narrativa. No contiene código fuente del producto, watchlists del owner, thresholds calibrados, ni datos privados del entorno de research del autor. Su propósito es mostrar arquitectura, decisiones de diseño y madurez técnica para clientes potenciales, partners e interesados en evaluar capacidad en pipelines event-driven con disciplina metodológica.

Para conversaciones técnicas detalladas, evaluación del framework de validación o demos del pipeline bajo NDA, contactar por los canales arriba.
