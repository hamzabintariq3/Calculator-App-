# SCREEN CONNECTION SPECIFICATION — PART 2: SCREEN CARDS (S01 to S17)

### SCREEN: S01, NeedAsk — My Lists (Landing)
- **Type:** Tab (root view; tab switch transitions)
- **Purpose:** Primary hub for viewing saved shopping lists, monitoring status, and exploring templates.
- **Comes from:** App launch [MAP], Bottom Nav "Lists" tab [ON SCREEN], S03 back/save [MAP], S08 finish [ON SCREEN].
- **Receives data:** None on first launch; updated `list_id` and array of user lists upon returning [MAP].
- **Layout, top to bottom:** Top bar ("Lists" + profile avatar), Screen title ("My lists" + "3 saved lists" + search icon), **Hero Banner ("Create a new list" with yellow card + "+" icon)**, Templates horizontal scroll, "Your lists" heading, List cards (Friday Bazar, Daily kitchen, Dhanmondi pharmacy), 4-Tab Bottom Nav.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Banner "+" / "Create a new list" | Tap | S03 | Full screen | new_list_flag | [ON SCREEN] |
| Template Card ("Weekly grocery") | Tap | S16 | Sheet | template_id: "weekly_grocery" | [ON SCREEN] |
| List Row ("Friday bazar market") | Tap | S03 | Full screen | list_id: "friday_bazar" | [ON SCREEN] |
| Top Bar Avatar | Tap | S12 | Tab/Full | user_id | [ON SCREEN] |
| Nav: Explore | Tap | S09 | Tab switch | none | [ON SCREEN] |
| Nav: Map | Tap | S10 | Tab switch | none | [ON SCREEN] |
| Nav: Profile | Tap | S12 | Tab switch | none | [ON SCREEN] |
- **States:** Default (3 lists shown). Empty state routes to S02. Loading/Error: Unclear. Offline: Cached lists accessible [MAP].
- **Rules & key copy:** Shows total count ("3 saved lists"); list cards show relative updated timestamp ("Updated yesterday, 7:40 PM"); status pills: `Active` (#FECA13), `Done` (#E0E3EA), `Draft` (#E0E3EA).
- **Shared components:** Bottom nav, Top bar, Banner card, Template card, List row, Status badge.
- **Visual needs:** None.
- **Depends on:** User list database records.
- **Open issues:** Overflow menu/card actions for S17 (Share) and S19 (Manage) are implied by list items.

---

### SCREEN: S02, NeedAsk — My Lists (Empty State)
- **Type:** Tab (root view when zero lists exist)
- **Purpose:** Onboarding screen prompting first-time users to create a list or start from a template.
- **Comes from:** App launch (zero lists) [MAP], S19 (after deleting/archiving all lists) [MAP].
- **Receives data:** Empty state flag [MAP].
- **Layout, top to bottom:** Top bar ("Lists" + profile avatar), Screen title ("My lists" + "0 saved lists"), **Hero Banner ("Create your first list" with yellow card + "+" icon)**, Templates horizontal scroll, "Your lists" section with empty state illustration ("No lists yet" + subtext), 4-Tab Bottom Nav.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Banner "+" / "Create your first list" | Tap | S03 | Full screen | new_list_flag | [ON SCREEN] |
| Template Card ("Weekly grocery") | Tap | S16 | Sheet | template_id | [ON SCREEN] |
| Bottom Nav tabs (Explore/Map/Profile) | Tap | S09/S10/S12 | Tab switch | none | [ON SCREEN] |
- **States:** Empty (default).
- **Rules & key copy:** Subtitle indicates "0 saved lists"; empty card copy: "No lists yet • Create one or start from a template".
- **Shared components:** Bottom nav, Top bar, Banner card, Template card.
- **Visual needs:** Empty state vector illustration [ON SCREEN].
- **Depends on:** DataStore list collection count = 0.
- **Open issues:** None.

---

### SCREEN: S03, NeedAsk — New List Editor
- **Type:** Full screen (opens modally over list landing; closes via back arrow)
- **Purpose:** Interface to curate shopping list items, modify quantities, review estimated prices, and initiate store matching.
- **Comes from:** S01 [ON SCREEN], S02 [ON SCREEN], S16 [MAP], S19 [MAP].
- **Receives data:** `list_id` (if editing) or empty template payload [MAP].
- **Layout, top to bottom:** Top header (Back arrow `<` + "List Editor" + avatar), List title ("Friday bazar market" + overflow icon `•••`), Quick-add input field (with search icon, placeholder, and mic icon), Item rows (Miniket rice, Rui fish, Teer oil, Eggs, Beef, Potato, Spinach, Salt), **Footer Bar ("Est. total ৳2,180 • 8 items" + primary button "Find nearby stores")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S01 | Full screen | updated_list_payload | [ON SCREEN] |
| Mic icon in search bar | Tap | S15 | Sheet | context: "add_item_voice" | [MAP] |
| Item row / chevron | Tap | S14 | Sheet | product_id, item_specs | [MAP] |
| "Find nearby stores" CTA | Tap | S04 | Full screen | items_array, est_total | [ON SCREEN] |
- **States:** Default (populated 8 items); Empty: Unclear; Offline: Local checklist edits persist [MAP].
- **Rules & key copy:** Automatic calculation of items count and estimated BDT total ("Est. total ৳2,180 • 8 items").
- **Shared components:** Top bar, Primary CTA button, Quantity indicators, Search input.
- **Visual needs:** None.
- **Depends on:** Product catalog, pricing index.
- **Open issues:** Deletion gesture (swipe to delete) is functional but lacks explicit visual cues on static card.

---

### SCREEN: S04, Nearby Stores Matching
- **Type:** Full screen (pushed from S03)
- **Purpose:** Compares nearby physical stores matching active list items and suggests optimal fulfillment routes.
- **Comes from:** S03 ("Find nearby stores") [ON SCREEN].
- **Receives data:** List items array, target quantities, user geolocation anchor [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "Nearby Stores Matching" + avatar), List context chip ("Weekly Grocery Refill • 4 items • Dhanmondi"), Summary header ("4 of 4 Items Found • 3 stores matched" + filter icon), Filter chips ("All Stores (3)", "100% Match (1)", "Cheapest Total"), **Hero Store Card: Shwapno Express (100% in stock, ৳1,140, aisle breakdown, "Start Route", "Store Details")**, Smart Split Planner banner ("Save ৳85 or walk 180m less?"), Other matches list (Al-Madina, Meena Bazar), Sticky footer ("Proceed ➔").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S03 | Full screen | none | [ON SCREEN] |
| Filter icon | Tap | S20 | Sheet | current_filters | [ON SCREEN] |
| "Start Route ➔" (Shwapno) | Tap | S06 | Full screen | store_id: "shwapno_01" | [ON SCREEN] |
| "Store Details" (Shwapno) | Tap | S11 | Full screen | store_id: "shwapno_01" | [ON SCREEN] |
| "View Multi-Store Plan ➔" | Tap | S05 | Full screen | split_plan_id | [ON SCREEN] |
| "Inspect Availability" (Al-Madina)| Tap | S21 | Sheet | store_id: "al_madina_01" | [ON SCREEN] |
| "Proceed ➔" (Bottom CTA) | Tap | S05 | Full screen | best_route_id | [ON SCREEN] |
- **States:** Default (3 stores matched); Out-of-stock items highlighted in red (e.g. "Dettol Antiseptic Out of Stock"); Zero-match: Unclear.
- **Rules & key copy:** Matches calculated as `X of Y items` (e.g., "4 of 4 Items Found", "3/4 Items (75%)"); pricing tags show estimated total vs subtotal.
- **Shared components:** Top bar, Store card, Smart Split banner, Filter chips, Primary CTA.
- **Visual needs:** Real photo (store storefront thumbnail).
- **Depends on:** Store catalog inventory feeds, GPS distance calculation.
- **Open issues:** Tapping Al-Madina row directly vs tapping "Inspect Availability" must be unified.

---

### SCREEN: S05, Multi Store Route Planner
- **Type:** Full screen (pushed from S04)
- **Purpose:** Breaks down a multi-stop shopping route across multiple stores to minimize walking distance and optimize savings.
- **Comes from:** S04 ("View Multi-Store Plan" or "Proceed") [ON SCREEN].
- **Receives data:** Multi-store routing itinerary, allocated item breakdown, estimated savings [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "Multi Store Route Planner" + avatar), Route status pill ("AI OPTIMIZED ROUTE • 100% COMPLETE"), Headline summary ("2 Stops • 680m Total Walking"), Metric cards (Est. Time 18m, Total Est ৳1,095, Saves ৳45), Route timeline progress line, "Why this routing split?" callout, **Stop 1 Card: Al-Madina General Store (store photo, 3 items, subtotal ৳945)**, Walking transition banner ("4-min walk (470m)"), **Stop 2 Card: Lazz Pharma (store photo, 1 item, subtotal ৳150)**, Alternative Optimization Plans selector, Sticky bottom CTA ("Accept Route & Start List Direction ➔").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S04 | Full screen | none | [ON SCREEN] |
| Walking transition banner | Tap | S24 | Sheet | route_legs | [INFERRED: provides transit selection] |
| Alternative Plans ("Single Store") | Tap | S25 | Sheet | current_plan_id | [INFERRED: allows route reordering] |
| "Accept Route & Start List Direction" | Tap | S06 | Full screen | route_itinerary_payload | [ON SCREEN] |
- **States:** Default (2 stops active).
- **Rules & key copy:** Highlights route savings ("Saves ৳45"); step-by-step waypoint progression ("Start → Stop 1 → Stop 2 → Done").
- **Shared components:** Top bar, Route timeline, Store stop cards, Metric stat boxes, Primary CTA.
- **Visual needs:** Real photos (Al-Madina storefront, Lazz Pharma counter).
- **Depends on:** Multi-store inventory optimization engine.
- **Open issues:** None.

---

### SCREEN: S06, Turn By Turn Store Navigation
- **Type:** Full screen (pushed from S04 or S05)
- **Purpose:** Pedestrian and rickshaw turn-by-turn guidance navigating the shopper to their active store stop.
- **Comes from:** S04 ("Start Route") [ON SCREEN], S05 ("Accept Route") [ON SCREEN], S10 ("Get Direction") [MAP], S21 ("Select This Store & Route") [MAP].
- **Receives data:** Active stop waypoint coordinates, walking path polyline, target store details [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "Store Navigation" + avatar), GPS status chip ("GPS Live Signal • Walking"), **Turn Guidance Banner ("Turn right in 210m • 3m" with yellow turn icon)**, Interactive Map Viewport (road layout, blue live location pulse, dashed route line, store pin), Active Stop Bottom Drawer: Stop badge ("STOP 1 OF 2 • Open Now"), Store name ("Al-Madina General Store"), Phone icon, Progress bar ("0 of 4 items gathered"), Item checklist preview chips, Next stop preview teaser, **Primary Action CTA ("Arrived at Store — Open Checklist ➔")**, Secondary buttons ("Skip Stop", "Report Obstacle"), Footer telemetry bar ("Live Pathfinding • 4.2 km/h • 210m remaining").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S05 | Full screen | none | [ON SCREEN] |
| "Report Obstacle" | Tap | S26 | Sheet | obstacle_loc | [ON SCREEN] |
| "Arrived at Store — Open Checklist" | Tap | S07 | Full screen | stop_id: "stop_1" | [ON SCREEN] |
| Proximity trigger (<20m) | Auto | S27 | Sheet | arrival_token | [MAP] |
| Phone icon | Tap | Native Tel | Dialog | store_phone | [ON SCREEN] |
- **States:** Navigating (default); Rerouting: Handled via S26.
- **Rules & key copy:** Real-time distance update ("210m remaining"); arrival detection threshold is 20 meters.
- **Shared components:** Top bar, Turn banner, Map canvas, Store drawer, Primary CTA.
- **Visual needs:** Vector map graphic (roads, waypoints, polyline).
- **Depends on:** Device GPS telemetry, routing engine.
- **Open issues:** None.

---

### SCREEN: S07, In Store Collection Checklist
- **Type:** Full screen (opened from S06 upon arrival)
- **Purpose:** Shelf companion checklist allowing shoppers to mark collected items, scan barcodes, handle shelf substitutions, and complete store stops.
- **Comes from:** S06 ("Arrived at Store — Open Checklist") [ON SCREEN], S27 ("Dismiss & Enter Store Checklist") [MAP].
- **Receives data:** Active stop item manifest, aisle positions, agreed baseline prices [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "In Store Collection Checklist" + avatar), Connectivity status chips ("Synced with Cart • Live Route Active"), Store header banner ("IN-STORE MODE • STOP 1 OF 2", Al-Madina, Aisle 3, clerk status, barcode icon), Progress bar ("Progress: 2 of 4 gathered • 50%"), Section heading ("Picks in this Store • 4 items listed"), Checklist item cards: Collected items (Miniket Rice, Teer Oil with green check), Active pick item (Farm Fresh Eggs with yellow indicator, "Mark Done", "Need Alternate?", substitution warning banner), Uncollected item (Salt 1kg), Spontaneous Quick-Add impulse row (Aarong Milk, Pran Toast with "+" icon), Next stop preview card (Lazz Pharma 470m), **Sticky bottom action bar (Subtotal ৳775, "Scan" button, Primary CTA "Complete Stop 1 & Go to Stop 2 ➔")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S06 | Full screen | none | [ON SCREEN] |
| "Mark Done" button | Tap | Stays | State update | item_id: collected | [ON SCREEN] |
| "Need Alternate?" / Alert banner | Tap | S29 | Sheet | product_id: "eggs_01" | [ON SCREEN] |
| "Scan" button | Tap | S28 | Sheet | scan_mode: "shelf" | [ON SCREEN] |
| Quick-Add "+" icon (Aarong Milk) | Tap | S31 | Sheet | quick_pick_id | [ON SCREEN] |
| "Complete Stop 1 & Go to Stop 2" | Tap | S06/S08 | Full screen | stop_1_completed | [ON SCREEN] |
- **States:** Default (in-progress 50%); Offline variant available (shows cached offline banner).
- **Rules & key copy:** Progress dynamically increments (`2 of 4 gathered 50%`); basket subtotal recalculates instantly upon check/swap. When all stops are completed, CTA label changes to "Complete Stop 2 & Checkout" and leads to S08.
- **Shared components:** Top bar, Checklist item cards, Progress bar, Quick-Add row, Sticky action bar.
- **Visual needs:** None.
- **Depends on:** Active checklist state.
- **Open issues:** None.

---

### SCREEN: S08, Shopping Trip Completed & Receipt
- **Type:** Full screen (opened from S07 after final stop)
- **Purpose:** Post-shopping audit summary displaying blockchain-verified receipt ledger, expense metrics, reward points, and store rating.
- **Comes from:** S07 (final stop completion) [ON SCREEN].
- **Receives data:** Full trip receipt payload, transaction hash, items gathered count, final spend, XP points [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "Trip Receipt & Summary" + avatar), Completion header badge ("Completed • 32 mins (-14m avg)"), Title ("Trip Completed! All 2 Stops Finished"), Metric summary cards (Gathered 4/4, Spent ৳1,095 [Saved ৳45], Earned +60 XP), Level reward banner ("140 pts to Dhaka Pro Shopper"), Blockchain Verified receipt ledger (#NA-8842-DHN, Block #488,102, Al-Madina subtotal ৳945, Lazz Pharma subtotal ৳150, Grand Total ৳1,095, SHA-256 barcode container), Store rating callout ("Rate Al-Madina General Store +10 PTS" with 5 stars and tag chips), Primary CTA ("Download Digital Receipt PDF"), Secondary button row ("Share Split Request", "Archive Trip"), Sticky footer ("Proceed to My Lists ➔").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | S07 | Full screen | none | [ON SCREEN] |
| "Download Digital Receipt PDF" | Tap | S33 | Sheet | receipt_id | [INFERRED: opens export/audit] |
| "Share Split Request" | Tap | S33 | Sheet | receipt_id, total | [ON SCREEN] |
| Rating stars / feedback card | Tap | S32 | Sheet | store_id, receipt_no | [ON SCREEN] |
| "Archive Trip" / "Proceed to My Lists"| Tap | S01 | Full screen | none | [ON SCREEN] |
- **States:** Completed (default).
- **Rules & key copy:** Immutable transaction record tagged `#NA-8842-DHN`; SHA-256 verification hash shown; displays speed XP bonus ("+15 Speed XP").
- **Shared components:** Top bar, Metric cards, Receipt ledger, Star rating row, Primary CTA.
- **Visual needs:** Barcode graphic [ON SCREEN].
- **Depends on:** Completed trip data from S07.
- **Open issues:** None.

---

### SCREEN: S09, Search and Discovery Hub
- **Type:** Tab (root view; tab switch transitions)
- **Purpose:** Multi-modal discovery engine enabling search by text, voice, visual lens, or barcode across Dhanmondi products and stores.
- **Comes from:** Bottom Nav "Explore" tab [ON SCREEN].
- **Receives data:** None (default state) or updated location radius from S23 [MAP].
- **Layout, top to bottom:** Top bar ("Explore" title, notification bell, avatar), Location context pill ("Dhanmondi, 2.0 km" with dropdown arrow), Section title ("Search & explore • Find products and stores near you"), Search input bar (magnifying glass, "Search 24,000+ local products", mic icon), Search mode toggles (Text, Voice AI, Lens, Barcode), Recent search pills ("Miniket Rice 5kg ↗", "Napa Extra ↗"), **Live Radar Promo Banner ("Active neighborhood radar • 45 Dhanmondi stores live", "View Radar ➔")**, Explore Categories grid (Groceries, Pharmacy, Fresh Bazar, Electronics, Street Hawkers, Baby Care), Trending nearby list (Eggs, Teer Oil, Paracetamol), 4-Tab Bottom Nav.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Location context pill | Tap | S23 | Sheet | current_radius: 2.0 | [ON SCREEN] |
| Voice search toggle | Tap | S15 | Sheet | mode: "voice_search" | [ON SCREEN] |
| Barcode search toggle | Tap | S28 | Sheet | mode: "barcode_search" | [ON SCREEN] |
| "View Radar ➔" banner | Tap | S10 | Tab switch | none | [ON SCREEN] |
| Category Card ("Groceries") | Tap | S10/S11 | Full/Tab | category_id: "groceries"| [ON SCREEN] |
| Trending item "+" icon (Eggs) | Tap | S13 | Sheet | product_id: "eggs_01" | [ON SCREEN] |
| Bottom Nav tabs | Tap | S10/S01/S12 | Tab switch | none | [ON SCREEN] |
- **States:** Default (active hub); Search typing state: Unclear.
- **Rules & key copy:** Search bar placeholder specifies indexed volume ("24,000+ local products"); trending items show live price and store availability count.
- **Shared components:** Bottom nav, Top bar, Search field, Category tiles, Promo banner.
- **Visual needs:** None.
- **Depends on:** Product index, merchant database.
- **Open issues:** "Lens" visual photo search mode currently has no dedicated screen.

---

### SCREEN: S10, Interactive Local Map
- **Type:** Tab (root view; tab switch transitions)
- **Purpose:** Geospatial map displaying local retail clusters, verified store pins, operating hours, and discovery radius filtering.
- **Comes from:** Bottom Nav "Map" tab [ON SCREEN], S09 ("View Radar") [ON SCREEN].
- **Receives data:** Geolocation coordinates, active radius, category filter [MAP].
- **Layout, top to bottom:** Top bar (Location label "Interactive Local Map", search icon, avatar), Search/filter header (Search input with clear `✕` and mic icon), Radius selector bar ("Radius: 1.5 km", presets 500m, 1km, 1.5km), Map floating controls (Layers, Saved, Recenter), **Interactive Map Canvas (street grid, current location dot, store pins: Al-Madina, Lazz Pharma, Prince Bazar)**, Bottom Store Drawer: Store title ("Al-Madina General Store", 4.8 stars, verified badge), Operating status ("Open Now • Closes 11:00 PM", 210m walk), Match callout ("High stock match for your Friday bazar..."), Drawer Action Buttons ("View Profile", "Get Direction"), "Other Stores in Satmasjid Hub" carousel, 4-Tab Bottom Nav.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Radius control pill ("1.5 km") | Tap | S23 | Sheet | radius: 1.5 | [ON SCREEN] |
| Store pin / drawer card | Tap | S22 | Sheet | store_id: "al_madina" | [INFERRED: opens quick peek] |
| "View Profile" button | Tap | S11 | Full screen | store_id: "al_madina" | [ON SCREEN] |
| "Get Direction" button | Tap | S06 | Full screen | store_id: "al_madina" | [ON SCREEN] |
| Bottom Nav tabs | Tap | S09/S01/S12 | Tab switch | none | [ON SCREEN] |
- **States:** Default (Satmasjid hub active); Pin selected state (drawer populated).
- **Rules & key copy:** Store pin shows stock availability preview badge ("4/5 in stock • 210m"); drawer highlights verified partner badge.
- **Shared components:** Bottom nav, Top bar, Map canvas, Store drawer, Radius pills.
- **Visual needs:** Interactive vector map graphic [ON SCREEN].
- **Depends on:** Mapbox/Google Maps API and merchant location coordinates.
- **Open issues:** None.

---

### SCREEN: S11, Shop and Listing Details Page
- **Type:** Full screen (opened from S04, S09, S10)
- **Purpose:** Comprehensive store profile displaying audited amenities, operational hours, live stock catalog, and pre-order capabilities.
- **Comes from:** S04 ("Store Details") [ON SCREEN], S09 [MAP], S10 ("View Profile") [ON SCREEN].
- **Receives data:** `store_id`, store profile metadata, catalog inventory array [MAP].
- **Layout, top to bottom:** Top bar (Back `<` + "Shop And Listing Details" + share icon + avatar), Hero image container (Store facade & aisles + views badge "12.4k Views"), Store credentials (Verified NeedAsk Partner, "Al-Madina General Store & Groceries", "Open Now 8:00 AM – 11:30 PM", Peak Fresh Time, Address, 210m badge), Quick action buttons ("Favorite", "Suggest Edit", "Claim Biz"), Mini branch map card ("Satmasjid Branch • Zone 4A • Open Directions ➔"), Navigation tabs ("Overview", "Inventory (42)", "Operational Hours"), Verified Amenities grid (Bike/Rickshaw parking, bKash/Nagad, AC, CCTV), **"In-Stock at This Store" catalog rows (Miniket Rice, Teer Oil, Eggs with "+ Add" buttons)**, Customer review card (4.8 stars), **Sticky Bottom Bar ("Call Store", Primary CTA "Pre-Order Pickup")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Back arrow `<` | Tap | Caller (S04/S10) | Full screen | none | [ON SCREEN] |
| Share icon | Tap | S17 | Sheet | store_url | [ON SCREEN] |
| "+ Add" button (Miniket Rice) | Tap | S13 | Sheet | product_id: "rice_01" | [ON SCREEN] |
| "Call Store" button | Tap | Native Tel | Dialog | phone_number | [ON SCREEN] |
| "Pre-Order Pickup" CTA | Tap | S27 | Sheet | store_id: pre-order | [ON SCREEN] |
- **States:** Default (Overview tab active); Inventory tab: Shows 42 items.
- **Rules & key copy:** Inventory shows stock availability and fixed prices ("MRP Fixed", "42 bags left"); highlights verified partner tenure ("Serving Dhanmondi Since 2011").
- **Shared components:** Top bar, Amenity chips, Inventory rows, Primary CTA, Tab bar.
- **Visual needs:** Real photo (store facade and aisles), mini vector map.
- **Depends on:** Store catalog database.
- **Open issues:** None.

---

### SCREEN: S12, User Profile and Finders NeedAsk ID
- **Type:** Tab (root view; tab switch transitions; also accessed from top bar avatar)
- **Purpose:** User account hub managing finder identity, loyalty tier, Master Pass QR, settings vault, and customer preferences.
- **Comes from:** Bottom Nav "Profile" tab [ON SCREEN], Top bar avatar on any screen [ON SCREEN].
- **Receives data:** User profile credentials, loyalty XP, tier ranking [MAP].
- **Layout, top to bottom:** Top bar ("Finders Profile & Id", search icon, bell icon, avatar), User profile card (Avatar photo, name "Hamza Bin Tariq", Verified Finder badge, ID chip "NEEDASK-DH-8921" with copy icon), Master Finder tier progress bar ("Tier 4 • 12,450 / 50k pts" + Next Unlock teaser), **Dynamic Master Pass Card (Header with auto-refresh timer, optical QR code with finger scan icon, "Share My Finder QR" button)**, Metric stat boxes (42 Lists, ৳1,840 Saved, 18 Reviews), Badges & Honors horizontal row, Vault & Preferences menu rows (Saved Delivery Locations, Digital Receipts & Warranty Vault, Linked Payment Methods, Notification Alerts, App Language switcher, Help/FAQ), Logout button, Build version footer, 4-Tab Bottom Nav.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| "Share My Finder QR" / Master Pass | Tap | S34 | Full modal | auth_token | [ON SCREEN] |
| "Digital Receipts & Warranty Vault" | Tap | S33 | Sheet | user_id | [ON SCREEN] |
| "Notification & Price Drop Alerts" | Tap | S18 | Sheet | user_id | [ON SCREEN] |
| Language toggle ("EN / বাংলা") | Tap | Stays | State update | lang_preference | [ON SCREEN] |
| Bottom Nav tabs | Tap | S09/S10/S01 | Tab switch | none | [ON SCREEN] |
- **States:** Default (authenticated Tier 4 user).
- **Rules & key copy:** Master QR pass refreshes every 5 minutes; displays verified finder badge; displays points toward next rank ("Next Unlock: Free Priority Pickup & 5% Flash Bazar Rebate").
- **Shared components:** Bottom nav, Top bar, Profile card, Master QR card, Menu rows.
- **Visual needs:** User headshot photo [ON SCREEN], QR graphic [ON SCREEN].
- **Depends on:** User account service, loyalty database.
- **Open issues:** None.

---

### SCREEN: S13, Add to List — Quick Select Modal
- **Type:** Bottom sheet (opens over S09 or S11; dismisses via `✕` or backdrop)
- **Purpose:** Quick-select sheet to route an individual discovered product into a specific saved shopping list.
- **Comes from:** S09 (trending item "+") [ON SCREEN], S11 (inventory item "+ Add") [ON SCREEN].
- **Receives data:** Selected `product_id`, item title, price, packaging thumbnail [MAP].
- **Layout, top to bottom:** Sheet drag handle, Header ("Add to List" + `✕` close button), Target product preview card (Thumbnail, title "Farm Fresh Brown Eggs", Verified tag, price "৳170", pack info), Section heading ("AVAILABLE LISTS"), List radio selection rows: **Active List ("Weekly Grocery Bazar", 4 items, ৳1,095, checked radio)**, "Monthly Pantry Refill" (12 items), "Daily Kitchen Refill" (Completed tag), "Party & BBQ Night" (Draft tag), **Primary CTA button ("Add to 'Weekly Grocery Bazar'")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| List radio option | Tap | Stays | State update | selected_list_id | [ON SCREEN] |
| "Add to 'Weekly Grocery...'" CTA | Tap | Closes sheet | Dismiss | target_list_id, product_id | [ON SCREEN] |
- **States:** Default (first active list selected).
- **Rules & key copy:** Single-select radio group; button label updates dynamically with the name of the selected list.
- **Shared components:** Bottom sheet chrome, Radio row, Primary CTA.
- **Visual needs:** Product thumbnail photo [ON SCREEN].
- **Depends on:** User's active list collection.
- **Open issues:** None.

---

### SCREEN: S14, Item Customization and Special Note
- **Type:** Bottom sheet (opens from S03 item tap; dismisses via `✕` or "Save")
- **Purpose:** Granular configuration sheet for grocery specifications: grain grade, packaging standards, and custom Bengali shopkeeper notes.
- **Comes from:** S03 (tap item row / details) [MAP].
- **Receives data:** `product_id`, default quantity, unit [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Miniket rice" + `✕` close), Quantity control card (Slider + `-` / `+` steppers + "5 kg" label), Quality & Packaging matrix buttons: Grade pills ("Standard", "Premium" [selected]), Packaging pills ("Loose", "Packed" [selected]), Photo sample container ("Photo: Miniket rice 5 kg pack"), Special note input box (Placeholder: "Add note for shopkeeper (e.g. extra clean, fresh batch)"), **Primary Action CTA ("Save item")**, Secondary button ("Remove item").
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | S03 | Dismiss | none | [ON SCREEN] |
| Quality/Packaging pills | Tap | Stays | State update | grade, packaging | [ON SCREEN] |
| Steppers / Slider | Slide/Tap | Stays | State update | quantity: 5 kg | [ON SCREEN] |
| "Save item" CTA | Tap | S03 | Dismiss | updated_item_specs | [ON SCREEN] |
| "Remove item" button | Tap | S03 | Dismiss | action: "delete_item" | [ON SCREEN] |
- **States:** Default (populated specs); Removing item triggers removal in S03.
- **Rules & key copy:** Real-time quantity recalculation; note field supports custom Bengali instructions for local shopkeeper.
- **Shared components:** Bottom sheet chrome, Stepper, Pill selectors, Primary CTA.
- **Visual needs:** Neutral photo placeholder block.
- **Depends on:** S03 item context.
- **Open issues:** Header title drift from earlier iteration resolved to "Miniket rice".

---

### SCREEN: S15, Smart Voice & Quick-Add Modal
- **Type:** Bottom sheet / Dialog (opened from S03 or S09; dismisses via `✕` or Add)
- **Purpose:** Speech-to-text bilingual ingestion interface that parses natural Bengali/English grocery requests into structured list items.
- **Comes from:** S03 (search mic icon) [MAP], S09 (Voice AI button) [ON SCREEN].
- **Receives data:** Calling context (`list_id` or global search) [MAP].
- **Layout, top to bottom:** Sheet handle, Top bar (`✕` close), Mode toggle tabs ("Voice Input" [active] / "Barcode Scanner"), Visual audio waveform container, Language indicator ("LISTENING IN BENGALI & ENGLISH"), Live speech transcription box (`"Miniket chal 5 kg aar Teer tel 2 litre..."`), Animated Microphone recording button ("Tap to Pause"), Detected entity stream cards: Item 1: Miniket Rice (Confirmed tag, ৳405), Item 2: Teer Soybean Oil (Confirmed tag, ৳370), Batch estimated total box (৳775), **Primary Action CTA ("Add 2 Items to List")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes modal | Dismiss | none | [ON SCREEN] |
| Mic toggle button | Tap | Stays | State update | recording_state | [ON SCREEN] |
| "Add 2 Items to List" CTA | Tap | S03 | Dismiss | parsed_items_array | [ON SCREEN] |
| "Barcode Scanner" tab | Tap | S28 | Sheet | switch_mode | [MAP] |
- **States:** Listening/Recording (active); Paused: mic icon toggles.
- **Rules & key copy:** Natural language parser extracts product entity, unit quantity, and calculates estimated baseline pricing.
- **Shared components:** Bottom sheet chrome, Audio waveform, Primary CTA.
- **Visual needs:** Audio waveform graphic [ON SCREEN].
- **Depends on:** Speech recognition service, SKU entity extraction model.
- **Open issues:** Canvas instance S59 requires header alignment review.

---

### SCREEN: S16, Mega List Template Customizer
- **Type:** Bottom sheet (opened from S01 or S02; dismisses via `✕` or Import)
- **Purpose:** Template inspection modal allowing shoppers to review pre-curated grocery bundles, toggle item selections, and import them in bulk.
- **Comes from:** S01 (Template card) [ON SCREEN], S02 (Template card) [ON SCREEN].
- **Receives data:** `template_id` ("weekly_grocery") [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("Weekly grocery" + `✕` close), Badge ("16 items • NeedAsk Official"), Summary bar: Estimated total ("Est. total ৳3,450"), "Select all 16" toggle switch, Template item checklist: Miniket rice (5 kg, ৳405, yellow check), Teer soybean oil (2 L, ৳370), Farm fresh brown eggs (12 pcs, ৳170), Aarong fresh milk (1 L, ৳95), Masoor dal (1 kg, ৳145), Red onion (2 kg, ৳160), Potato (2 kg, ৳110), Radhuni turmeric powder (200g, ৳120), Scroll expander ("Scroll for 8 more items..."), **Primary CTA button ("Use these 14 items ➔")**.
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Select all 16" toggle | Tap | Stays | State update | toggle_all_checks | [ON SCREEN] |
| Item checkbox | Tap | Stays | State update | recalculates_total| [ON SCREEN] |
| "Use these 14 items ➔" CTA | Tap | S03 | Full screen | selected_template_items | [ON SCREEN] |
- **States:** Default (14 of 16 selected); All selected state.
- **Rules & key copy:** Estimated total updates dynamically based on checked items; imports chosen items directly into S03 editor.
- **Shared components:** Bottom sheet chrome, Item check rows, Toggle switch, Primary CTA.
- **Visual needs:** None.
- **Depends on:** Template catalog database.
- **Open issues:** None.

---

### SCREEN: S17, List Share & Export Sheet
- **Type:** Bottom sheet (opened from S01 or S11; dismisses via `✕` or action)
- **Purpose:** Multi-channel sharing modal offering instant P2P terminal cloning via QR, WhatsApp dispatch, collaborator pairing, and file export.
- **Comes from:** S01 (list card share) [MAP], S11 (top bar share) [ON SCREEN].
- **Receives data:** `list_id`, list title, shareable link token [MAP].
- **Layout, top to bottom:** Sheet handle, Header ("List Share & Export Sheet" + `✕` close), Sync status ("Friday Bazar Market • 7 items synced"), **Hero Terminal Clone Card: Instant Terminal Clone badge, Token pill ("TOKEN: #BZR-77"), Optical QR code container, subtext ("Display for companion phone or scanner"), Primary action button ("Scan to Clone Live List")**, Fast Dispatch row ("Share via WhatsApp • Includes parsed checklist • 7 items"), Add Collaborator input ("NeedAsk ID (@username) or phone", "Pair" button), Access Clearance toggles ("Can Edit" [active] / "View Only"), Output & Portability grid (Formatted Text [SMS], Printable PDF, JSON Payload).
- **Taps:**
| Element | Action | Goes to | Transition | Data sent | Tag |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Close `✕` | Tap | Closes sheet | Dismiss | none | [ON SCREEN] |
| "Scan to Clone Live List" | Tap | S28 | Sheet | scan_mode: "clone" | [MAP] |
| "Share via WhatsApp" row | Tap | Native App | External | formatted_checklist_text| [ON SCREEN] |
| "Pair" collaborator button | Tap | Stays | State update | collaborator_id | [ON SCREEN] |
| "Printable PDF" tile | Tap | Native Export | Download | pdf_document | [ON SCREEN] |
- **States:** Default (live broadcast active).
- **Rules & key copy:** Optical token `#BZR-77` enables immediate zero-pairing list transfer; exports uncompleted checklist rows to WhatsApp.
- **Shared components:** Bottom sheet chrome, QR container, Action pills.
- **Visual needs:** Optical QR code graphic [ON SCREEN].
- **Depends on:** Cloud sync service, share token generation.
- **Open issues:** None.
