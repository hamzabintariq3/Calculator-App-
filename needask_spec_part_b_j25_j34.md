# PART B. SCREEN DESCRIPTIONS (J25 TO J34)

### S27 [J25] Store Arrival & Pickup Code Modal
- **What it is:** A counter arrival verification modal displaying a large optical pickup token, barcode, and pre-pack batch manifest for express clerk collection.
- **Why it exists:** Speeds up counter transactions by allowing the shopkeeper to identify pre-packed orders from across the counter without spoken misunderstanding.
- **Why the user comes here:** The user arrived within 20m of the store (GPS proximity trigger) or tapped "Pre-Order Pickup" on a store profile.
- **What the user does here:** Presents the large token `#ND-782` or barcode to the shopkeeper, inspects the pre-pack checklist, and enters the store checklist.
- **What the user gets:** Counter verification of the order and immediate entry into the in-store collection workflow.
- **What is on it:** Sheet handle, Proximity header ("PROXIMITY TRIGGER ACTIVE • Within 18m of counter • GPS Confirmed"), Title ("Store Arrival & Pickup Code" + close `✕`), Store context (Icon, "Al-Madina General Store", Counter 02, Ready badge), **Hero Element: Token Card (Yellow fill, "PRESENT TO COUNTER CLERK", Tap to Enlarge button, large bold token "#ND-782", express pickup queue tag)**, Optical Barcode container (POS Slot #04, 1D Barcode, QR Code, High Contrast toggle), Pre-pack Batch Summary (2 of 3 Verified: Miniket Rice ৳405, Teer Oil ৳370, Farm Fresh Eggs ৳170), Clerk instruction callout ("Show this code or barcode to clerk Mohammad Rafiq..."), **Primary Action CTA ("Dismiss & Enter Store Checklist ➔")**, Secondary button ("Call Store Counter").
- **Special rules:** Large token `#ND-782` sized for readability from 2 meters across a retail counter. Optical barcode is scannable by POS readers.
- **Comes from:** S06 [J23] Turn By Turn Store Navigation, via proximity trigger (<20m) [MAP]; S11 [J15] Shop and Listing Details Page, via "Pre-Order Pickup" [ON SCREEN]; S22 [J14] Store Quick-Preview, via "Reserve & Pre-Order" [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Token card / "Tap to Enlarge" > S27 [J25] (stays on screen, enlarges barcode) [ON SCREEN]
  - Primary CTA "Dismiss & Enter Store Checklist ➔" > S07 [J26] In Store Collection Checklist (full screen) [ON SCREEN]
  - "Call Store Counter" button > Native Tel (call dialog) [ON SCREEN]
- **Data it passes on:** `pickup_pin` (`#ND-782`), optical barcode data, manifest items array.
- **Needs:** Scannable barcode and QR vector graphics [ON SCREEN].
- **Open issue:** None.

---

### S07 [J26] In Store Collection Checklist
- **What it is:** The in-store shopping companion checklist used inside the physical shop to locate items on shelves, check them off, scan barcodes, and handle substitutions.
- **Why it exists:** Prevents shoppers from forgetting items, buying the wrong brands, or overpaying at the physical retail counter.
- **Why the user comes here:** The user has arrived inside the shop and is walking down aisles or standing at the counter collecting items.
- **What the user does here:** Taps checkmarks to mark items collected, taps "Need Alternate?" if an item is missing, launches barcode scanner, quick-adds impulse items, and completes the stop.
- **What the user gets:** A verified basket with exact subtotal calculation, leading to the next store stop or checkout.
- **What is on it:** Top bar (Back arrow `<` + "In Store Collection Checklist" + avatar), Status chips ("Synced with Cart • Live Route Active"), Store header banner ("IN-STORE MODE • STOP 1 OF 2", "Al-Madina General Store", Aisle 3, clerk ready badge, barcode icon), Progress bar ("Progress: 2 of 4 gathered • 50%"), Section heading ("Picks in this Store • 4 items listed"), Checklist item cards: Collected items (Miniket Rice 5kg ৳405, Teer Oil 2L ৳370 with green checks), **Hero Element: Active Pick Item Card (Farm Fresh Brown Eggs 12pcs ৳170, yellow indicator, buttons "Mark Done" and "Need Alternate?", substitution alert banner "Missing Farm Fresh Eggs? Ask shopkeeper for Aarong Dairy...")**, Uncollected item (Salt 1kg ৳42), Spontaneous Quick-Add impulse row ("Aarong Milk 1L ৳90", "Pran Toast ৳55" with "+" icons), Next stop preview card ("Lazz Pharma (Stop 2) • 470m • 3 min walk"), Sticky bottom action bar ("Stop 1 Subtotal (2 items collected): ৳775", "Scan" button, Primary CTA "Complete Stop 1 & Go to Stop 2 ➔").
- **Special rules:** Progress percentage and subtotal dynamically update upon checking/swapping items. When on the final stop, CTA label updates to "Complete Stop 2 & Checkout" and leads to S08 [J30].
- **Comes from:** S06 [J23] Turn By Turn Store Navigation, via "Arrived at Store — Open Checklist" [ON SCREEN]; S27 [J25] Store Arrival & Pickup Code Modal, via "Dismiss & Enter Store Checklist" [MAP].
- **Goes to:**
  - Back arrow `<` > S06 [J23] Turn By Turn Store Navigation (full screen) [ON SCREEN]
  - "Mark Done" button > S07 [J26] (stays on screen, updates state to collected) [ON SCREEN]
  - "Need Alternate?" / substitution banner > S29 [J28] In-Store Shelf Substitution Modal (sheet) [ON SCREEN]
  - "Scan" button > S28 [J27] In-Store Barcode & Price Scanner Modal (sheet) [ON SCREEN]
  - Quick-Add "+" button ("Aarong Milk") > S31 [J29] In-Store Spontaneous Item Quick-Add Modal (sheet) [ON SCREEN]
  - Primary CTA "Complete Stop 1 & Go to Stop 2 ➔" > S06 [J23] (for stop 2) or S08 [J30] (final stop checkout) [ON SCREEN]
- **Data it passes on:** Collected SKUs array, swapped items payload, basket final total (৳775 / ৳1,095).
- **Needs:** None.
- **Open issue:** An offline variant screen exists on canvas (`S07: In Store Collection Checklist (Offline Mode)`).

---

### S28 [J27] In-Store Barcode & Price Scanner Modal
- **What it is:** An optical camera viewfinder modal that scans shelf UPC tags to verify shelf prices against agreed app pricing and mark items collected.
- **Why it exists:** Protects shoppers against overpricing at the physical shelf and verifies that the correct product variant is being picked up.
- **Why the user comes here:** The user tapped "Scan" on S07 [J26] to check an item's barcode or tapped "Barcode" mode in Search (S09 [J10]).
- **What the user does here:** Points the camera at a product barcode or shelf price tag, checks price variance, and marks the item as collected.
- **What the user gets:** Optical confirmation of price accuracy (0% variance verified) and automatic checkoff in their shopping list.
- **What is on it:** Sheet handle, Header ("Sensors Active • 60 FPS", "Barcode & Price Scanner" title + close `✕`), Camera Viewfinder viewport (`#2D3136` dark container, HD Cam toggle, flash icon, audio toggle, yellow targeting brackets, illuminated barcode graphic, "Barcode Locked • Synced with Shelf Price" pill), Subtext ("Point camera at product barcode or shelf price-tag"), **Hero Element: Scan Confirmation Card (Price & Brand Match Confirmed badge, Aisle 04 Bay B, Teer Soybean Oil 2L photo, UPC: 894110023412, Metric blocks: Shelf Price ৳370, List Agreed ৳370 [0% Variance], Required Qty 1 Bottle)**, Manual entry accordion ("Cannot scan? Type barcode manually"), **Primary Action CTA ("Mark as Collected in Checklist ✓")**, Secondary button ("Scan Another Item").
- **Special rules:** Validates 0% variance between store shelf tag and app agreement (৳370). Flashlight toggle enables scanning in dimly lit market corners.
- **Comes from:** S07 [J26] In Store Collection Checklist, via "Scan" button [ON SCREEN]; S09 [J10] Search and Discovery Hub, via "Barcode" mode [ON SCREEN]; S15 / S17 / S31 [MAP].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Primary CTA "Mark as Collected in Checklist ✓" > S07 [J26] In Store Collection Checklist (dismiss & check item) [ON SCREEN]
  - Secondary button "Scan Another Item" > S28 [J27] (stays on screen, resets viewfinder) [ON SCREEN]
  - Flashlight icon > S28 [J27] (stays on screen, toggles torch) [ON SCREEN]
- **Data it passes on:** Scanned UPC code, confirmed unit price, item collected boolean.
- **Needs:** Product thumbnail photo, barcode reticle graphic [ON SCREEN].
- **Open issue:** None.

---

### S29 [J28] In-Store Shelf Substitution Modal
- **What it is:** An in-store shelf replacement assistant that recommends certified alternative brands when a planned grocery item is confirmed empty on the shelf.
- **Why it exists:** Prevents a failed shopping trip when an everyday item like eggs is out of stock by suggesting identical items available in the same aisle.
- **Why the user comes here:** The user found an empty shelf spot in the store and tapped "Need Alternate?" on S07 [J26].
- **What the user does here:** Evaluates replacement options by price difference (+৳5 / -৳5) and shelf bay location, confirms swap, or marks item as skipped.
- **What the user gets:** An approved replacement item swapped into their active checklist with an updated running subtotal.
- **What is on it:** Sheet handle, Header ("Shelf Item Substitution" title + close `✕`), Subtitle ("Al-Madina General Store • Aisle 03"), Stock-Out Alert card ("STOCK-OUT DETECTED • 0 LEFT ON SHELF", Farm Fresh Brown Eggs 12pcs, Counter 2 Bin A, Original ৳170), **Hero Element: Replacement Options List: Option 1: Aarong Dairy Brown Eggs 12pcs (৳175, +৳5 diff, Match badge, Verified Match Rack C 8 Cartons in Bay, checked radio)**; Option 2: Kazi Farms Organic White Eggs 12pcs (৳165, -৳5 savings, Rack D); Option 3: Postpone to Next Stop (Lazz Pharma / Shwapno +0.4 km), Clerk handover note ("Counter Dispatcher: Mohammad Rafiq On Duty..."), **Primary Action CTA ("Confirm Swap in Checklist (+৳5) ➔")**, Secondary button ("Mark Item as Skipped").
- **Special rules:** Automatically calculates the price difference delta (+৳5) and updates the checklist subtotal on S07 [J26] immediately upon confirmation.
- **Comes from:** S07 [J26] In Store Collection Checklist, via "Need Alternate?" button or substitution alert banner [ON SCREEN].
- **Goes to:**
  - Close `✕` > S07 [J26] In Store Collection Checklist (dismiss) [ON SCREEN]
  - Replacement radio option > S29 [J28] (stays on screen, selects substitute) [ON SCREEN]
  - Primary CTA "Confirm Swap in Checklist (+৳5) ➔" > S07 [J26] In Store Collection Checklist (dismiss & swap) [ON SCREEN]
  - Secondary button "Mark Item as Skipped" > S07 [J26] In Store Collection Checklist (dismiss & skip) [ON SCREEN]
- **Data it passes on:** Swapped SKU payload, new unit price, price delta (+৳5).
- **Needs:** None.
- **Open issue:** None.

---

### S31 [J29] In-Store Spontaneous Item Quick-Add Modal
- **What it is:** An in-store impulse addition modal to quickly add counter snacks, checkout items, or forgotten essentials during shopping without restarting trip planning.
- **Why it exists:** Solves the real-world problem of remembering an item while standing in the physical aisle without breaking the active routing plan.
- **Why the user comes here:** The user spotted an item near the checkout counter and tapped the spontaneous quick-add row on S07 [J26].
- **What the user does here:** Taps a counter quick-pick chip, searches or scans a barcode, adjusts quantity steppers, and appends the item to the active stop.
- **What the user gets:** The spontaneous item is appended to Stop 1's checklist and subtotal without disturbing the existing route.
- **What is on it:** Sheet handle, Header ("Quick-Add Impulse Item" title + close `✕`), Subtitle ("Al-Madina General Store • Counter Line"), Search/scan bar (Input "Aarong Cow Milk 1L", clear `✕`, "Instant Scan" button), Counter Quick-Picks chips ("Aarong Cow Milk 1L (৳95)" [checked], "Pran Toast Biscuit (৳45)"), **Hero Element: Target Item Card (Product photo: Aarong Milk, Dairy Aisle, SKU #88019, Unit Rate: ৳95, Quantity steppers `-` 1 `+`, Item Total ৳95)**, Stop 1 Checklist Impact box (Current Checklist ৳775 → Adjusted Total ৳870, "+৳95 (1 item)"), **Primary Action CTA ("Add to Stop 1 Checklist • ৳870 ➔")**, Secondary button ("Cancel & Return to Checklist").
- **Special rules:** Dynamically recalculates active stop subtotal (৳775 + ৳95 = ৳870) without invalidating completed ticks or next-stop routing.
- **Comes from:** S07 [J26] In Store Collection Checklist, via impulse row or "+" button [ON SCREEN].
- **Goes to:**
  - Close `✕` / "Cancel..." > S07 [J26] In Store Collection Checklist (dismiss) [ON SCREEN]
  - Quick-Pick chip > S31 [J29] (stays on screen, selects item) [ON SCREEN]
  - Quantity steppers (`-`, `+`) > S31 [J29] (stays on screen, updates quantity) [ON SCREEN]
  - "Instant Scan" button > S28 [J27] In-Store Barcode & Price Scanner Modal (sheet) [MAP]
  - Primary CTA "Add to Stop 1 Checklist..." > S07 [J26] In Store Collection Checklist (dismiss & append) [ON SCREEN]
- **Data it passes on:** Appended impulse item SKU, unit price, quantity, updated stop subtotal.
- **Needs:** Product thumbnail photo placeholder [ON SCREEN].
- **Open issue:** None.

---

### S08 [J30] Shopping Trip Completed & Receipt
- **What it is:** The post-shopping audit screen displaying an immutable, blockchain-verified digital receipt, expenditure savings metrics, finder reward points, and store rating.
- **Why it exists:** Provides proof of purchase, verifies price guarantees against overcharging, rewards shopper loyalty, and makes expense auditing painless.
- **Why the user comes here:** The user has finished paying at the final store counter and completed their shopping itinerary.
- **What the user does here:** Audits their digital receipt, downloads tax PDF, initiates roommate bill splitting, rates the shopkeeper, and returns to lists.
- **What the user gets:** Verified tamper-proof proof of purchase, earned XP points, and an easy way to split expenses with roommates.
- **What is on it:** Top bar (Back arrow `<` + "Trip Receipt & Summary" + avatar), Completion header badge ("Completed • 32 mins (-14m avg)"), Title ("Trip Completed! All 2 Stops Finished" + subtext "Weekly Grocery & Health List • Completed today at 4:18 PM in Dhanmondi"), 3-Metric Summary cards (Gathered: 4/4, Spent: ৳1,095 [Saved ৳45 est], Earned: +60 XP [+15 XP speed bonus]), Loyalty perk banner ("NeedAsk Explorer Perk • 140 pts to Dhaka Pro Shopper"), **Hero Element: Blockchain Verified Digital Receipt Ledger (#NA-8842-DHN, Block #488,102, Stop 1 Al-Madina ৳945, Stop 2 Lazz Pharma ৳150, Grand Total ৳1,095, scannable optical barcode container)**, Store Rating card ("Rate Al-Madina General Store +10 PTS" with 5 star buttons and feedback tag pills), Primary CTA button ("Download Digital Receipt PDF"), Secondary button row ("Share Split Request", "Archive Trip"), Sticky footer ("Proceed to My Lists ➔").
- **Special rules:** Displays immutable receipt hash `#NA-8842-DHN`. Calculates speed bonus XP based on trip completion time.
- **Comes from:** S07 [J26] In Store Collection Checklist, via "Complete Stop 2 & Checkout" [ON SCREEN].
- **Goes to:**
  - Back arrow `<` > S07 [J26] In Store Collection Checklist (full screen) [ON SCREEN]
  - "Download Digital Receipt PDF" > S33 [J32] Receipt Audit & Split-Bill Modal (sheet) [INFERRED: opens export/audit]
  - "Share Split Request" > S33 [J32] Receipt Audit & Split-Bill Modal (sheet) [ON SCREEN]
  - Rating stars / feedback card > S32 [J31] Store Rating & Review Modal (sheet) [ON SCREEN]
  - "Archive Trip" / "Proceed to My Lists ➔" > S01 [J03] NeedAsk — My Lists (Landing) (full screen) [ON SCREEN]
- **Data it passes on:** Receipt number (`#NA-8842-DHN`), total spent (৳1,095), store ID, transaction verification hash.
- **Needs:** Optical barcode graphic [ON SCREEN].
- **Open issue:** None.

---

### S32 [J31] Store Rating & Review Modal
- **What it is:** A merchant feedback and review modal where shoppers rate shopkeeper service, select positive highlight tags, and upload photo proof to earn finder XP.
- **Why it exists:** Builds crowd-sourced trust for neighborhood shops, verifies accurate pricing, and rewards community contributors with loyalty XP.
- **Why the user comes here:** The user completed a shopping trip (S08 [J30]) and tapped the rating stars or feedback card.
- **What the user does here:** Selects an emoji sentiment, toggles positive highlight tags, types field notes, uploads photo proof, and submits.
- **What the user gets:** +30 Finder XP points awarded to their account and verified review published to the store's profile.
- **What is on it:** Sheet handle, Header ("Store Rating & Review Modal" title + close `✕`), Reward banner ("Help Dhanmondi shoppers discover quality picks... • +30 XP"), Store context card (Icon, "Al-Madina General Store", Receipt #DH-9042, Verified Trip badge), **Hero Element: Overall Sentiment Selector (5 emoji buttons: Poor, Fair, Okay, Good, Stellar [selected], "Exceptional 🤩" badge)**, What Stood Out? tag pills ("Fast Pre-pack" [active], "Accurate Prices" [active], "Polite Shopkeeper" [active], "Fresh Groceries", "Easy Rickshaw Parking"), Notes & Field Tips textarea (Placeholder "Share details to help other Dhanmondi Finders...", 0/280 chars), Visual Proof upload row ("Boosts trust rating", "+ Photo" button, uploaded store photo with delete `✕`, uploaded receipt photo with delete `✕`), **Primary Action CTA ("Submit Rating & Earn +30 XP")**.
- **Special rules:** Tapping sentiment and tags updates the submission payload. Awards +30 XP upon submission.
- **Comes from:** S08 [J30] Shopping Trip Completed & Receipt, via rating stars or feedback card [ON SCREEN].
- **Goes to:**
  - Close `✕` > S08 [J30] Shopping Trip Completed & Receipt (dismiss) [ON SCREEN]
  - Emoji sentiment button > S32 [J31] (stays on screen, updates sentiment) [ON SCREEN]
  - Highlight tag pill > S32 [J31] (stays on screen, toggles tag) [ON SCREEN]
  - "+ Photo" button > Device Cam (photo dialog) [ON SCREEN]
  - Photo delete `✕` > S32 [J31] (stays on screen, removes photo) [ON SCREEN]
  - Primary CTA "Submit Rating..." > S08 [J30] Shopping Trip Completed & Receipt (dismiss & submit) [ON SCREEN]
- **Data it passes on:** Rating score (1–5), sentiment tag array, uploaded photo proofs, +30 XP reward trigger.
- **Needs:** Real photo placeholders (uploaded store facade & receipt proofs).
- **Open issue:** None.

---

### S33 [J32] Receipt Audit & Split-Bill Modal
- **What it is:** A digital receipt audit and expense-splitting modal that verifies government tax e-ledgers, calculates roommate shares, and generates WhatsApp payment requests.
- **Why it exists:** Eliminates awkward manual math and friction when splitting group grocery bills among bachelor roommates or family members in Dhaka.
- **Why the user comes here:** The user tapped "Share Split Request" or "Download PDF" on S08 [J30], or opened the Receipts Vault from Profile (S12 [J33]).
- **What the user does here:** Audits the SHA-256 tax certificate, chooses a split mode (e.g. 3 people), copies the hash, and dispatches formatted payment requests to WhatsApp.
- **What the user gets:** Formatted payment request sent to roommates via WhatsApp with exact bKash/Nagad payment instructions.
- **What is on it:** Sheet handle, Header ("Receipt Audit & Split Bill Modal" title + close `✕`), Official E-Ledger Certificate card (BIN: 002941849-0101, NBR-VAL-2024, #NA-8842-DHN badge, SHA-256 Proof Hash with copy icon, "100% Tax Settled" badge), Payable Balance box (৳1,095 BDT, 8 Grocery Items • 5% VAT included), **Hero Element: Quick Split Modes Cards: "2 People" (৳547.50, 50/50); "3 People" (৳365.00, Roommates, checked radio); Custom Split Count stepper (`-` 3 `+`)**, Broadcast Message Preview box ("Hey! Total receipt from Dhanmondi Store is ৳1,095. Your share is ৳365. Please send via bKash or Nagad to 01700-112233. Verified Hash: #NA-8842"), Download action row ("Download Official Tax PDF" with arrow), **Primary Action CTA ("Share Split Request via WhatsApp ➔")**.
- **Special rules:** Immutable SHA-256 hash guarantees receipt authenticity. Broadcast preview dynamically updates per-person share calculation (`৳1,095 / 3 = ৳365.00`).
- **Comes from:** S08 [J30] Shopping Trip Completed & Receipt, via "Share Split Request" or "Download Digital Receipt PDF" [ON SCREEN]; S12 [J33] User Profile and Finders NeedAsk ID, via "Digital Receipts Vault" [ON SCREEN].
- **Goes to:**
  - Close `✕` > Caller screen (dismiss) [ON SCREEN]
  - Split Mode card ("3 People") > S33 [J32] (stays on screen, selects split) [ON SCREEN]
  - Steppers (`-`, `+`) > S33 [J32] (stays on screen, updates count) [ON SCREEN]
  - Copy hash button > Clipboard (toast notification) [ON SCREEN]
  - "Download Official Tax PDF" > Native PDF (download intent) [ON SCREEN]
  - Primary CTA "Share Split Request..." > Native WhatsApp (external intent) [ON SCREEN]
- **Data it passes on:** Receipt ledger ID (`#NA-8842-DHN`), per-person share amount (৳365.00), bKash payment phone number.
- **Needs:** None.
- **Open issue:** None.

---

### S12 [J33] User Profile and Finders NeedAsk ID
- **What it is:** The user's account and profile hub managing their finder identity, Master Finder loyalty rank, dynamic Master Pass QR, and app settings.
- **Why it exists:** Manages user identity, tracks earned shopping rewards and savings, stores receipts, and displays the in-store loyalty pass.
- **Why the user comes here:** The user wants to show their loyalty QR code at checkout, check their saved money, access receipts, or change settings.
- **What the user does here:** Taps "Share My Finder QR" to open the fullscreen pass, reviews savings metrics, navigates to receipt vaults, and toggles preferences.
- **What the user gets:** Complete profile overview, loyalty perks, and access to all account utilities.
- **What is on it:** Top bar ("Finders Profile & Id" title, search icon, bell icon, avatar), Profile identity card (Avatar photo, name "Hamza Bin Tariq", Verified Finder badge, ID chip "NEEDASK-DH-8921" with copy icon), Master Finder tier progress card ("Tier 4 • 12,450 / 50k pts" + "Next Unlock: Free Priority Pickup & 5% Flash Bazar Rebate at 20,000 pts"), **Hero Element: Dynamic Master Pass Card (Auto-refresh 5m timer pill, optical QR code with central fingerprint emblem, subtext "Show this Master QR at any partner shop...", Primary CTA "Share My Finder QR")**, 3-Stat Metric cards (Lists: 42, Saved: ৳1,840 [Bazar Deal], Reviews: 18 [Top 5%]), Badges & Honors row (Early Adopter, Review Champion), Vault & Preferences menu list (Saved Delivery & Home Locations, Digital Receipts & Warranty Vault, Linked Payment Methods, Notification & Price Drop Alerts, App Language switcher [EN/বাংলা], Help, FAQ & WhatsApp Support), Logout button ("Log Out from NeedAsk Finder Engine"), Version footer ("NeedAsk Finder Engine v2.4.1"), 4-Tab Bottom Nav.
- **Special rules:** Master QR pass refreshes every 5 minutes for fraud security.
- **Comes from:** Bottom Nav "Profile" tab on S01 [J03], S02 [J01], S09 [J10], S10 [J13] [ON SCREEN]; Top bar avatar icon on any screen [ON SCREEN].
- **Goes to:**
  - "Share My Finder QR" / Master Pass card > S34 [J34] Master QR Pass & Loyalty Modal (full modal) [ON SCREEN]
  - "Digital Receipts & Warranty Vault" row > S33 [J32] Receipt Audit & Split-Bill Modal (sheet) [ON SCREEN]
  - "Notification & Price Drop Alerts" row > S18 [J04] List Reminder & Geofence Alarm Modal (sheet) [ON SCREEN]
  - Language toggle ("EN / বাংলা") > S12 [J33] (stays on screen, state update) [ON SCREEN]
  - Bottom Nav tabs: Explore/Map/Lists > S09 [J10] / S10 [J13] / S01 [J03] (tab switch) [ON SCREEN]
- **Data it passes on:** `finder_id` (`NEEDASK-DH-8921`), loyalty tier level (Tier 4), active session token.
- **Needs:** User headshot photo placeholder, optical QR graphic [ON SCREEN].
- **Open issue:** None.

---

### S34 [J34] Master QR Pass & Loyalty Modal
- **What it is:** A fullscreen dynamic AES-256 encrypted optical pass presented to clerks at checkout for instant loyalty discounts, POS receipts, and member perks.
- **Why it exists:** Provides a frictionless, fraud-proof digital identity pass that POS barcode/QR scanners can read in half a second.
- **Why the user comes here:** The user is standing at the cashier checkout counter and tapped "Share My Finder QR" or their Master Pass card on Profile (S12 [J33]).
- **What the user does here:** Displays the bright fullscreen QR to the clerk's scanner, monitors the refresh countdown, or copies the manual token.
- **What the user gets:** Verified member discounts and digital receipts automatically attached to their NeedAsk account.
- **What is on it:** Sheet handle, Header ("Master Qr Pass & Loyalty Modal" title + close `✕`), Security chips ("AES-256 Session Active", "Encrypted ID"), **Hero Element: Dynamic QR Code Container (Optical QR matrix with yellow fingerprint center emblem, yellow scanning corner reticles, 04:27 countdown timer pill)**, Manual Token ID box ("NEEDASK-DH-8921-X9" with "Copy" button), Screen brightness advisory ("Screen brightness auto-set to maximum for clerk optical reader"), User credentials card (Avatar photo, name "Hamza Bin Tariq", Verified Finder Tier 4 badge, 12,450 XP, Active Hub: Dhanmondi Central #042), Authorized Privileges list (1-Scan Digital Receipt Recording, Priority Pre-Order Pickup, 5% Flash Rebate), **Primary Action CTA ("Copy Manual Token")**.
- **Special rules:** Optical QR refreshes every 5 minutes to prevent screenshot fraud. Automatically sets device screen brightness to maximum on display.
- **Comes from:** S12 [J33] User Profile and Finders NeedAsk ID, via "Share My Finder QR" button or Master Pass card tap [ON SCREEN].
- **Goes to:**
  - Close `✕` > S12 [J33] User Profile and Finders NeedAsk ID (dismiss) [ON SCREEN]
  - "Copy" manual token button > Clipboard (toast notification) [ON SCREEN]
- **Data it passes on:** `finder_id`, active AES-256 encryption session token, loyalty tier authorization.
- **Needs:** Scannable optical QR graphic, user avatar photo [ON SCREEN].
- **Open issue:** None.
