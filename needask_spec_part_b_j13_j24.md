# PART B. SCREEN DESCRIPTIONS (J13 TO J24)

### S10 [J13] Interactive Local Map
- **What it is:** The geospatial map tab displaying local retail clusters, verified merchant pins, real-time operating hours, and walking distances.
- **Why it exists:** Visualizes physical store locations, walking distances, and stock availability across Dhanmondi neighborhoods on a spatial canvas.
- **Why the user comes here:** The user wants to see what stores are around them, find late-night open pharmacies, or explore street vendors on a map.
- **What the user does here:** Adjusts discovery radius presets, taps map pins to view store details in the bottom drawer, and requests navigation.
- **What the user gets:** Instant spatial awareness of stores, stock matches, and a pathway to full store profiles or navigation.
- **What is on it:** Top bar ("Interactive Local Map" title, search icon, avatar), Search/filter bar (Search input with clear `✕` and mic icon), Radius selector bar ("Radius: 1.5 km", presets 500m, 1km, 1.5km [selected], 3km), Floating map controls (Layers, Saved, Recenter), **Hero Element: Interactive Vector Map Canvas (Road casings, Satmasjid Road anchor, current location dot, store pins: Al-Madina General Store [selected, 4/5 in stock • 210m], Lazz Pharma, Prince Bazar)**, Bottom Store Drawer: Store title ("Al-Madina General Store", 4.8 stars, verified badge), Operating status ("Open Now (Closes 11:00 PM)", 210m • 3 min walk), NeedAsk match callout ("High stock match for your Friday bazar..."), Drawer action buttons ("View Profile", "Get Direction"), "Other Stores in Satmasjid Hub" carousel (Lazz Pharma, Prince Bazar), 4-Tab Bottom Nav.
- **Special rules:** Store pins reflect real-time operational status (open/closed) and stock match ratios (e.g. "4/5 in stock").
- **Comes from:** Bottom Nav "Map" tab on S01 [J03], S02 [J01], S09 [J10], S12 [J33] [ON SCREEN]; S09 [J10] Search and Discovery Hub, via "View Radar ➔" banner [ON SCREEN].
- **Goes to:**
  - Radius control pill ("1.5 km") > S23 [J11] Search Radius & Location Selector Modal (sheet) [ON SCREEN]
  - Store pin / map marker > S22 [J14] Store Quick-Preview & Inventory Peek Modal (sheet) [INFERRED: opens store peek drawer]
  - "View Profile" button in drawer > S11 [J15] Shop and Listing Details Page (full screen) [ON SCREEN]
  - "Get Direction" button in drawer > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - Bottom Nav tabs: Explore/Lists/Profile > S09 [J10] / S01 [J03] / S12 [J33] (tab switch) [ON SCREEN]
- **Data it passes on:** Selected `store_id`, map coordinate pin, active radius (1.5 km).
- **Needs:** Interactive vector map graphic [ON SCREEN].
- **Open issue:** None.

---

### S22 [J14] Store Quick-Preview & Inventory Peek Modal
- **What it is:** A map drawer peek modal displaying verified stock match progress, shelf telemetry, related quick-picks, and pre-order actions for a pinned merchant.
- **Why it exists:** Gives map explorers instant visibility into whether a store on the map has their list items without leaving the map context.
- **Why the user comes here:** The user tapped a store marker pin on the Interactive Local Map (S10 [J13]).
- **What the user does here:** Checks stock match percentage, reviews telemetry verification freshness, adds quick-picks, gets walking directions, or pre-orders.
- **What the user gets:** Quick verification of a merchant and immediate navigation or pre-ordering pathways.
- **What is on it:** Sheet handle, Header ("Store Quick Preview & Inventory Peek" title + close `✕`), Merchant summary (Icon, "Lazz Pharma", Verified, "Open 24/7", 4.9 stars, 470m walk), Match progress bar ("Your List Match • 1 / 1 Available (100%)"), **Hero Element: In-Stock Telemetry Card (Napa Extra 500mg/65mg, Exact Match badge, ৳25, 34 in stock, "Verified 2m ago")**, Related Quick-Picks Nearby list (Dettol Antiseptic 100ml ৳90, 3-Ply Surgical Masks ৳40 with `+` buttons), Store Amenities chips (Air Conditioned, bKash/Nagad), **Primary Action CTA ("Reserve & Pre-Order for Pickup")**, Secondary button ("Get Walking Directions").
- **Special rules:** Telemetry card displays live sync freshness ("Verified 2m ago") based on real-time pharmacy inventory feeds.
- **Comes from:** S10 [J13] Interactive Local Map, via store pin tap [INFERRED: opens store peek drawer].
- **Goes to:**
  - Close `✕` > S10 [J13] Interactive Local Map (dismiss) [ON SCREEN]
  - Primary CTA "Reserve & Pre-Order for Pickup" > S27 [J25] Store Arrival & Pickup Code Modal (sheet) [ON SCREEN]
  - Secondary button "Get Walking Directions" > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - Quick-Pick `+` button > S22 [J14] (stays on screen, state update) [ON SCREEN]
- **Data it passes on:** `store_id`, pin coordinates, pre-order payload.
- **Needs:** None.
- **Open issue:** None.

---

### S11 [J15] Shop and Listing Details Page
- **What it is:** The comprehensive storefront profile page displaying verified amenities, operating hours, peak fresh times, in-stock catalog, and pre-order capabilities.
- **Why it exists:** Provides transparent store credentials and catalog availability so customers know exactly what a merchant offers before visiting.
- **Why the user comes here:** The user wants to learn more about a store, check its phone number, inspect its full catalog, or pre-order items for pickup.
- **What the user does here:** Browses store amenities, checks operating hours, adds catalog items directly to their list, calls the shop, or taps pre-order.
- **What the user gets:** Verified store information and the ability to pre-order or add store items to lists.
- **What is on it:** Top bar (Back arrow `<` + "Shop And Listing Details" + share icon + avatar), Hero image container (Store facade & aisle view photo + "12.4k Views" badge), Store credentials (Verified NeedAsk Partner badge, "Serving Dhanmondi Since 2011", Title: "Al-Madina General Store & Groceries", "Open Now (8:00 AM – 11:30 PM)", "Peak Fresh Time: Morning", Address "House 42, Road 27, Satmasjid Road", 210m badge), Quick action buttons ("Favorite", "Suggest Edit", "Claim Biz"), Mini branch map card ("Satmasjid Road & Rd 27 • Open Directions ➔"), Navigation tabs ("Overview" [active], "Inventory (42)", "Operational Hours"), Verified Amenities grid (Dedicated Bike/Rickshaw Parking, bKash/Nagad/Cards, Air Conditioned, CCTV Secured), **Hero Element: In-Stock Catalog Rows (Miniket Rice 5kg ৳405 [42 bags left], Teer Oil 2L ৳370 [MRP Fixed], Farm Fresh Eggs 12pcs ৳170 with "+ Add" buttons)**, Customer review card (4.8 stars, 184 reviews), Sticky Bottom Action Bar ("Call Store" button, Primary CTA "Pre-Order Pickup").
- **Special rules:** Catalog items show live stock counts ("42 bags left") and MRP tags.
- **Comes from:** S04 [J17] Nearby Stores Matching, via "Store Details" [ON SCREEN]; S10 [J13] Interactive Local Map, via "View Profile" [ON SCREEN]; S09 [J10] Search and Discovery Hub, via search result [MAP].
- **Goes to:**
  - Back arrow `<` > Caller screen (S04 or S10) (full screen) [ON SCREEN]
  - Share icon in top bar > S17 [J06] List Share & Export Sheet (sheet) [ON SCREEN]
  - "+ Add" button on inventory items > S13 [J12] Add to List — Quick Select Modal (sheet) [ON SCREEN]
  - "Call Store" button > Native Tel (call dialog) [ON SCREEN]
  - Primary CTA "Pre-Order Pickup" > S27 [J25] Store Arrival & Pickup Code Modal (sheet) [ON SCREEN]
- **Data it passes on:** `store_id`, store profile metadata, catalog inventory items.
- **Needs:** Real photo (store facade & aisles), mini vector map.
- **Open issue:** None.

---

### S30 [J16] Emergency Alternative and Stock Swap Modal
- **What it is:** A certified pharmaceutical alternative modal that suggests approved generic bio-equivalents when an essential medicine is out of stock.
- **Why it exists:** Ensures patient health safety by recommending verified generic drug substitutes approved by DGDA Bangladesh, with explicit red flags on formulation differences.
- **Why the user comes here:** During list building (S03) or store matching (S04), an essential medicine (e.g. Ace Plus) was flagged as out of stock.
- **What the user does here:** Compares bio-equivalent options, reviews medical certifications and red-flag warnings, confirms the generic swap, or keeps it missing.
- **What the user gets:** An approved, medically equivalent medicine swapped into their list with zero clinical risk.
- **What is on it:** Sheet handle, Header ("Stock Alert & Smart Alternative" title + close `✕`), Location chip ("Lazz Pharma — Satmasjid Branch"), Stock-out alert card ("OUT OF STOCK AT SELECTED COUNTER", Ace Plus 500mg/65mg Paracetamol + Caffeine, Req: 1 Strip, Baseline ৳25), Section heading ("AI MEDICAL EQUIVALENTS (3) • Verified"), **Hero Element: Bio-Equivalent Options List: Option 1: Napa Extra (100% MATCH badge, Beximco, ৳25 No Price Change, Paracetamol 500mg + Caffeine 65mg, 34 strips in stock, Pharmacist-Certified Generic, checked radio)**; Option 2: Fast Plus (SAME ACTIVE, Square, ৳24, -৳1 cheaper, 12 strips); Option 3: Napa 500mg (PARTIAL, ৳12, Single Active, RED FLAG WARNING: Lacks Caffeine accelerator, reduced relief speed), DGDA certification disclaimer ("NeedAsk certified medical alternative database verified against licensed DGDA Bangladesh formulary"), Sticky footer summary ("Target Item: Napa Extra (৳25)"), **Primary Action CTA ("Confirm & Swap ⇄")**, Secondary button ("Keep Missing").
- **Special rules:** Enforces DGDA-certified medical equivalents. Displays explicit red flag warning box if a partial alternative lacks active ingredients (e.g. Napa 500mg lacking caffeine).
- **Comes from:** S03 [J07] NeedAsk — New List Editor or S04 [J17] Nearby Stores Matching, when a medicine is flagged out-of-stock [MAP].
- **Goes to:**
  - Close `✕` / "Keep Missing" > Caller screen (S03 or S04) (dismiss) [ON SCREEN]
  - Bio-equivalent radio row > S30 [J16] (stays on screen, selects alternative) [ON SCREEN]
  - Primary CTA "Confirm & Swap ⇄" > Caller screen (S03 or S04) (dismiss & update) [ON SCREEN]
- **Data it passes on:** Swapped medicine SKU payload (Napa Extra), DGDA certification token, updated price.
- **Needs:** None.
- **Open issue:** None.

---

### S04 [J17] Nearby Stores Matching
- **What it is:** The store discovery engine comparing nearby physical retail outlets against the shopper's active list items.
- **Why it exists:** Solves the exhausting problem of walking store-to-store in Dhaka only to find items missing or overpriced.
- **Why the user comes here:** After building a list, the user wants to see which nearby shops currently have their exact items in stock.
- **What the user does here:** Evaluates single-store full matches, inspects multi-store split recommendations, filters stores, and initiates routing.
- **What the user gets:** A clear decision on whether to visit a single 100% matched store or split across two shops to save money and walking distance.
- **What is on it:** Top bar (Back arrow `<` + "Nearby Stores Matching" title + avatar), Context pill ("Weekly Grocery Refill • 4 items • Dhanmondi"), Summary header ("4 of 4 Items Found • 3 stores matched" + filter icon button), Quick filter pills ("All Stores (3)" [active], "100% Match (1)", "Cheapest Total"), **Hero Element: Top Matched Store Card: Shwapno Express (100% In Stock badge, ৳1,140 Est. Total, 420m away, Open till 11 PM, photo of storefront, 4 items list breakdown, buttons "Start Route ➔" and "Store Details")**, Smart Split Planner banner ("Save ৳85 or walk 180m less?" + CTA "View Multi-Store Plan ➔"), Other matches list (Al-Madina General Store [3/4 items, 75%, 210m, Dettol out of stock, "Inspect Availability ➔"], Meena Bazar [3/4 items, Missing Eggs]), Sticky footer bar ("Ready for Multi-Store Plan" + CTA "Proceed ➔").
- **Special rules:** Stores ranked by match percentage, distance, and total basket price. Out-of-stock items flagged in red text (e.g. "Dettol Antiseptic Out of Stock").
- **Comes from:** S03 [J07] NeedAsk — New List Editor, via "Find nearby stores" CTA [ON SCREEN].
- **Goes to:**
  - Back arrow `<` > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
  - Filter icon button > S20 [J18] Store Filter & Sort Sheet (sheet) [ON SCREEN]
  - "Start Route ➔" on Shwapno card > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - "Store Details" on Shwapno card > S11 [J15] Shop and Listing Details Page (full screen) [ON SCREEN]
  - "View Multi-Store Plan ➔" (Smart Split banner) > S05 [J20] Multi Store Route Planner (full screen) [ON SCREEN]
  - "Inspect Availability ➔" on Al-Madina row > S21 [J19] Store Inventory & Price Breakdown Modal (sheet) [ON SCREEN]
  - Sticky bottom CTA "Proceed ➔" > S05 [J20] Multi Store Route Planner (full screen) [ON SCREEN]
  - Medicine out-of-stock trigger (if applicable) > S30 [J16] Emergency Alternative and Stock Swap Modal (sheet) [MAP]
- **Data it passes on:** Selected `store_id` (single store) or `route_plan_id` (multi-store split), item allocations.
- **Needs:** Real photo (store storefront thumbnail).
- **Open issue:** None.

---

### S20 [J18] Store Filter & Sort Sheet
- **What it is:** A filter and sorting configuration sheet to narrow matched stores by stock fulfillment percentage, walking radius, total bill, and operating hours.
- **Why it exists:** Allows shoppers to prioritize what matters most to them: getting 100% of items at one store, minimizing walking distance, or finding the cheapest basket.
- **Why the user comes here:** The user tapped the filter icon on Nearby Stores Matching (S04 [J17]) to refine store recommendations.
- **What the user does here:** Selects sort criteria, toggles store status, adjusts walking radius slider, picks minimum match percentage, and applies filters.
- **What the user gets:** A filtered and re-ranked list of stores matching their exact criteria.
- **What is on it:** Sheet handle, Header ("Filter & Sort Stores" title + close `✕`), Subtitle ("3 criteria customized" + "Reset" button), Sort Stores By grid: **"Stock Match %" (checked)**, "Nearest Distance", "Lowest Total Bill", "Customer Rating", Operational status toggles: "Open Now Only", "Verified Partner Only", Walking Radius slider (500m, 1.0 km, 1.5 km [selected], 3.0 km), Minimum Inventory Match pills (≥50%, ≥75% [selected], ≥90%, 100%), **Hero Element: Primary Action CTA ("Apply Filters (14 Stores Found)")**.
- **Special rules:** Dynamic CTA button text reflects real-time matched merchant count based on active slider and toggle positions.
- **Comes from:** S04 [J17] Nearby Stores Matching, via filter icon button [ON SCREEN].
- **Goes to:**
  - Close `✕` > S04 [J17] Nearby Stores Matching (dismiss) [ON SCREEN]
  - "Reset" button > S20 [J18] (stays on screen, resets to default filters) [ON SCREEN]
  - Sort tile / Status toggle / Slider > S20 [J18] (stays on screen, state update) [ON SCREEN]
  - Primary CTA "Apply Filters..." > S04 [J17] Nearby Stores Matching (dismiss & apply) [ON SCREEN]
- **Data it passes on:** Updated filter parameters object (sort priority, walking radius km, open-now boolean, min match percentage).
- **Needs:** None.
- **Open issue:** None.

---

### S21 [J19] Store Inventory & Price Breakdown Modal
- **What it is:** A detailed single-store inventory breakdown modal showing aisle locations, stock availability, and partner rebates for an individual merchant.
- **Why it exists:** Allows shoppers to verify exactly where items are located inside a supermarket before walking there.
- **Why the user comes here:** The user tapped "Inspect Availability" or a store card on S04 [J17] to investigate a specific store's shelves.
- **What the user does here:** Reviews aisle coordinates for each item, checks instant partner discounts, calls the store, or selects this store to start routing.
- **What the user gets:** Granular reassurance of item locations and net payable amount at the POS counter.
- **What is on it:** Sheet handle, Header ("Store Inventory & Price" title + close `✕`), Store credentials (Verified Partner badge, Live Stock indicator, "Shwapno Express", Dhanmondi 27, 420m away, Open till 11:00 PM), Stock Match dial ("100% READY • 4 of 4 Items Found"), Section heading ("ITEM BREAKDOWN (4 ITEMS) • Tap item to locate"), Item rows: Miniket Rice 5kg (Aisle 3, ৳410), Teer Soybean Oil 2L (Aisle 5, ৳375), Farm Fresh Eggs 12pcs (Dairy Rack B, ৳175), Dettol Antiseptic 100ml (Health Hub, ৳180), **Hero Element: Price Breakdown Container (Estimated Subtotal ৳1,140, Partner Instant Rebate -৳45, Final Payable at POS counter ৳1,095)**, Store amenities chips (Fast Checkout, bKash QR, Rickshaw Park), **Primary Action CTA ("Select This Store & Route ➔")**, Secondary button ("Call Store Clerk").
- **Special rules:** Subtotal subtraction calculates net payable at checkout (`৳1,140 - ৳45 = ৳1,095`).
- **Comes from:** S04 [J17] Nearby Stores Matching, via store card or "Inspect Availability ➔" [ON SCREEN].
- **Goes to:**
  - Close `✕` > S04 [J17] Nearby Stores Matching (dismiss) [ON SCREEN]
  - Primary CTA "Select This Store & Route ➔" > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - "Call Store Clerk" button > Native Tel (call dialog) [ON SCREEN]
- **Data it passes on:** Target `store_id` (`shwapno_01`), aisle coordinates, agreed POS payable total.
- **Needs:** None.
- **Open issue:** None.

---

### S05 [J20] Multi Store Route Planner
- **What it is:** A multi-stop itinerary planner that sequences stops across multiple retail stores to minimize walking distance and optimize savings.
- **Why it exists:** Helps users fulfill 100% of their shopping list when no single store has everything, without unnecessary walking in Dhaka traffic.
- **Why the user comes here:** User chose to split their shopping trip between multiple nearby stores (e.g., grocery store + pharmacy).
- **What the user does here:** Reviews the waypoint timeline, checks estimated time and savings, reviews walking legs between stores, and accepts the route.
- **What the user gets:** An optimized, step-by-step route schedule covering all items across multiple stops.
- **What is on it:** Top bar (Back arrow `<` + "Multi Store Route Planner" + avatar), Status pill ("AI OPTIMIZED ROUTE • 100% COMPLETE"), Headline ("2 Stops • 680m Total Walking" + subtext "Dhanmondi sector split curated for zero missed items & best price"), 3-Metric Stat cards (Est. Time 18m, Total Est ৳1,095, Saves ৳45), Route timeline progress line ("Start → Stop 1 Al-Madina 210m → Stop 2 Lazz Pharma 470m → Done"), Strategy advisory box ("Why this routing split? Guarantees lowest walking trajectory..."), **Hero Element: Stop 1 Card: Al-Madina General Store (Storefront photo, 210m away, 3 items: Miniket Rice ৳405, Teer Oil ৳370, Farm Fresh Eggs ৳170, Subtotal ৳945)**, Walking transition banner ("4-min walk (470m) • Via Satmasjid Road" + chevron), Stop 2 Card: Lazz Pharma Dhanmondi (Counter photo, 1 item: Dettol Antiseptic 100ml ৳150, Subtotal ৳150), Alternative Optimization Plans selector ("Least Walking (Recommended)" [selected], "Single Store Only (Shwapno)", "Lowest Total Price"), Sticky bottom CTA bar ("Consolidated Total ৳1,095 • 4 of 4 items matched" + Primary CTA "Accept Route & Start List Direction ➔").
- **Special rules:** Highlights net savings compared to single-store markups ("Saves ৳45"). Calculates combined walking distance (680m).
- **Comes from:** S04 [J17] Nearby Stores Matching, via "View Multi-Store Plan ➔" or "Proceed ➔" [ON SCREEN].
- **Goes to:**
  - Back arrow `<` > S04 [J17] Nearby Stores Matching (full screen) [ON SCREEN]
  - Walking transition banner > S24 [J21] Transit Mode & Rickshaw Fare Modal (sheet) [INFERRED: opens transit modal for that leg]
  - Alternative Plans selector > S25 [J22] Route Reorder & Optimization Modal (sheet) [INFERRED: opens route reordering modal]
  - Primary CTA "Accept Route & Start List Direction ➔" > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
- **Data it passes on:** Full routing itinerary payload (ordered stops, item allocations per stop, transit mode).
- **Needs:** Real photos (Al-Madina storefront, Lazz Pharma counter).
- **Open issue:** None.

---

### S24 [J21] Transit Mode & Rickshaw Fare Modal
- **What it is:** A transit strategy decision sheet evaluating Walking vs. Rickshaw travel times, weather advisories, and standard negotiated rickshaw fares.
- **Why it exists:** Solves the common Dhaka dilemma: deciding whether to walk with heavy groceries or take a rickshaw when rain or long distances make walking difficult.
- **Why the user comes here:** The user tapped the walking transition banner between stops on the Multi Store Route Planner (S05 [J20]).
- **What the user does here:** Checks weather and payload weight advisories, compares calorie burn vs. time savings, selects a transit mode, and launches navigation.
- **What the user gets:** A confirmed transit strategy with fixed fare benchmarks applied to their turn-by-turn navigation.
- **What is on it:** Sheet handle, Header ("Transit Mode & Rickshaw Fare" title + close `✕`), Route Waypoint timeline (House 42 Origin → Al-Madina +210m → Lazz Pharma +470m), Weather & Load Advisory card ("Light rain expected in Dhanmondi. Rickshaw recommended for 7.5 kg grocery payload across 2 stores"), Section heading ("SELECT TRANSIT STRATEGY • Real-time Traffic"), **Hero Element: Transit Strategy Selection Cards: Card 1: Walking Only (Eco badge, ৳0 Free, Time 18 mins, Distance 680m, Burn 54 kcal, Footpath accessibility 85% Clear); Card 2: Rickshaw Assisted (Suggested badge, ৳30 [was ৳40 standard], checked radio, Time 7 mins, Trajectory 1.1 km, 100% Hooded canopy, Stand 30m away)**, **Primary Action CTA ("Confirm Transit Plan & Start Navigation ➔")**, Secondary button ("Keep Default Walking").
- **Special rules:** Compares calorie burn (54 kcal) against time saved (11 mins). Displays negotiated bargain-free standard rickshaw fares.
- **Comes from:** S05 [J20] Multi Store Route Planner, via walking transition banner [INFERRED: opens transit modal for route leg].
- **Goes to:**
  - Close `✕` > S05 [J20] Multi Store Route Planner (dismiss) [ON SCREEN]
  - Strategy card > S24 [J21] (stays on screen, selects transit mode) [ON SCREEN]
  - Primary CTA "Confirm Transit Plan..." > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - Secondary button "Keep Default Walking" > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
- **Data it passes on:** Selected transit mode (Walking vs. Rickshaw), fare estimate (৳30), travel duration.
- **Needs:** None.
- **Open issue:** None.

---

### S25 [J22] Route Reorder & Optimization Modal
- **What it is:** A route sequencing modal allowing shoppers to switch optimization algorithms (Least Walking, Single Store, Lowest Price) and manually re-order stops.
- **Why it exists:** Gives users control over their shopping schedule when closing hours, budget constraints, or personal preferences require a different stop order.
- **Why the user comes here:** The user tapped the alternative plans selector on S05 [J20] to adjust stop order or change route goals.
- **What the user does here:** Inspects mini-map route preview, evaluates store schedule warnings, picks an algorithm, and updates the itinerary.
- **What the user gets:** A newly sequenced store itinerary updated on the Multi Store Route Planner.
- **What is on it:** Sheet handle, Header ("Route Reorder & Optimization" title + close `✕`), Telemetry status ("Dhanmondi Cluster • 98% Optimal • 3 waypoints"), Mini-Map container ("680m Total Span • Est: 14 min" with recenter control), Store Schedule Advisory card ("Closing Soon: Lazz Pharma closes in 45 min. Priority ordering applied..."), Section label ("1. OPTIMIZATION STRATEGY • Select One"), **Hero Element: Strategy Selection Cards: "Least Walking (Fastest)" (SELECTED badge, 680m, 14 min, 100% items found)**, "Single Store Only (Shwapno)" (850m, 5 min, 1 missing item [Dettol]), "Lowest Total Price" (1.2 km, 23 min, Save ৳75 [৳1,060 Total]), Section label ("2. REORDER STOPS • Drag or tap arrows"), **Primary Action CTA ("Update Route Plan ➔")**, Secondary button ("Cancel").
- **Special rules:** Automatically prioritizes stores with imminent closing times (e.g. Lazz Pharma closing in 45 min) to prevent checkout lockout.
- **Comes from:** S05 [J20] Multi Store Route Planner, via alternative plans selector [INFERRED: opens route reordering modal].
- **Goes to:**
  - Close `✕` / "Cancel" > S05 [J20] Multi Store Route Planner (dismiss) [ON SCREEN]
  - Strategy card > S25 [J22] (stays on screen, selects strategy) [ON SCREEN]
  - Primary CTA "Update Route Plan ➔" > S05 [J20] Multi Store Route Planner (dismiss & update) [ON SCREEN]
- **Data it passes on:** Selected optimization algorithm, reordered stops array.
- **Needs:** Vector mini-map graphic (waypoint preview).
- **Open issue:** None.

---

### S06 [J23] Turn By Turn Store Navigation
- **What it is:** The live GPS turn-by-turn walking and rickshaw navigation screen guiding the shopper from their starting point to the destination store.
- **Why it exists:** Provides specialized pedestrian guidance through Dhanmondi residential lanes, alleys, and rickshaw corridors.
- **Why the user comes here:** The user accepted a route and is physically walking or riding to their first shopping stop.
- **What the user does here:** Follows route directions, monitors distance and remaining items, reports road obstacles, and confirms arrival at the store counter.
- **What the user gets:** Real-time navigation telemetry and a seamless transition to the store checklist upon arrival.
- **What is on it:** Top bar (Back arrow `<` + "Store Navigation" + avatar), Top status chip ("GPS Live Signal • Walking • Dhaleshwari Route"), Turn guidance banner ("Turn right in 210m • 3m" with yellow turn arrow icon), **Hero Element: Interactive Vector Map Viewport (Dark/light road grid, blue live location pulse, dashed cyan route polyline, store pin with stock match preview "Al-Madina • 210m", map controls: recenter, audio, layers)**, Active Stop Bottom Drawer: Stop badge ("STOP 1 OF 2 • Open Now" + "Closes 11:30 PM"), Store title ("Al-Madina General Store", House 14, Road 27), Phone icon button, Progress bar ("0 of 4 items gathered • 0% Ready"), Item checklist preview chips ("Miniket Rice", "Teer Oil", "Brown Eggs", "Salt"), Next stop preview teaser ("Next: Lazz Pharma"), **Primary Action CTA ("Arrived at Store — Open Checklist ➔")**, Secondary button row ("Skip Stop", "Report Obstacle"), Footer telemetry bar ("Live Pathfinding • 4.2 km/h • 210m remaining").
- **Special rules:** Proximity geofence (<20m from store counter) automatically triggers S27 [J25] arrival token modal.
- **Comes from:** S04 [J17] Nearby Stores Matching, via "Start Route ➔" [ON SCREEN]; S05 [J20] Multi Store Route Planner, via "Accept Route..." [ON SCREEN]; S10 [J13] Interactive Local Map, via "Get Direction" [MAP]; S21 [J19] Store Inventory & Price Breakdown Modal, via "Select This Store & Route" [MAP].
- **Goes to:**
  - Back arrow `<` > S05 [J20] Multi Store Route Planner (full screen) [ON SCREEN]
  - "Report Obstacle" button > S26 [J24] Navigation Reroute & Incident Report Modal (sheet) [ON SCREEN]
  - Primary CTA "Arrived at Store — Open Checklist ➔" > S07 [J26] In Store Collection Checklist (full screen) [ON SCREEN]
  - Proximity threshold (<20m) > S27 [J25] Store Arrival & Pickup Code Modal (sheet) [MAP]
  - Phone icon > Native Tel (call dialog) [ON SCREEN]
  - "Skip Stop" > S06 [J23] (stays on screen, recalculates to Stop 2) [ON SCREEN]
- **Data it passes on:** Active stop ID (`stop_1`), store metadata, allocated checklist items.
- **Needs:** Vector map graphic (roads, live location dot, polyline, pins).
- **Open issue:** None.

---

### S26 [J24] Navigation Reroute & Incident Report Modal
- **What it is:** A real-time detour selection modal that presents pedestrian shortcuts around active road excavations, waterlogging, or rickshaw gridlock.
- **Why it exists:** Solves active navigation breakdowns caused by unpredictable Dhaka street conditions and civic utility work.
- **Why the user comes here:** The user tapped "Report Obstacle" on S06 [J23], or the app detected a severe walking slowdown ahead.
- **What the user does here:** Reviews the obstruction alert, evaluates detour options (shortcut alley vs. continuing current path), and applies the reroute.
- **What the user gets:** An updated turn-by-turn navigation path that avoids the obstacle and saves time.
- **What is on it:** Sheet handle, Header ("Navigation Reroute & Incident Report" title + close `✕`), Telemetry status ("Dhanmondi Sector 4A • Live Reroute Updated 10s ago"), Obstruction Alert banner ("Satmasjid Road Section 4A — Road Digging & Rickshaw Jam Detected", 95m ahead, Suggested Path: Lane 9/A Clean), Section label ("SELECT DETOUR ROUTE • Auto-reroute in 18s"), **Hero Element: Detour Option Cards: "Alleyway 9/A Bypass" (OPTIMAL • -4 MIN badge, 3 min [saves 4 mins], 180m shorter, tags: Well-lit Street, Pedestrian Lane, Direct Store Entry, checked radio)**, "Continue Current Path" (+6 MIN DELAY, 9 min, Heavy Rickshaw Gridlock), **Primary Action CTA ("Apply Reroute & Update Navigation ➔")**, Secondary button ("Cancel / Keep Active Path").
- **Special rules:** 18-second auto-reroute countdown applies optimal bypass if user does not intervene. Highlights pedestrian safety ("Well-lit Street").
- **Comes from:** S06 [J23] Turn By Turn Store Navigation, via "Report Obstacle" or live alert [ON SCREEN].
- **Goes to:**
  - Close `✕` / "Cancel" > S06 [J23] Turn By Turn Store Navigation (dismiss) [ON SCREEN]
  - Detour radio option > S26 [J24] (stays on screen, selects detour) [ON SCREEN]
  - Primary CTA "Apply Reroute..." > S06 [J23] Turn By Turn Store Navigation (dismiss & update) [ON SCREEN]
- **Data it passes on:** Detour waypoint coordinates, updated navigation polyline.
- **Needs:** None.
- **Open issue:** None.
