# SRS reference (summary)

This repository implements **Release 1 (MVP)** of SmartScrap AI as
specified in "SmartScrap AI — Software Requirements Specification" v4.0.
The full SRS is the authoritative source; this file is a quick index for
contributors navigating the codebase.

## Roles & capabilities (§2)

Four roles, modelled as two capabilities (`canBuy`, `canSell`) plus
business type — not a single role field:

- **Industry** — sell only
- **Scrap Dealer** — buy and sell
- **Buyer** — buy only
- **Super Admin** — neither; platform administration

## Modules and requirement ID prefixes (§5)

| Prefix | Module | Branch |
| --- | --- | --- |
| FR-AUTH | Authentication and accounts | `feature/auth` |
| FR-ADM | Super Admin | `feature/admin` |
| FR-SCR | Scrap inventory | `feature/scrap-inventory` |
| FR-LST | Listings and marketplace | `feature/listings` |
| FR-QUO | Quotations | `feature/quotations` |
| FR-SAL | Sales and stock deduction | `feature/sales` |
| FR-AUC | Auctions | `feature/auctions` |
| FR-TND | Tenders | `feature/tenders` |
| FR-DLR | Scrap Dealer | `feature/dealer` |
| FR-REP | Reports | `feature/reports` |
| — | Notifications (§5.11) | `feature/notifications` |

Non-functional requirements are prefixed `NFR-P` (performance), `NFR-S`
(security), `NFR-R` (reliability/integrity), `NFR-A` (availability/
scalability), `NFR-U` (usability). Business rules are prefixed `BR-`.

## Build order (§11.1)

1. Quotation flow end-to-end (establishes sale, stock deduction, and
   commission logic reused by the other two selling modes)
2. Tender (reuses the Quotation entity + comparison screen)
3. Auction (adds concurrency control, real-time messaging, scheduled
   closing — build last)

## Things easy to get wrong (flagged explicitly in the SRS)

- **FR-AUC-07 / FR-AUC-12**: bid validation + insert must be one locked
  transaction; the auction-closing job must be idempotent.
- **§2.1**: authorise on capabilities, not role name.
- **§4.4**: a quotation always covers the full listing quantity in
  Release 1 — but the `quantity` field should exist on the Quotation
  entity now to avoid a schema migration when partial quantities arrive
  in Release 2.
- **§4.5 / FR-DLR-06**: a dealer's upstream supplier is never exposed to
  the dealer's buyers.
- **NFR-S-09**: sealed tender offers must not be retrievable through any
  interface before closing — including by the seller.
