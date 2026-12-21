# Asset Management Domain Glossary & Global Information Design Blueprint

## Purpose & Scope

This document provides a **generalized, product-agnostic domain glossary and object design blueprint** for an institutional Asset Management platform (supporting fixed income, leveraged loans, corporate credit, structured products, and securitized vehicles such as CLOs).

While the platform spans three major pillars—**Global Information (Master Data)**, **Portfolio & Ledger Management**, and **Compliance / Waterfall Modeling**—this document focuses primarily on **Global Information** so engineers can design clean, real-world object models free of legacy database quirks.

---

## 1. High-Level Architectural Planes ("Lay of the Land")

To prevent conceptual overlap when designing domain classes and microservice boundaries, all platform concepts should be organized into **four distinct planes**:

```mermaid
flowchart TB
    subgraph P1["Plane 1: Global Reference & Master Data (Firm-Wide / Shared)"]
        direction LR
        LE["Legal Entities & Roles<br/>(Companies, Obligors, Issuers,<br/>Borrowers, Banks, Counterparties, Agents)"]
        CA["Contractual Structures<br/>(Credit Agreements & Facilities)"]
        IN["Financial Instruments<br/>(Issues: Loans, Bonds, Equities, Derivatives)"]
        MD["Market & Reference Data<br/>(Index History, FX Rates, Ratings, Industries)"]
    end

    subgraph P2["Plane 2: Portfolio & Position Plane (Fund / Deal-Specific)"]
        direction LR
        PF["Portfolio / Fund / Deal<br/>(Vehicles, Capital Stack, Tranches/Notes)"]
        POS["Holdings & Lots<br/>(Positions, Purchase Lots, Unfunded Commitments)"]
        ACC["Cash Accounts & Buckets<br/>(Collection, Reserve, Operating, Sweeps)"]
    end

    subgraph P3["Plane 3: Transaction & Accrual Ledger (Append-Only Events)"]
        direction LR
        GT["Global Events<br/>(Rate Resets, Amortizations, Agent Notices)"]
        DT["Portfolio Transactions<br/>(Trades, Settlements, Cash Flows, Allocations)"]
        AC["Accrual Engine<br/>(Daily Interest, Fees, PIK Capitalization)"]
    end

    subgraph P4["Plane 4: Compliance & Waterfall Modeling (Rules & Snapshots)"]
        direction LR
        RU["Rule Modeling<br/>(Eligibility, Concentration, OC/IC Tests)"]
        WF["Waterfall Engine<br/>(Priority of Payments, Diversions, Cures)"]
        SN["Point-in-Time Snapshots<br/>(Frozen State + Test Evaluation)"]
    end

    P1 -->|"Referenced by"| P2
    P1 -->|"Drives terms & schedules"| P3
    P2 -->|"Updated by"| P3
    P1 & P2 & P3 -->|"Materialized into"| SN
    RU & WF -->|"Evaluated against"| SN
```

---

## 2. Domain Glossary: Global Information (Primary Focus)

Global Information represents real-world financial entities, legal contracts, and market facts that exist **independently of any single portfolio or fund**.

### A. Legal Entities & Roles (Parties)

> **Design Principle:** Avoid creating completely separate, duplicated tables/classes for *Company*, *Issuer*, *Borrower*, *Bank*, and *Counterparty*. In real-world finance, a single institution (e.g., JPMorgan Chase or a corporate parent) plays **multiple roles simultaneously**. Model one `LegalEntity` and attach **Roles**.

| Term | Definition | Role in Asset Management |
| :--- | :--- | :--- |
| **Legal Entity / Company** | A distinct corporate, governmental, or institutional organization recognized by law (identified by LEI, Tax ID, etc.). | The foundational "noun" behind every borrower, issuer, lender, bank, or trading partner. |
| **Obligor** | The legal entity (or consolidated corporate parent group) that bears the **ultimate credit risk** and obligation to repay debt. | Used to aggregate credit exposure across subsidiaries for risk limits and concentration rules (e.g., max 2% exposure to one obligor group). |
| **Issuer** | The specific legal entity that formally **issues** a financial instrument (bond, loan, note, or equity). | Ties instruments back to credit ratings, financial statements, country of risk, and industry classifications. |
| **Borrower** | A party that **draws funds** under a credit agreement or loan facility. Often an operating subsidiary of an Obligor. | Tracks who is legally receiving loan proceeds and making interest/principal repayments under a facility. |
| **Bank / Custodian** | A regulated financial institution that holds cash accounts, safekeeps securities, settles wires, or provides liquidity. | Hosts segregated portfolio cash accounts; monitored via short-term/long-term credit ratings for counterparty risk compliance. |
| **Agent (Administrative Agent)** | The bank or institution appointed by a lending syndicate to administer a credit agreement or syndicated facility. | Collects borrower payments, sends rate-reset and drawdown notices, manages tax withholding, and distributes cash pro-rata to lenders. |
| **Counterparty** | The institutional party on the opposite side of a trade, repurchase agreement, or derivative/hedge contract (swap, cap, CDS). | Tracks settlement risk, broker-dealer execution, and derivative mark-to-market credit exposure. |

---

### B. Contractual Debt Structures

| Term | Definition | Role in Asset Management |
| :--- | :--- | :--- |
| **Credit Agreement** | The overarching master legal contract executed between a borrower/obligor group, an administrative agent, and a syndicate of lenders. | Establishes shared covenants, representations, governing law, events of default, and houses one or more underlying **Facilities**. |
| **Facility** | A distinct credit line or tranche carved out inside a Credit Agreement (e.g., *Term Loan B*, *Revolving Credit Facility*, *Delayed-Draw Term Loan*). | Defines the **Commitment Amount** (maximum available credit), maturity date, collateral seniority, and borrowing rules. |
| **Commitment Amount** | The maximum total capital a lender (or syndicate) is legally obligated to lend under a Facility. | Represents total credit capacity—used to calculate fee income and unfunded liquidity reserve requirements. |
| **Principal Balance (Funded / Drawn)** | The portion of a Facility or Loan actually disbursed to the borrower and currently outstanding (less repayments). | The primary base on which contractual loan interest accrues. |
| **Unfunded Commitment** | The undrawn portion of a Facility (`Commitment Amount - Principal Balance`, adjusted for permanent reductions). | Often earns a smaller **commitment fee**; requires portfolios to reserve liquid cash to honor future borrower draw requests. |

---

### C. Financial Instruments (The Catalog)

| Term | Definition | Role in Asset Management |
| :--- | :--- | :--- |
| **Issue / Instrument** | The **master catalog definition** of a tradable or holdable financial product (identified by CUSIP, ISIN, LIN, FIGI). | Describes *what the product is* globally—currency, coupon/rate terms, maturity, seniority—independent of who owns it. |
| **Loan** | A bilateral or syndicated debt instrument (typically private, floating-rate, senior secured). May be a fixed **Term Loan** or a **Drawdown** under a Facility. | Core yielding asset in credit/CLO portfolios; typically settles slowly (T+7 to T+20) via Agent Bank notices. |
| **Security** | A standardized, tradable financial instrument (corporate bond, high-yield note, sovereign bill, structured ABS/CLO note). | Held in portfolios as investments (asset side) or issued by securitized vehicles as funding tranches (liability side). |
| **Equity** | An ownership stake in a company (common stock, preferred stock, warrants)—often received directly or via debt restructuring. | Tracked for dividend income, voting/corporate actions, and non-debt exposure limits. |
| **Derivative / Hedge / CDS** | A contract whose value derives from an underlying asset, rate, or credit event (IR Swap, FX Swap, Cap, Credit Default Swap). | Mitigates interest rate mismatches, currency risk, or default risk across individual items or an entire portfolio. |

---

### D. Reference & Market Data

| Term | Definition | Role in Asset Management |
| :--- | :--- | :--- |
| **Index / Benchmark Rate** | Standardized floating reference rates (e.g., SOFR, EURIBOR, Prime) stored as daily historical time-series fixings. | Combined with a spread (`Index + Spread`) to compute floating-rate coupons and daily accruals. |
| **Credit Rating & Watchlist** | Independent risk assessments assigned by agencies (Moody's, S&P, Fitch, DBRS) to Legal Entities and individual Issues. | Drives credit quality metrics, risk weightings, par haircuts, and counterparty eligibility checks. |
| **Industry Classification** | Standardized sector taxonomies (maintained independently per rating agency/provider). | Enables portfolio diversification reporting and industry concentration limit tests. |
| **FX / Exchange Rate** | Spot and historical currency conversion rates relative to a portfolio's base currency. | Converts multi-currency holdings, cash balances, and accruals into a single reporting currency. |

---

## 3. Domain Glossary: Portfolio, Ledger & Compliance (Context)

These terms live downstream of Global Information and consume it:

* **Portfolio / Fund / Deal:** The investment vehicle itself—holds assets, maintains cash accounts, and (in securitized products) issues liabilities/tranches.
* **Holding / Position (Asset):** A specific portfolio's stake in a global `Issue` or `Facility` (not the catalog definition itself).
* **Purchase Lot / Sale Lot:** Immutable acquisition or disposal slice tracking exact trade date, settlement date, par bought, price, and cost basis.
* **Liability / Tranche / Note:** Debt or equity issued *by* a structured deal to raise capital, ranked by payment seniority.
* **Global Transaction:** An event occurring at the shared instrument/facility level (e.g., borrower amortization, rate reset) that fans out to holding portfolios.
* **Portfolio Transaction:** An event scoped to one portfolio (e.g., buy/sell trade, cash receipt, fee payment, internal account transfer).
* **Accrual:** Earned but not-yet-paid interest or fee calculated over a period (`Principal × Rate × Days / Basis`).
* **PIK (Payment-in-Kind):** Interest deferred and capitalized directly onto the principal balance instead of paid in cash.
* **Compliance Test / Waterfall:** Indenture or fund rules evaluating portfolio health (e.g., Overcollateralization, Interest Coverage, Concentration) and governing payment priority.

---

## 4. Entity Relationship Diagram (Conceptual Data Map)

```mermaid
erDiagram
    LEGAL_ENTITY ||--o{ ENTITY_ROLE : "plays roles"
    LEGAL_ENTITY ||--o{ RATING_RECORD : "rated by agencies"
    LEGAL_ENTITY }o--o{ INDUSTRY_CLASS : "classified under"
    LEGAL_ENTITY ||--o{ CREDIT_AGREEMENT : "is obligor/borrower/agent"

    CREDIT_AGREEMENT ||--o{ FACILITY : "defines"
    FACILITY ||--o{ INSTRUMENT_ISSUE : "governs loan draws"
    LEGAL_ENTITY ||--o{ INSTRUMENT_ISSUE : "issues"

    INSTRUMENT_ISSUE ||--|| RATE_TERMS : "has coupon/accrual terms"
    INSTRUMENT_ISSUE ||--o{ RATING_RECORD : "has issue-level ratings"
    INDEX_BENCHMARK ||--o{ INDEX_FIXING : "daily rates"
    RATE_TERMS }o--o| INDEX_BENCHMARK : "references"

    PORTFOLIO ||--o{ HOLDING_POSITION : "owns (Assets)"
    PORTFOLIO ||--o{ CASH_ACCOUNT : "holds cash"
    PORTFOLIO ||--o{ LIABILITY_TRANCHE : "issues (Optional/CLO)"

    HOLDING_POSITION }o--|| INSTRUMENT_ISSUE : "references"
    HOLDING_POSITION }o--o| FACILITY : "links commitment"
    HOLDING_POSITION ||--o{ PURCHASE_LOT : "acquired in lots"
    HOLDING_POSITION ||--o{ ACCRUAL_PERIOD : "accrues"

    CASH_ACCOUNT }o--|| LEGAL_ENTITY : "hosted by Bank"
    PORTFOLIO ||--o{ TRANSACTION_EVENT : "records ledger"
    INSTRUMENT_ISSUE ||--o{ TRANSACTION_EVENT : "global/deal events"
```

---

## 5. Greenfield OOP / C# Class Diagram

This design favors **shallow inheritance** for stable invariants (`LegalEntity`, `FinancialInstrument`) and **composition / value objects** (`EntityRoleAssignment`, `RateTerms`, `Money`) for roles and terms that evolve over time.

```mermaid
classDiagram
    class Money {
        <<record>>
        +decimal Amount
        +string Currency
    }

    class RateTerms {
        <<record>>
        +bool IsFloating
        +Guid? BenchmarkIndexId
        +decimal? SpreadBps
        +decimal? FixedRate
        +decimal? FloorRate
        +string DayCountConvention
        +bool AllowsPik
    }

    class LegalEntity {
        +Guid Id
        +string LegalName
        +string? LeiCode
        +string CountryCode
        +IReadOnlyCollection~EntityRoleAssignment~ Roles
        +IReadOnlyCollection~RatingSnapshot~ Ratings
        +AssignRole(PartyRole role, DateOnly from)
    }

    class EntityRoleAssignment {
        <<record>>
        +PartyRole Role
        +DateOnly EffectiveFrom
        +DateOnly? EffectiveTo
    }

    class CreditAgreement {
        +Guid Id
        +Guid ObligorEntityId
        +Guid AgentBankEntityId
        +DateOnly ClosingDate
        +IReadOnlyCollection~CreditFacility~ Facilities
    }

    class CreditFacility {
        +Guid Id
        +Guid CreditAgreementId
        +FacilityKind Kind
        +Money TotalCommitment
        +Money FundedPrincipal
        +Money UnfundedCommitment()
        +DateOnly MaturityDate
        +RateTerms RateTerms
    }

    class FinancialInstrument {
        <<abstract>>
        +Guid Id
        +Guid IssuerEntityId
        +string Currency
        +DateOnly? MaturityDate
        +InstrumentIdentifiers Identifiers
    }

    class DebtInstrument {
        +RateTerms RateTerms
        +SeniorityTier Seniority
        +bool IsSyndicatedLoan
    }

    class EquityInstrument {
        +bool IsPreferred
        +decimal? DividendRate
    }

    class DerivativeContract {
        +Guid CounterpartyEntityId
        +DerivativeKind Kind
        +Money NotionalAmount
        +RateTerms PayLeg
        +RateTerms ReceiveLeg
    }

    class BenchmarkIndex {
        +Guid Id
        +string Code
        +string Currency
        +IReadOnlyCollection~IndexFixing~ Fixings
    }

    class Portfolio {
        +Guid Id
        +Guid TenantId
        +string Name
        +string BaseCurrency
        +IReadOnlyCollection~PortfolioHolding~ Holdings
        +IReadOnlyCollection~CashAccount~ CashAccounts
        +IReadOnlyCollection~LiabilityTranche~ Liabilities
    }

    class PortfolioHolding {
        +Guid Id
        +Guid PortfolioId
        +Guid InstrumentId
        +Guid? FacilityId
        +IReadOnlyCollection~PurchaseLot~ Lots
    }

    class PurchaseLot {
        <<record>>
        +Guid Id
        +DateOnly TradeDate
        +DateOnly? SettlementDate
        +Money ParAmount
        +decimal PurchasePricePct
        +Money CostBasis
    }

    class CashAccount {
        +Guid Id
        +Guid PortfolioId
        +Guid CustodianBankEntityId
        +AccountBucket Bucket
        +Money Balance
    }

    class LiabilityTranche {
        +Guid Id
        +Guid PortfolioId
        +int SeniorityRank
        +Money OriginalPrincipal
        +Money CurrentPrincipal
        +Money PikBalance
        +RateTerms CouponTerms
    }

    LegalEntity "1" *-- "*" EntityRoleAssignment : has
    CreditAgreement "1" *-- "*" CreditFacility : contains
    CreditFacility --> RateTerms : uses
    FinancialInstrument <|-- DebtInstrument
    FinancialInstrument <|-- EquityInstrument
    FinancialInstrument <|-- DerivativeContract
    DebtInstrument --> RateTerms : uses
    RateTerms --> BenchmarkIndex : references
    Portfolio "1" *-- "*" PortfolioHolding : owns
    Portfolio "1" *-- "*" CashAccount : maintains
    Portfolio "1" *-- "*" LiabilityTranche : issues
    PortfolioHolding "1" *-- "*" PurchaseLot : tracks
    PortfolioHolding --> FinancialInstrument : references
    PortfolioHolding --> CreditFacility : optional link
    CashAccount --> LegalEntity : hosted by Bank
```