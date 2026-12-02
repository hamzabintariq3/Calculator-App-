# SCREEN CONNECTION SPECIFICATION

## 1. GLOBAL OVERVIEW

### 1.1 Screen Register
| ID | Screen Name | Type | Opener Screen | Purpose | Flow Name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S01 | NeedAsk — My Lists (Landing) | Tab | App launch, Bottom Nav | Hub for saved shopping lists, status tracking & template browsing | List Curation |
| S02 | NeedAsk — My Lists (Empty State) | Tab | App launch (zero data), S19 | First-run onboarding state prompting initial list or template import | List Curation |
| S03 | NeedAsk — New List Editor | Full screen | S01, S02, S16, S19 | Add, inspect, adjust quantities and manage items before store discovery | List Curation |
| S04 | Nearby Stores Matching | Full screen | S03 | Compares local retail outlets matching current list SKUs and stock match | Store Matching |
| S05 | Multi Store Route Planner | Full screen | S04 | Optimizes itinerary sequence across multiple retail stops | Route Planning |
| S06 | Turn By Turn Store Navigation | Full screen | S04, S05, S10, S21 | Real-time pedestrian/transit guidance to destination store | Navigation |
| S07 | In Store Collection Checklist | Full screen | S06 | Interactive shelf checklist for scanning and gathering active store SKUs | In-Store Collection |
| S08 | Shopping Trip Completed & Receipt | Full screen | S07 | Trip audit summary, blockchain hash, expenditure metrics & feedback trigger | Receipts & Audit |
| S09 | Search and Discovery Hub | Tab | Bottom Nav | Multi-modal discovery engine across products, local shops and trends | Search & Discovery |
| S10 | Interactive Local Map | Tab | Bottom Nav, S09 | Geospatial radar showing store pins, operating hours & discovery radius | Map Exploration |
| S11 | Shop and Listing Details Page | Full screen | S04, S09, S10 | Full store profile, audited amenities, complete catalog & pre-order CTA | Store Profiles |
| S12 | User Profile and Finders NeedAsk ID | Tab | Bottom Nav, Top Bar Avatar | Account profile, loyalty level, settings vault & Master Pass access | Profile & Identity |
| S13 | Add to List — Quick Select Modal | Bottom sheet | S09, S11 | Direct injection modal targeting specific lists for discovered items | Search & Discovery |
| S14 | Item Customization and Special Note | Bottom sheet | S03 | Grain grade, packaging format, and shopkeeper Bengali memo setup | List Curation |
| S15 | Smart Voice & Quick-Add Modal | Bottom sheet | S03, S09 | Real-time bilingual speech parser converting audio into item draft rows | Search & Discovery |
| S16 | Mega List Template Customizer | Bottom sheet | S01, S02 | Template SKU inspection and bulk selective import into active lists | List Curation |
| S17 | List Share & Export Sheet | Bottom sheet | S01, S11 | P2P terminal cloning QR, WhatsApp dispatch and export formatting | List Management |
| S18 | List Reminder & Geofence Alarm Modal | Bottom sheet | S01, S12 | Scheduling target bazar days, alarm audio and arrival proximity geofences | List Management |
| S19 | List Duplicate, Reset & Archive Modal | Bottom sheet | S01 | Routine operations: re-order cloning, merging, check-clearing, archiving | List Management |
| S20 | Store Filter & Sort Sheet | Bottom sheet | S04 | Filtering store matches by stock percentage, distance, bill & status | Store Matching |
| S21 | Store Inventory & Price Breakdown Modal | Bottom sheet | S04 | Detailed aisle location breakdown and pricing for a single store | Store Matching |
| S22 | Store Quick-Preview & Inventory Peek Modal | Bottom sheet | S10 | Map drawer previewing stock match, verified items and quick pre-order | Map Exploration |
| S23 | Search Radius & Location Selector Modal | Bottom sheet | S09, S10 | Configures discovery radius boundary and selects saved location hubs | Search & Discovery |
| S24 | Transit Mode & Rickshaw Fare Modal | Bottom sheet | S05 | Compares walking vs. negotiated rickshaw travel times and expenses | Transit Planning |
| S25 | Route Reorder & Optimization Modal | Bottom sheet | S05 | Reranks store itinerary by shortest walking, single stop or low cost | Route Planning |
| S26 | Navigation Reroute & Incident Report Modal | Bottom sheet | S06 | Real-time detour bypass around traffic jams or road construction | Navigation |
| S27 | Store Arrival & Pickup Code Modal | Bottom sheet | S06, S11 | Pickup token #ND-782, optical barcode and manifest for counter clerk | In-Store Collection |
| S28 | In-Store Barcode & Price Scanner Modal | Bottom sheet | S07, S09 | Camera viewfinder verifying UPC shelf tag prices against agreed rates | In-Store Collection |
| S29 | In-Store Shelf Substitution Modal | Bottom sheet | S07 | Recommends shelf alternatives when an item is confirmed out of stock | In-Store Collection |
| S30 | Emergency Alternative and Stock Swap Modal | Bottom sheet | S03, S04 | Medical bio-equivalent swap for out-of-stock pharmaceutical items | Store Matching |
| S31 | In-Store Spontaneous Item Quick-Add Modal | Bottom sheet | S07 | Quick-add modal for counter impulse items without resetting checklist | In-Store Collection |
| S32 | Store Rating & Review Modal | Bottom sheet | S08 | Emoji sentiment, positive tag pills, notes and photo proof submission | Receipts & Audit |
| S33 | Receipt Audit & Split-Bill Modal | Bottom sheet | S08, S12 | Fair roommate expense split calculation and WhatsApp billing dispatch | Receipts & Audit |
| S34 | Master QR Pass & Loyalty Modal | Full modal | S12 | Dynamic AES-256 encrypted QR code for POS identification and perks | Profile & Identity |

---

### 1.2 App Map
```
[Bottom Navigation Chrome]
  ├── Tab 1: Explore (S09)
  │     ├── S23 Search Radius & Location Selector Modal
  │     ├── S15 Smart Voice & Quick-Add Modal
  │     ├── S28 In-Store Barcode & Price Scanner Modal
  │     ├── S13 Add to List — Quick Select Modal
  │     └── S11 Shop and Listing Details Page
  │
  ├── Tab 2: Map (S10)
  │     ├── S23 Search Radius & Location Selector Modal
  │     ├── S22 Store Quick-Preview & Inventory Peek Modal
  │     │     └── S27 Store Arrival & Pickup Code Modal
  │     ├── S11 Shop and Listing Details Page
  │     └── S06 Turn By Turn Store Navigation
  │
  ├── Tab 3: Lists (S01 / S02)
  │     ├── S02 NeedAsk — My Lists (Empty State)
  │     ├── S16 Mega List Template Customizer
  │     ├── S17 List Share & Export Sheet
  │     ├── S18 List Reminder & Geofence Alarm Modal
  │     ├── S19 List Duplicate, Reset & Archive Modal
  │     └── S03 NeedAsk — New List Editor (Full Screen)
  │           ├── S14 Item Customization and Special Note
  │           ├── S15 Smart Voice & Quick-Add Modal
  │           ├── S30 Emergency Alternative and Stock Swap Modal
  │           └── S04 Nearby Stores Matching (Full Screen)
  │                 ├── S20 Store Filter & Sort Sheet
  │                 ├── S21 Store Inventory & Price Breakdown Modal
  │                 ├── S05 Multi Store Route Planner (Full Screen)
  │                 │     ├── S24 Transit Mode & Rickshaw Fare Modal
  │                 │     ├── S25 Route Reorder & Optimization Modal
  │                 │     └── S06 Turn By Turn Store Navigation (Full Screen)
  │                 │           ├── S26 Navigation Reroute & Incident Report Modal
  │                 │           ├── S27 Store Arrival & Pickup Code Modal
  │                 │           └── S07 In Store Collection Checklist (Full Screen)
  │                 │                 ├── S28 In-Store Barcode & Price Scanner Modal
  │                 │                 ├── S29 In-Store Shelf Substitution Modal
  │                 │                 ├── S31 In-Store Spontaneous Item Quick-Add Modal
  │                 │                 └── S08 Shopping Trip Completed & Receipt (Full Screen)
  │                 │                       ├── S32 Store Rating & Review Modal
  │                 │                       └── S33 Receipt Audit & Split-Bill Modal
  │                 └── S06 Turn By Turn Store Navigation (Direct Single-Store)
  │
  └── Tab 4: Profile (S12)
        ├── S34 Master QR Pass & Loyalty Modal
        ├── S33 Receipt Audit & Split-Bill Modal
        └── S18 List Reminder & Geofence Alarm Modal
```

---

### 1.3 Navigation Rules
1. **Back Arrow Navigation (`<`):**
   - Visible on all Full Screen views (S03, S04, S05, S06, S07, S08, S11).
   - Pops the active screen from the navigation stack, returning exactly to the calling screen.
2. **Modal / Sheet Close Button (`✕` or Handle Drag):**
   - Closes the active bottom sheet/dialog overlay without modifying navigation stack history or discarding uncommitted edits.
   - User remains on the underlying parent screen (e.g., closing S28 returns immediately to S07).
3. **Bottom Navigation Bar Visibility:**
   - **Visible:** Exclusively on parent root tabs: S01 (Lists Landing), S02 (Lists Empty State), S09 (Explore Hub), S10 (Interactive Map), S12 (User Profile).
   - **Hidden:** On all focused transactional full screens (S03 through S08, S11) and concealed behind open bottom sheets/modals.
4. **Overlay Stacking Behavior:**
   - Bottom sheets render in a focused modal scrim over their respective caller screen. Backdrop interaction or `✕` tap dismisses the sheet.
5. **Snackbar & Alert Behavior:**
   - Lightweight status updates (e.g., "Link copied to clipboard", "Added to list") trigger non-blocking floating snackbars that auto-dismiss after 3 seconds.

---

### 1.4 Data Objects
* **List:** `list_id`, `title`, `item_count`, `status` (Active, Done, Draft), `est_total` (BDT), `updated_date`, `assigned_hub`.
* **List Item:** `product_id`, `name`, `quantity`, `unit` (kg, L, pcs), `unit_price`, `est_price`, `brand`, `quality_grade`, `packaging`, `shopkeeper_note`, `is_collected`.
* **Template:** `template_id`, `title`, `category`, `item_count`, `est_budget`, `preview_skus`, `badge` ("NeedAsk Official").
* **Store:** `store_id`, `name`, `address_line`, `branch_zone`, `distance` (meters/km), `walking_time` (minutes), `operating_hours`, `open_status` (Open Now, Closed), `match_percentage`, `verified_partner` (boolean), `amenities` (bKash, CCTV, Rickshaw Parking), `rating`, `review_count`.
* **Product:** `product_id`, `name`, `brand`, `category`, `unit_rate`, `upc_barcode`, `aisle_location`, `stock_quantity`, `is_in_stock`.
* **Route & Stops:** `route_plan_id`, `total_distance`, `total_walk_time`, `total_est_cost`, `total_savings`, `stops_array` (ordered sequence of `store_id`, `stop_index`, `allocated_skus`).
* **Transit Info:** `transit_mode` (Walking, Rickshaw Assisted), `fare_bdt`, `duration_mins`, `comfort_rating`.
* **Pickup Token:** `pickup_pin` (`#ND-782`), `optical_barcode_data`, `manifest_items`.
* **Receipt & Audit:** `receipt_no` (`#NA-8842-DHN`), `blockchain_hash`, `store_subtotals`, `grand_total`, `vat_amount`, `payment_method`, `xp_awarded`.
* **Bill Split:** `split_count` (2, 3, Custom), `per_person_share`, `formatted_payload`, `bkash_number`.
* **Review:** `rating_score` (1-5), `sentiment_tier` (Poor to Stellar), `feature_tags`, `review_note`, `proof_photos`.
* **User Profile & Pass:** `finder_id` (`NEEDASK-DH-8921`), `user_name`, `tier_level` (Master Finder Tier 4), `xp_points`, `active_hub`, `qr_token`, `refresh_interval`.

---

### 1.5 Flow Chains
* **FC01: Create a List:** S01 [ON SCREEN] > S03 [MAP]
* **FC02: Use a Template:** S01 / S02 [ON SCREEN] > S16 [ON SCREEN] > S03 [MAP]
* **FC03: Add by Voice:** S03 / S09 [ON SCREEN] > S15 [ON SCREEN] > S03 [MAP]
* **FC04: Add from Search:** S09 [ON SCREEN] > S13 [ON SCREEN] > S01 / S03 [INFERRED: Updates targeted list in data store]
* **FC05: Find Stores:** S03 [ON SCREEN] > S04 [ON SCREEN]
* **FC06: Compare Store Inventory:** S04 [ON SCREEN] > S21 [ON SCREEN]
* **FC07: Swap Out-of-Stock Item (Pre-Trip):** S03 / S04 [MAP] > S30 [ON SCREEN] > S03 / S04 [MAP]
* **FC08: Plan Multi-Store Route:** S04 [ON SCREEN] > S05 [ON SCREEN]
* **FC09: Reorder & Configure Transit:** S05 [ON SCREEN] > S24 / S25 [ON SCREEN] > S05 [MAP]
* **FC10: Turn-by-Turn Navigation:** S05 / S04 [ON SCREEN] > S06 [ON SCREEN]
* **FC11: Handle Navigation Detour:** S06 [ON SCREEN] > S26 [ON SCREEN] > S06 [MAP]
* **FC12: Store Arrival & Counter Token:** S06 [MAP] > S27 [ON SCREEN] > S07 [ON SCREEN]
* **FC13: In-Store Collection Checklist:** S06 / S27 [ON SCREEN] > S07 [ON SCREEN]
* **FC14: Shelf Barcode Price Scan:** S07 [ON SCREEN] > S28 [ON SCREEN] > S07 [MAP]
* **FC15: Shelf Item Substitution:** S07 [ON SCREEN] > S29 [ON SCREEN] > S07 [MAP]
* **FC16: Spontaneous Impulse Add:** S07 [ON SCREEN] > S31 [ON SCREEN] > S07 [MAP]
* **FC17: Complete Trip & Receipt:** S07 [ON SCREEN] > S08 [ON SCREEN]
* **FC18: Audit & Split Bill:** S08 / S12 [ON SCREEN] > S33 [ON SCREEN]
* **FC19: Rate Store Experience:** S08 [ON SCREEN] > S32 [ON SCREEN]
* **FC20: Share & Export List:** S01 / S11 [ON SCREEN] > S17 [ON SCREEN]
* **FC21: Schedule Geofence Reminder:** S01 / S12 [ON SCREEN] > S18 [ON SCREEN]
* **FC22: Manage & Duplicate List:** S01 [MAP] > S19 [ON SCREEN] > S03 [MAP]
* **FC23: Profile & Dynamic Master Pass:** S12 [ON SCREEN] > S34 [ON SCREEN]
* **FC24: Map Discovery to Route:** S10 [ON SCREEN] > S22 [ON SCREEN] > S06 [ON SCREEN]
