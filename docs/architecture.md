# Arquitectura Acc-narrativa

Pipeline rule-based de seis capas con responsabilidades estrictamente separadas. Cada capa es testable de forma independiente. El sistema es deterministic end-to-end (mismo input → mismo output).

## Visión por capas

```
Ingest Tier      → 42 RSS sources + APIs + IR scraping con circuit breaker
NLP Tier         → 18-class event classifier + multi-stage entity resolution
Evidence Tier    → 6 gates validation chain → decision (TRADE/WATCH/CURATE/REJECT)
Risk Tier        → P1 WatchPromoter + P2 KellySizer + P3 ExitMonitor
Edge Tier        → magnitude scorer + two-lane classifier + pre-event calendar
Output Tier      → Critic Worker (5 rules) → 6 Telegram capsules + audit log
Observability    → Prometheus metrics + /health /ready /metrics + Telegram health-check
```

---

## Ingest Tier

### RSS Fetcher

`feedparser` sobre 42 fuentes RSS configurables en `conf/sources.yaml`. Cada fuente tiene su circuit breaker individual (`<NAME>_DISABLED=1`). Tipo de fuentes:

- **Regulatory**: SEC EDGAR (10-K, 10-Q, 8-K filings).
- **Press distribution**: GlobeNewswire, PRNewswire, BusinessWire.
- **Journalism**: Yahoo Finance, MarketWatch.
- **Government**: Defense.gov, SAM.gov.
- **Sector-specific**: pharma, defense, tech feeds.

Respectful pacing con delays aleatorios + cap de concurrencia + compliance robots.txt.

### API Fetchers

- **Finnhub**: news + insider Form 4 + recommendations + quotes.
- **SAM.gov**: US government contracts (UEI↔CIK mapping, NAICS filtering).
- **Alphavantage**: precios + technical indicators.
- **Newsdata.io**: news aggregation alternativa.

Retry con `tenacity` + circuit breaker + exponential backoff.

### IR Page Scraper

BeautifulSoup multi-stage para extraer headlines reales de IR pages corporativas:
1. CSS selector multi-etapa (`article.press-release`, `div.news-item`, `li[class*='news']`, etc.) para identificar containers.
2. Dentro de containers, buscar headlines en `h1-h4`, `.title`, `.headline`.
3. Blocklist de 30+ términos genéricos ("Latest news", "Read more", "View press release", etc.).
4. Validación: longitud mínima, mínimo de palabras, URL patterns esperables (`/news/`, `/press/`, `/article/`).
5. Fallback graceful si BeautifulSoup no disponible.

---

## NLP Tier

### 18-class Event Classifier

Clasificador determinista rule-based con scoring de confianza por evento. Cada clase de evento tiene su definición:

```python
# Estructura conceptual (sin valores propietarios)
@dataclass
class EventRule:
    event_type: str
    required_keywords: list[str]
    optional_keywords: list[str]
    exclusion_keywords: list[str]
    patterns: list[re.Pattern]
    base_confidence: float
    boost_per_optional: float
```

18 clases cubren:
- **Earnings**: earnings_beat, earnings_miss, guidance_raise, guidance_cut.
- **M&A**: merger_acquisition (con FSM rumor → confirmation → closing).
- **Regulatory**: fda_approval, fda_rejection, legal_settlement.
- **Insider activity**: insider_buy, insider_sell.
- **Corporate actions**: buyback, dividend, leadership_change, restructuring.
- **Commercial**: contract_win, product_launch, partnership.
- **Analyst**: analyst_action (upgrades, downgrades, initiations).

### Entity Resolver (multi-stage)

Resolución de tickers en 4 etapas:

1. **Direct extraction**: tag exchange (`NASDAQ: AAPL`) o CIK SEC en el item.
2. **Dictionary lookup**: cache local de ~500 empresas con aliases conocidos + fuzzy matching.
3. **Full-text fetch**: opcional, solo si threshold de coste/tier de fuente lo justifica.
4. **API lookup**: OpenFIGI o SEC EDGAR como último resort.

Output: `EntityMatch` con `confidence ∈ {STRONG, MEDIUM, WEAK, NONE}` + `asset_type` (equity_common, etf, cef, adr).

---

## Evidence Layer (6 gates)

Validación en cadena. Cada gate puede retornar PASS / WARN / REJECT. El output final es la decisión consolidada.

| Gate | Propósito | Resultado posible |
|------|-----------|-------------------|
| **G1 Sanity** | Estructura mínima del item (campos requeridos, formato URL, encoding válido) | PASS / REJECT |
| **G2 Source reliability** | Provenance bucket assignment con peso diferencial | weight ∈ {1.5x regulatory, 1.3x journalism, 1.0x pr, 0.5x low-quality, BLOCK blacklist} |
| **G3 Editorial spam (R1/R2)** | Detección de patterns de spam editorial (lawsuit ads, investor alerts, class action solicitations) | PASS / WARN / REJECT |
| **G4 Entity validation** | Confianza del entity match aplicado en stage NLP | STRONG → TRADE-eligible, MEDIUM → WATCH, WEAK/NONE → CURATE/REJECT |
| **G5 Event anchor** | Consistencia entre contenido del item y evento reclamado | PASS / WARN |
| **G6 Source weight aggregation** | Cálculo final del score combinando todos los gates anteriores | numeric score + decision |

Output del Evidence Layer:
```
TRADE_CANDIDATE: G1-G6 pass + entity STRONG + event clear
WATCH:          algunos gates con WARN + entity MEDIUM
CURATE:         entity WEAK pero discovery valioso (no tradeable)
REJECT:         G1/G2/G3/G6 reject + reject_reason documentado
```

---

## Risk Layer (P1-P3)

### P1 WatchPromoter

Tracking stateful de WATCH items. Persistencia en JSON con:
- `ticker`, `event_type`, `confidence_initial`, `first_seen_at`.
- `mention_count` (cuántas veces ha aparecido en follow-up).
- `context_window` (ventana temporal de promoción, default 48h).

Auto-promotion si llega follow-up news compatible con evidencia fuerte:
- `partnership` → `merger_acquisition` (upgrade).
- `guidance_raise` → `earnings_beat` (upgrade post-call).
- `insider_buy` → repeated insider activity (upgrade).

Sin promoción forzada si la ventana expira: el WATCH simplemente caduca a CURATE.

### P2 KellySizer

Half-Kelly sizing con caps explícitos:

```
position_size = min(
    max_position_pct,                    # cap máximo (e.g. 10%)
    half_kelly_calculation(
        edge=expected_return,
        variance=historical_variance,
        cost_aware=True
    ) * confidence_adjusted
)
```

Warnings si:
- N < minimum_samples → unreliable Kelly estimate.
- Hit-rate < threshold → low precision base.
- P5 muy negativo → tail risk no controlado.

Liquidity-aware: aplica `LiquidityFilter` antes de calcular tamaño final.

### P3 ExitMonitor

Scan diario de open positions contra new adverse events:
- **Hard exits**: delisting, fraud detected, dilution event, regulatory red flag.
- **Soft exits**: trend reversal post-earnings, downgrade en cascada.
- **Time-based exits**: horizon de 30 días por defecto.

Output: list de positions con `exit_signal` + `reason` + `severity` (info / warn / critical).

---

## Edge Evaluator

### Magnitude Scorer

Métricas expandidas más allá del hit_rate clásico:

| Métrica | Definición | Uso |
|---------|------------|-----|
| `hit_rate` | % de trades con return positivo | Precision Lane gate |
| `mean_return` | Media aritmética de returns | Precision Lane gate |
| `prob_gt_5pct_lb` | Wilson CI lower bound de P(return > 5%) | Home-Run Lane gate |
| `prob_gt_10pct_lb` | Wilson CI lower bound de P(return > 10%) | Home-Run Lane gate |
| `mean_top_decile` | Media del decil superior | Home-Run Lane confirmación |
| `p5` | 5th percentile (tail risk) | KellySizer warning |
| `p95` | 95th percentile (outlier upside) | Home-Run Lane gate |

Wilson CI lower bound (conservador) en lugar de point estimate evita inferir edge sobre muestras pequeñas.

### Two-Lane Classifier

Combinación `(event_type × horizon)` se clasifica en:

- **Precision Lane**: `hit_rate ≥ X` Y `mean_return ≥ Y` Y `N ≥ N_min`. Apto para consistent small wins.
- **Home-Run Lane**: `prob_gt_5pct_lb ≥ X` O `prob_gt_10pct_lb ≥ Y`, con `p95 ≥ Z` Y `N ≥ N_min_larger`. Apto para occasional large wins, `size_hint=small`.
- **Disabled**: no cumple ninguna lane → no tradeable.

Window map por event_type para no mezclar dinámicas:
- Earnings: 1d, 5d.
- Contracts: 10d, 20d, 60d.
- M&A: 5d (announced), 20d (pending close).
- Insider buy: 10d, 20d.
- etc.

### Pre-Event Calendar (anticipation mode)

Módulo separado que carga eventos conocidos del calendario (earnings dates desde Yahoo Finance / Finnhub, IR events, conference dates).

Genera `PreEventSignal` con `position_modifier` decreciente según proximidad:
- 7+ días antes → modifier 1.0 (sin reducción).
- 3-7 días antes → modifier 0.5.
- 1-2 días antes → modifier 0.25.
- Día del evento → modifier 0.0 (sin entry nueva).

Integración con KellySizer: position final = `kelly_size * position_modifier`.

Separación clara: **reactive mode** (Evidence Layer + Edge) vs **anticipation mode** (calendar + modified Kelly).

---

## Output Tier

### Critic Worker (5 reglas pre-Telegram, ADR-063)

Capa adversarial post-pipeline antes del envío. Cada regla es función pura testeable:

| Regla | Propósito | Resultado |
|-------|-----------|-----------|
| **R-CRIT-1** | Verifica consistencia entre `event_type` y contenido del item | WARN / BLOCK |
| **R-CRIT-2** | Verifica confidence mínima del item (parametrizable) | WARN / BLOCK |
| **R-CRIT-3** | Detecta drifts respecto a baseline (volumen anormal de alerts del día) | WARN |
| **R-CRIT-4** | Verifica que el item no sea duplicado de batch reciente | WARN / BLOCK |
| **R-CRIT-5** | Verifica que entity match tenga `confidence >= STRONG` para TRADE alerts | BLOCK |

Fail-safe: WARN no bloquea (notifica pero envía). BLOCK requiere 2+ criterios simultáneos para evitar over-blocking de items legítimos.

### 6 Telegram Capsules

- `01_alerts.md` — TRADE_CANDIDATE only con confidence alto + edge validado.
- `02_narratives.md` — Theme clustering (top 5-8 narrativas del día). Incluye `[UNSOURCED]` / `[WEAK-SRC]` tags (ADR-065).
- `03_catalysts.md` — Ledger completo (TRADE + WATCH) con fuente y event_type.
- `04_crypto.md` — Señales Bitcoin / Ethereum / Solana / altcoins exchange-agnostic.
- `05_emphasis.md` — Watchlist residual con mention count, **marcada no-tradeable explícitamente**.
- `06_edge.md` — Reglas Edge validadas por (event_type × horizon).

### Audit Log

JSONL append-only en `artifacts/daily/YYYY-MM-DD/audit.jsonl`. Cada decisión registrada con:
- Timestamp.
- Item completo (URL, source, content snippet).
- Resultado de cada gate del Evidence Layer.
- Decisión final (TRADE/WATCH/CURATE/REJECT) + razón.
- Si emitida: a qué cápsula(s).
- Si bloqueada por Critic: qué regla y por qué.

---

## Observability Tier

### Métricas Prometheus

Instrumentadas en `app/monitoring/metrics.py`:
- `narrativa_signals_generated_total` (counter, labels: event_type, decision).
- `narrativa_signal_score` (histogram).
- `narrativa_trades_executed_total` (counter, deshabilitado en research mode).
- `narrativa_trade_pnl` (histogram, deshabilitado en research mode).
- `narrativa_active_positions` (gauge, deshabilitado en research mode).
- `narrativa_position_duration_seconds` (histogram).

### Health Probes (FastAPI)

- `GET /health`: estado de componentes (filesystem, data fresh, classifiers ready). HTTP 503 si unhealthy.
- `GET /ready`: readiness probe Kubernetes (carga inicial completa).
- `GET /metrics`: exposición Prometheus format text.

Scraping anotado en K8s `deployment.yaml`:
```yaml
prometheus.io/scrape: "true"
prometheus.io/path: "/metrics"
prometheus.io/port: "8000"
```

### Telegram Health-Check Daily

Health-check diario con estados HEALTHY / DEGRADED / FAILED / UNKNOWN. Trigger desde `daily-pipeline.yml`. Notifica al canal Telegram del owner con resumen del run.

### Logging

JSONL estructurado con `RedactingFormatter` que redacta automáticamente:
- API keys, secrets, tokens.
- Telegram chat IDs.
- Cualquier valor que matchee patterns sensibles.

---

## Decisiones de diseño clave

| Decisión | ADR | Resumen |
|---|---|---|
| Trading Decision Matrix con 4 carriles | ADR-052 | TRADE / WATCH / CURATE / REJECT con double validation |
| Risk Layer P1-P3 | ADR-053 | WatchPromoter + KellySizer + ExitMonitor integrados |
| Extended Horizons + Liquidity Gate | ADR-058 | 1d/5d/10d/20d/40d/60d + filtro de microcaps |
| Magnitude Scorer + Two-Lane | ADR-061 v2 | Wilson CI LB + separación Precision / Home-Run |
| Pre-Event Calendar | ADR-055 | Anticipation mode vs reactive mode |
| Enhanced Ticker Resolution | ADR-056 | 4 etapas en cascada de coste |
| IR Page Scraper sofisticado | ADR-054 | CSS multi-stage + blocklist genéricos |
| Emphasis as Candidate Feed | ADR-062 | Unificar pipeline detection en watchlist |
| Critic Worker Rule-Based | ADR-063 | 5 reglas pre-Telegram con fail-safe |
| Pipeline YAML Recipe | ADR-064 | Declarativo over imperativo |
| Inline Citations & Tagging | ADR-065 | `[UNSOURCED]` / `[WEAK-SRC]` para trazabilidad |
| Golden Master Methodology | ADR-VAL-GOLDEN-V1 | κ-audit + 3-step dedup + versionado |
| Benchmark Comparison Cadence | ADR-VAL-BENCHMARK-MANDATORY | Walk-forward + B0-B6 framework |

---

## Limitaciones conocidas (transparencia operacional)

- **NO-GO de capital allocation**: el benchmark M8 cerró en NO-GO y el catálogo de 20 pruebas pre-registradas (2026-10-06) no encontró ventaja propia demostrable.
- **Backtest agregado, no por ticker**: por diseño conservador hasta tener golden master.
- **Sin Sharpe / max drawdown documentados**: deliberado hasta benchmark walk-forward 12m completo.
- **Emphasis stream NO tradeable**: estructura, no recomendación. Marcado explícitamente.
- **MLflow declarado pero no usado**: tracking de experimentos pendiente de activar post-M8.
- **SLOs formales no documentados**: gap conocido, próximo trabajo doctrinal.
- **Single-user**: no multi-tenant. Activación posible post-M8.
