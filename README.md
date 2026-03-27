# QuantVault

**Institutional-grade quantitative trading platform — built for everyone.**

QuantVault is a full-stack trading dashboard that demonstrates enterprise architecture, security engineering, and financial domain expertise. It features a **dual-mode interface**: a Bloomberg-style Professional Terminal for quants and a clean Business Dashboard for non-technical stakeholders and small businesses.

> **Live Demo:** Clone this repo and open `QuantVault.jsx` in any React environment, or paste it into a React sandbox.
> **Demo Credentials:** `admin@quantvault.io` / `demo1234`

---

## Screenshots

| Login | Business Dashboard | Pro Terminal |
|-------|-------------------|--------------|
| Split-panel auth with security indicators | Clean metrics with plain-English explanations | Full Bloomberg-style terminal |

---

## Key Features

### Dual-Mode Interface
- **Business Mode** — Jargon-free dashboard with 💡 explanation tooltips on every metric. Designed for investors, small business owners, and non-technical stakeholders who need clarity without complexity.
- **Pro Mode** — Full terminal with Bollinger Bands, circuit breaker states, raw log streams with trace ID correlation, and microservice health monitoring.

### Security Engineering
- JWT RS256 authentication with token lifecycle management
- CSRF double-submit cookie pattern
- Rate limiting with account lockout (token bucket algorithm)
- Session sliding-window expiration with refresh token rotation
- Generic error messages to prevent username enumeration

### Real-Time Microservice Monitoring
- 6 simulated microservices with independent health checks
- Circuit breaker state tracking (CLOSED / HALF-OPEN / OPEN)
- p99 latency, error rate, throughput, CPU/memory per service
- 24-hour throughput timeline with stacked area visualization

### Financial Analytics
- Geometric Brownian Motion price simulation (Black-Scholes model)
- Portfolio allocation with diversification breakdown
- Multi-strategy comparison (Momentum, Mean Reversion, Arbitrage)
- Sharpe ratio, Sortino ratio, max drawdown, win rate tracking

### Growth & ROI Calculator (Investor-Facing)
- Interactive revenue projection with adjustable inputs
- 12-month MRR modeling with compound growth
- TAM, unit economics, and gross margin metrics
- Built specifically for accelerator applications and investor decks

### Guided Onboarding
- 3-step wizard that introduces the platform to new users
- Explains both interface modes and lets users choose their experience
- Demonstrates product thinking beyond pure engineering

---

## Architecture

```
Client (React SPA)
     │
     ▼
┌──────────────────┐     ┌──────────────────┐
│   API Gateway    │────▶│  Rate Limiter     │  (Redis + Token Bucket)
│   (Kong / Envoy) │     │                   │
└───────┬──────────┘     └──────────────────┘
        │
  ┌─────┼──────────┬──────────┬──────────┬──────────┐
  ▼     ▼          ▼          ▼          ▼          ▼
┌────┐┌─────┐  ┌───────┐ ┌───────┐ ┌────────┐ ┌──────┐
│Auth││Mkt  │  │Order  │ │Risk   │ │Analyt- │ │Notif-│
│Svc ││Data │  │Engine │ │Mgr    │ │ics     │ │ication│
└──┬─┘└──┬──┘  └───┬───┘ └───┬───┘ └───┬────┘ └──┬───┘
   │     │         │         │          │         │
┌──┴─┐┌──┴──┐  ┌──┴──┐  ┌──┴──┐   ┌──┴──┐   ┌──┴──┐
│PgSQL││TSDb │  │PgSQL│  │Redis│   │Click│   │SQS/ │
│    ││     │  │     │  │     │   │House│   │SNS  │
└────┘└─────┘  └─────┘  └─────┘   └─────┘   └─────┘
```

**Message Bus:** Apache Kafka (event-driven communication)
**Service Mesh:** Istio (mTLS, traffic management, observability)
**Orchestration:** Kubernetes (EKS/GKE) with HPA
**CI/CD:** GitHub Actions → Docker → ECR → ArgoCD → K8s
**Observability:** Fluentd → Kafka → Elasticsearch → Grafana/Kibana

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend | React 18+ (Hooks) | Industry standard, demonstrates modern patterns |
| Charts | Recharts | Composable, React-native charting library |
| State | useReducer + Context | Finite state machine for auth, avoids over-engineering |
| Styling | CSS-in-JS (inline) | Zero-config, portable single-file demo |
| Auth | JWT RS256 (simulated) | Asymmetric signing for microservice verification |
| Data | Geometric Brownian Motion | Same mathematical model as Black-Scholes |

---

## Security Model

| Threat | Mitigation | Implementation |
|--------|-----------|----------------|
| Brute Force | Rate limiting + account lockout | Token bucket: 5 attempts / 15min window |
| Session Hijacking | Short-lived JWTs + refresh rotation | 15min access token, 7-day refresh in httpOnly cookie |
| XSS Token Theft | Memory-only token storage | Tokens in React state, never localStorage |
| CSRF | Double-submit cookie pattern | CSRF token in both cookie and header |
| Username Enumeration | Generic error messages | "Invalid credentials" for all failure modes |
| Timing Attacks | Random response delay | 600-1000ms jitter on auth responses |

---

## Project Structure (Production Roadmap)

```
quantvault/
├── apps/
│   ├── web/                 # React SPA (this file)
│   ├── mobile/              # React Native (future)
│   └── admin/               # Internal admin panel
├── services/
│   ├── auth/                # Authentication & authorization
│   ├── market-data/         # Price feeds & WebSocket streams
│   ├── order-engine/        # Trade execution & matching
│   ├── risk-manager/        # Position limits & circuit breakers
│   ├── analytics/           # Performance metrics & reporting
│   └── notifications/       # Alerts & messaging
├── packages/
│   ├── design-system/       # Shared UI components
│   ├── api-client/          # Generated API client (OpenAPI)
│   └── shared-types/        # TypeScript types across services
├── infra/
│   ├── terraform/           # AWS/GCP infrastructure as code
│   ├── k8s/                 # Kubernetes manifests
│   └── docker/              # Dockerfiles per service
├── docs/
│   ├── architecture.md      # System design documentation
│   ├── security.md          # Security model & threat analysis
│   └── api/                 # API documentation (OpenAPI specs)
└── .github/
    └── workflows/           # CI/CD pipeline definitions
```

---

## For Investors & Accelerators

### The Problem
Algorithmic trading platforms are built for quants with PhDs. Small and mid-size businesses are locked out of automated trading strategies that could meaningfully improve their financial operations.

### The Solution
QuantVault democratizes quantitative trading by providing institutional-grade tools with a business-friendly interface. The dual-mode design serves both technical and non-technical users from a single platform.

### Market Opportunity
- **TAM:** $12.4B global algorithmic trading software market
- **Target:** SMB + Mid-Market (underserved segment)
- **Model:** SaaS subscription ($500-$5,000/mo per firm)
- **Unit Economics:** LTV:CAC > 3:1 at 18-month average retention
- **Gross Margin:** ~85% (cloud infrastructure)

### Traction Signals
- Full working prototype with dual-audience interface
- Comprehensive security model (OWASP-compliant)
- Production-ready architecture design
- Interactive ROI calculator built into the product

---

## Getting Started

This is a single-file React component. To run it:

**Option 1 — React Sandbox**
1. Go to [codesandbox.io](https://codesandbox.io) or [stackblitz.com](https://stackblitz.com)
2. Create a new React project
3. Replace `App.jsx` with `QuantVault.jsx`
4. Install recharts: `npm install recharts`

**Option 2 — Local Development**
```bash
npx create-react-app quantvault
cd quantvault
npm install recharts
# Replace src/App.js with QuantVault.jsx content
npm start
```

---

## Interview Talking Points

Every section of the codebase is documented with comments designed to demonstrate knowledge in interviews. Key areas:

- **Section 2 (Security):** Password hashing trade-offs, JWT signing algorithms, CSRF patterns
- **Section 3 (Data):** GBM price modeling, microservice communication patterns
- **Section 4 (State):** useReducer as a finite state machine, auth flow transitions
- **Section 5 (Design):** Dual-theme design system, accessibility considerations
- **Section 8 (Onboarding):** Product thinking, user experience design
- **Section 9 (Dashboard):** Real-time data, chart patterns, responsive layout

---

## License

MIT — free to use, modify, and distribute.

---

<p align="center">
  <strong>Built with React + Recharts</strong><br/>
  <em>QuantVault v3.0.0</em>
</p>
