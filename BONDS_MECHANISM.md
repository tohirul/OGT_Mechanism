# Bonds Mechanism

This document describes the complete lifecycle of bonds in the OGT platform — from edition creation through primary purchase, secondary market trading, company buyback, and final reclaim. It covers every model, every status transition, and every business rule currently encoded in the schema.

---

## Table of Contents

1. [Data Model Overview](#1-data-model-overview)
2. [Bond Edition Lifecycle](#2-bond-edition-lifecycle)
3. [Supply Control](#3-supply-control)
4. [Primary Market — Purchasing a Bond](#4-primary-market--purchasing-a-bond)
5. [Secondary Market — User Bid Listings](#5-secondary-market--user-bid-listings)
6. [Company Buyback](#6-company-buyback)
7. [Reclaim](#7-reclaim)
8. [Bond Status — Complete State Machine](#8-bond-status--complete-state-machine)
9. [Holding Limit Guard](#9-holding-limit-guard)
10. [Audit Trail — BondEvent](#10-audit-trail--bondevent)
11. [Ledger Integration](#11-ledger-integration)
12. [Field Reference](#12-field-reference)

---

## 1. Data Model Overview

Seven database models collaborate to implement the bonds system. The diagram below shows how they relate to each other.

```mermaid
flowchart LR
    User --> |current owner| Bond
    User --> |original purchaser| Bond
    User --> |seller| UserBidListing
    User --> |buyer| UserBidListing
    User --> |submitter| CompanyBuybackRequest
    User --> |claimant| ReclaimRequest
    User --> |one override| BondHoldingOverride

    BondEdition --> |mints bonds| Bond
    BondEdition --> |eligible resale edition| Bond
    BondEdition --> |listing context| UserBidListing
    BondEdition --> |current edition ref| CompanyBuybackRequest
    BondEdition --> |previous edition ref| CompanyBuybackRequest

    Bond --> |event log| BondEvent
    Bond --> |listings| UserBidListing
    Bond --> |buyback requests| CompanyBuybackRequest
    Bond --> |one reclaim| ReclaimRequest
```

### Model Responsibilities

| Model | Role |
|---|---|
| `BondEdition` | Defines a batch of bonds — supply, price, timing windows, and admin-controlled market limit |
| `Bond` | A single bond token owned by a user. Ownership, status, and resale eligibility can all change |
| `BondEvent` | Immutable append-only log of every significant event on a bond |
| `UserBidListing` | A secondary market listing created by a bond owner to sell to another user |
| `CompanyBuybackRequest` | A request for the company to buy a bond back from a user at a negotiated price |
| `ReclaimRequest` | A request to recover the original investment from a bond in an archived edition |
| `BondHoldingOverride` | Admin-controlled per-user override for the default active bond holding limit |

---

## 2. Bond Edition Lifecycle

A `BondEdition` progresses through six statuses. Each status gates what users and admins can do with the bonds in that edition.

```mermaid
stateDiagram-v2
    direction LR

    [*] --> draft : Admin creates edition
    draft --> active : Admin activates
    active --> sold_out : Market supply exhausted
    sold_out --> user_bidding : Bidding window opens
    user_bidding --> completed : Bidding window closes
    completed --> archived : Admin archives
    archived --> [*]
```

| Status | What it means | What is allowed |
|---|---|---|
| `draft` | Edition configured but not yet open | Admin edits only |
| `active` | Primary market open — users can purchase bonds | Bond purchases, admin supply adjustments |
| `sold_out` | Market supply exhausted | Admin can raise `marketSupplyLimit` to re-open |
| `user_bidding` | Secondary market open — owners can list and sell bonds | `UserBidListing` creation and purchases |
| `completed` | All activity windows closed | Read-only |
| `archived` | Edition retired | Bonds from this edition become `reclaimable` |

---

## 3. Supply Control

Every `BondEdition` has two supply-related fields that work together to control how many bonds users can purchase.

```mermaid
flowchart TD
    A["totalSupply = 500<br/>Hard cap — cannot be exceeded"] --> C
    B["marketSupplyLimit = 300<br/>Admin-controlled, nullable"] --> C
    C["effectiveLimit = marketSupplyLimit OR totalSupply<br/>Users can buy up to 300<br/>200 bonds held back by admin"] --> D
    D["soldCount tracks bonds sold so far"] --> E
    E{"soldCount within effectiveLimit?"}
    E --> |Yes| F["Purchase allowed"]
    E --> |No| G["Purchase blocked — supply exhausted"]
```

### Admin Controls

- **Set a limit:** Admin sets `marketSupplyLimit = 300` on an edition with `totalSupply = 500`. Only 300 bonds are purchasable. The remaining 200 are reserved and not visible to the market.
- **Release more supply:** Admin raises `marketSupplyLimit` to 400. 100 more bonds immediately become available.
- **Remove the limit:** Admin sets `marketSupplyLimit = null`. The full `totalSupply` becomes available.
- **Service layer must enforce:**
  - `marketSupplyLimit` cannot be set below the current `soldCount`
  - `marketSupplyLimit` cannot exceed `totalSupply`

---

## 4. Primary Market — Purchasing a Bond

A user purchases directly from a `BondEdition` at the fixed `priceOgt`. Three gates must pass before a bond is minted.

```mermaid
flowchart TD
    START([User submits purchase]) --> G1{"Is edition status active?"}
    G1 --> |No| FAIL1["Rejected: edition not open"]

    G1 --> |Yes| G2{"Is soldCount within effectiveLimit?"}
    G2 --> |No| FAIL2["Rejected: market supply exhausted<br/>Admin-reserved bonds not available"]

    G2 --> |Yes| G3{"Is user bond count within holding limit?"}
    G3 --> |No| FAIL3["Rejected: holding limit reached"]

    G3 --> |Yes| DEBIT["LedgerTransaction DEBIT<br/>user deposit wallet<br/>type: bond_purchase"]

    DEBIT --> MINT["Bond created<br/>status: active<br/>acquiredVia: edition_purchase<br/>ownerUserId = originalPurchaseUserId<br/>canUserBidAgain = true"]

    MINT --> EVT["BondEvent: minted"]
    MINT --> INC["edition.soldCount + 1"]

    INC --> CHECK{"soldCount equals effectiveLimit?"}
    CHECK --> |Yes| SOLD["BondEdition status: sold_out"]
    CHECK --> |No| DONE([Done])
    SOLD --> DONE
```

### What gets created on purchase

| Record | Key values set |
|---|---|
| `Bond` | `status: active`, `acquiredVia: edition_purchase`, `canUserBidAgain: true`, `ownerUserId = originalPurchaseUserId` |
| `LedgerTransaction` | `direction: debit`, `type: bond_purchase`, `referenceType: Bond` |
| `BondEvent` | `eventType: minted`, `actorUserId: buyer` |

> `originalPurchaseUserId` is set at creation and **never changes**, even after the bond is sold to another user. It permanently records who first bought the bond from the platform.

---

## 5. Secondary Market — User Bid Listings

During the `user_bidding` edition phase, a bond owner can list their bond for sale at a price of their choosing. **Each bond may only be traded user-to-user once** — enforced by the `canUserBidAgain` flag on the `Bond` record.

### 5a. Creating a Listing

```mermaid
flowchart TD
    OWNER([Bond owner wants to list]) --> C1{"Is bond status active?"}
    C1 --> |No| F1["Rejected: bond not in listable state"]

    C1 --> |Yes| C2{"Is canUserBidAgain true?"}
    C2 --> |No| F2["Rejected: lifetime resale limit reached<br/>This bond was already traded once"]

    C2 --> |Yes| C3{"Is edition status user_bidding?"}
    C3 --> |No| F3["Rejected: secondary market not open"]

    C3 --> |Yes| CREATE["UserBidListing created<br/>status: active<br/>sellerUserId = owner<br/>askPriceOgt = owner choice"]
    CREATE --> UPDATE["Bond status: listed_user_bid"]
```

### 5b. Purchasing a Listing

```mermaid
flowchart TD
    BUYER([Buyer submits purchase]) --> B1{"Is listing status active?"}
    B1 --> |No| F1["Rejected: listing not available"]

    B1 --> |Yes| B2{"Does buyer have enough funds?"}
    B2 --> |No| F2["Rejected: insufficient funds"]

    B2 --> |Yes| B3["UserBidListing: purchased<br/>buyerUserId set, purchasedAt set"]

    B3 --> BOND["Bond updated<br/>ownerUserId = buyer<br/>acquiredVia = user_bid<br/>status = active<br/>canUserBidAgain = false — permanent"]

    B3 --> LED1["LedgerTransaction DEBIT<br/>buyer deposit wallet<br/>type: user_bid_purchase"]

    B3 --> LED2["LedgerTransaction CREDIT<br/>seller deposit wallet<br/>type: user_bid_sale"]

    B3 --> EVT["BondEvent: sold_user_bid"]
```

### 5c. Cancelling or Expiring a Listing

```mermaid
flowchart TD
    LIST["Active UserBidListing"] --> CAN{"Owner cancels?"}
    CAN --> |Yes| CL["UserBidListing: cancelled"]
    CL --> BOND1["Bond: active<br/>canUserBidAgain still true<br/>Owner may re-list"]

    LIST --> EXP{"Listing window expires?"}
    EXP --> |Yes| EL["UserBidListing: expired"]
    EL --> BOND2["Bond: active<br/>canUserBidAgain still true"]
```

### The Single-Resale Rule — `canUserBidAgain`

This flag controls the **lifetime** secondary market eligibility of a bond. It is checked when creating a listing and set permanently to `false` when a listing is purchased.

| Scenario | `canUserBidAgain` | Can be listed? |
|---|---|---|
| Freshly minted from edition | `true` | Yes — first listing allowed |
| Listing cancelled or expired | `true` | Yes — flag is unchanged |
| Listing successfully purchased | **`false`** | No — lifetime limit reached |
| New owner via user bid | **`false`** | No — inherits the locked flag |

> The flag lives on the `Bond` record, not the user. The new buyer after a user bid purchase **inherits `canUserBidAgain = false`** and cannot re-list the bond regardless of who they are.

---

## 6. Company Buyback

During the company buyback window, a user can request to sell their bond back to the company. Two payout tiers exist, and pricing is calculated using two edition references.

```mermaid
flowchart TD
    USER([User submits buyback request]) --> R["CompanyBuybackRequest created<br/>status: requested<br/>currentEditionId = active edition today<br/>previousEditionId = bond minted from"]

    R --> BOND1["Bond: buyback_requested"]
    R --> OPT{"payoutOption?"}

    OPT --> |discounted_early| DE["Payout minus discountPercent<br/>Faster settlement<br/>User takes a reduction for immediacy"]
    OPT --> |standard_full| SF["Full payoutAmountOgt<br/>Longer processing<br/>User receives maximum value"]

    R --> ADMIN{"Admin reviews"}

    ADMIN --> |Queue| Q["BuybackRequest: queued"]
    Q --> SETTLE{"Admin settles"}
    SETTLE --> S["BuybackRequest: settled"]
    S --> LED["LedgerTransaction CREDIT<br/>user deposit wallet<br/>type: company_buyback"]
    S --> BOND2["Bond: sold_company"]
    S --> EVT["BondEvent: buyback_settled"]

    ADMIN --> |Reject| RJ["BuybackRequest: rejected"]
    RJ --> BOND3["Bond: active — user retains ownership"]

    ADMIN --> |User cancels| CN["BuybackRequest: cancelled"]
    CN --> BOND4["Bond: active"]
```

### Why two edition IDs?

`currentEditionId` is the edition active at the time of the request. `previousEditionId` is the edition the bond was minted from. The number of editions elapsed between them informs the payout calculation — a bond from an older edition is priced differently against the current edition's face value.

| Field | Meaning |
|---|---|
| `currentEditionId` | The live edition at request time |
| `previousEditionId` | The edition the bond was minted from |
| `payoutOption` | `discounted_early` or `standard_full` |
| `payoutAmountOgt` | Final agreed payout amount |
| `discountPercent` | Percentage reduction for early payout — only set when `discounted_early` |

---

## 7. Reclaim

When an edition is archived, all bonds from that edition become eligible for reclaim. The user recovers the original investment amount. Each bond can have **at most one** `ReclaimRequest`, enforced by a `@unique` constraint on `bondId` at the database level.

```mermaid
flowchart TD
    ARCH["Admin archives BondEdition"] --> ELIG["Bonds from that edition<br/>status: reclaimable"]
    ELIG --> RR["ReclaimRequest created<br/>status: eligible<br/>reclaimAmountOgt = original purchase price"]

    RR --> USR{"User submits reclaim"}
    USR --> REQ["ReclaimRequest: requested"]

    REQ --> ADMIN{"Admin reviews"}
    ADMIN --> |Settle| S["ReclaimRequest: settled"]
    S --> LED["LedgerTransaction CREDIT<br/>user deposit wallet<br/>type: reclaim"]
    S --> BOND["Bond: reclaimed"]

    ADMIN --> |Reject| RJ["ReclaimRequest: rejected"]
    RJ --> NOTE["Bond remains reclaimable<br/>User may re-submit if policy allows"]
```

> The `@unique` constraint on `ReclaimRequest.bondId` guarantees no bond is reclaimed twice — even if rejected and re-submitted. This is enforced at the database level, not only in code.

---

## 8. Bond Status — Complete State Machine

Every valid status a `Bond` record can hold and every transition between them.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> active : Minted from edition

    active --> listed_user_bid : Owner lists on secondary market
    listed_user_bid --> active : Listing cancelled or expired
    listed_user_bid --> active : Listing purchased — ownership transferred

    active --> buyback_requested : User submits buyback request
    buyback_requested --> active : Buyback rejected or cancelled
    buyback_requested --> sold_company : Buyback settled

    active --> reclaimable : Edition archived
    reclaimable --> reclaimed : Reclaim settled

    active --> final_conversion_pending : End of lifecycle

    sold_company --> [*]
    reclaimed --> [*]
```

> When a listing is purchased the bond transitions through `sold_user_bid` and back to `active` under the new owner with `canUserBidAgain = false`. This is what prevents the new owner from re-listing.

### Status Reference

| Status | Description |
|---|---|
| `active` | Bond is owned and available for eligible actions |
| `listed_user_bid` | Bond is live on the secondary market — transfers locked until resolved |
| `sold_user_bid` | Ownership transfer in progress after a listing purchase |
| `buyback_requested` | Company buyback submitted and pending admin action |
| `sold_company` | Company completed the buyback — terminal state |
| `reclaimable` | Edition archived — original investment is claimable |
| `reclaimed` | Reclaim settled — terminal state |
| `final_conversion_pending` | End-of-lifecycle conversion awaiting processing |

---

## 9. Holding Limit Guard

By default a user may hold **1 active bond** at a time. Admins can grant a higher limit to specific users via `BondHoldingOverride`.

```mermaid
flowchart TD
    U([User attempts bond purchase]) --> Q{"Does BondHoldingOverride exist for this user?"}

    Q --> |Yes| CUSTOM["Use override.allowedActiveBondCount<br/>e.g. 5 for a VIP investor"]
    Q --> |No| DEFAULT["Use default limit = 1"]

    CUSTOM --> GATE{"Is user bond count within the limit?"}
    DEFAULT --> GATE

    GATE --> |Yes| ALLOW["Proceed to supply and funds checks"]
    GATE --> |No| BLOCK["Rejected: holding limit reached"]
```

### BondHoldingOverride Rules

- One record per user (`@unique` on `userId`) — admins update the existing record, never create duplicates.
- `createdByAdminId` is required — no anonymous overrides.
- Lowering the limit below a user's current count does **not** auto-liquidate existing bonds. It only blocks new purchases.
- The check is enforced in the service layer. There is no database-level count constraint.

---

## 10. Audit Trail — BondEvent

Every significant event on a bond is appended as a `BondEvent`. This table is write-only — records are never updated or deleted.

```mermaid
flowchart LR
    BOND["Bond"] --> EVT1["minted<br/>actor: buyer"]
    BOND --> EVT2["listed<br/>actor: owner"]
    BOND --> EVT3["sold_user_bid<br/>actor: buyer"]
    BOND --> EVT4["buyback_requested<br/>actor: owner"]
    BOND --> EVT5["buyback_settled<br/>actor: system"]
    BOND --> EVT6["reclaimed<br/>actor: system"]
```

| Field | Description |
|---|---|
| `bondId` | The bond this event belongs to — indexed together with `createdAt` |
| `eventType` | String identifying what happened — map to a defined constant set in application code |
| `actorUserId` | Nullable. `null` for system-triggered events such as admin settlements |
| `data` | JSON payload for event-specific detail: price, payout amount, metadata |
| `createdAt` | Set at insert. No `updatedAt` — this record is immutable |

---

## 11. Ledger Integration

Every financial movement tied to a bond posts a `LedgerTransaction`. The ledger is the source of truth for balances — wallet `balance` fields are derived state kept in sync.

```mermaid
flowchart TD
    subgraph PrimaryMarket["Primary Market"]
        BP["User buys from edition"] --> L1["DEBIT deposit wallet<br/>type: bond_purchase"]
    end

    subgraph SecondaryMarket["Secondary Market"]
        UBS["Buyer purchases listing"] --> L2["DEBIT buyer deposit wallet<br/>type: user_bid_purchase"]
        UBS --> L3["CREDIT seller deposit wallet<br/>type: user_bid_sale"]
    end

    subgraph Buyback["Company Buyback"]
        CBR["Buyback settled"] --> L4["CREDIT deposit wallet<br/>type: company_buyback"]
    end

    subgraph ReclaimSection["Reclaim"]
        RC["Reclaim settled"] --> L5["CREDIT deposit wallet<br/>type: reclaim"]
    end
```

Each `LedgerTransaction` stores:

- `idempotencyKey` — prevents duplicate postings on network retry
- `referenceType` and `referenceId` — points back to the source record e.g. `Bond`, `UserBidListing`
- `balanceAfter` — snapshot of the wallet balance immediately after this transaction

---

## 12. Field Reference

### BondEdition — Key Fields

| Field | Type | Notes |
|---|---|---|
| `totalSupply` | `Int` | Hard cap. Set at creation, should not change |
| `marketSupplyLimit` | `Int?` | Admin-controlled. `null` means use `totalSupply`. Controls user-purchasable supply |
| `soldCount` | `Int` | Incremented on each bond mint. Never decremented |
| `priceOgt` | `Decimal(36,18)` | Fixed price per bond for primary purchase |
| `startsAt / endsAt` | `Timestamptz` | Primary sale window |
| `userBiddingStartsAt / Ends` | `Timestamptz` | Secondary market window |
| `companyBuybackStartsAt / Ends` | `Timestamptz` | Company buyback window |

### Bond — Key Fields

| Field | Type | Notes |
|---|---|---|
| `ownerUserId` | `UUID` | Current owner. Changes on secondary sale |
| `originalPurchaseUserId` | `UUID` | First buyer from the edition. Immutable |
| `acquiredVia` | `Enum` | `edition_purchase` or `user_bid`. Updated on ownership transfer |
| `canUserBidAgain` | `Boolean` | `true` = eligible for one listing. Set to `false` permanently once that listing is purchased |
| `eligibleSellEditionId` | `UUID?` | Optional admin restriction on which edition a bond may be listed against |
| `bondCode` | `String` | Unique human-readable identifier for the bond |

### CompanyBuybackRequest — Key Fields

| Field | Type | Notes |
|---|---|---|
| `currentEditionId` | `UUID` | The live edition at request time — used for pricing |
| `previousEditionId` | `UUID` | The edition the bond was minted from — used for pricing |
| `payoutOption` | `Enum` | `discounted_early` or `standard_full` |
| `payoutAmountOgt` | `Decimal(36,18)` | Final payout value agreed at request time |
| `discountPercent` | `Decimal(10,4)?` | Only set when `discounted_early` |
