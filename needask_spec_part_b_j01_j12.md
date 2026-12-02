# PART B. SCREEN DESCRIPTIONS (J01 TO J12)

### S02 [J01] NeedAsk — My Lists (Empty State)
- **What it is:** The first-run onboarding screen shown when a user opens the lists tab with zero saved shopping lists.
- **Why it exists:** Prevents a blank dead-end screen for new users by guiding them to create their very first list or pick an official starter template.
- **Why the user comes here:** First app launch with an empty database, or after deleting/archiving all previous lists.
- **What the user does here:** Taps the hero card to start a blank list, or taps a pre-made template card.
- **What the user gets:** A clear, welcoming entry point into the app's core feature without confusion.
- **What is on it:** Top bar ("Lists" title + avatar), Header ("My lists" + "0 saved lists"), **Hero Element: Yellow Banner Card ("Create your first list" with subtext "Start with a blank shopping checklist" + "+" icon)**, Templates horizontal carousel ("Weekly grocery", "Monthly essential"), Section heading ("Your lists"), Empty State container (Checklist vector icon + "No lists yet" + subtext), 4-Tab Bottom Nav.
- **Special rules:** Replaces S01 whenever `user_lists.length === 0`.
- **Comes from:** App launch (zero lists) [MAP]; S19 [J05] List Duplicate, Reset & Archive Modal, via archiving/deleting last list [MAP].
- **Goes to:**
  - Banner "+" / "Create your first list" > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
  - Template Card ("Weekly grocery") > S16 [J02] Mega List Template Customizer (sheet) [ON SCREEN]
  - Bottom Nav: Explore/Map/Profile > S09 [J10] / S10 [J13] / S12 [J33] (tab switch) [ON SCREEN]
- **Data it passes on:** `new_list_flag: true`.
- **Needs:** None (vector checklist icon).
- **Open issue:** None.

---

### S16 [J02] Mega List Template Customizer
- **What it is:** A template inspection and customizer modal allowing shoppers to review pre-curated grocery bundles, toggle item selections, and import them in bulk.
- **Why it exists:** Removes the mental effort of remembering 15–20 routine household bazaar items by offering expert, ready-to-use lists.
- **Why the user comes here:** The user tapped a template card (e.g., "Weekly grocery") from the empty state (S02) or main lists landing hub (S01).
- **What the user does here:** Reviews the curated items, toggles individual checkboxes or "Select all", checks the budget, and imports selected items.
- **What the user gets:** Selected template items imported directly into the List Editor (S03) as an active shopping list.
- **What is on it:** Sheet handle, Header ("Weekly grocery" title + close `✕`), Badge ("16 items • NeedAsk Official"), Summary bar: Estimated total ("Est. total ৳3,450"), "Select all 16" toggle switch, **Hero Element: Template Item Checklist: Miniket rice (5 kg, ৳405, yellow check), Teer soybean oil (2 L, ৳370), Farm fresh brown eggs (12 pcs, ৳170), Aarong fresh milk (1 L, ৳95), Masoor dal (1 kg, ৳145), Red onion (2 kg, ৳160), Potato (2 kg, ৳110), Radhuni turmeric powder (200g, ৳120)**, Scroll expander ("Scroll for 8 more items..."), **Primary CTA button ("Use these 14 items ➔")**.
- **Special rules:** Estimated total dynamically recalculates as items are checked or unchecked.
- **Comes from:** S02 [J01] NeedAsk — My Lists (Empty State), via template card [ON SCREEN]; S01 [J03] NeedAsk — My Lists (Landing), via template card [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - "Select all 16" toggle > S16 [J02] (stays on screen, state update) [ON SCREEN]
  - Item checkbox > S16 [J02] (stays on screen, recalculates total) [ON SCREEN]
  - Primary CTA "Use these 14 items ➔" > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
- **Data it passes on:** Pre-curated template items array, quantities, calculated budget total.
- **Needs:** None.
- **Open issue:** None.

---

### S01 [J03] NeedAsk — My Lists (Landing)
- **What it is:** The primary home tab for the user's shopping lists. It displays all active, completed, and draft lists alongside curated starter templates.
- **Why it exists:** Solves the disorganization of handwritten bazaar notes by providing a single place to track recurring household shopping lists and templates.
- **Why the user comes here:** The user opens the app to check what groceries are needed, review past bazaar runs, or start a new shopping trip.
- **What the user does here:** Taps the primary banner to start a new list, taps an existing list to edit/shop, or browses pre-curated template packs.
- **What the user gets:** Immediate visibility over list statuses and quick entry into list curation.
- **What is on it:** Top bar ("Lists" title + avatar), Header ("My lists" + "3 saved lists" count + search icon), **Hero Element: Yellow Banner Card ("Create a new list" with "+" circle button)**, Templates horizontal carousel ("Weekly grocery", "Monthly essential"), Section heading ("Your lists"), List rows ("Friday bazar market" [Active, 8 items], "Daily kitchen refill" [Done], "Dhanmondi pharmacy run" [Draft]), 4-Tab Bottom Nav.
- **Special rules:** Status pill colors: `Active` (#FECA13 yellow), `Done` (#E0E3EA grey), `Draft` (#E0E3EA grey). If list count is 0, system displays S02 instead.
- **Comes from:** S03 [J07] NeedAsk — New List Editor, via back arrow `<` [ON SCREEN]; S08 [J30] Shopping Trip Completed & Receipt, via "Archive Trip" or "Proceed" [ON SCREEN]; S09 [J10], S10 [J13], S12 [J33], via Bottom Nav "Lists" tab [ON SCREEN]; App Launch [MAP].
- **Goes to:**
  - Yellow Banner "+" / "Create a new list" > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
  - Template Card ("Weekly grocery") > S16 [J02] Mega List Template Customizer (sheet) [ON SCREEN]
  - Saved List Row ("Friday bazar market") > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
  - Top Bar Avatar > S12 [J33] User Profile and Finders NeedAsk ID (tab/full) [ON SCREEN]
  - Nav: Explore > S09 [J10] Search and Discovery Hub (tab switch) [ON SCREEN]
  - Nav: Map > S10 [J13] Interactive Local Map (tab switch) [ON SCREEN]
  - Nav: Profile > S12 [J33] User Profile and Finders NeedAsk ID (tab switch) [ON SCREEN]
  - List Row Options (implied) > S17 [J06] List Share & Export Sheet or S19 [J05] List Duplicate, Reset & Archive Modal (sheet) [MAP]
- **Data it passes on:** `list_id`, title, active status metadata.
- **Needs:** None.
- **Open issue:** None.

---

### S18 [J04] List Reminder & Geofence Alarm Modal
- **What it is:** A smart scheduling and proximity alarm configuration sheet to schedule target shopping days, morning alarms, family WhatsApp notifications, and arrival geofencing.
- **Why it exists:** Ensures busy shoppers remember to visit the bazaar on peak fresh days and automatically alerts family members upon arrival.
- **Why the user comes here:** The user wants to set an alarm for Friday morning bazaar or configure geofenced proximity reminders around Dhanmondi market.
- **What the user does here:** Selects target bazaar day, adjusts morning notification time steppers, toggles weekly repeat and WhatsApp sync, and saves.
- **What the user gets:** Active schedule reminder and GPS geofence monitoring tied to the shopping list.
- **What is on it:** Sheet handle, Header ("Smart Bazar Reminder" title + close `✕`), List summary card ("Weekly Grocery Bazar", #BD-704, ৳1,095, 4 items), Tab switcher ("1. Time & Schedule" [active], "2. Proximity Geofence"), Target Bazar Day pills ("Today", "Friday Bazar (Recommended / Peak Fresh)" [selected], "Saturday"), **Hero Element: Alarm Notification Time Card ("08:30 AM", "Morning fresh bazar batch" + `-` / `+` steppers)**, Repeat Weekly Alert toggle switch, Family Alert Sync via WhatsApp toggle switch ("Auto-ping spouse when you arrive at Bazar"), Alert Ring Mode pill selector ("Sound + Vibe" [selected], "Silent Push"), **Primary Action CTA ("Save Smart Reminder")**, Secondary button ("Turn Off Alert").
- **Special rules:** Friday flagged as "Peak Fresh" time for local wet markets. WhatsApp sync triggers automated dispatch upon GPS geofence confirmation.
- **Comes from:** S01 [J03] NeedAsk — My Lists (Landing), via reminder icon on list card [MAP]; S12 [J33] User Profile and Finders NeedAsk ID, via notification settings [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Day selector pill ("Friday") > S18 [J04] (stays on screen, state update) [ON SCREEN]
  - Time steppers (`-`, `+`) > S18 [J04] (stays on screen, state update) [ON SCREEN]
  - Primary CTA "Save Smart Reminder" > S01 [J03] or S12 [J33] (dismiss & save) [ON SCREEN]
  - Secondary button "Turn Off Alert" > S01 [J03] or S12 [J33] (dismiss & disable) [ON SCREEN]
- **Data it passes on:** Reminder configuration object (target day, alert time, geofence coordinates, WhatsApp sync boolean).
- **Needs:** None.
- **Open issue:** None.

---

### S19 [J05] List Duplicate, Reset & Archive Modal
- **What it is:** A list maintenance modal handling routine lifecycle actions: duplicating a list for fresh bazaar runs, merging lists, clearing completed checkmarks, or archiving.
- **Why it exists:** Saves users from rebuilding recurring weekly grocery lists from scratch every week.
- **Why the user comes here:** The user tapped the overflow menu on a saved list card in S01 to maintain, re-order, or clean up an older list.
- **What the user does here:** Selects one of four maintenance actions and executes the command.
- **What the user gets:** A fresh duplicate list, a cleared checklist, or an archived document.
- **What is on it:** Sheet handle, Header ("List Duplicate, Reset & Archive" title + close `✕`), Context card ("Weekly Grocery Bazar", ID: #WZ-841, 4 SKUs, "Active" tag, last shopped Al-Madina), Section label ("Select Routine Action • Choose 1 of 4"), **Hero Element: Action Radio Rows: "Duplicate & Re-order Entire List" (Recommended badge, checked radio, subtext "Re-opens all 4 items into a fresh instance with live index-adjusted market prices...")**, "Merge with Another List", "Clear Completed Checklist Ticks", "Archive List", **Primary Action CTA ("Execute: Duplicate & Re-order")**, Secondary button ("Cancel").
- **Special rules:** Duplicating fetches fresh live index prices for the new instance while preserving the item quantities.
- **Comes from:** S01 [J03] NeedAsk — My Lists (Landing), via list card overflow action [MAP].
- **Goes to:**
  - Close `✕` / "Cancel" > S01 [J03] NeedAsk — My Lists (Landing) (dismiss) [ON SCREEN]
  - Action radio row > S19 [J05] (stays on screen, selects action) [ON SCREEN]
  - Primary CTA "Execute: Duplicate & Re-order" > S03 [J07] NeedAsk — New List Editor (full screen) [ON SCREEN]
- **Data it passes on:** Action directive type, target `list_id`, duplicated list payload.
- **Needs:** None.
- **Open issue:** None.

---

### S17 [J06] List Share & Export Sheet
- **What it is:** A multi-channel list sharing and export modal offering instant peer-to-peer terminal cloning via QR, WhatsApp checklist dispatch, and file exports.
- **Why it exists:** Enables family members, spouses, or roommates to share and delegate shopping lists without manual re-typing.
- **Why the user comes here:** The user wants to send their grocery list to a spouse via WhatsApp or display a QR code for a companion's phone to clone.
- **What the user does here:** Displays the live clone QR, shares formatted checklist to WhatsApp, adds a collaborator by ID, or exports a PDF.
- **What the user gets:** Shared or exported list manifest across external channels or companion devices.
- **What is on it:** Sheet handle, Header ("List Share & Export Sheet" title + close `✕`), Sync status ("Friday Bazar Market • 7 items synced"), **Hero Element: Instant Terminal Clone Card (Token pill "TOKEN: #BZR-77", optical QR code container, subtext "Display for companion phone or scanner. Instantly syncs quantities...", Primary button "Scan to Clone Live List")**, Fast Dispatch row ("Share via WhatsApp • Includes parsed checklist • 7 items" + arrow), Add Collaborator field (Input "NeedAsk ID (@username) or phone", "Pair" button), Access clearance pills ("Can Edit" [active], "View Only"), Output & Portability grid (Formatted Text [SMS], Printable PDF, JSON Payload).
- **Special rules:** Token `#BZR-77` enables immediate device-to-device pairing. Formatted text export structures uncompleted checklist items for WhatsApp.
- **Comes from:** S01 [J03] NeedAsk — My Lists (Landing), via list card share action [MAP]; S11 [J15] Shop and Listing Details Page, via top bar share icon [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - "Scan to Clone Live List" > S28 [J27] In-Store Barcode & Price Scanner Modal (sheet) [MAP]
  - "Share via WhatsApp" row > Native WhatsApp (external intent) [ON SCREEN]
  - "Pair" collaborator button > S17 [J06] (stays on screen, state update) [ON SCREEN]
  - "Printable PDF" tile > Native Export (PDF download) [ON SCREEN]
- **Data it passes on:** `list_token` (`#BZR-77`), share URL, parsed checklist text.
- **Needs:** Optical QR code graphic [ON SCREEN].
- **Open issue:** None.

---

### S03 [J07] NeedAsk — New List Editor
- **What it is:** The core list-building workspace where users curate grocery and medicine items, adjust quantities, review estimated prices, and trigger store discovery.
- **Why it exists:** Eliminates uncertainty about what is being bought, how much it will cost, and whether nearby shops have it.
- **Why the user comes here:** Creating a new list from scratch, editing an existing list, or reviewing imported template items.
- **What the user does here:** Types in search bar or uses voice to add items, adjusts item quantity steppers, taps an item for quality specs, and taps the primary CTA to find matching stores.
- **What the user gets:** A finalized shopping manifest with calculated BDT total and item count, ready for physical store matching.
- **What is on it:** Top header (Back arrow `<` + "List Editor" title + avatar), List title ("Friday bazar market" + overflow icon `•••`), Quick-add search input bar (magnifying glass, placeholder "Add item (e.g. Rui fish, rice)", mic icon), Item rows (Miniket rice 5kg ৳405, Rui fish 1.5kg ৳525, Teer oil 2L ৳370, Eggs 12pcs ৳170, Beef 1kg ৳750, Potato 2kg ৳110, Spinach 2 bunches ৳60, Salt 1kg ৳42), **Hero Element: Sticky Footer Action Bar ("Est. total ৳2,180 • 8 items" + Primary CTA "Find nearby stores")**.
- **Special rules:** Running tally dynamically updates BDT estimated total and item count. Fixed-price government MRP items display fixed tags.
- **Comes from:** S01 [J03] NeedAsk — My Lists (Landing), via banner or list card [ON SCREEN]; S02 [J01] NeedAsk — My Lists (Empty State), via banner [ON SCREEN]; S16 [J02] Mega List Template Customizer, via import CTA [ON SCREEN]; S19 [J05] List Duplicate, Reset & Archive Modal, via duplicate CTA [ON SCREEN].
- **Goes to:**
  - Back arrow `<` > S01 [J03] NeedAsk — My Lists (Landing) (full screen) [ON SCREEN]
  - Mic icon in search bar > S15 [J09] Smart Voice & Quick-Add Modal (sheet) [MAP]
  - Item row / chevron ("Miniket rice") > S14 [J08] Item Customization and Special Note (sheet) [MAP]
  - Primary CTA "Find nearby stores" > S04 [J17] Nearby Stores Matching (full screen) [ON SCREEN]
  - Quantity steppers / delete > S03 [J07] (stays on screen, state update) [MAP]
- **Data it passes on:** Complete items manifest array, quantities, custom quality specs, estimated total BDT.
- **Needs:** None.
- **Open issue:** Documented from agreed specification.

---

### S14 [J08] Item Customization and Special Note
- **What it is:** A detailed configuration modal for a specific grocery item to define grain quality, packaging preferences, and custom Bengali shopkeeper instructions.
- **Why it exists:** Addresses Dhaka-specific retail realities where items like rice have multiple grades (Standard, Premium) and custom shopkeeper requests are common.
- **Why the user comes here:** The user tapped an item row or pencil icon in the List Editor (S03) to configure exact specifications.
- **What the user does here:** Adjusts quantity via slider and steppers, selects grain grade and packaging, types a shopkeeper note, and saves.
- **What the user gets:** Updated item specifications saved directly into the active list.
- **What is on it:** Sheet handle, Header ("Miniket rice" title + close `✕`), Quantity control card (Slider + `-` / `+` steppers + "5 kg" label), **Hero Element: Quality & Packaging Matrix Buttons: Grade pills ("Standard", "Premium" [selected]), Packaging pills ("Loose", "Packed" [selected])**, Photo sample box ("Photo: Miniket rice 5 kg pack"), Special note input box (Placeholder "Add note for shopkeeper (e.g. extra clean, fresh batch)"), **Primary Action CTA ("Save item")**, Secondary button ("Remove item").
- **Special rules:** Real-time quantity recalculation. The note field supports Bengali text for local counter dispatchers.
- **Comes from:** S03 [J07] NeedAsk — New List Editor, via item card tap or details chevron [MAP].
- **Goes to:**
  - Close `✕` > S03 [J07] NeedAsk — New List Editor (dismiss) [ON SCREEN]
  - Quality / Packaging pills > S14 [J08] (stays on screen, state update) [ON SCREEN]
  - Primary CTA "Save item" > S03 [J07] NeedAsk — New List Editor (dismiss & save) [ON SCREEN]
  - Secondary button "Remove item" > S03 [J07] NeedAsk — New List Editor (dismiss & delete) [ON SCREEN]
- **Data it passes on:** Updated item specs (quantity, quality grade, packaging type, shopkeeper note string).
- **Needs:** Neutral photo sample placeholder block.
- **Open issue:** None.

---

### S15 [J09] Smart Voice & Quick-Add Modal
- **What it is:** A speech-to-text bilingual audio ingestion interface that parses natural spoken Bengali and English grocery requests into structured list items.
- **Why it exists:** Solves typing friction for users in busy environments or those who prefer speaking natural bazaar lists in Bengali.
- **Why the user comes here:** The user tapped the mic icon in Search (S09) or List Editor (S03) to speak their grocery needs.
- **What the user does here:** Speaks items aloud, watches the live waveform and transcription, pauses/resumes recording, and confirms adding parsed items.
- **What the user gets:** Spoken items parsed into structured SKUs with quantities and prices, ready to insert into their list.
- **What is on it:** Sheet handle, Header ("Smart Voice & Quick-Add" title + close `✕`), Mode toggle tabs ("Voice Input" [active], "Barcode Scanner"), Visual audio waveform container, Language indicator ("LISTENING IN BENGALI & ENGLISH"), Live speech transcription box (`"Miniket chal 5 kg aar Teer tel 2 litre..."`), Animated Microphone recording button ("Tap to Pause"), **Hero Element: Detected Entity Stream Cards (Item 1: Miniket Rice, Confirmed tag, ৳405; Item 2: Teer Soybean Oil, Confirmed tag, ৳370)**, Batch estimated total box ("Batch Estimated Total ৳775 BDT"), **Primary Action CTA ("Add 2 Items to List")**.
- **Special rules:** Natural language entity extractor isolates product name, numeric quantity, unit (kg, L), and matches against Dhanmondi baseline prices.
- **Comes from:** S03 [J07] NeedAsk — New List Editor, via search bar mic icon [MAP]; S09 [J10] Search and Discovery Hub, via "Voice AI" button [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Mic button > S15 [J09] (stays on screen, toggles recording state) [ON SCREEN]
  - Primary CTA "Add 2 Items to List" > S03 [J07] NeedAsk — New List Editor (dismiss & inject SKUs) [ON SCREEN]
  - "Barcode Scanner" tab > S28 [J27] In-Store Barcode & Price Scanner Modal (sheet) [MAP]
- **Data it passes on:** Parsed SKUs array, quantities, batch estimated total BDT.
- **Needs:** Audio waveform graphic [ON SCREEN].
- **Open issue:** None.

---

### S09 [J10] Search and Discovery Hub
- **What it is:** The multi-modal search and local discovery root tab where users find products, shops, street hawkers, and trending items across Dhanmondi.
- **Why it exists:** Gives shoppers one unified search engine to discover local offline inventory before stepping outside.
- **Why the user comes here:** The user wants to search for a specific product, browse local categories, scan a barcode, or see what is trending nearby.
- **What the user does here:** Toggles search modes (Text, Voice AI, Lens, Barcode), explores category tiles, adjusts search radius, and taps trending products.
- **What the user gets:** Search results, quick-add shortcuts to lists, or direct transitions to the interactive map.
- **What is on it:** Top bar ("Explore" title, notification bell, avatar), Location context pill ("Dhanmondi, 2.0 km" with dropdown arrow), Title ("Search & explore • Find products and stores near you"), Search input bar (magnifying glass, placeholder "Search 24,000+ local products", mic icon), Search mode pill buttons (Text [active], Voice AI, Lens, Barcode), Recent search chips ("Miniket Rice 5kg ↗", "Napa Extra ↗", "Dettol 100ml ↗"), **Hero Element: Active Neighborhood Radar Banner (Yellow card, "Active neighborhood radar • 45 Dhanmondi stores live with real-time stock" + button "View Radar ➔")**, Explore Categories grid (Groceries & Pantry [19 shops], Pharmacy & First Aid [8 verified], Fresh Bazar & Fish [14 stalls], Electronics & Parts [7 stores], Street Hawkers [11 nearby], Baby Care & Diapers [5 shops]), Trending nearby list (Farm Fresh Eggs ৳170, Teer Oil ৳370, Paracetamol ৳35 with "+" add buttons), 4-Tab Bottom Nav.
- **Special rules:** Search bar volume index reflects verified local catalog (`24,000+ local products`).
- **Comes from:** Bottom Nav "Explore" tab on S01 [J03], S02 [J01], S10 [J13], S12 [J33] [ON SCREEN].
- **Goes to:**
  - Location context pill ("Dhanmondi, 2.0 km") > S23 [J11] Search Radius & Location Selector Modal (sheet) [ON SCREEN]
  - Search mode button: Voice AI > S15 [J09] Smart Voice & Quick-Add Modal (sheet) [ON SCREEN]
  - Search mode button: Barcode > S28 [J27] In-Store Barcode & Price Scanner Modal (sheet) [ON SCREEN]
  - "View Radar ➔" banner > S10 [J13] Interactive Local Map (tab switch) [ON SCREEN]
  - Category card ("Groceries & Pantry") > S10 [J13] Interactive Local Map or S11 [J15] Shop Details [ON SCREEN]
  - Trending item "+" button ("Eggs") > S13 [J12] Add to List — Quick Select Modal (sheet) [ON SCREEN]
  - Bottom Nav tabs: Map/Lists/Profile > S10 [J13] / S01 [J03] / S12 [J33] (tab switch) [ON SCREEN]
- **Data it passes on:** Query keywords, selected category ID, search radius value (2.0 km).
- **Needs:** None.
- **Open issue:** "Lens" visual photo search mode currently has no dedicated screen.

---

### S23 [J11] Search Radius & Location Selector Modal
- **What it is:** A spatial configuration modal to adjust discovery radius boundaries and switch anchor location hubs between Home, Work, and commercial centers.
- **Why it exists:** Allows shoppers to recalibrate local store recommendations depending on whether they are shopping near home, office, or transit stops.
- **Why the user comes here:** The user tapped the location context pill in Search (S09) or the radius selector on Map (S10).
- **What the user does here:** Checks live GPS accuracy, slides the radius control, selects a saved hub radio card, or adds a custom map pin.
- **What the user gets:** Recalibrated search radius and anchor coordinates for all local store and product feeds.
- **What is on it:** Sheet handle, Header ("Discovery Radius & Location" title + close `✕`), Subtitle ("Set GPS anchor and store coverage"), Live GPS Status card (Active dot, ±4m accuracy, "Dhanmondi, Sector 27", coordinates, refresh icon), Discovery Radius slider (0.5 km to 5.0 km, "1.5 km" selected), Coverage callout box ("Covers Satmasjid Rd & Dhanmondi 27 • ~45 stores indexed • 8 min avg walk"), Section heading ("SAVED LOCATION HUBS (3 OF 5) • Manage"), **Hero Element: Saved Hub Radio Cards: "Home" (House 42, Road 27, checked radio)**, "Work / Tech Lab", "Shimanto Square Hub", Add custom pin button ("+ Add custom pin on map"), **Primary Action CTA ("Confirm Location & Radius ➔")**, Sync footnote ("Syncs automatically with store catalog feed").
- **Special rules:** Slider dynamically updates indexed store coverage metrics (e.g. `~45 stores indexed • 8 min avg walk`).
- **Comes from:** S09 [J10] Search and Discovery Hub, via location pill [ON SCREEN]; S10 [J13] Interactive Local Map, via radius pill [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Radius slider > S23 [J11] (stays on screen, state update) [ON SCREEN]
  - Saved Hub radio row > S23 [J11] (stays on screen, selects hub) [ON SCREEN]
  - Primary CTA "Confirm Location & Radius ➔" > Caller screen (S09 [J10] or S10 [J13]) (dismiss & update) [ON SCREEN]
- **Data it passes on:** Selected GPS anchor point, discovery radius in kilometers.
- **Needs:** None.
- **Open issue:** None.

---

### S13 [J12] Add to List — Quick Select Modal
- **What it is:** A targeted bottom sheet allowing shoppers to route an individual discovered product into one of their saved shopping lists.
- **Why it exists:** Makes it effortless to save products found while browsing search or store profiles into specific active lists without navigating away.
- **Why the user comes here:** The user tapped the "+" or "Add" button on a product card in Search (S09) or Store Details (S11).
- **What the user does here:** Selects the target list from a radio list (e.g., Weekly Grocery Bazar) and confirms addition.
- **What the user gets:** The product is appended to the chosen shopping list, and the sheet closes.
- **What is on it:** Sheet drag handle, Header ("Add to List" + close `✕`), Subtitle ("Select destination for Farm Fresh..."), Target product preview card (Thumbnail photo, title "Farm Fresh Brown Eggs", Verified tag, pack info "Pack of 12 pcs", price "৳170"), Section heading ("AVAILABLE LISTS"), **Hero Element: List Selection Radio Rows: "Weekly Grocery Bazar" (Active badge, 4 items • Dhanmondi stores matched, Est. total ৳1,095, checked radio)**, "Monthly Pantry Refill" (Planned for Friday • 12 items), "Daily Kitchen Refill" (Completed tag • 4 items), "Party & BBQ Night" (Draft tag • 6 items), **Primary CTA button ("Add to 'Weekly Grocery Bazar'")**.
- **Special rules:** Single-select radio group. The primary CTA button label dynamically updates with the name of the selected list.
- **Comes from:** S09 [J10] Search and Discovery Hub, via trending item "+" button [ON SCREEN]; S11 [J15] Shop and Listing Details Page, via catalog item "+ Add" button [ON SCREEN].
- **Goes to:**
  - Close `✕` / backdrop > Caller screen (S09 or S11) (dismiss) [ON SCREEN]
  - List radio row > S13 [J12] (stays on screen, selects radio) [ON SCREEN]
  - Primary CTA "Add to 'Weekly Grocery Bazar'" > Caller screen (S09/S11) or S03 [J07] (dismiss & append) [ON SCREEN]
- **Data it passes on:** Selected `product_id`, unit price, and target `list_id`.
- **Needs:** Product thumbnail photo placeholder.
- **Open issue:** None.
