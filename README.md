# BlackScythe Alpha • Learn market concepts with paper money

**Source and product dossier | December 30, 2026**

A local-first educational paper-trading and multilingual learning app. **All balances, executions, profits and losses are hypothetical. No money can be withdrawn. No broker orders, funding, live-money trading, betting, investment recommendations or guaranteed earnings.** The intended value is learning concepts, examining simulation assumptions and reflecting on decisions without financial transactions, not producing a track record or telling people how to invest.

This public documentation describes already-public source only. [Public source README at the checkpoint](https://github.com/kapasainitishreddy/ALpha/blob/459249f0b983c9a2d4312d5b82367668ec59da3d/README.md) · [Feature/evidence ledger](FEATURE_LEDGER.csv) · [Content review](docs/education-content-review.md) · [Security/privacy review](docs/security-privacy-review.md)

## Source status and branch reconciliation

The repository default is [main a056aaa](https://github.com/kapasainitishreddy/ALpha/commit/a056aaaf5caa39a5a11abe7aa816590cea5f7dfa) (initial app). Two later source lines are **divergent** and need integration review before release. There are four listed branch refs; next search page empty. One open draft PR.

| Public branch/ref | Exact SHA and scope |
|---|---|
| main | [a056aaa](https://github.com/kapasainitishreddy/ALpha/commit/a056aaaf5caa39a5a11abe7aa816590cea5f7dfa), initial baseline |
| codex/alpha-release-hardening-20260827 | [53f4051](https://github.com/kapasainitishreddy/ALpha/commit/53f4051a87b094403e8ed68475cc5fa39ea1339b), 40 ahead/0 behind baseline, [draft PR #1](https://github.com/kapasainitishreddy/ALpha/pull/1). Independent security/recovery/quote/metrics work; not current runtime certification. |
| recovery/original-paper-trading-20261010 | [51971a2](https://github.com/kapasainitishreddy/ALpha/commit/51971a263bb15648f8ee2eda1b7f59ef1fb8ee42), preserved original richer paper-trading source, not a generated rewrite |
| codex/blackscythe-22-checkpoint | [459249f](https://github.com/kapasainitishreddy/ALpha/commit/459249f0b983c9a2d4312d5b82367668ec59da3d), five commits beyond recovery, six ahead/40 behind independent hardening branch. Broader educational feature scope, backup and source-language checks. |

This README is based on the latter educational source checkpoint, not a combined release. Do **not** assume the hardening branch's security, transport, metrics or static header additions are included here. Public [source recovery notes](docs/github-sync-checkpoint.md), [PR #1](https://github.com/kapasainitishreddy/ALpha/pull/1) and the [hardening gate](https://github.com/kapasainitishreddy/ALpha/blob/53f4051a87b094403e8ed68475cc5fa39ea1339b/AUTOMATION_RELEASE_PLAN.md) explain the different source lines. No branch was merged or production app modified. 

## Experience and feature inventory

### 1. Learn without opening an investing account

- **24 authored lessons** in English, Telugu and Hindi with source links, definitions, original synthetic worked examples, quizzes with rotated choices, answer feedback, progress, read-aloud using platform speech and links into the relevant modeled practice. Language selection changes onboarding, navigation, common controls and curated tutor replies. Advanced historical copy/model details may still be English. Source review is not native-speaker certification.
- Topics include ownership/dividends, order types, risk, expectancy, candles/trends, indicators, fundamentals, allocation/concentration, shorts, futures/options/spreads, historical testing/overfit, pairs, market microstructure, arbitrage, machine learning/RL, sentiment limitations, research and decision psychology. Distinguish informational definitions from any individual recommendation.
- Coach/debate and offline curated tutor, with optional user-configured provider, deliberately not a live investment advisor. The source's simple keyword headline example is not a professional sentiment model, nor a financial forecasting service. Research page is a list of original-source references and a saved thesis checklist to encourage source checking.

### 2. Explore a synthetic session

- Manual paper orders and deterministic synthetic scenarios, modeled market/limit/stop orders and virtual positions; per-session scope, pending-order reserve, ledger, pause/cancel, closed-session journal, daily-limit and challenge logic. User can replay and inspect outcomes, not place real orders. Source is educational, not an actual exchange matching engine.
- Replay chronological daily historical bars or validated CSV import, persistent session position, explicit synthetic replay, gap handling, conservative same-bar ordering and terminal cleanup. It cannot infer the path within a bar or reproduce order-book depth, queue, latency, real fills or true costs.
- Live-practice screen shows quote source/time/freshness from selected unofficial third-party data where available, blocks stale snapshot use for the modeled order, and offers synthetic/CSV work when provider fails. A displayed live quote is not live execution. Weekday-time market hours approximated; no holiday calendar or corporate-action/survivorship adjustments. No licensed real-time feed claim.
- Portfolio keeps the common paper ledger, available/reserved notional, positions and journal-linked results, with explicit credential-free backup preview and restore/delete. Backtests/experiments are separate research results and do not credit paper gains into the ledger. 

### 3. Examine strategy/model assumptions without money

- Assisted, Auto and Swarm, Strategy Builder/Lab, scenario and challenge screens, review/debate, synthetic historical tests, compare and reflection. Auto/Swarm mean virtual account updates only, not automated brokerage access or a real signal system. A simulated challenge is not a prop-trading evaluation or payout.
- Separate derivatives laboratory with a ₹50,000 **virtual** starting balance, simplified futures/options contract models, payoff structures, Greeks and model-based settlement/expiry effects. Independent in-app ledger. Illustrative assumptions do not match current exchange terms or guarantee risk limits. No recommendation to open a derivatives position or to use the lab results in real trading.
- Seven distinct small synthetic experiments (pairs, inventory-grid, market-making, two-venue model, inverse-volatility allocation, OLS, tabular Q-learning) illustrate different assumptions and held-out evaluation, not trained institutional models or an income system. Optional LoRA source exists but no training, conversion, accuracy or deployed professional model verified. 
- Earlier public hardening branch has separate performance-quality metrics (expectancy, profit factor, average win/loss and drawdown), backup/security and quote transport enhancements, not assumed merged here. 
- Compound simulation is arithmetic, not a future return projection. Teach that fees, slippage, liquidity, borrowing, leverage, taxes and market changes alter real outcomes. Never market simulator returns, win rates, calibration or agent behavior as expected live earnings.

## Privacy, data and safety limits

Local browser storage is **plaintext**, not encrypted active storage or a secure account vault. No server account, sync, public leaderboard, broker connection or billing. The cosmetic optional local passcode is not authentication. Browser profiles/extensions/shared devices can access or alter data. Keep a separate trusted profile and backup. 

Credential-free v2 device backup includes the modeled common account, pending orders/replay/event context, separate derivatives and research notes. Preview and explicit replacement, data validation, rollback behavior, capped input and compatible v1 restore (v1 cannot recreate older absent groups); export and optional/delete controls. Browser profile loss, quota, interrupted writes or missing backup can still lose data. Ordinary exported JSON contains user-entered context, so treat it as sensitive. [Backup format](docs/backup-format.md) and [public source review](docs/security-privacy-review.md).

Optional provider access uses memory-only credential fields and explicit setup; a configured request can transmit the question and limited virtual-account context to a third party and incur charges under the provider's terms. Do not enable it just to learn. No app-owned spending control claim; client topic/phrase filters, timeout/fallback are limited, not complete injection/security guarantees. Optional broker settings are not connectivity or brokerage authorisation. Never provide a real credential for ordinary paper practice. Third-party quote requests may disclose selected symbols and be stale/rate limited. Offline shell caching covers previously visited same-origin app routes, not live data or AI responses. 

Evidence boundaries: educational source citations do not establish advice quality, licensed market data, trader qualification, regulatory, clinical, security or accessibility certification. No actual securities order, purchase, money movement or income. For real decisions use independent qualified guidance and primary official resources. Keep all markets/quotes hypothetical/synthetic in demonstrations; preserve the paper-only boundary.

## Actual checks and evidence

- Original October 4 public checkpoint reports clean locked install, TypeScript/build, limited nine mobile Chromium captures at 390×844 (English/Telugu/Hindi and learning/manual/model/derivatives/research/portfolio/replay), no page errors in that rendering review; local quote/history checks in that environment. No automated suite was run as part of that original build review. [Status](docs/implementation-status.md).
- Recovered source checkpoint records 14 files/91 tests, production build and syntax checks. Historical source-map audit advisory was recorded before later remediation, not current clean certification.
- The current [feature ledger](FEATURE_LEDGER.csv) and [education review](docs/education-content-review.md) record **125/125 tests** and build, localized lesson routes/choice rotation, wrong-answer feedback, saved progress after reload, modeled order/risk/backup assertions. Browser restore/delete paths covered synthetic fixtures; some feature families remain “partial”. The [privacy review](docs/security-privacy-review.md) records fixes to dependency audit findings and then-current zero reports, not a fresh scan.
- Independent August hardening draft [PR #1](https://github.com/kapasainitishreddy/ALpha/pull/1) records targeted helper/quote tests and external-blocked full build/browser/production gates. Its historical evidence score is scoped there, not a current whole-product rating. Do not blend successful tests across divergent branches.

**Media:** the public source reports real mobile browser captures in previous local runs but contains no actual retrieved screenshot/video artifact from the reviewed branch. No runnable Alpha checkout with compatible existing locked dependencies was available for fresh capture in this documentation review; no new package downloads, screenshots, recordings or device tests. We do not use competitor screenshots, design mockups, unrelated app captures or claim an iPhone simulator. A future genuine 20–60 second silent browser record should show one localized lesson, a deterministic synthetic session, educational review, and local ledger/backup preview, no paid provider/real funds. Label mobile browser emulation apart from native signed/device experience. [Codex Cloud preview documentation](https://help.openai.com/en/articles/20001545-using-codex-cloud) describes a browser preview, not native hardware validation.

## Run locally from pinned educational source

React 18.3.1/Router 7, TypeScript 5.9, Vite 8.3, Tailwind 4, Lightweight Charts, Zustand, local browser storage, Node built-in server, optional Netlify function and Vitest. Source package version 0.2.0/Node ≥22.19. No secrets or provider credentials required for synthetic practice. Run using compatible locked dependencies in an authorised environment:

```sh
npm ci
npm run dev -- --host 127.0.0.1
npm run typecheck
npm test
npm run build
npm audit
```

For production-like loopback with the local server:

```sh
npm run build
npm start
```

Use isolated synthetic profiles, avoid optional AI or live data calls for testing. The production-like app has a local Node server/API; serving static dist alone does not provide market data APIs. No remote service deploy command here. Existing build workflow and Netlify configuration are source, not proof deployed. The PWA shell is not an APK/IPA, nor a substitute for physical phone or Safari/Chrome testing.

## Market comparison (public US listings, checked December 30, 2026)

These comparisons concern education/virtual practice only; no brokerage or financial-product recommendation.

| Product | Price and product focus | Stronger today | Alpha's evidence-led opportunity |
|---|---|---|---|
| [TradingView](https://www.tradingview.com/pricing/) | Free Basic, paid chart tiers; Essential annual-billed promotional listing $12.95/mo in one observed offer, varies by term/region. [Paper trading listing](https://apps.apple.com/us/app/tradingview-track-all-markets/id1205990992) | Extensive charting, studies, community scripts, data feeds, replay, multi-platform sync | A learning-first local synthetic workspace, source-linked lessons in three languages, clear model-vs-market separation. Not comparable data/chart coverage. |
| [Webull Paper Trading](https://www.webull.com/help/faq/11069) | Publisher describes simulator as [free](https://www.webull.com/charts-tools), distinct from other products | Established mobile/desktop/web simulation, broader product support and advanced charts | No brokerage flow or account required, deterministic lesson practice and explicit model limitations. Not a brokerage substitute. |
| [Trader Trainer](https://apps.apple.com/us/app/trader-trainer-paper-trading/id1193565881) | Free download; US listed $9.99/mo/$59.99 annual, all features subscription per listing | 22 structured lessons plus historical stock scenarios and graded practice | 24 multilingual source lessons, transparent local models and credential-free backup. No proved better learning outcomes or better exchange simulation. |
| [Paper Trading Stock Simulator](https://apps.apple.com/us/app/paper-trading-stock-simulator/id1618162738) | Free download; Premium Market $5.99 listed, annual $24.99; do not confuse purchase items with an active Alpha price. | Accessible simple stock practice and clear portfolio display | Multi-language concepts and separate synthetic research, no purchase of virtual cash, no financial returns. |

Qualitative review sample: [TradingView listing](https://apps.apple.com/us/app/tradingview-track-all-markets/id1205990992) shows users appreciating chart controls but a reviewer criticizes subscription cost; earlier [public competitor review](docs/competitor-research.md) documents a specific reported quote/indicator issue and positive counterexample. [Webull reviews](https://apps.apple.com/us/app/webull-investing-trading/id1179213067?see-all=reviews) include a positive/ mixed older review of paper practice/charting with concerns about community quality, while another found beginner navigation difficult. [Paper Trading Stock Simulator reviews](https://apps.apple.com/us/app/paper-trading-stock-simulator/id1618162738?platform=iphone&see-all=reviews) include comments praising an easy-to-operate workflow and practicing without real funds; subjective outcome claims there are not evidence of actual returns. Trader Trainer feature/pricing verified, representative review sentiment not inferred. Sample is nonrepresentative, self-selected and across dates; do not assume specific complaints apply to Alpha. Practical design takeaway: clear paper-only mode, concise controls, offline alternative, explain each source/time/model boundary.

## Illustrative business model for educational software only

There is no billing in current source and no verified consumer price, sales, activation or subscriptions. An **entirely hypothetical** educational content subscription at $4.99/month (for more lessons/structured scenarios, never returns, signals, virtual stakes, deposits or cash-out) illustrates gross revenue arithmetic only. This is not an announced product plan or launch offer. Activated learner = completed an educational exercise; counts, conversion and retained-payer assumptions invented for scenario comparison, not market evidence.

| Scenario | Activated learners | Conversion × retained | Hypothetical retained subscribers | Gross MRR at $4.99 |
|---|---:|---:|---:|---:|
| Low | 1,000 | 1% × 80% | 8 | $39.92 |
| Base | 20,000 | 3% × 75% | 450 | $2,245.50 |
| High | 100,000 | 5% × 80% | 4,000 | $19,960 |

No revenue verified; $0 possible. Not profit; excludes tax, refunds, fees, educational review, support, licensed data, deployment and security costs. No forecast or promise of subscriptions, actual market returns, financial profit or income. Do not introduce payments or paid data/AI for this example. Any future commercial feature requires separate approval and safe legal/distribution review.

## Before any release

- Select and reconcile exact independent educational and hardening source lines, no blind merge. Full locked build/typecheck/test, browser suite, data/AI privacy and independent security/readability review at resulting commit.
- Strengthen actual native-viewport/browser/accessibility tests on Android and iPhone; local restore/delete/multi-tab/eviction/quota/corruption, permissions, offline recovery, quote freshness and model failure. Current PWA only. No licensed true data or real order execution.
- Specialist finance educator and language review, source/evidence limits, data rights/terms and privacy, regulated-product/store/jurisdiction/age boundary. Educational scope only. Clear no-earnings statements, no financial advice. No broker or regulated activity in this documentation.
- Validate current UI and actual silent recordings from synthetic scenarios; small viewport, large text, keyboard/screen reader, obvious simulation labels. Prior evidence supports narrow claims only.
- Define distribution/payment only if independently justified and appropriately reviewed. Do not sell virtual returns, leverage, prediction signals or rewards. Do not interpret simulated profit as business revenue.

## Documentation scope

Public docs-only branch from the pinned existing public checkpoint, no main merge, new source feature, credentials, external private material, account information, live data request, trading, deployment or spending. [Netlify official skip docs](https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/) explicitly permit [skip ci]/[skip netlify] on direct branch commits to avoid Git-triggered branch or production deploys; both included in this documentation commit. No PR or manually initiated deployment. Repository code remains unchanged. 


## Security, testing, compliance and cryptographic readiness — Dec 31, 2026

**Status: engineering release gate, not a certification or claim of quantum-safe production.** No new functional change is asserted by this documentation pass.

- Reviewed source pin: [459249f0b983](https://github.com/kapasainitishreddy/ALpha/commit/459249f0b983c9a2d4312d5b82367668ec59da3d); earlier release gate: Keep simulated and real activity visibly separate. Existing test/visual claims are historical unless explicitly labeled fresh.
- Existing README test evidence (not rerun here): Recovered source checkpoint records 14 files/91 tests, production build and syntax checks. Historical source-map audit advisory was recorded before later remediation, not current clean certification.

- **Data and trust scope:** Hypothetical paper trading, learning data and market simulations.
- **Required security and regression evidence:** Test no real funding/order/broker links, seeded prices labeled, local data cleanup, rate/identity boundaries if live provider. Additionally check dependency vulnerabilities, secrets/configuration, malformed inputs, authorization/permissions where applicable, safe error handling, retention and recovery; record exact commit, actual tests, failed/skipped checks and device/production limitations. [OWASP ASVS 5.0](https://owasp.org/projects/ASVS/) and [MASVS](https://mas.owasp.org/MASVS/) provide relevant verification checklists, not automatic compliance.
- **Post-quantum readiness:** Inventory hypothetical vs real external data and auth; no PQC trading claim. [NIST's Dec 30 accelerated transition](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) prioritizes quantum-vulnerable public-key uses. Inventory managed TLS, signatures, public-key exchange and long-lived sensitive data first; choose supported standardized ML-KEM (FIPS 203) or ML-DSA/SLH-DSA (FIPS 204/205) only where appropriate. Do not replace sound symmetric encryption arbitrarily, roll custom crypto, break backup compatibility, or claim quantum resistance until interoperability, key lifecycle, rollback, tamper and recovery tests are independently verified. No cryptographic migration performed by this README change.
- **Release/compliance:** verify privacy disclosures, consent and scope, retention/export/deletion, age and specialist limitations where applicable, accessibility, third-party licenses, actual seller/tax/payment authorization and platform testing. [Apple review](https://developer.apple.com/app-store/review/guidelines/) and [Google Play user data](https://support.google.com/googleplay/android-developer/answer/10144311) apply when distributing there; account deletion if accounts are created. Verify exact production configuration and any relevant jurisdictional obligations before release; no blanket legal, HIPAA, store or security certification. No new deployment, paid service, or account setting changed.
