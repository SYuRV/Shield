<a href="https://t.me/SYurKyr"><img src="evidence/tg_cta_badge.svg" alt="Quant Architect | @SYurKyr" height="32" align="absmiddle"></a>

<a name="english"></a>

<div align="center">

[<kbd>&emsp;**EN | English**&emsp;</kbd>](#english) <span>&emsp;&emsp;</span> [<kbd>&emsp;**RU | Русский**&emsp;</kbd>](#russian)

</div>

# SHIELD v5 — Systematic Volatility & Tail-Convexity Framework

### **Capital Preservation Axiom:** Capital survival overrides yield optimization in every regime — better to pay for tail protection 100 times unnecessarily than miss it once when needed.

**Senior Quantitative Researcher & Derivative Risk Architect** · **Weekly Option Cycles · Unified Portfolio Margin · Institutional RFQ Liquidity ($2.0M–$10.0M+)**

> **Blind OOS (110 Active Weekly Cycles, 2024–2026):** **+67.5% CAGR** | **-1.7% MaxDD** | **Sharpe 2.05 (W) / 2.44 (5Y DDQ)** | **0 / 110 Max-Loss Cap Breaches**  
> **Architecture:** Sealed Quant Container (`Python R&D + Go 0 allocs/op Runtime`) wrapped in a **100% Transparent Glass-Box Risk Perimeter**.

<p align="center">
  <a href="https://raw.githubusercontent.com/SYuRV/Shield/main/scheme.svg" target="_blank">
    <img src="scheme.svg" alt="SHIELD v5 System Architecture & Risk Isolation Perimeter" width="100%">
  </a>
</p>

---

## 1. Institutional Thesis & Execution Scale

**SHIELD v5** is a systematic, delta-neutral option execution and risk-governance framework engineered for liquid crypto derivatives under **Unified Portfolio Margin (PM)**. Unlike continuous short-volatility strategies exposed to severe adverse selection during market dislocations, SHIELD v5 harvests structural volatility term-structure premiums across **weekly option cycles** while maintaining **asymmetric tail convexity** (`-0.17` to `-0.29` correlation to spot).

* **Built for Institutional Liquidity ($2.0M–$10.0M+ Capacity):** Execution architecture and sizing rules are calibrated for institutional **RFQ / Block liquidity pools** and cross-margined clearing rails rather than thin retail orderbooks.
* **Zero Expiration Pin-Risk:** Deterministic pre-settlement unwind protocols eliminate Friday clearing pin-risk.
* **Adaptive Regime Calibration:** Parameterized to match the desk's exact risk-return objective—from higher carry capture in range-bound weeks to amplified crisis convexity during systemic drawdowns.

---



### Collaboration Thesis & Evolution (v4.99 -> v5)

- **Core Value Proposition:** I bring validated alpha, derivative risk architecture, and an active R&D roadmap; the desk provides execution pipes, OMS, and compliance wrappers so I can focus 100% on research and scaling.
- **Regime-Selective Architecture:** Early prototypes (`v4.99`) explored high-frequency gamma scalping, which proved suboptimal on real crypto microstructure due to wide spreads and adverse selection. **SHIELD v5** shifts to regime-selective weekly cycles, enforcing strict capital preservation filters during low-edge markets while deploying asymmetric convexity with proactive margin-buffer governance during volatility expansions.
- **Engagement Readiness:** Pre-live validated framework (prior legacy live archives unavailable), ready for immediate desk shadow-trading or order-intent routing.

## 2. Validated Performance (Blind OOS: Jan 2024 – Nov 2026)

*Pure Out-of-Sample trajectory across **110 active weekly cycles** (151 calendar weeks total; ~27% held in unencumbered cash reserves during toxic volatility regimes for Profiles #1 and #2). VIP-0 fees and realistic liquidity slippage modeled. Base NAV: $1.0M.*

![SHIELD v5 Blind OOS Performance](evidence/03_performance_table_en.svg)

**Tear Sheets (PDF):** **#1 Flagship Adaptive** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-Flagship-ADAPTIVE-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-Flagship-ADAPTIVE-RU-2026-12.pdf)) &nbsp;|&nbsp; **#2 Conservative** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-Conservative-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-Conservative-RU-2026-12.pdf)) &nbsp;|&nbsp; **#3 High-Capacity Core** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-High-Capacity-CORE-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-High-Capacity-CORE-RU-2026-12.pdf))

> **Full 6-PDF Tear Sheet Release Bundle:** Available directly in [Releases v5.0.0](https://github.com/SYuRV/Shield/releases/tag/v5.0.0).

---

## 3. Institutional 5Y DDQ & Stress Audit (2022–2026)

* **5-Year Constant Pool Audit (185 Weeks, Flagship #1):** Sharpe **2.44** | Sortino **42.22** | MAR **107.5** | MaxDD **-4.8%** | Win Rate **80.5%** | Max Loss Streak **3w** | **0 / 185 Max-Loss Cap Breaches**.
* **Deflated Sharpe Ratio (DSR):** **91.9%–99.1% confidence across N=45** parameter trials (`99.1%` Flagship, `93.4%` Conservative, `91.9%` High-Capacity Core; MinTRL passed).
* **Intraday / Stress CVaR(2%) & Tail Ratio:** CVaR(2%) **-6.10%** (#1), **-5.35%** (#2), **-6.12%** (#3) | Tail Ratio **11.47** (#1), **9.34** (#2), **12.17** (#3).
* **Execution Degradation Stress:** Under **2.5x slippage + 30-minute execution lag**, Flagship #1 retains **+61.1% CAGR / -2.4% MaxDD** (OOS) and **Sharpe 2.33 / -5.2% MaxDD / 0/185 breaches** (185w pool).
* **Black Swan Gap Resilience (200 Weeks):** Survived **16 instantaneous spot gaps of ±26% to ±40%** with **-0.2% to -1.9% MaxDD** and **0 / 200 Max-Loss Cap Hits**.
* **Crisis Microstructure Calibration:** Benchmarked against **280,801 real 1-second ticks** from the August 5–8, 2024 liquidation cascade (MaxDD **-4.2%**).

---

## 4. Deployment Architecture: Glass-Box Risk / Sealed Container

To protect intellectual property while giving the desk 100% operational safety, **SHIELD v5** integrates seamlessly with desk engineering teams while isolating core IP:

1. **Sealed Quant Container (IP-Protected):** Proprietary volatility regime diagnostics, surface calibration, and weekly sizing logic run inside a compiled, isolated container (`Go 0 allocs/op` hot path, currently completing `Shadow-Book` telemetry assembly).
2. **100% Transparent Desk Risk Perimeter (`Glass-Box Risk`):** The container connects to the desk's existing OMS/execution connectors via a local API, emitting order intents while desk risk systems retain full custody, real-time portfolio Greeks, hard margin caps, **Exchange-Native Fail-Safes** (server-side OCO brackets), and instant kill-switch control.
3. **Commercial Engagement Models:**
   * **Alpha Pod Lead / Senior Quant PM:** Dedicated pod running inside desk infrastructure (`Base Retainer + PnL Split`, IP retained under `Term Sheet` governance).
   * **Sealed Container / Compiled Binary Integration:** Plug-and-play deployment into fund infrastructure with dedicated engineering support.
   * **Managed Segregated Sub-Account:** Non-custodial API mandate (`$1.0M–$10.0M+`, zero withdrawal permissions).

---

## 5. About the Architect & Contact

* **Domain Expertise:** **7+ years** researching and structuring multi-leg option strategies (US index options `SPY/VIX`, `T+0` risk profiles, arbitrage-free `SVI/SSVI` volatility surfaces, second-order Greeks) and **18+ years** in financial market risk analysis and microstructure, with continuous R&D focus on crypto Portfolio Margin derivatives.
* **Engineering Workflow:** Research-first Quantitative Architect leveraging AI-accelerated tooling to deliver clean, deterministic specifications and compiled modules ready to interface with institutional desk engineers.
* **Timezone & Communication:** Operating in **UTC+10** (natural coverage of Asian liquidity hours and daily option settlement windows without night-shift fatigue). **100% Async Text-First** technical due diligence.
* **Direct Contact (Founders, CIOs & Quant Recruiters):** <a href="https://t.me/SYurKyr"><img src="evidence/tg_cta_badge.svg" alt="Quant Architect | @SYurKyr" height="32" align="absmiddle"></a>

<div align="center">

[<kbd>&emsp;**EN | English**&emsp;</kbd>](#english) <span>&emsp;&emsp;</span> [<kbd>&emsp;**RU | Русский**&emsp;</kbd>](#russian)

</div>

---

<a name="russian"></a>

# SHIELD v5 — Систематический опционный фреймворк управления волатильностью и выпуклостью

### **Аксиома сохранности капитала:** Безопасность капитала превыше всего — лучше 100 раз купить страховку зря, чем не купить один раз, когда нужно.

**Senior Quantitative Researcher & Derivative Risk Architect** · **Недельные опционные циклы · Unified Portfolio Margin · Институциональная RFQ-ликвидность ($2.0M–$10.0M+)**

> **Слепой OOS (110 активных недельных циклов, 2024–2026):** **+67.5% CAGR** | **-1.7% MaxDD** | **Sharpe 2.05 (Нед) / 2.44 (5Y DDQ)** | **0 / 110 Max-Loss Cap Breaches**  
> **Архитектура:** Изолированный квантовый контейнер (`Python R&D + Go 0 allocs/op Runtime`) внутри **100% прозрачного риск-периметра деска (Glass-Box Risk)**.

<p align="center">
  <a href="https://raw.githubusercontent.com/SYuRV/Shield/main/scheme.svg" target="_blank">
    <img src="scheme.svg" alt="SHIELD v5 Архитектура системы и периметр изоляции рисков" width="100%">
  </a>
</p>

---

## 1. Инвестиционная логика и масштаб исполнения

**SHIELD v5** — систематический дельта-нейтральный опционный фреймворк для ликвидных крипто-деривативов в режиме **Unified Portfolio Margin (PM)**. В отличие от классической продажи волатильности, уязвимой к резким сменам рыночных фаз, SHIELD v5 монетизирует структурные неэффективности кривой волатильности в **недельных опционных циклах**, сохраняя **положительную асимметричную выпуклость (tail convexity)** и отрицательную корреляцию со спотом (`-0.17 .. -0.29`).

* **Институциональная ёмкость ($2.0M–$10.0M+):** Архитектура исполнения и сайзинг спроектированы под работу с **институциональными RFQ / Block-пулами ликвидности** и единым кросс-маржинальным клирингом, а не под розничные стаканы малого объёма.
* **Нулевой Pin-Risk на экспирации:** Жёсткий протокол закрытия и разгрузки позиций до пятничного клиринга полностью исключает риск застревания на расчёте.
* **Адаптивная настройка под задачи фонда:** Система гибко параметризуется под целевой профиль риска и доходности деска — от более активного сбора премии в спокойных недельных циклах до усиленной защиты от системных рыночных шоков.

---



### Фокус сотрудничества и эволюция (v4.99 -> v5)

- **Коммерческий тезис:** Я приношу валидированную альфу, риск-архитектуру деривативов и дальнейший R&D-план; фонд или проп-деск предоставляет торговую инфраструктуру, OMS и риск-обвязку, позволяя мне полностью сфокусироваться на исследованиях и масштабировании стратегии.
- **Селективная архитектура вместо HFT:** Ранние прототипы (`v4.99`) тестировали высокочастотный скальпинг гаммы, оказавшийся неэффективным на реальной микроструктуре из-за широких спредов и неблагоприятного отбора. **SHIELD v5** переходит к режимной селективности в недельных циклах: отсекает фазы с низким матожиданием и развёртывает структуры с асимметричной выпуклостью и упреждающим контролем маржинального буфера при скачках волатильности.
- **Готовность к запуску:** Индустриально валидированный фреймворк (старые live-архивы недоступны), полностью готов к немедленному shadow-trading или трансляции торговых интентов в контуре деска.

## 2. Верифицированные показатели (Blind OOS: Янв 2024 – Ноя 2026)

*Чистая Out-of-Sample траектория по **110 активным недельным циклам** (151 календарная неделя; ~27% времени капитал находится в свободном кэш-резерве в фазах токсичной волатильности для Профилей #1 и #2). Учтены комиссии VIP-0 и реальное проскальзывание. База расчёта: $1.0M NAV.*

![SHIELD v5 Верифицированные показатели Blind OOS](evidence/03_performance_table_ru.svg)

**Tear Sheets (PDF):** **#1 Флагманский (Adaptive)** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-Flagship-ADAPTIVE-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-Flagship-ADAPTIVE-RU-2026-12.pdf)) &nbsp;|&nbsp; **#2 Консервативный** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-Conservative-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-Conservative-RU-2026-12.pdf)) &nbsp;|&nbsp; **#3 Высокой ёмкости (Core)** ([EN](tearsheets/SHIELD-v5-Tear-Sheet-High-Capacity-CORE-EN-2026-12.pdf) · [RU](tearsheets/SHIELD-v5-Tear-Sheet-High-Capacity-CORE-RU-2026-12.pdf))

> **Полный пакет из 6 PDF Tear Sheets:** Доступен для скачивания в разделе [Releases v5.0.0](https://github.com/SYuRV/Shield/releases/tag/v5.0.0).

---

## 3. Институциональный 5-летний DDQ и стресс-аудит (2022–2026)

* **5-летний аудит на постоянном пуле (185 недель, Флагманский #1):** Sharpe **2.44** | Sortino **42.22** | MAR **107.5** | MaxDD **-4.8%** | Win Rate **80.5%** | Макс. серия убытков **3 нед.** | **0 / 185 Max-Loss Cap Breaches**.
* **Deflated Sharpe Ratio (DSR):** Доверительная вероятность **91.9%–99.1% across N=45** проверенных конфигураций (`99.1%` Флагманский, `93.4%` Консервативный, `91.9%` Высокой ёмкости; тест MinTRL пройден).
* **Внутридневной / стресс-CVaR(2%) и Tail Ratio:** CVaR(2%) **-6.10%** (#1), **-5.35%** (#2), **-6.12%** (#3) | Tail Ratio **11.47** (#1), **9.34** (#2), **12.17** (#3).
* **Тест на деградацию исполнения:** При **2.5x проскальзывании + 30-минутном лаге исполнения** Флагманский #1 сохраняет **+61.1% CAGR / -2.4% MaxDD** (OOS) и **Sharpe 2.33 / -5.2% MaxDD / 0/185 breaches** (185-недельный пул).
* **Стресс-тест Black Swan (200 недель):** Система выдержала **16 мгновенных ценовых гэпов спота на ±26%..40%** с просадкой **-0.2% .. -1.9% MaxDD** и **0 / 200 Max-Loss Cap Hits**.
* **Калибровка на кризисной тиковой микроструктуре:** Проверка на **280,801 реальном 1-секундном тике** каскада ликвидаций 5–8 августа 2024 года (MaxDD **-4.2%**).

---

## 4. Модель интеграции: Прозрачный риск-контроль / Закрытый контейнер

Архитектура **SHIELD v5** проектирована для совместной работы с инженерами деска при изоляции математического ядра и обеспечивает фонду или проп-деску полный контроль над капиталом и рисками:

1. **Закрытый квантовый контейнер (Sealed Container):** Диагностика режимов волатильности, калибровка поверхности и расчёт сайзинга недельного цикла работают внутри изолированного скомпилированного контейнера (`Go 0 allocs/op` hot-path, завершается сборка телеметрии `Shadow-Book`).
2. **100% прозрачный риск-периметр деска (`Glass-Box Risk`):** Контейнер подключается к существующей OMS и биржевым коннекторам фонда по локальному API, передавая только торговые поручения. Деск полностью контролирует счета, видит живые греки портфеля, удерживает жёсткие лимиты маржи, **биржевые защитные ордера (Exchange-Native Fail-Safes / серверные OCO)** и кнопку мгновенной остановки (`Kill-Switch`).
3. **Форматы сотрудничества:**
   * **Alpha Pod Lead / Senior Quant PM:** Развёртывание в инфраструктуре деска (`Базовый ретейнер + доля от PnL`, сохранение прав на IP фиксируется в `Term Sheet`).
   * **Интеграция закрытого контейнера (Sealed Binary):** Подключение к существующему торговому контуру фонда при поддержке штатных инженеров деска.
   * **Управление сегрегированным суб-аккаунтом:** Подключение по API без прав на вывод средств (`$1.0M–$10.0M+`).

---

## 5. Об архитекторе и контакты

* **Профильный опыт:** **7+ лет** исследования и конструирования сложных опционных структур (индексные опционы США `SPY/VIX`, профили `T+0`, безарбитражные поверхности волатильности `SVI/SSVI`, греки второго порядка) и **18+ лет** в анализе финансовых рынков и управлении рисками с непрерывным R&D-мониторингом крипто-деривативов под Portfolio Margin.
* **Инженерный подход:** Quant Architect с фокусом на математику, статистическую устойчивость и риск-инженерию; использую AI-ускоренный пайплайн для создания строгих спецификаций и компилируемых модулей, готовых к бесшовной стыковке с боевыми коннекторами фонда.
* **Часовой пояс и формат работы:** **UTC+10** — естественное покрытие азиатской сессии и ежедневного опционного клиринга без ночных дежурств. **100% Async Text-First** при проведении технического Due Diligence.
* **Прямой контакт (фаундеры, CIO, рекрутеры):** <a href="https://t.me/SYurKyr"><img src="evidence/tg_cta_badge.svg" alt="Quant Architect | @SYurKyr" height="32" align="absmiddle"></a>

<div align="center">

[<kbd>&emsp;**EN | English**&emsp;</kbd>](#english) <span>&emsp;&emsp;</span> [<kbd>&emsp;**RU | Русский**&emsp;</kbd>](#russian)

</div>
