# SCREEN CONNECTION SPECIFICATION — PART 3: SCREEN CARDS (S18 to S34)

### SCREEN: S18, List Reminder & Geofence Alarm Modal
- **Type:** Bottom sheet (opens over S01 or S12; closes via `✕` or "Save")
- **Purpose:** Configure target shopping schedule, reminder alarms, family alert sync, and arrival geofencing.
- **Comes from:** S01 (reminder icon) [MAP], S12 (notifications) [ON SCREEN].
- **Receives data:** `list_id`, title, estimated budget [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Smart Bazar Reminder" + `✕`), List summary card ("Weekly Grocery Bazar", #BD-704, ৳1,095, 4 items), Tab switcher ("1. Time & Schedule" [active] / "2. Proximity Geofence"), Target Bazar Day pills ("Today", "Friday Bazar (Recommended)" [selected], "Saturday"), Alarm Notification Time card ("08:30 AM" with `-` / `+` steppers), Repeat Weekly Alert toggle, Family Alert Sync (WhatsApp) toggle, Alert Ring Mode toggle ("Sound + Vibe" [selected] / "Silent Push"), **Primary Action CTA ("Save Smart Reminder")**, Secondary button ("Turn Off Alert").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Day selector pill ("Friday") | Tap | Stays | State update | target_day: friday | [ON SCREEN] |
| Time steppers (`-`, `+`) | Tap | Stays | State update | time: 08:30 AM | [ON SCREEN] |
| "Save Smart Reminder" CTA | Tap | S01 | Dismiss | reminder_config | [ON SCREEN] |
| "Turn Off Alert" | Tap | S01 | Dismiss | reminder_disabled | [ON SCREEN] |
- **States:** Default (Friday 08:30 AM preset).
- **Rules & key copy:** Friday flagged as "Peak Fresh"; WhatsApp family alert auto-notifies spouse upon bazar arrival.
- **Shared components:** Bottom sheet chrome, Steppers, Toggle switches, Primary CTA.
- **Visual needs:** None.
- **Depends on:** S01 list context.
- **Open issues:** None.

---

### SCREEN: S19, List Duplicate, Reset & Archive Modal
- **Type:** Bottom sheet (opens over S01; closes via `✕` or "Cancel")
- **Purpose:** Manage routine list maintenance: duplicate for fresh runs, merge into pantry, reset tick marks, or archive.
- **Comes from:** S01 (list card overflow) [MAP].
- **Receives data:** `list_id`, title, active status [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("List Duplicate, Reset & Archive" + `✕`), Context card ("Weekly Grocery Bazar", ID: #WZ-841, 4 SKUs, "Active" tag, last shopped Al-Madina), Section label ("Select Routine Action • Choose 1 of 4"), Action radio rows: **"Duplicate & Re-order Entire List" (Recommended tag, checked)**, "Merge with Another List", "Clear Completed Checklist Ticks", "Archive List", **Primary Action CTA ("Execute: Duplicate & Re-order")**, Secondary button ("Cancel").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` / "Cancel" | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Action radio row | Tap | Stays | State update | selected_action | [ON SCREEN] |
| "Execute: Duplicate..." CTA | Tap | S03 | Full screen | duplicated_list_payload | [ON SCREEN] |
- **States:** Default (Duplicate selected).
- **Rules & key copy:** Re-orders 4 items into a fresh instance with live index-adjusted market prices.
- **Shared components:** Bottom sheet chrome, Radio options, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Existing saved list in S01.
- **Open issues:** None.

---

### SCREEN: S20, Store Filter & Sort Sheet
- **Type:** Bottom sheet (opens over S04; closes via `✕` or "Apply")
- **Purpose:** Filter and sort matched physical stores by inventory match, distance, total bill, and operational status.
- **Comes from:** S04 (filter icon) [ON SCREEN].
- **Receives data:** Active search radius, store list count [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Filter & Sort Stores" + `✕`), Subtitle ("3 criteria customized" + "Reset" button), Sort Stores By grid: **"Stock Match %" (checked)**, "Nearest Distance", "Lowest Total Bill", "Customer Rating", Operational status toggles: "Open Now Only", "Verified Partner Only", Walking Radius slider (500m to 3.0 km, "1.5 km" selected), Minimum Inventory Match pills (≥50%, ≥75% [selected], ≥90%, 100%), **Primary Action CTA ("Apply Filters (14 Stores Found)")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Reset" button | Tap | Stays | State update | default_filters | [ON SCREEN] |
| Sort tile / Status toggle | Tap | Stays | State update | filter_params | [ON SCREEN] |
| Radius slider | Slide | Stays | State update | radius: 1.5 km | [ON SCREEN] |
| "Apply Filters..." CTA | Tap | S04 | Dismiss | updated_store_query | [ON SCREEN] |
- **States:** Default (Stock Match % + Open Now active).
- **Rules & key copy:** Dynamic CTA reflects real-time matched count ("14 Stores Found").
- **Shared components:** Bottom sheet chrome, Filter tiles, Slider, Toggles, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Store list on S04.
- **Open issues:** None.

---

### SCREEN: S21, Store Inventory & Price Breakdown Modal
- **Type:** Bottom sheet (opens over S04; closes via `✕` or action)
- **Purpose:** Granular inventory breakdown showing aisle locations, stock availability, and instant partner rebates for a single merchant.
- **Comes from:** S04 ("Inspect Availability" or store card) [ON SCREEN].
- **Receives data:** `store_id`, store metadata, list items [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Store Inventory & Price" + `✕`), Store credentials (Verified Partner, Live Stock, "Shwapno Express", Dhanmondi 27, 420m away, Open till 11:00 PM), Stock Match Dial ("100% READY • 4 of 4 Items Found"), Section heading ("ITEM BREAKDOWN (4 ITEMS) • Tap item to locate"), Item rows: Miniket Rice 5kg (Aisle 3, ৳410), Teer Soybean Oil 2L (Aisle 5, ৳375), Farm Fresh Eggs 12pcs (Dairy Rack B, ৳175), Dettol Antiseptic 100ml (Health Hub, ৳180), Price Breakdown box: Subtotal ৳1,140, Partner Instant Rebate -৳45, Final Payable ৳1,095, Amenities chips (Fast Checkout, bKash QR, Rickshaw Park), **Primary Action CTA ("Select This Store & Route ➔")**, Secondary button ("Call Store Clerk").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Select This Store & Route" | Tap | S06 | Full screen | store_id: "shwapno_01" | [ON SCREEN] |
| "Call Store Clerk" | Tap | Native Tel | Dialog | store_phone | [ON SCREEN] |
- **States:** Default (100% matched store).
- **Rules & key copy:** Subtotal deduction calculates net POS bill ("Final Payable at POS counter ৳1,095").
- **Shared components:** Bottom sheet chrome, Dial meter, Item rows, Price breakdown box, Primary CTA.
- **Visual needs:** None.
- **Depends on:** S04 store context.
- **Open issues:** None.

---

### SCREEN: S22, Store Quick-Preview & Inventory Peek Modal
- **Type:** Bottom sheet (opens over S10 from map pin tap; closes via `✕` or action)
- **Purpose:** Map drawer peek displaying verified stock match, shelf telemetry, and quick pre-order pickup actions.
- **Comes from:** S10 (store map pin) [INFERRED: opens store preview].
- **Receives data:** `store_id`, pin coordinates [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Store Quick Preview & Inventory Peek" + `✕`), Merchant summary (Icon, "Lazz Pharma", Verified, "Open 24/7", 4.9 stars, 470m walk), Match progress bar ("Your List Match • 1 / 1 Available (100%)"), In-Stock Telemetry card (Napa Extra 500mg/65mg, Exact Match tag, ৳25, 34 in stock, "Verified 2m ago"), Related Quick-Picks list (Dettol 100ml ৳90, Surgical Masks ৳40 with `+` buttons), Store Amenities chips (AC, bKash/Nagad), **Primary Action CTA ("Reserve & Pre-Order for Pickup")**, Secondary button ("Get Walking Directions").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Reserve & Pre-Order..." CTA | Tap | S27 | Sheet | pre_order_payload | [ON SCREEN] |
| "Get Walking Directions" | Tap | S06 | Full screen | store_id: "lazz_pharma" | [ON SCREEN] |
| Quick-Pick `+` button | Tap | Stays | State update | item_id: quick_pick | [ON SCREEN] |
- **States:** Default (single matching pharmacy item).
- **Rules & key copy:** Displays live sync freshness ("Verified 2m ago"); match bar reflects 100% list fulfillment.
- **Shared components:** Bottom sheet chrome, Progress bar, Telemetry card, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Selected map pin in S10.
- **Open issues:** None.

---

### SCREEN: S23, Search Radius & Location Selector Modal
- **Type:** Bottom sheet (opens over S09 or S10; closes via `✕` or "Confirm")
- **Purpose:** Adjust spatial discovery radius and switch anchor hubs (Home, Work, Shimanto Square).
- **Comes from:** S09 (radius chip) [ON SCREEN], S10 (radius control) [ON SCREEN].
- **Receives data:** Active geolocation anchor, current radius [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Discovery Radius & Location" + `✕`), Subtitle ("Set GPS anchor and store coverage"), Live GPS Status card (Active dot, ±4m accuracy, "Dhanmondi, Sector 27", coordinates, refresh icon), Discovery Radius slider (0.5 km to 5.0 km, "1.5 km" selected), Coverage callout ("Covers Satmasjid Rd & Dhanmondi 27 • ~45 stores indexed • 8 min avg walk"), Section heading ("SAVED LOCATION HUBS (3 OF 5) • Manage"), Saved hub radio cards: **"Home" (House 42, Road 27, checked)**, "Work / Tech Lab", "Shimanto Square Hub", Add custom pin button ("+ Add custom pin on map"), **Primary Action CTA ("Confirm Location & Radius ➔")**, Sync footnote ("Syncs automatically with store catalog feed").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Radius slider | Slide | Stays | State update | radius_km: 1.5 | [ON SCREEN] |
| Saved Hub radio | Tap | Stays | State update | anchor_hub_id | [ON SCREEN] |
| "Confirm Location & Radius" | Tap | S09/S10 | Dismiss | radius, anchor_point | [ON SCREEN] |
- **States:** Default (Home anchor, 1.5 km radius).
- **Rules & key copy:** Slider updates coverage metric (~45 stores indexed); stores sync immediately upon confirmation.
- **Shared components:** Bottom sheet chrome, GPS card, Slider, Hub cards, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Device GPS or user saved hubs.
- **Open issues:** None.

---

### SCREEN: S24, Transit Mode & Rickshaw Fare Modal
- **Type:** Bottom sheet (opens over S05; closes via `✕` or action)
- **Purpose:** Evaluate and select itinerary transit strategies (Walking Only vs Rickshaw Assisted) with fare benchmarks.
- **Comes from:** S05 (walking info banner) [INFERRED: opens transit modal].
- **Receives data:** Route itinerary waypoints, total payload weight [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Transit Mode & Rickshaw Fare" + `✕`), Route Waypoint timeline (House 42, Road 27 Origin → Al-Madina +210m → Lazz Pharma +470m), Weather & Load Advisory card (Light rain expected, Rickshaw recommended for 7.5 kg payload), Section heading ("SELECT TRANSIT STRATEGY • Real-time Traffic"), Strategy selection cards: Card 1: Walking Only ("Eco", ৳0 Free, Time 18 mins, Distance 680m, Burn 54 kcal, 85% clear footpaths), **Card 2: Rickshaw Assisted ("Suggested", ৳30 [was ৳40], checked, Time 7 mins, Trajectory 1.1 km, 100% Hooded, stand 30m away)**, **Primary Action CTA ("Confirm Transit Plan & Start Navigation ➔")**, Secondary button ("Keep Default Walking").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Strategy Card | Tap | Stays | State update | selected_transit_mode | [ON SCREEN] |
| "Confirm Transit Plan..." CTA | Tap | S06 | Full screen | transit_mode: rickshaw | [ON SCREEN] |
| "Keep Default Walking" | Tap | S06 | Full screen | transit_mode: walking | [ON SCREEN] |
- **States:** Default (Rickshaw Assisted selected).
- **Rules & key copy:** Compares calorie burn (54 kcal) vs time savings (11 mins saved); factors in rain and 7.5 kg grocery payload.
- **Shared components:** Bottom sheet chrome, Route timeline, Strategy cards, Primary CTA.
- **Visual needs:** None.
- **Depends on:** S05 route itinerary.
- **Open issues:** None.

---

### SCREEN: S25, Route Reorder & Optimization Modal
- **Type:** Bottom sheet (opens over S05; closes via `✕` or "Update")
- **Purpose:** Adjust route sequencing algorithms (Fastest Walking, Single Store, Lowest Price) and manually re-order stops.
- **Comes from:** S05 (optimization selector) [INFERRED: opens reorder modal].
- **Receives data:** Store stops array, item allocation matrix [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Route Reorder & Optimization" + `✕`), Telemetry subheader ("Dhanmondi Cluster • 98% Optimal • 3 waypoints"), Waypoint Mini-Map container ("680m Total Span • Est: 14 min" with recenter control), Store Schedule Advisory ("Closing Soon: Lazz Pharma closes in 45 min"), Section label ("1. OPTIMIZATION STRATEGY • Select One"), Strategy selection cards: **"Least Walking (Fastest)" (SELECTED, 680m, 14 min, 100% items found)**, "Single Store Only (Shwapno)" (850m, 5 min, 1 missing item), "Lowest Total Price" (1.2 km, 23 min, Save ৳75), Section label ("2. REORDER STOPS • Drag or tap arrows"), **Primary Action CTA ("Update Route Plan ➔")**, Secondary button ("Cancel").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` / "Cancel" | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Optimization Strategy card | Tap | Stays | State update | selected_strategy | [ON SCREEN] |
| "Update Route Plan" CTA | Tap | S05 | Dismiss | reordered_stops_array | [ON SCREEN] |
- **States:** Default (Least Walking selected).
- **Rules & key copy:** Prioritizes Lazz Pharma due to imminent closing time ("closes in 45 min").
- **Shared components:** Bottom sheet chrome, Mini map, Advisory card, Strategy cards, Primary CTA.
- **Visual needs:** Vector map graphic (waypoint preview).
- **Depends on:** S05 itinerary.
- **Open issues:** None.

---

### SCREEN: S26, Navigation Reroute & Incident Report Modal
- **Type:** Bottom sheet (opens over S06; closes via action)
- **Purpose:** Real-time detour selection around road excavations, waterlogging, or traffic jams during active walking.
- **Comes from:** S06 ("Report Obstacle" or live alert) [ON SCREEN].
- **Receives data:** Obstruction coordinates, current GPS path [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Navigation Reroute & Incident Report" + `✕`), Telemetry status ("Dhanmondi Sector 4A • Live Reroute Updated 10s ago"), Live Obstruction Alert banner ("Satmasjid Road Section 4A — Road Digging & Rickshaw Jam Detected", 95m ahead, Suggested Path: Lane 9/A), Section label ("SELECT DETOUR ROUTE • Auto-reroute in 18s"), Detour route cards: **"Alleyway 9/A Bypass" (OPTIMAL • -4 MIN, 3 min [saves 4 mins], 180m shorter, well-lit, direct store entry, checked)**, "Continue Current Path" (+6 MIN DELAY, 9 min, heavy gridlock), **Primary Action CTA ("Apply Reroute & Update Navigation ➔")**, Secondary button ("Cancel / Keep Active Path").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` / "Cancel" | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Detour radio option | Tap | Stays | State update | selected_detour | [ON SCREEN] |
| "Apply Reroute..." CTA | Tap | S06 | Dismiss | updated_waypoints | [ON SCREEN] |
- **States:** Default (Alleyway 9/A selected, 18s countdown).
- **Rules & key copy:** Auto-applies optimal detour in 18 seconds if user does not interact; highlights pedestrian safety ("Well-lit Street").
- **Shared components:** Bottom sheet chrome, Alert banner, Detour cards, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Live navigation in S06.
- **Open issues:** None.

---

### SCREEN: S27, Store Arrival & Pickup Code Modal
- **Type:** Bottom sheet (opens over S06 or S11; closes via `✕` or checklist entrance)
- **Purpose:** Display counter arrival verification token, optical barcode, and pre-pack manifest for express pickup.
- **Comes from:** S06 (proximity trigger <20m) [MAP], S11 ("Pre-Order Pickup") [ON SCREEN].
- **Receives data:** `store_id`, `pickup_pin` (`#ND-782`), batch manifest [MAP].
- **Layout, top to bottom:** Sheet handle, Proximity header ("PROXIMITY TRIGGER ACTIVE • Within 18m of counter • GPS Confirmed"), Title ("Store Arrival & Pickup Code" + `✕`), Store context (Icon, "Al-Madina General Store", "Counter 02", "Ready" badge), **Hero Token Card (Yellow fill, "PRESENT TO COUNTER CLERK", Tap to Enlarge pill, large bold token "#ND-782", express pickup queue tag)**, Optical Barcode container (POS Slot #04, 1D Barcode, QR Code, High Contrast toggle), Pre-pack Batch Summary (2 of 3 Verified, Miniket Rice, Teer Oil, Farm Fresh Eggs), Clerk instruction callout ("Show this code or barcode to clerk Mohammad Rafiq..."), **Primary Action CTA ("Dismiss & Enter Store Checklist ➔")**, Secondary button ("Call Store Counter").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Tap to Enlarge / Token card | Tap | Stays | State update | fullscreen_barcode | [ON SCREEN] |
| "Dismiss & Enter Store Checklist" | Tap | S07 | Full screen | arrival_confirmed | [ON SCREEN] |
| "Call Store Counter" | Tap | Native Tel | Dialog | store_phone | [ON SCREEN] |
- **States:** Default (token active).
- **Rules & key copy:** Large token `#ND-782` visible from 2 meters across physical retail counter; optical barcode scannable by Honeywell/Zebra POS scanners.
- **Shared components:** Bottom sheet chrome, Token card, Barcode container, Checklist rows, Primary CTA.
- **Visual needs:** Barcode and QR vector graphics [ON SCREEN].
- **Depends on:** Proximity trigger in S06 or pre-order in S11.
- **Open issues:** None.

---

### SCREEN: S28, In-Store Barcode & Price Scanner Modal
- **Type:** Bottom sheet / Viewfinder (opens over S07 or S09; closes via `✕` or action)
- **Purpose:** Optical camera viewfinder verifying shelf UPC tags against agreed app pricing and confirming checklist items.
- **Comes from:** S07 ("Scan") [ON SCREEN], S09 ("Barcode" mode) [ON SCREEN].
- **Receives data:** Target item expected UPC and agreed price (৳370) [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Sensors Active • 60 FPS", "Barcode & Price Scanner" + `✕`), Camera Viewfinder viewport (`#2D3136` container, HD Cam toggle, flash icon, audio icon, yellow targeting brackets, illuminated barcode graphic, "Barcode Locked • Synced with Shelf Price" pill), Subtext ("Point camera at product barcode or shelf price-tag"), Scan Confirmation card (Price & Brand Match Confirmed, Aisle 04 Bay B, Teer Soybean Oil 2L photo, UPC: 894110023412, Metric blocks: Shelf Price ৳370, List Agreed ৳370 [0% Variance], Required Qty 1 Bottle), Manual entry accordion ("Cannot scan? Type barcode manually"), **Primary Action CTA ("Mark as Collected in Checklist ✓")**, Secondary button ("Scan Another Item").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Mark as Collected in Checklist" | Tap | S07 | Dismiss | item_collected_sku | [ON SCREEN] |
| "Scan Another Item" | Tap | Stays | State update | reset_viewfinder | [ON SCREEN] |
| Flashlight icon | Tap | Stays | State update | toggle_torch | [ON SCREEN] |
- **States:** Default (barcode locked, 0% price variance verified).
- **Rules & key copy:** Validates 0% variance between store shelf tag and app agreement (৳370); confirms physical collection.
- **Shared components:** Bottom sheet chrome, Camera viewfinder, Metric blocks, Primary CTA.
- **Visual needs:** Product thumbnail photo, barcode reticle.
- **Depends on:** Camera sensor, item context from S07.
- **Open issues:** None.

---

### SCREEN: S29, In-Store Shelf Substitution Modal
- **Type:** Bottom sheet (opens over S07; closes via `✕` or swap)
- **Purpose:** In-store physical shelf replacement assistant when a selected grocery item is confirmed empty on shelf.
- **Comes from:** S07 ("Need Alternate?" or substitution banner) [ON SCREEN].
- **Receives data:** Out-of-stock item ID (`eggs_01`), store ID [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Shelf Item Substitution" + `✕`), Context subtitle ("Al-Madina General Store • Aisle 03"), Stock-Out Alert card ("STOCK-OUT DETECTED • 0 LEFT ON SHELF", Farm Fresh Brown Eggs 12pcs, Counter 2 Bin A, Original ৳170), Replacement options list: **Option 1: Aarong Dairy Brown Eggs 12pcs (৳175, +৳5 diff, Match tag, Verified Match Rack C 8 Cartons in Bay, checked)**, Option 2: Kazi Farms Organic White Eggs 12pcs (৳165, -৳5 savings, Rack D), Option 3: Postpone to Next Stop (Lazz Pharma / Shwapno +0.4 km), Clerk handover note ("Counter Dispatcher: Mohammad Rafiq On Duty..."), **Primary Action CTA ("Confirm Swap in Checklist (+৳5) ➔")**, Secondary button ("Mark Item as Skipped").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Replacement radio option | Tap | Stays | State update | selected_substitute | [ON SCREEN] |
| "Confirm Swap..." CTA | Tap | S07 | Dismiss | swapped_sku_payload | [ON SCREEN] |
| "Mark Item as Skipped" | Tap | S07 | Dismiss | item_skipped_sku | [ON SCREEN] |
- **States:** Default (Aarong Dairy selected, +৳5 diff).
- **Rules & key copy:** Calculates price variance delta (+৳5); updates checklist subtotal on S07 immediately upon swap.
- **Shared components:** Bottom sheet chrome, Alert card, Substitute radio cards, Primary CTA.
- **Visual needs:** None.
- **Depends on:** S07 checklist item context.
- **Open issues:** None.

---

### SCREEN: S30, Emergency Alternative and Stock Swap Modal
- **Type:** Bottom sheet (opens over S03 or S04; closes via `✕` or swap)
- **Purpose:** Certified generic bio-equivalent replacement for out-of-stock pharmaceuticals with medical safety verification.
- **Comes from:** S03 / S04 (when a medicine is flagged out-of-stock) [MAP].
- **Receives data:** Out-of-stock medicine SKU (`Ace Plus 500mg/65mg`) [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Stock Alert & Smart Alternative" + `✕`), Location chip ("Lazz Pharma — Satmasjid Branch"), Stock-out alert card ("OUT OF STOCK AT SELECTED COUNTER", Ace Plus 500mg/65mg Paracetamol + Caffeine, Req: 1 Strip, Baseline ৳25), Section heading ("AI MEDICAL EQUIVALENTS (3) • Verified"), Generic bio-equivalent options: **Option 1: Napa Extra (100% MATCH, Beximco, ৳25 No Price Change, Paracetamol 500mg + Caffeine 65mg, 34 strips in stock, Pharmacist-Certified Generic, checked)**, Option 2: Fast Plus (SAME ACTIVE, Square, ৳24, -৳1 cheaper, 12 strips), Option 3: Napa 500mg (PARTIAL, ৳12, Single Active, RED FLAG WARNING: Lacks Caffeine accelerator, reduced relief speed), DGDA certification disclaimer ("NeedAsk certified medical alternative database verified against licensed DGDA Bangladesh formulary"), Sticky footer summary ("Target Item: Napa Extra (৳25)"), Action buttons ("Keep Missing", **Primary CTA "Confirm & Swap ⇄"**).
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` / "Keep Missing" | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Bio-equivalent radio option | Tap | Stays | State update | selected_bioequivalent| [ON SCREEN] |
| "Confirm & Swap ⇄" CTA | Tap | S03/S04 | Dismiss | swapped_medicine_sku | [ON SCREEN] |
- **States:** Default (Napa Extra 100% match selected).
- **Rules & key copy:** Enforces red flag warnings on non-identical formulations (e.g. Napa 500mg lacking caffeine accelerator); verified by Directorate General of Drug Administration (DGDA).
- **Shared components:** Bottom sheet chrome, Alert card, Medicine radio cards, Red flag warning box, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Out-of-stock medicine trigger in S03/S04.
- **Open issues:** None.

---

### SCREEN: S31, In-Store Spontaneous Item Quick-Add Modal
- **Type:** Bottom sheet (opens over S07; closes via `✕` or "Add")
- **Purpose:** Quick-add impulse, checkout counter, or forgotten items during in-store shopping without restarting trip planning.
- **Comes from:** S07 (impulse quick-add row or `+` button) [ON SCREEN].
- **Receives data:** Active store ID, current stop subtotal (৳775) [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Quick-Add Impulse Item" + `✕`), Subtitle ("Al-Madina General Store • Counter Line"), Search/scan bar ("Aarong Cow Milk 1L", clear icon, "Instant Scan" button), Counter Quick-Picks chips ("Aarong Cow Milk 1L (৳95)" [checked], "Pran Toast Biscuit (৳45)"), Target item card (Photo: Aarong Milk, Dairy Aisle, SKU #88019, Unit Rate: ৳95, Quantity steppers `-` 1 `+`, Item Total ৳95), Stop 1 Checklist Impact box (Current Checklist ৳775 → Adjusted Total ৳870, "+৳95 (1 item)"), **Primary Action CTA ("Add to Stop 1 Checklist • ৳870 ➔")**, Secondary button ("Cancel & Return to Checklist").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` / "Cancel" | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Quick-Pick chip | Tap | Stays | State update | active_quick_pick | [ON SCREEN] |
| Quantity steppers (`-`, `+`) | Tap | Stays | State update | impulse_quantity | [ON SCREEN] |
| "Instant Scan" button | Tap | S28 | Sheet | scan_mode: "impulse" | [MAP] |
| "Add to Stop 1 Checklist" CTA | Tap | S07 | Dismiss | appended_item_payload | [ON SCREEN] |
- **States:** Default (Aarong Cow Milk 1L selected, 1 unit).
- **Rules & key copy:** Recalculates Stop 1 subtotal dynamically (৳775 + ৳95 = ৳870); does not invalidate routing or existing checklist ticks.
- **Shared components:** Bottom sheet chrome, Steppers, Impact summary box, Quick-pick chips, Primary CTA.
- **Visual needs:** Product thumbnail photo [ON SCREEN].
- **Depends on:** Active checklist in S07.
- **Open issues:** None.

---

### SCREEN: S32, Store Rating & Review Modal
- **Type:** Bottom sheet (opens over S08; closes via `✕` or submit)
- **Purpose:** Submit shopkeeper feedback, emoji sentiment, verified service tags, and photo proof to earn finder XP.
- **Comes from:** S08 (rating stars or feedback card) [ON SCREEN].
- **Receives data:** `store_id`, `receipt_no` (#DH-9042) [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Store Rating & Review Modal" + `✕`), Reward banner ("Help Dhanmondi shoppers discover quality picks... • +30 XP"), Store context card (Icon, "Al-Madina General Store", Receipt #DH-9042, "Verified Trip" badge), Overall Sentiment selector ("Exceptional 🤩", 5 emoji buttons: Poor, Fair, Okay, Good, **Stellar [selected]**), What Stood Out? tag pills ("Fast Pre-pack" [active], "Accurate Prices" [active], "Polite Shopkeeper" [active], "Fresh Groceries", "Easy Rickshaw Parking"), Notes & Field Tips textarea (Placeholder: "Share details to help other Dhanmondi Finders...", 0/280 chars), Visual Proof upload row ("Boosts trust rating", "+ Photo" button, uploaded store photo with delete `✕`, uploaded bill receipt photo with delete `✕`).
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Emoji sentiment button | Tap | Stays | State update | sentiment_rating | [ON SCREEN] |
| Highlight tag pill | Tap | Stays | State update | toggles_tags | [ON SCREEN] |
| "+ Photo" upload button | Tap | Device Cam | Dialog | attached_proof_photo | [ON SCREEN] |
| Photo delete `✕` | Tap | Stays | State update | removes_photo | [ON SCREEN] |
- **States:** Default (Stellar selected, 3 tags active, 2 photos attached).
- **Rules & key copy:** Tapping sentiment/tags updates submission payload; awarding +30 XP to user profile upon submission.
- **Shared components:** Bottom sheet chrome, Emoji selector, Tag pills, Photo upload slots.
- **Visual needs:** Real photos (uploaded store and bill photo proofs).
- **Depends on:** Verified trip in S08.
- **Open issues:** Lacks explicit primary "Submit Rating" button; auto-commits on dismiss/sentiment tap.

---

### SCREEN: S33, Receipt Audit & Split-Bill Modal
- **Type:** Bottom sheet (opens over S08 or S12; closes via `✕` or action)
- **Purpose:** Audit tamper-proof government e-ledger tax receipt, calculate roommate bill shares, and dispatch via WhatsApp.
- **Comes from:** S08 ("Share Split Request" or "Download PDF") [ON SCREEN], S12 ("Digital Receipts Vault") [ON SCREEN].
- **Receives data:** `receipt_no` (`#NA-8842-DHN`), total spent (৳1,095) [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Receipt Audit & Split Bill Modal" + `✕`), Official E-Ledger Certificate card (BIN: 002941849-0101, NBR-VAL-2024, #NA-8842-DHN badge, SHA-256 Proof Hash with copy icon, "100% Tax Settled" badge), Payable Balance box (৳1,095 BDT, 8 Grocery Items • 5% VAT included), Quick Split Modes cards: "2 People" (৳547.50, 50/50), **"3 People" (৳365.00, Roommates, checked)**, Custom Split Count stepper (`-` 3 `+`), Broadcast Message Preview box ("Hey! Total receipt from Dhanmondi Store is ৳1,095. Your share is ৳365. Please send via bKash or Nagad to 01700-112233. Verified Hash: #NA-8842"), Download action row ("Download Official Tax PDF" with arrow).
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| Split Mode card ("3 People") | Tap | Stays | State update | split_count: 3 | [ON SCREEN] |
| Steppers (`-`, `+`) | Tap | Stays | State update | custom_split_count | [ON SCREEN] |
| "Download Official Tax PDF" | Tap | Native PDF | Download | pdf_document | [ON SCREEN] |
| Copy hash button | Tap | Clipboard | Toast | sha256_hash_string | [ON SCREEN] |
- **States:** Default (3 People split active, ৳365.00/person).
- **Rules & key copy:** Immutable SHA-256 hash guarantees authenticity; pre-formats bKash/Nagad roommate payment request.
- **Shared components:** Bottom sheet chrome, Certificate card, Split cards, Message preview box.
- **Visual needs:** None.
- **Depends on:** S08 receipt payload.
- **Open issues:** WhatsApp dispatch button represented in message preview.

---

### SCREEN: S34, Master QR Pass & Loyalty Modal
- **Type:** Full modal (opens over S12; closes via `✕` or backdrop)
- **Purpose:** Fullscreen dynamic AES-256 encrypted optical pass for in-store checkout discounts, digital receipts, and loyalty verification.
- **Comes from:** S12 ("Share My Finder QR" or Master Pass card) [ON SCREEN].
- **Receives data:** `user_id`, tier rank, encryption session token [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Master Qr Pass & Loyalty Modal" + `✕`), Security chips ("AES-256 Session Active", "Encrypted ID"), **Hero Dynamic QR container (Optical QR matrix with yellow fingerprint center emblem, yellow scanning corner reticles, 04:27 countdown timer pill)**, Manual Token ID box ("NEEDASK-DH-8921-X9" with "Copy" button), Screen brightness advisory ("Screen brightness auto-set to maximum for clerk optical reader"), User credentials card (Avatar, "Hamza Bin Tariq", Verified Finder Tier 4 badge, 12,450 XP, Active Hub: Dhanmondi Central #042), Authorized Privileges list teaser.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes modal | Dismiss | none | [ON SCREEN] |
| "Copy" manual token button | Tap | Clipboard | Toast | manual_token_string | [ON SCREEN] |
- **States:** Default (live 5-minute session active).
- **Rules & key copy:** QR code dynamically auto-refreshes every 5 minutes to prevent fraud; forces maximum screen brightness on clerk presentation.
- **Shared components:** Full modal chrome, Master QR container, Token box, User credentials card.
- **Visual needs:** Dynamic optical QR graphic [ON SCREEN], user avatar photo.
- **Depends on:** Authenticated user session from S12.
- **Open issues:** None.
