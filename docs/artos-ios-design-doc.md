# Artos iOS - Design Document

**Version:** 1.0
**Date:** 2026-04-06
**Author:** Adarsh Pugalia / Rekisha
**Status:** Draft

---

## Table of Contents

1. [Overview](#1-overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [Technology Stack](#3-technology-stack)
4. [App Architecture](#4-app-architecture)
5. [Data Models](#5-data-models)
6. [Feature Breakdown & Phased Rollout](#6-feature-breakdown--phased-rollout)
7. [Screen-by-Screen Design](#7-screen-by-screen-design)
8. [Data Layer & Storage](#8-data-layer--storage)
9. [Networking & External Integrations](#9-networking--external-integrations)
10. [Backup & Restore](#10-backup--restore)
11. [Security & Privacy](#11-security--privacy)
12. [Testing Strategy (Mac-Only)](#12-testing-strategy-mac-only)
13. [App Store Submission](#13-app-store-submission)
14. [Project Structure](#14-project-structure)
15. [Development Timeline](#15-development-timeline)
16. [Risks & Mitigations](#16-risks--mitigations)
17. [Appendix](#17-appendix)

---

## 1. Overview

### What is Artos?

Artos (package: `com.rekisha.geld`) is a **privacy-first investment and expense tracker** for the Indian market. It tracks 15+ asset classes (stocks, mutual funds, crypto, NPS, PPF, EPF, gold, deposits, loans, credit cards, etc.), computes XIRR returns, displays net worth history, and provides market insights - all while keeping user data entirely on-device with no mandatory login.

### Why iOS?

- Users have consistently requested an iOS version (noted on Reddit r/Artos and TechEnclave forums).
- No equivalent privacy-first investment tracker exists for iOS in the Indian market.
- The existing Android app (v59.1.9, 660+ ratings, 3.8 stars on Play Store) has proven product-market fit.
- A separate unrelated app "Artos - Money Manager" exists on the App Store (by PT. Pemrogram Kode Indonesia) - our app must be clearly differentiated.

### Core Principles (Carry Forward from Android)

1. **Privacy-first:** No login required. All user data stays on-device. No server-side storage of personal financial data.
2. **Offline-capable:** Core portfolio tracking works without internet. Network needed only for price refreshes and metadata sync.
3. **Comprehensive:** Support all 15 asset classes from day one (phased approach for advanced features).
4. **Indian market focus:** NSE/BSE stocks, AMFI mutual funds, NPS, EPF/PPF/SSY, with secondary support for US equities and crypto.

---

## 2. Goals & Non-Goals

### Goals

| # | Goal | Success Metric |
|---|------|---------------|
| G1 | Feature parity with Android for core portfolio tracking | All 15 asset classes trackable |
| G2 | Native iOS experience (not a port) | Follows HIG, uses SF Symbols, native navigation |
| G3 | Ship to App Store within defined phases | Phase 1 on App Store, subsequent phases as updates |
| G4 | All development/testing on Mac (no physical iPhone) | 100% testable on Simulator + Mac Catalyst |
| G5 | Share backend infrastructure (Firestore, Automation pipeline) | Zero changes to existing backend |
| G6 | Support iCloud backup/restore (iOS equivalent of Google Drive backup) | Users can backup and restore via iCloud |

### Non-Goals (v1)

- Cross-platform framework (Flutter/React Native) - we want native Swift performance and full iOS API access.
- iPad-optimized layout (v1 targets iPhone; iPad will work via compatibility mode).
- Apple Watch companion app.
- Broker API integrations (Zerodha/Groww/Upstox) - these require iOS-specific OAuth flows and will come in Phase 3.
- SMS parsing - iOS does not allow apps to read SMS. Alternative approaches (notification parsing via Notification Service Extension) will be explored in Phase 3.
- On-device LLM (Gemma 3 via LiteRT) - iOS equivalent (Core ML) integration deferred to Phase 4.

---

## 3. Technology Stack

### Core

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Language** | Swift 6.0 | Latest stable, strict concurrency, modern async/await |
| **UI Framework** | SwiftUI | Declarative UI, native iOS feel, less boilerplate than UIKit |
| **Min iOS Version** | iOS 17.0 | Covers ~90% of active devices; enables SwiftData, latest SwiftUI APIs |
| **Architecture** | MVVM + Repository Pattern | Clean separation; testable; aligns with SwiftUI's data flow |
| **Build System** | Xcode 16+ / Swift Package Manager | SPM for dependencies; no CocoaPods/Carthage complexity |

### Data & Storage

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Local Database** | SwiftData (Core Data successor) | Native Apple framework, Swift-first, iCloud sync capable |
| **Keychain** | Apple Keychain Services | Secure storage for PIN, biometric tokens |
| **UserDefaults** | Foundation.UserDefaults | App preferences, settings |
| **File Storage** | FileManager + App Documents | Exported data, cached files |

### Networking

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **HTTP Client** | URLSession + async/await | Native, no third-party dependency needed |
| **JSON Parsing** | Codable (Foundation) | Built-in, type-safe JSON decoding |
| **Firebase** | Firebase iOS SDK (SPM) | Firestore for asset metadata sync, Remote Config for feature flags |
| **Cloud Backup** | CloudKit / iCloud Drive | Apple-native backup; replaces Google Drive |

### Charts & Visualization

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Charts** | Swift Charts (iOS 16+) | Native Apple framework, integrates with SwiftUI |
| **Fallback** | DGCharts (MPAndroidChart port) | If Swift Charts lacks needed features (candlestick, etc.) |

### Security

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Biometric Auth** | LocalAuthentication (Face ID / Touch ID) | Native iOS biometric framework |
| **Screen Lock** | Custom PIN + LAContext | Matches Android implementation |
| **Data Encryption** | CryptoKit | AES-256 for sensitive local data |

### Analytics & Monitoring

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Crash Reporting** | Firebase Crashlytics | Consistent with Android |
| **Analytics** | Amplitude iOS SDK (or Firebase Analytics) | Consistent with Android tracking |
| **Remote Config** | Firebase Remote Config | Feature flags, A/B testing |

---

## 4. App Architecture

### High-Level Architecture

```
+---------------------------------------------------------------+
|                        SwiftUI Views                          |
|  (Screens, Components, Navigation)                            |
+---------------------------------------------------------------+
         |                    |                    |
         v                    v                    v
+------------------+  +----------------+  +------------------+
|   ViewModels     |  |  ViewModels    |  |   ViewModels     |
|  (Portfolio,     |  |  (Market,      |  |  (Expenses,      |
|   Assets,        |  |   Watchlist,   |  |   Goals,         |
|   NetWorth)      |  |   Screener)    |  |   Settings)      |
+------------------+  +----------------+  +------------------+
         |                    |                    |
         v                    v                    v
+---------------------------------------------------------------+
|                    Repository Layer                            |
|  (PortfolioRepo, AssetRepo, MarketRepo, ExpenseRepo, etc.)   |
+---------------------------------------------------------------+
         |                    |                    |
         v                    v                    v
+------------------+  +----------------+  +------------------+
|  SwiftData       |  |  Network       |  |  Keychain /      |
|  (Local DB)      |  |  Services      |  |  UserDefaults    |
+------------------+  +----------------+  +------------------+
         |                    |
         v                    v
+------------------+  +----------------------------------+
|  iCloud Sync     |  |  External APIs                   |
|  (Backup/Restore)|  |  (Firestore, NSE, AMFI, Yahoo,  |
+------------------+  |   CoinGecko, Morningstar, etc.)  |
                      +----------------------------------+
```

### MVVM Pattern Details

```swift
// View -> ViewModel -> Repository -> DataSource

// View: Declarative SwiftUI
struct PortfolioView: View {
    @StateObject var viewModel: PortfolioViewModel
    var body: some View { ... }
}

// ViewModel: Business logic + state
@MainActor
class PortfolioViewModel: ObservableObject {
    @Published var netWorth: NetWorth?
    @Published var holdings: [AssetHolding] = []
    private let repository: PortfolioRepository

    func refresh() async { ... }
}

// Repository: Data coordination
class PortfolioRepository {
    private let localStore: SwiftDataStore
    private let networkService: NetworkService

    func getNetWorth(portfolioId: Int) async -> NetWorth { ... }
}
```

### Navigation Architecture

Use `NavigationStack` with programmatic navigation via `NavigationPath`:

```
TabView (5 tabs)
  +-- Home (Dashboard)
  |     +-- Portfolio Summary
  |     +-- Net Worth Chart
  |     +-- Asset Class Breakdown
  |     +-- Quick Actions
  |
  +-- Investments
  |     +-- Asset Class List
  |     +-- Asset Detail -> Transaction List -> Add/Edit Transaction
  |     +-- Analysis (XIRR, Sector Exposure, Stock Overlap)
  |
  +-- Market
  |     +-- Market Watch
  |     +-- Index Dashboard
  |     +-- Stock/Fund Search
  |     +-- Screener
  |
  +-- Expenses
  |     +-- Monthly Summary
  |     +-- Category Breakdown
  |     +-- Add Expense
  |     +-- Credit Card Tracking
  |
  +-- Settings
        +-- Portfolio Management
        +-- Backup & Restore
        +-- Security (PIN/Biometric)
        +-- Appearance (Theme)
        +-- About & Feedback
```

### Module Structure

Organize code into Swift packages (local SPM packages) for modularity:

```
ArtosApp/
  ArtosCore/          -- Shared models, enums, utilities
  ArtosData/          -- SwiftData models, repositories, migrations
  ArtosNetwork/       -- API clients, Firestore integration
  ArtosUI/            -- Shared UI components, design system
  ArtosFeatures/      -- Feature modules
    Portfolio/
    Investments/
    Market/
    Expenses/
    Goals/
    Settings/
```

---

## 5. Data Models

### Core Entities (SwiftData)

Map from the Android Room entities. Key models:

#### Money (Value Object)

```swift
/// Currency-aware monetary value (mirrors Android Money.java)
struct Money: Codable, Hashable {
    var value: Decimal        // Use Decimal for financial precision
    var currency: Currency    // ISO 4217 code
    var conversionRate: Decimal?  // Rate to portfolio base currency

    var convertedValue: Decimal {
        value * (conversionRate ?? 1)
    }
}

enum Currency: String, Codable, CaseIterable {
    case inr = "INR"
    case usd = "USD"
    case eur = "EUR"
    case gbp = "GBP"
    // ... all supported currencies
}
```

#### Portfolio

```swift
@Model
class Portfolio {
    @Attribute(.unique) var id: UUID
    var name: String
    var baseCurrency: Currency
    var createdAt: Date
    var isDefault: Bool

    // Visibility settings (mirrors Android Portfolio.java)
    var showStocks: Bool = true
    var showMutualFunds: Bool = true
    var showCrypto: Bool = true
    var showNps: Bool = true
    var showFixedIncome: Bool = true
    var showGold: Bool = true
    var showCash: Bool = true
    var showCreditCards: Bool = true
    var showLoans: Bool = true
    var showOtherAssets: Bool = true
    var showUlips: Bool = true

    // Inclusion in net worth
    var includeStocksInNetWorth: Bool = true
    var includeMfInNetWorth: Bool = true
    // ... etc.

    @Relationship(deleteRule: .cascade) var assets: [AssetHolding] = []
    @Relationship(deleteRule: .cascade) var netWorthHistory: [NetWorthSnapshot] = []
}
```

#### Asset Holding (Generic - mirrors AssetV2.java)

```swift
@Model
class AssetHolding {
    @Attribute(.unique) var id: UUID
    var portfolioId: UUID
    var name: String
    var assetClass: AssetClass
    var isin: String?             // ISIN identifier
    var symbol: String?           // Ticker symbol
    var exchange: Exchange?

    // Current valuation
    var currentPrice: Decimal?
    var totalQuantity: Decimal
    var averageBuyPrice: Decimal
    var investedValue: Decimal
    var currentValue: Decimal
    var currency: Currency

    // Returns
    var absoluteReturn: Decimal
    var percentReturn: Decimal
    var xirr: Decimal?

    // Metadata
    var broker: Broker?
    var notes: String?
    var createdAt: Date
    var updatedAt: Date

    @Relationship(deleteRule: .cascade) var transactions: [AssetTransaction] = []
    @Relationship(deleteRule: .cascade) var dividends: [Dividend] = []
}
```

#### Asset Transaction

```swift
@Model
class AssetTransaction {
    @Attribute(.unique) var id: UUID
    var holdingId: UUID
    var type: TransactionType
    var date: Date
    var quantity: Decimal
    var price: Decimal
    var totalAmount: Decimal
    var charges: Decimal         // Brokerage, STT, etc.
    var currency: Currency
    var notes: String?
}

enum TransactionType: String, Codable {
    case buy, sell, dividend, bonus, split, rights
    case sipBuy            // SIP auto-invest
    case interest          // For deposits
    case maturity          // For FD/RD
    case installment       // For loans
}
```

#### Net Worth Snapshot

```swift
@Model
class NetWorthSnapshot {
    @Attribute(.unique) var id: UUID
    var portfolioId: UUID
    var date: Date

    // Breakdown by asset class (mirrors Android NetWorth.java)
    var equityValue: Decimal
    var debtValue: Decimal
    var goldValue: Decimal
    var cashValue: Decimal
    var cryptoValue: Decimal
    var otherValue: Decimal

    var totalAssets: Decimal
    var totalLiabilities: Decimal
    var netWorth: Decimal

    var currency: Currency
}
```

#### Asset Class Enum (mirrors Android AssetClassEnum)

```swift
enum AssetClass: String, Codable, CaseIterable, Identifiable {
    case stocks
    case mutualFunds
    case etfs
    case crypto
    case nps
    case ppf
    case epf
    case ssy
    case fixedDeposit
    case recurringDeposit
    case gold
    case ulip
    case cashAccount
    case creditCard
    case loan
    case otherAsset

    var id: String { rawValue }

    var displayName: String { ... }
    var icon: String { ... }          // SF Symbol name
    var superClass: AssetSuperClass { ... }  // equity, debt, gold, cash, other
}

enum AssetSuperClass: String, Codable {
    case equity, debt, gold, cash, crypto, other
}
```

### Full Entity List (Mapped from Android)

| Android Entity | iOS Model | Notes |
|---|---|---|
| Portfolio.java | `Portfolio` | Multi-portfolio support |
| NetWorth.java / NetWorthHistory.java | `NetWorthSnapshot` | Combined into single model |
| Money.java | `Money` (struct) | Value type, not persisted separately |
| AssetV2.java | `AssetHolding` | Generic asset container |
| AssetTransaction.java | `AssetTransaction` | All transaction types |
| AssetDividends.java | `Dividend` | Separate from transactions |
| AssetPrice.java | `AssetPrice` | Price history |
| AssetSplits.java | `AssetSplit` | Stock splits/bonuses |
| Currencies.java | `CurrencyRate` | Exchange rates |
| Indices.java / IndicesV2.java | `MarketIndex` | Index data |
| IndexHistory.java | `IndexSnapshot` | Index historical values |
| InsiderTrades.java | `InsiderTrade` | Stock insider trades |
| ShareholdingPattern.java | `ShareholdingPattern` | Stock ownership breakdown |
| MutualFundHoldings.java | `MutualFundHolding` | MF portfolio |
| EtfHoldings.java | `EtfHolding` | ETF constituents |
| NpsScheme.java | `NpsScheme` | NPS scheme master |
| Screeners.java | `Screener` | Saved screener filters |
| TaggedGoals.java | `Goal` | Financial goals |
| Reminder.java | `Reminder` | Price/event alerts |
| Cookies.java | N/A (URLSession handles cookies) | Not needed |
| ZerodhaAccountData.java | `BrokerAccount` (Phase 3) | Deferred |

---

## 6. Feature Breakdown & Phased Rollout

### Phase 1: Core Portfolio Tracker (MVP)

**Target: App Store submission**

| Feature | Description | Priority |
|---------|------------|----------|
| Multi-portfolio management | Create, switch, configure portfolios | P0 |
| Manual asset entry | Add all 15 asset classes manually | P0 |
| Transaction tracking | Buy, sell, dividend, SIP for all assets | P0 |
| Net worth dashboard | Total net worth with historical chart | P0 |
| Asset class breakdown | Pie chart showing allocation | P0 |
| Individual asset detail | Price, returns, XIRR, transaction history | P0 |
| Price refresh | Fetch current prices from APIs | P0 |
| Basic search | Search stocks, MFs, ETFs by name/symbol | P0 |
| PIN lock | 4/6 digit PIN with biometric | P0 |
| iCloud backup/restore | Export/import full portfolio to iCloud | P0 |
| Dark mode | Automatic + manual toggle | P0 |
| Onboarding | First-launch walkthrough | P1 |
| Dividend tracking | View dividends by FY, all-time | P1 |
| Multi-currency | Track assets in different currencies | P1 |

### Phase 2: Market Intelligence

| Feature | Description | Priority |
|---------|------------|----------|
| Market watch | Indices (Nifty, Sensex, NASDAQ) live | P0 |
| Watchlist | Save favorite stocks/MFs | P0 |
| Stock detail page | P/E, market cap, 52w high/low, charts | P0 |
| MF detail page | NAV history, category, holdings, returns | P0 |
| Sector exposure | Analyze portfolio by sector | P1 |
| Stock overlap | See which stocks are held across MFs | P1 |
| MF overlap tool | Compare holdings of 2+ mutual funds | P1 |
| Historical P/E | Index P/E analysis charts | P1 |
| Insider trading data | Insider buy/sell activity for stocks | P2 |
| Shareholding patterns | FII, DII, retail breakdowns | P2 |
| Price alerts | Notifications when price hits target | P1 |

### Phase 3: Integrations & Automation

| Feature | Description | Priority |
|---------|------------|----------|
| CSV import | Import from broker CSV statements | P0 |
| PDF parsing | Parse CAMS/KFintech MF statements | P1 |
| Broker OAuth | Zerodha, Groww, Upstox integration | P1 |
| Expense tracking | Manual expense entry with categories | P0 |
| Credit card tracking | CC balance, spend categories | P1 |
| EMI calculator | Loan EMI computation tool | P1 |
| Notification parsing | Parse iOS notifications for txns (limited) | P2 |
| Shortcuts integration | Siri Shortcuts for quick actions | P2 |

### Phase 4: Advanced Features

| Feature | Description | Priority |
|---------|------------|----------|
| Widgets | Home screen widgets (net worth, watchlist) | P0 |
| Goal tracking | Financial goals with progress | P1 |
| Stock screener | Filter stocks by metrics | P1 |
| iPad optimization | Multi-column layouts, sidebar | P1 |
| Apple Watch | Glance at net worth, watchlist | P2 |
| On-device ML | Core ML for transaction categorization | P2 |
| Share extension | Import data from other apps | P2 |
| App Intents | Spotlight search, Siri integration | P2 |

---

## 7. Screen-by-Screen Design

### 7.1 Tab Bar (Root Navigation)

Five tabs mirroring Android bottom navigation:

| Tab | Icon (SF Symbol) | Screen |
|-----|-------------------|--------|
| Home | `house.fill` | Dashboard |
| Investments | `chart.pie.fill` | Asset listing |
| Market | `chart.line.uptrend.xyaxis` | Market watch |
| Expenses | `creditcard.fill` | Expense tracker |
| Settings | `gearshape.fill` | App settings |

### 7.2 Home / Dashboard

```
+------------------------------------------+
|  [Portfolio Selector v]     [Lock] [Bell] |
+------------------------------------------+
|                                          |
|  Net Worth                               |
|  Rs 12,34,567.89          +2.3% today    |
|                                          |
|  [===== Line Chart (1W/1M/3M/1Y/All) ==]|
|                                          |
+------------------------------------------+
|  Asset Allocation          [See All >]   |
|  +------+------+------+------+           |
|  |Equity|Debt  |Gold  |Cash  |           |
|  |68%   |22%   |5%    |5%    |           |
|  +------+------+------+------+           |
+------------------------------------------+
|  Top Gainers               [See All >]   |
|  RELIANCE  +3.2%   Rs 2,450             |
|  INFY      +1.8%   Rs 1,520             |
+------------------------------------------+
|  Dividends (FY 2026-27)   [See All >]   |
|  Total: Rs 15,230                        |
+------------------------------------------+
```

### 7.3 Investments Screen

```
+------------------------------------------+
|  Investments               [+ Add Asset] |
+------------------------------------------+
|  [Search assets...]                      |
+------------------------------------------+
|  > Stocks (12)            Rs 5,45,000    |
|    +2.1% / Rs 11,200 XIRR: 14.2%       |
|                                          |
|  > Mutual Funds (8)      Rs 3,20,000    |
|    +1.5% / Rs 4,800  XIRR: 12.8%       |
|                                          |
|  > Fixed Deposits (3)    Rs 2,00,000    |
|    +6.5% interest                        |
|                                          |
|  > PPF (1)                Rs 1,50,000   |
|    +7.1%                                 |
|                                          |
|  > Gold (1)               Rs 80,000     |
|    +5.2%                                 |
|                                          |
|  > NPS (1)                Rs 45,000     |
|    +9.3%                                 |
|  ...                                     |
+------------------------------------------+
```

**Asset Detail Screen:**
```
+------------------------------------------+
|  < Back     RELIANCE       [Edit] [...] |
+------------------------------------------+
|  Rs 2,450.30              +42.50 (+1.8%) |
|  [===== Price Chart (1D/1W/1M/1Y/All) ==]|
+------------------------------------------+
|  Your Holdings                           |
|  Qty: 50    Avg: Rs 2,100   Inv: 1,05,000|
|  Current: 1,22,515   P&L: +17,515 (+16.7%)|
|  XIRR: 18.4%                            |
+------------------------------------------+
|  Transactions              [+ Add]       |
|  Buy  20 @ 2,050  01-Jan-2025           |
|  Buy  30 @ 2,133  15-Mar-2025           |
|  Div  Rs 450      20-Jun-2025           |
+------------------------------------------+
|  Dividends | Splits | Info              |
+------------------------------------------+
```

### 7.4 Add Asset Flow

```
Step 1: Select Asset Class
  +-- Stock
  +-- Mutual Fund
  +-- ETF
  +-- Crypto
  +-- NPS
  +-- PPF / EPF / SSY
  +-- Fixed Deposit / Recurring Deposit
  +-- Gold
  +-- ULIP
  +-- Cash Account
  +-- Credit Card
  +-- Loan
  +-- Other Asset

Step 2: Search & Select (for market-linked assets)
  [Search by name, ISIN, or symbol...]
  Results from Firestore master data

Step 3: Add Transaction
  Type: [Buy/Sell/SIP/...]
  Date: [Date Picker]
  Quantity: [___]
  Price: [___]
  Charges: [___] (optional)
  Notes: [___] (optional)
  [Save]
```

### 7.5 Market Watch Screen

```
+------------------------------------------+
|  Market                   [Search]       |
+------------------------------------------+
|  NIFTY 50    22,450   +0.8%             |
|  SENSEX      73,200   +0.7%             |
|  NIFTY BANK  48,100   +1.2%             |
+------------------------------------------+
|  My Watchlist              [Edit]        |
|  RELIANCE    Rs 2,450   +1.8%           |
|  HDFC BANK   Rs 1,620   -0.3%           |
|  TCS         Rs 3,850   +0.5%           |
+------------------------------------------+
|  Most Held by MFs          [See All >]  |
|  HDFC Bank   held by 142 funds          |
|  ICICI Bank  held by 138 funds          |
+------------------------------------------+
```

### 7.6 Expenses Screen

```
+------------------------------------------+
|  Expenses     [April 2026 v]  [+ Add]   |
+------------------------------------------+
|  Income        Rs 1,50,000              |
|  Spent         Rs 85,000               |
|  Saved         Rs 65,000    (43%)       |
+------------------------------------------+
|  [====== Category Pie Chart ============]|
+------------------------------------------+
|  Food & Dining      Rs 15,000   (18%)   |
|  Rent               Rs 25,000   (29%)   |
|  Shopping           Rs 12,000   (14%)   |
|  Transport          Rs  5,000   (6%)    |
|  ...                                     |
+------------------------------------------+
```

### 7.7 Settings Screen

```
+------------------------------------------+
|  Settings                                |
+------------------------------------------+
|  Portfolio                               |
|    Manage Portfolios           >         |
|    Default Currency            INR >     |
|                                          |
|  Security                                |
|    App Lock                    On  >     |
|    Face ID                     On        |
|                                          |
|  Data                                    |
|    Backup to iCloud            >         |
|    Restore from iCloud         >         |
|    Export to CSV                >         |
|    Import from CSV             >         |
|                                          |
|  Appearance                              |
|    Theme                       Auto >    |
|                                          |
|  About                                   |
|    Version                     1.0.0     |
|    Rate on App Store           >         |
|    Send Feedback               >         |
|    Privacy Policy              >         |
+------------------------------------------+
```

---

## 8. Data Layer & Storage

### 8.1 SwiftData Schema

SwiftData models replace Android's Room database. Key differences from Android:

| Android (Room) | iOS (SwiftData) |
|---|---|
| `@Entity` | `@Model` |
| `@Dao` | Repository classes with `ModelContext` queries |
| `@TypeConverter` | Custom `Codable` conformance |
| Migrations via `Migration` classes | `VersionedSchema` + `SchemaMigrationPlan` |
| 50+ DAOs | Consolidated into ~10 Repository classes |

### 8.2 Repository Layer

```swift
// Each repository handles one domain area
protocol PortfolioRepository {
    func getAll() async -> [Portfolio]
    func getById(_ id: UUID) async -> Portfolio?
    func save(_ portfolio: Portfolio) async
    func delete(_ portfolio: Portfolio) async
    func getNetWorth(portfolioId: UUID) async -> NetWorthSnapshot?
    func getNetWorthHistory(portfolioId: UUID, range: DateRange) async -> [NetWorthSnapshot]
}

protocol AssetRepository {
    func getHoldings(portfolioId: UUID, assetClass: AssetClass?) async -> [AssetHolding]
    func getHolding(id: UUID) async -> AssetHolding?
    func save(_ holding: AssetHolding) async
    func delete(_ holding: AssetHolding) async
    func addTransaction(_ txn: AssetTransaction, to holdingId: UUID) async
    func getTransactions(holdingId: UUID) async -> [AssetTransaction]
}

protocol MarketRepository {
    func searchAssets(query: String, assetClass: AssetClass) async -> [AssetSearchResult]
    func getPrice(isin: String) async -> AssetPrice?
    func getIndices() async -> [MarketIndex]
    func getWatchlist() async -> [WatchlistItem]
}

protocol ExpenseRepository { ... }
protocol GoalRepository { ... }
```

### 8.3 Data Migration Strategy

Since this is a new app, no legacy migrations needed. However, we must support:

1. **Android-to-iOS migration:** Export from Android (JSON/CSV), import on iOS.
   - Define a canonical JSON export format that both platforms support.
   - Format: `artos_backup_v1.json` containing all portfolios, holdings, transactions.

2. **SwiftData versioning:** Use `VersionedSchema` from day one:
   ```swift
   enum ArtosSchemaV1: VersionedSchema {
       static var versionIdentifier = Schema.Version(1, 0, 0)
       static var models: [any PersistentModel.Type] = [
           Portfolio.self, AssetHolding.self, AssetTransaction.self, ...
       ]
   }
   ```

### 8.4 Firestore Integration (Shared with Android)

The iOS app connects to the **same** Firebase project as Android. Shared Firestore collections:

| Collection | Purpose | Read/Write |
|---|---|---|
| `nse_stocks_v4` (paginated: `nse_1`, `nse_2`, `nse_3`) | NSE stock master data | Read only |
| `mutual_funds_v2` | MF scheme master data | Read only |
| `etfs` | ETF master data | Read only |
| `crypto` | Crypto coin data | Read only |
| `nps_schemes` | NPS scheme data | Read only |
| `indices` | Market index data | Read only |
| `remote_config` | Feature flags | Read only |

No user data is written to Firestore. The iOS app only reads shared asset metadata.

Firebase iOS SDK setup:
```swift
// Add via SPM: https://github.com/firebase/firebase-ios-sdk
// Use the same GoogleService-Info.plist (iOS config from existing Firebase project)
import FirebaseFirestore
import FirebaseRemoteConfig
```

---

## 9. Networking & External Integrations

### 9.1 API Client Architecture

```swift
protocol APIClient {
    func request<T: Decodable>(_ endpoint: Endpoint) async throws -> T
}

struct Endpoint {
    let baseURL: URL
    let path: String
    let method: HTTPMethod
    let headers: [String: String]
    let queryItems: [URLQueryItem]?
    let body: Data?
}

// Concrete clients (mirrors Android Retrofit clients)
class NseClient: APIClient { ... }      // NSE India data
class AmfiClient: APIClient { ... }     // Mutual fund NAVs
class YahooFinanceClient: APIClient { ... }  // Stock prices, historical data
class CoinGeckoClient: APIClient { ... }    // Crypto prices
class GoldPriceClient: APIClient { ... }    // Gold spot price
class NsdlClient: APIClient { ... }     // NPS NAV data
```

### 9.2 Data Refresh Strategy

```
App Launch / Pull-to-Refresh:
  1. Fetch current prices for all held assets (parallel requests)
  2. Update net worth calculation
  3. Save new NetWorthSnapshot if date changed
  4. Refresh market indices
  5. Check Firestore for master data updates (debounced, max 1x/day)
```

Refresh frequency:
- **Prices:** On-demand (pull-to-refresh) + every 5 minutes when app is foregrounded during market hours.
- **Master data (Firestore):** Once per day, cached locally.
- **Indices:** Real-time during market hours (5-min polling).
- **Net worth snapshot:** Once daily (end of day).

### 9.3 Rate Limiting & Caching

- Use `URLCache` for HTTP response caching.
- Implement ETag / If-Modified-Since for Firestore-proxied data.
- Rate limit API calls: max 1 request per endpoint per 30 seconds.
- Batch price requests where APIs support it (e.g., Yahoo Finance multi-quote).

---

## 10. Backup & Restore

### 10.1 iCloud Backup

Replace Google Drive with iCloud Drive for iOS:

```swift
class BackupService {
    private let container = CKContainer.default()
    private let fileManager = FileManager.default

    /// Export full database as JSON to iCloud Drive
    func backup() async throws -> URL {
        let data = try await exportAllData()  // JSON serialization
        let backupURL = iCloudDocumentsURL()
            .appendingPathComponent("artos_backup_\(Date().iso8601).json")
        try data.write(to: backupURL)
        return backupURL
    }

    /// List available backups from iCloud Drive
    func listBackups() async throws -> [BackupFile] { ... }

    /// Restore from a backup file
    func restore(from url: URL) async throws { ... }
}
```

### 10.2 Cross-Platform Migration

For users migrating from Android:
1. Android app exports `artos_backup.json` to Google Drive or local storage.
2. User transfers file to iPhone (AirDrop, email, Files app, etc.).
3. iOS app imports via "Open With" / Share Sheet / Files picker.
4. Parse and insert all data into SwiftData.

Backup JSON format (shared schema):
```json
{
  "version": 1,
  "exportDate": "2026-04-06T10:30:00Z",
  "portfolios": [...],
  "holdings": [...],
  "transactions": [...],
  "netWorthHistory": [...],
  "watchlist": [...],
  "goals": [...],
  "expenses": [...],
  "settings": {...}
}
```

---

## 11. Security & Privacy

### 11.1 App Lock

```swift
class AppLockManager {
    enum LockMethod {
        case pin(String)          // 4 or 6 digit
        case biometric            // Face ID or Touch ID
        case pinAndBiometric      // Both
    }

    /// Store PIN hash in Keychain (never store raw PIN)
    func setPin(_ pin: String) {
        let hash = SHA256.hash(data: Data(pin.utf8))
        KeychainService.save(key: "app_pin_hash", data: hash)
    }

    /// Authenticate with Face ID / Touch ID
    func authenticateWithBiometric() async -> Bool {
        let context = LAContext()
        return try await context.evaluatePolicy(
            .deviceOwnerAuthenticationWithBiometrics,
            localizedReason: "Unlock Artos"
        )
    }
}
```

### 11.2 Data Protection

- All SwiftData stores use iOS Data Protection (NSFileProtectionComplete).
- Keychain used for: PIN hash, biometric enrollment flag, any API tokens.
- No analytics on portfolio contents - only feature usage events.
- Privacy manifest (`PrivacyInfo.xcprivacy`) declares:
  - No tracking.
  - Data collection: None that identifies users.
  - Required reason APIs: UserDefaults (app preferences), file timestamp (backup management).

### 11.3 App Transport Security

All API calls use HTTPS. ATS exceptions only if absolutely required for a specific data provider (document and minimize).

### 11.4 Privacy Nutrition Label (App Store)

| Category | Data Collected |
|----------|---------------|
| Financial Info | Not collected (all local) |
| Usage Data | Analytics (not linked to identity) |
| Diagnostics | Crash logs (not linked to identity) |
| Identifiers | None |
| Contact Info | None |

---

## 12. Testing Strategy (Mac-Only)

Since no physical iPhone is available, all testing must run on Mac.

### 12.1 Environments

| Environment | Tool | Use Case |
|---|---|---|
| **iPhone Simulator** | Xcode Simulator | Primary testing for all UI and functionality |
| **Mac Catalyst** | (Optional) Build for Mac | Quick iteration, native Mac testing |
| **Xcode Previews** | SwiftUI Preview Canvas | Rapid UI iteration without building |

### 12.2 Simulator Testing Matrix

Test on these simulators to cover the device range:

| Device | Screen Size | Rationale |
|--------|------------|-----------|
| iPhone 16 Pro | 6.3" | Latest flagship |
| iPhone SE (3rd gen) | 4.7" | Smallest supported screen |
| iPhone 16 Pro Max | 6.9" | Largest screen |
| iPhone 15 | 6.1" | Mid-range reference |

### 12.3 Unit Testing

```
Framework: XCTest + Swift Testing (@Test macro)
Target: 80%+ coverage on Repository and ViewModel layers

Test Categories:
  - Money/Currency calculations (precision, conversion)
  - XIRR calculations (known inputs/outputs from Android tests)
  - Net worth aggregation
  - Transaction processing (buy/sell/dividend effects on holdings)
  - API response parsing (mock JSON fixtures)
  - Backup export/import round-trip
  - Date/time utilities
```

### 12.4 UI Testing

```
Framework: XCUITest
Run on: iPhone Simulator

Test Scenarios:
  - Onboarding flow (first launch)
  - Add portfolio -> Add stock -> Add transaction -> Verify dashboard
  - PIN lock/unlock cycle
  - Backup and restore round-trip
  - Navigation between all tabs
  - Search and add mutual fund
  - Dark mode toggle
  - Pull-to-refresh price update
  - Delete asset and verify removal
```

### 12.5 Snapshot Testing

Use `swift-snapshot-testing` (Point-Free) for visual regression:
- Capture screenshots of every screen in light + dark mode.
- Compare against baselines on each PR.
- Run on iPhone 16 Pro simulator.

### 12.6 Performance Testing

```swift
// Measure launch time, scroll performance, database query time
func testPortfolioLoadPerformance() {
    measure {
        // Load portfolio with 100 assets, 1000 transactions
    }
}
```

### 12.7 TestFlight (Beta Testing)

Since no physical iPhone is available:
- Use **TestFlight** to distribute to external beta testers (r/Artos community).
- Monitor crash reports via Firebase Crashlytics.
- Collect feedback via TestFlight's built-in screenshot + feedback mechanism.
- This is critical for catching device-specific issues (notch, Dynamic Island, etc.).

### 12.8 Limitations of Simulator Testing

| Feature | Simulator Support | Workaround |
|---------|------------------|------------|
| Face ID | Simulated (menu) | Use Xcode > Features > Face ID > Enrolled/Match/Non-match |
| Touch ID | Simulated | Same as above |
| Push Notifications | Supported (drag .apns file) | Create test .apns payloads |
| iCloud | Supported (with dev account) | Test with personal iCloud |
| Camera | Not supported | N/A for this app |
| SMS | Not supported | Not needed (no SMS parsing on iOS) |
| Performance | Faster than device | Use Instruments for profiling; validate on TestFlight |
| Network conditions | Link Conditioner | Use Network Link Conditioner system preference |

---

## 13. App Store Submission

### 13.1 Prerequisites

| Requirement | Details |
|---|---|
| **Apple Developer Account** | $99/year enrollment (enroll at developer.apple.com) |
| **App Name** | "Artos: Investment & Expenses" (match Android; check availability) |
| **Bundle ID** | `com.rekisha.artos` (or `com.rekisha.geld.ios`) |
| **App Category** | Finance |
| **Age Rating** | 4+ (no objectionable content) |
| **Price** | Free |

### 13.2 App Store Connect Setup

1. Create App ID in Apple Developer portal.
2. Create provisioning profiles (Development + Distribution).
3. Configure App Store Connect listing:
   - App name, subtitle, description (adapt from Play Store listing).
   - Keywords: investment tracker, portfolio, mutual funds, stocks, net worth, expense tracker, India.
   - Support URL, Privacy Policy URL (required).
4. Upload screenshots (generated from Simulator).

### 13.3 Required Screenshots

Generate from Simulator using `xcrun simctl io`:

| Device | Required Sizes |
|--------|---------------|
| iPhone 6.9" | 1320 x 2868 px (iPhone 16 Pro Max) |
| iPhone 6.3" | 1206 x 2622 px (iPhone 16 Pro) |
| iPhone 6.1" | 1179 x 2556 px (iPhone 15) |
| iPhone 5.5" | 1242 x 2208 px (iPhone 8 Plus - optional) |

Recommended screenshots (5-10):
1. Net worth dashboard with chart
2. Asset class breakdown
3. Stock/MF detail with price chart
4. Market watch screen
5. Expense tracking
6. Privacy callout (no login required)
7. Dark mode showcase
8. Backup/restore
9. Multi-portfolio selector
10. Add transaction flow

### 13.4 App Review Guidelines Compliance

Key review risks and mitigations:

| Guideline | Risk | Mitigation |
|---|---|---|
| **4.2 Minimum Functionality** | Must be more than a wrapper | Fully native SwiftUI app with rich features |
| **5.1.1 Data Collection** | Finance category has extra scrutiny | No user data collected; privacy manifest included |
| **2.1 App Completeness** | Must be fully functional | Thorough QA on simulator before submission |
| **4.0 Design** | Must follow HIG | Use SF Symbols, standard navigation, native components |
| **3.1.1 In-App Purchase** | If premium features added later | Use StoreKit 2 for any future monetization |
| **5.1.2 Data Use & Sharing** | Privacy nutrition labels must be accurate | Declare minimal data collection |
| **2.5.1 Software Requirements** | Must use public APIs only | No private API usage |

### 13.5 Submission Checklist

- [ ] App binary uploaded via Xcode / Transporter
- [ ] Privacy Policy URL live and linked
- [ ] App Store description, keywords, screenshots uploaded
- [ ] Privacy nutrition labels configured accurately
- [ ] `PrivacyInfo.xcprivacy` manifest included in bundle
- [ ] TestFlight beta tested with external testers
- [ ] No placeholder content in submitted build
- [ ] Crash-free rate > 99% in TestFlight
- [ ] Respond to App Review feedback within 24 hours

### 13.6 CI/CD Pipeline

```
GitHub Actions / Xcode Cloud:

  PR Check:
    - SwiftLint
    - Build (Debug)
    - Unit Tests
    - Snapshot Tests

  Main Branch:
    - Build (Release)
    - Full Test Suite
    - Archive & Upload to TestFlight (automated)

  Release Tag:
    - Build (Release, signed)
    - Upload to App Store Connect
    - Submit for Review (manual trigger)
```

Recommend **Xcode Cloud** (free tier: 25 hours/month) since it runs on Apple hardware and can build/test/distribute natively.

---

## 14. Project Structure

```
artos-ios/
+-- ArtosApp/
|   +-- ArtosApp.swift              # @main App entry point
|   +-- ContentView.swift           # Root TabView
|   +-- Info.plist
|   +-- PrivacyInfo.xcprivacy
|   +-- Assets.xcassets/            # App icon, colors, images
|   +-- GoogleService-Info.plist    # Firebase config
|   +-- Localizable.xcstrings       # Localization
|
+-- Sources/
|   +-- Core/
|   |   +-- Models/
|   |   |   +-- Money.swift
|   |   |   +-- Currency.swift
|   |   |   +-- AssetClass.swift
|   |   |   +-- Exchange.swift
|   |   |   +-- Broker.swift
|   |   |   +-- TransactionType.swift
|   |   +-- Extensions/
|   |   |   +-- Date+Extensions.swift
|   |   |   +-- Decimal+Extensions.swift
|   |   |   +-- String+Extensions.swift
|   |   +-- Utils/
|   |       +-- XIRRCalculator.swift
|   |       +-- NumberFormatter+Money.swift
|   |       +-- DateRange.swift
|   |
|   +-- Data/
|   |   +-- SwiftData/
|   |   |   +-- Models/
|   |   |   |   +-- Portfolio.swift
|   |   |   |   +-- AssetHolding.swift
|   |   |   |   +-- AssetTransaction.swift
|   |   |   |   +-- NetWorthSnapshot.swift
|   |   |   |   +-- Dividend.swift
|   |   |   |   +-- MarketIndex.swift
|   |   |   |   +-- WatchlistItem.swift
|   |   |   |   +-- Goal.swift
|   |   |   |   +-- Expense.swift
|   |   |   +-- Schema/
|   |   |   |   +-- ArtosSchemaV1.swift
|   |   |   |   +-- ArtosMigrationPlan.swift
|   |   |   +-- DataContainer.swift
|   |   |
|   |   +-- Repositories/
|   |   |   +-- PortfolioRepository.swift
|   |   |   +-- AssetRepository.swift
|   |   |   +-- MarketRepository.swift
|   |   |   +-- ExpenseRepository.swift
|   |   |   +-- GoalRepository.swift
|   |   |   +-- BackupRepository.swift
|   |   |
|   |   +-- Network/
|   |   |   +-- APIClient.swift
|   |   |   +-- Endpoint.swift
|   |   |   +-- Clients/
|   |   |   |   +-- NseClient.swift
|   |   |   |   +-- AmfiClient.swift
|   |   |   |   +-- YahooFinanceClient.swift
|   |   |   |   +-- CoinGeckoClient.swift
|   |   |   |   +-- GoldPriceClient.swift
|   |   |   |   +-- NsdlClient.swift
|   |   |   +-- FirestoreService.swift
|   |   |
|   |   +-- Keychain/
|   |       +-- KeychainService.swift
|   |
|   +-- Features/
|   |   +-- Dashboard/
|   |   |   +-- DashboardView.swift
|   |   |   +-- DashboardViewModel.swift
|   |   |   +-- Components/
|   |   |       +-- NetWorthCard.swift
|   |   |       +-- NetWorthChart.swift
|   |   |       +-- AssetAllocationChart.swift
|   |   |       +-- TopMoversCard.swift
|   |   |       +-- DividendSummaryCard.swift
|   |   |
|   |   +-- Investments/
|   |   |   +-- InvestmentsView.swift
|   |   |   +-- InvestmentsViewModel.swift
|   |   |   +-- AssetDetail/
|   |   |   |   +-- AssetDetailView.swift
|   |   |   |   +-- AssetDetailViewModel.swift
|   |   |   |   +-- PriceChartView.swift
|   |   |   |   +-- TransactionListView.swift
|   |   |   +-- AddAsset/
|   |   |   |   +-- AddAssetView.swift
|   |   |   |   +-- AssetSearchView.swift
|   |   |   |   +-- AddTransactionView.swift
|   |   |   +-- Analysis/
|   |   |       +-- SectorExposureView.swift
|   |   |       +-- StockOverlapView.swift
|   |   |       +-- MFOverlapView.swift
|   |   |
|   |   +-- Market/
|   |   |   +-- MarketView.swift
|   |   |   +-- MarketViewModel.swift
|   |   |   +-- WatchlistView.swift
|   |   |   +-- IndexDetailView.swift
|   |   |   +-- StockScreenerView.swift
|   |   |
|   |   +-- Expenses/
|   |   |   +-- ExpensesView.swift
|   |   |   +-- ExpensesViewModel.swift
|   |   |   +-- AddExpenseView.swift
|   |   |   +-- ExpenseCategoryChart.swift
|   |   |
|   |   +-- Settings/
|   |   |   +-- SettingsView.swift
|   |   |   +-- PortfolioManagementView.swift
|   |   |   +-- BackupRestoreView.swift
|   |   |   +-- SecuritySettingsView.swift
|   |   |   +-- AppearanceSettingsView.swift
|   |   |
|   |   +-- Onboarding/
|   |   |   +-- OnboardingView.swift
|   |   |
|   |   +-- Lock/
|   |       +-- LockScreenView.swift
|   |       +-- PinEntryView.swift
|   |
|   +-- DesignSystem/
|       +-- Theme.swift
|       +-- Colors.swift
|       +-- Typography.swift
|       +-- Components/
|           +-- MoneyText.swift         # Formatted currency display
|           +-- PercentBadge.swift      # +2.3% green / -1.2% red
|           +-- AssetIcon.swift         # SF Symbol per asset class
|           +-- LoadingView.swift
|           +-- EmptyStateView.swift
|           +-- SearchBar.swift
|
+-- Tests/
|   +-- UnitTests/
|   |   +-- XIRRCalculatorTests.swift
|   |   +-- MoneyTests.swift
|   |   +-- PortfolioRepositoryTests.swift
|   |   +-- AssetRepositoryTests.swift
|   |   +-- APIClientTests.swift
|   |   +-- BackupServiceTests.swift
|   |   +-- DashboardViewModelTests.swift
|   +-- UITests/
|   |   +-- OnboardingUITests.swift
|   |   +-- DashboardUITests.swift
|   |   +-- AddAssetUITests.swift
|   |   +-- LockScreenUITests.swift
|   +-- SnapshotTests/
|       +-- DashboardSnapshotTests.swift
|       +-- InvestmentsSnapshotTests.swift
|
+-- Package.swift                        # SPM dependencies
+-- .swiftlint.yml                       # SwiftLint config
+-- .github/
    +-- workflows/
        +-- ci.yml                       # GitHub Actions CI
```

---

## 15. Development Timeline

### Phase 1: MVP (Core Portfolio Tracker)

| Week | Milestone | Deliverables |
|------|-----------|-------------|
| 1-2 | **Project Setup & Core Models** | Xcode project, SPM deps, SwiftData models, design system tokens, Firebase integration |
| 3-4 | **Data Layer** | Repositories, API clients (NSE, AMFI, Yahoo, CoinGecko), Firestore service, XIRR calculator |
| 5-6 | **Dashboard & Navigation** | Tab bar, dashboard with net worth chart, asset allocation, portfolio selector |
| 7-8 | **Investments - List & Detail** | Asset class listing, asset detail with price chart, transaction history |
| 9-10 | **Add/Edit Asset Flow** | Search from Firestore, add transactions, edit/delete |
| 11 | **Security & Backup** | PIN lock, Face ID, iCloud backup/restore |
| 12 | **Polish & Testing** | Unit tests, UI tests, dark mode, onboarding, edge cases |
| 13 | **TestFlight Beta** | Upload to TestFlight, gather feedback from community |
| 14 | **App Store Submission** | Screenshots, metadata, submit for review |

### Phase 2: Market Intelligence

| Week | Milestone |
|------|-----------|
| 15-16 | Market watch, indices, watchlist |
| 17-18 | Stock/MF detail pages with comprehensive data |
| 19-20 | Analysis tools (sector exposure, MF overlap, historical P/E) |
| 21 | Price alerts via local notifications |
| 22 | Testing + App Store update |

### Phase 3: Integrations

| Week | Milestone |
|------|-----------|
| 23-24 | CSV/PDF import parsers |
| 25-26 | Expense tracking module |
| 27-28 | Broker OAuth integrations |
| 29-30 | Testing + App Store update |

### Phase 4: Advanced

| Week | Milestone |
|------|-----------|
| 31-32 | Home screen widgets (WidgetKit) |
| 33-34 | Goal tracking, stock screener |
| 35-36 | iPad optimization, Apple Watch |

---

## 16. Risks & Mitigations

| # | Risk | Impact | Likelihood | Mitigation |
|---|------|--------|-----------|------------|
| R1 | **App name conflict** ("Artos - Money Manager" exists on App Store) | App Store rejection or user confusion | Medium | Use full name "Artos: Investment & Expenses"; distinct icon and branding; consider "Artos by Rekisha" as subtitle |
| R2 | **No SMS parsing on iOS** | Missing key Android feature (auto-transaction detection) | High (iOS limitation) | Phase 3: Explore notification parsing via Notification Service Extension; manual entry + CSV import as primary |
| R3 | **Simulator-only testing misses device-specific bugs** | Bugs in production that weren't caught | Medium | Distribute via TestFlight to community beta testers; monitor Crashlytics closely |
| R4 | **API rate limiting / blocking** | Data providers (NSE, Yahoo) block iOS user-agent | Medium | Use same user-agent strategy as Android; implement caching; have fallback data providers |
| R5 | **SwiftData immaturity** | Bugs or limitations in Apple's newest persistence framework | Medium | Keep Core Data as fallback; SwiftData is built on Core Data so migration path exists |
| R6 | **App Store Finance category review delays** | Longer review times for finance apps | Low-Medium | Submit early; ensure compliance docs ready; be responsive to reviewer questions |
| R7 | **Firestore read costs** | High Firestore reads from iOS + Android users combined | Low | Cache aggressively; batch reads; use Firestore offline persistence |
| R8 | **One developer bandwidth** | iOS development competes with Android maintenance | High | Phase the rollout; prioritize MVP; accept Android feature parity will lag |

---

## 17. Appendix

### A. SPM Dependencies

```swift
// Package.swift
dependencies: [
    // Firebase
    .package(url: "https://github.com/firebase/firebase-ios-sdk.git", from: "11.0.0"),

    // Charts (if Swift Charts insufficient)
    .package(url: "https://github.com/ChartsOrg/Charts.git", from: "5.0.0"),

    // Linting
    .package(url: "https://github.com/realm/SwiftLint.git", from: "0.57.0"),

    // Snapshot Testing
    .package(url: "https://github.com/pointfreeco/swift-snapshot-testing.git", from: "1.17.0"),

    // CSV Parsing
    .package(url: "https://github.com/dehesa/CodableCSV.git", from: "0.6.0"),

    // PDF Parsing (for CAMS/KFintech statements)
    .package(url: "https://github.com/nicklockwood/PDFParser.git", from: "1.0.0"),
]
```

### B. Key Differences: Android vs iOS

| Feature | Android | iOS |
|---------|---------|-----|
| Database | Room (SQLite) | SwiftData (Core Data/SQLite) |
| UI | XML Layouts + Fragments | SwiftUI |
| Navigation | Activities + Fragments + BottomNav | NavigationStack + TabView |
| Charts | MPAndroidChart | Swift Charts + DGCharts |
| HTTP | Retrofit + OkHttp | URLSession async/await |
| Auth | Firebase Auth (anonymous) | Sign in with Apple (optional, future) |
| Backup | Google Drive | iCloud Drive |
| Biometric | BiometricPrompt | LocalAuthentication |
| SMS Parsing | SmsRetriever + BroadcastReceiver | Not available (use alternatives) |
| LLM | LiteRT (Gemma 3) | Core ML (deferred) |
| Background | WorkManager | BGTaskScheduler |
| Notifications | FCM | APNs + local notifications |
| Widgets | Glance / App Widgets | WidgetKit |

### C. Firebase Project Configuration

The iOS app shares the existing Firebase project. Steps:
1. In Firebase Console, add an iOS app to the existing project.
2. Bundle ID: `com.rekisha.artos`
3. Download `GoogleService-Info.plist` and add to Xcode project.
4. Enable Firestore, Remote Config, Crashlytics in Firebase Console (already enabled for Android).
5. No changes needed to Firestore security rules (iOS reads same public collections).

### D. XIRR Calculation (Port from Android)

The Android app has an XIRR calculator in `xirr/` package. Port the Newton-Raphson method to Swift:

```swift
/// Calculate XIRR (Extended Internal Rate of Return)
/// - Parameters:
///   - cashflows: Array of (date, amount) pairs. Negative = investment, Positive = redemption.
/// - Returns: Annualized return rate as Decimal, or nil if convergence fails.
func calculateXIRR(cashflows: [(date: Date, amount: Decimal)]) -> Decimal? {
    // Newton-Raphson iterative method
    // Port from Android: com.rekisha.geld.xirr.XIRRCalculator
    // Max iterations: 100, tolerance: 1e-7
    ...
}
```

### E. App Store Listing Draft

**App Name:** Artos: Investment & Expenses

**Subtitle:** Track Portfolio & Net Worth

**Description:**
Artos is a privacy-first app to track all your investments and expenses in one place. No login required. Your data never leaves your device.

Track 15+ asset types:
- Stocks (NSE, BSE, NASDAQ)
- Mutual Funds & ETFs
- Cryptocurrency
- NPS, PPF, EPF, SSY
- Fixed Deposits & Recurring Deposits
- Gold & Sovereign Gold Bonds
- ULIPs
- Cash Accounts, Credit Cards & Loans

Key Features:
- Net worth tracking with historical charts
- XIRR returns for every asset
- Dividend tracking by financial year
- Asset allocation & sector exposure analysis
- Market watch with live indices
- Mutual fund overlap comparison
- Expense tracking with categories
- iCloud backup & restore
- Face ID / PIN lock security
- Dark mode support
- Multi-portfolio & multi-currency support

Your financial data stays on YOUR device. No accounts. No servers. No compromise.

**Keywords:** investment,tracker,portfolio,mutual fund,stocks,net worth,expense,NPS,PPF,gold,crypto,XIRR

---

*End of Design Document*
