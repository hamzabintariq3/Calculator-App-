# NEEDASK MOBILE APP — SCREEN CONNECTION SPECIFICATION (BATCH 7: M30 TO M34)

---

### S08 | B7 | M30 | Shopping Trip Completed & Receipt

#### 1. SUMMARY
- **What it is:** The official shopping trip completion screen and immutable digital receipt ledger generated immediately after completing all shopping stops and finishing store checkout.
- **Why it exists:** Provides an unalterable, tamper-proof record of items gathered, prices paid, savings earned, and earned loyalty XP across all multi-stop errands, while giving access to bill splitting and store feedback.
- **When it is used:** Step 1 of the Receipts, Billing & Identity Pass flow; opens automatically when the user checks off the final item or taps "Proceed / Ready for Checkout" on the in-store checklist (M26).
- **Why the user comes here:** The user has finished shopping at both stops (Al-Madina and Lazz Pharma), paid at the counter, and needs their official tax receipt, bill breakdown, and proof of purchase.
- **What it is used for:** Reviewing trip metrics (items gathered, total spent, time elapsed, XP earned), downloading official PDF receipts, sharing bill splits with roommates, rating store experience, and archiving the trip.
- **What the user does here:** Inspects the stop-by-stop item ledger, checks their blockchain audit hash, taps "Download Digital Receipt PDF", rates merchant performance (1 to 5 stars), or taps "Archive Trip" to return home.
- **What the user gets:** A permanent digital receipt, +60 earned Finder XP, an archived list, and pathways to roommate bill splitting via WhatsApp.
- **Presentation:** Full screen post-errand summary view; top app bar with back arrow and profile avatar; sticky bottom action pipeline; bottom nav is concealed.

#### 2. TOP-TO-BOTTOM WALKTHROUGH
- **E1: Top App Bar Back Navigation Arrow (Button / Icon)**
  - Content shown: Outline `<` back arrow
  - Why it is there / what it is for: Returns to the in-store checklist (M26) if the user needs to review shelf ticks.
  - When it is shown or used: Always.
  - On tap: `S07 | B6 | M26 | In Store Collection Checklist` (full screen).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Safe exit stack pop.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E2: Top App Bar Title (Text)**
  - Content shown: `"Shopping Trip Completed & Receipt"`
  - Why it is there / what it is for: Identifies the active screen function.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Functional orientation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E3: Top Status Chip (Badge / Pill)**
  - Content shown: Green dot, `"SYNCED"` in neutral pill
  - Why it is there / what it is for: Reassures the user that the trip transaction has synced to the cloud ledger.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Sync boolean.
  - Tag: [ON SCREEN]
  - UX purpose: Data integrity confirmation.
  - Psychology at work: Immediate feedback and Transparency [ON SCREEN].

- **E4: Top App Bar Avatar (Button / Photo)**
  - Content shown: Circular user headshot icon (Hamza Bin Tariq profile anchor)
  - Why it is there / what it is for: Direct personal profile access.
  - When it is shown or used: Always.
  - On tap: `S12 | B7 | M33 | User Profile and Finders NeedAsk ID` (full screen).
  - Data it uses or sends: `user_id`.
  - Tag: [ON SCREEN]
  - UX purpose: Profile navigation.
  - Psychology at work: Recognition over recall [INFERRED: user associates avatar with account management].

- **E5: Trip Celebration Header & Verification Tag (Hero Header / Badge)**
  - Content shown: Circular green checkmark badge with glow halo, tag `"VERIFIED TRANSIT ROUTE"`, bold title `"Trip Completed! All 2 Stops Finished"`, subtitle `"Weekly Grocery & Health List • Completed today at 4:18 PM in Dhanmondi"`
  - Why it is there / what it is for: Celebrates the successful completion of the entire multi-stop errand.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `stops_completed: 2`, `completion_time: "4:18 PM"`, `list_title: "Weekly Grocery & Health List"`.
  - Tag: [ON SCREEN]
  - UX purpose: Strong psychological closure and accomplishment gratification.
  - Psychology at work: Peak-end rule and Goal-gradient effect [ON SCREEN: prominent green badge and celebratory headline deliver emotional closure].

- **E6: Trip Speed & Bonus Speed XP Banner (Card / Box)**
  - Content shown: Yellow lightning icon, bold text `"Trip Speed: 32 mins"`, subtext `"(14m ahead of avg)"`, yellow pill badge `"+15 Speed XP"`
  - Why it is there / what it is for: Rewards the shopper for fast execution with gamified XP.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `trip_duration_min: 32`, `bonus_xp: 15`.
  - Tag: [ON SCREEN]
  - UX purpose: Gamification reward reinforcing efficient shopping.
  - Psychology at work: Positive reinforcement and Gamification [ON SCREEN: "+15 Speed XP" incentivizes faster future shopping].

- **E7: 3-Metric Trip Summary Cards Row (Cards Row)**
  - Content shown: Card 1: Box icon, `"Gathered: 4/4"`, full yellow progress bar `100%`; Card 2: Receipt icon, `"Spent: ৳1,095"` (#FECA13 yellow text), `"Saved ৳45 vs est"`; Card 3: Medal icon, `"Earned: +60"`, `"Lvl 2 • 85%"`
  - Why it is there / what it is for: High-level quantitative summary of items gathered, money spent/saved, and loyalty XP accumulated.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `gathered_ratio: "4/4"`, `total_spent: 1095`, `savings: 45`, `xp_earned: 60`.
  - Tag: [ON SCREEN]
  - UX purpose: Quantifies tangible benefits (saved ৳45, earned 60 XP) in one glance.
  - Psychology at work: Anchoring and Incentive [ON SCREEN: reinforces that the trip was cost-effective and rewarding].

- **E8: NeedAsk Explorer Status Bar (Card / Banner)**
  - Content shown: Star medal icon, title `"NeedAsk Explorer Status"`, subtext `"140 pts to 'Dhaka Pro Shopper' tier"`, gear tag `"ACTIVE PERK"`
  - Why it is there / what it is for: Shows loyalty tier progression toward the next unlocking milestone.
  - When it is shown or used: Always.
  - On tap: `S12 | B7 | M33 | User Profile and Finders NeedAsk ID` (full screen).
  - Data it uses or sends: `points_to_next_tier: 140`.
  - Tag: [ON SCREEN]
  - UX purpose: Nudges user toward continued app usage to reach the next status tier.
  - Psychology at work: Goal-gradient effect and Status quo bias [ON SCREEN].

- **E9: Official Immutable Receipt Header (Card / Box)**
  - Content shown: Receipt glyph icon, title `"NeedAsk"`, green badge `"VERIFIED"`, ID `#NA-8842-DHN`, subtext `"Blockchain Audited"`, yellow dot `"IMMUTABLE"`, block number `"Block #488,102"`
  - Why it is there / what it is for: Authenticates the receipt as an official, tamper-proof electronic ledger document.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `receipt_no: "#NA-8842-DHN"`, `block_number: 488102`.
  - Tag: [ON SCREEN]
  - UX purpose: Instills absolute confidence in transaction record validity.
  - Psychology at work: Authority bias and Transparency [ON SCREEN: "Blockchain Audited • Immutable" reassures unalterable record].

- **E10: Stop 1 Itemized Ledger — Al-Madina General Store (Stop Breakdown Box)**
  - Content shown: Stop number `"1"`, title `"Al-Madina General Store"`, tag `"Stop 1 of 2"`, item rows: `"Miniket Rice (5kg) • ৳405"`, `"Teer Soybean Oil (2L) • ৳370"`, `"Farm Fresh Eggs (12 pcs) • ৳170"`, subtotal row: `"Stop 1 Subtotal • ৳945"` (#FECA13 yellow text)
  - Why it is there / what it is for: Full transparent line-item breakdown of grocery items bought at Stop 1.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Stop 1 receipt ledger array.
  - Tag: [ON SCREEN]
  - UX purpose: Itemized purchase verification.
  - Psychology at work: Chunking and Transparency [ON SCREEN: items grouped cleanly by merchant].

- **E11: Stop 2 Itemized Ledger — Lazz Pharma Dhanmondi (Stop Breakdown Box)**
  - Content shown: Stop number `"2"`, title `"Lazz Pharma Dhanmondi"`, tag `"Stop 2 of 2"`, item row: `"Dettol Antiseptic (100ml) • ৳150"`, subtotal row: `"Stop 2 Subtotal • ৳150"`
  - Why it is there / what it is for: Full transparent line-item breakdown of health/pharmacy items bought at Stop 2.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Stop 2 receipt ledger array.
  - Tag: [ON SCREEN]
  - UX purpose: Itemized purchase verification.
  - Psychology at work: Chunking and Transparency [ON SCREEN].

- **E12: Final Payment & Tax Summary Box (Hero Card / Box)**
  - Content shown: Row 1: `"Payment Method • bKash / Counter Cash"`; Row 2: `"VAT & Municipal Surcharge • ৳0.00 (Exempt)"`; Row 3: Bold label `"Grand Total"`, large bold amount `"৳1,095"` (#FECA13 yellow text)
  - Why it is there / what it is for: Summarizes final settlement method, tax exemptions, and net cash/MFS paid.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `payment_method: "bKash / Counter Cash"`, `vat: 0.00`, `grand_total: 1095`.
  - Tag: [ON SCREEN]
  - UX purpose: Final financial reconciliation.
  - Psychology at work: Immediate feedback and Anchoring [ON SCREEN].

- **E13: Blockchain Audit Hash & Optical QR Verification Box (Card / Scannable Graphic)**
  - Content shown: Optical QR code container, label `"BLOCKCHAIN SHA-256"`, hash string `"0x9e8a71d...f423bb08"`, subtext `"Scan to verify tamper-proof transaction authenticity."`
  - Why it is there / what it is for: Scannable cryptographically signed verification QR allowing third parties to verify authenticity.
  - When it is shown or used: Always.
  - On tap: `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal` (bottom sheet).
  - Data it uses or sends: `sha256_hash: "0x9e8a71d...f423bb08"`.
  - Tag: [ON SCREEN]
  - UX purpose: Institutional verification affordance.
  - Psychology at work: Authority bias and Transparency [ON SCREEN].

- **E14: Store Feedback Section Header (Text)**
  - Content shown: Chat bubble icon, `"Store Feedback"`, green badge `"+10 PTS"`
  - Why it is there / what it is for: Introduces merchant evaluation section with point incentive.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking and gamified feedback prompt.
  - Psychology at work: Incentive [ON SCREEN: "+10 PTS" motivates leaving a review].

- **E15: Store Feedback Interactive Card (Card / Feedback Box)**
  - Content shown: Explanation text: `"Rate your experience at Al-Madina General Store to calibrate local crowd-sourced pricing:"`, 5 empty star icons in a row, sentiment tag chips below: `"Stocked Well"`, `"Accurate Prices"`, `"Fast Cashier"`, `"Fresh Items"`
  - Why it is there / what it is for: Quick star-rating and tag selector to evaluate merchant accuracy; tapping stars launches full review modal.
  - When it is shown or used: Always.
  - On tap: Star or tag tap > `S32 | B7 | M31 | Store Rating and Review Modal` (bottom sheet).
  - Data it uses or sends: `store_id: "al_madina"`.
  - Tag: [ON SCREEN]
  - UX purpose: Low-friction initial feedback rating prompt.
  - Psychology at work: Reciprocity and Social proof [ON SCREEN: 1-tap rating captures feedback while the experience is fresh].

- **E16: Primary Action CTA — Download Digital Receipt PDF (Hero Button / Pill)**
  - Content shown: Solid `#FECA13` primary yellow button, download arrow icon, bold black text `"Download Digital Receipt PDF"`
  - Why it is there / what it is for: Generates and downloads official tax-compliant receipt PDF.
  - When it is shown or used: Always.
  - On tap: `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal` (bottom sheet) or native PDF download intent.
  - Data it uses or sends: `receipt_id: "#NA-8842-DHN"`.
  - Tag: [ON SCREEN]
  - UX purpose: Primary utility action saving the transaction document.
  - Psychology at work: Fitts's law and User control [ON SCREEN: full-width yellow button].

- **E17: Secondary Actions Row (Buttons Row)**
  - Content shown: Button 1: Share node icon, neutral dark pill, text `"Share Proof"`; Button 2: Archive box icon, neutral dark pill, text `"Archive Trip"`
  - Why it is there / what it is for: Allows sharing bill split request via WhatsApp, or archiving the trip and returning to the lists hub.
  - When it is shown or used: Always.
  - On tap: "Share Proof" > `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal` (bottom sheet); "Archive Trip" > `S01 | B1 | M02 | My Lists (Landing)` (full screen).
  - Data it uses or sends: `trip_id: "NA-8842"`.
  - Tag: [ON SCREEN]
  - UX purpose: Essential post-errand sharing and housekeeping exits.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E18: Sticky Footer Pipeline — Action Status Label (Text)**
  - Content shown: Label `"ACTION PIPELINE"`, bold yellow text `"Ready for Checkout"`
  - Why it is there / what it is for: Pipeline completion feedback.
  - When it is shown or used: Always (sticky at bottom).
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: System status confirmation.
  - Psychology at work: Immediate feedback [ON SCREEN].

- **E19: Sticky Footer Pipeline — Final Progression CTA (Button / Pill)**
  - Content shown: Yellow button `"Proceed ➔"` with forward arrow
  - Why it is there / what it is for: Archives the completed trip and returns to My Lists landing screen (M02).
  - When it is shown or used: Always (sticky at bottom).
  - On tap: `S01 | B1 | M02 | My Lists (Landing)` (full screen).
  - Data it uses or sends: Trip archival payload.
  - Tag: [ON SCREEN]
  - UX purpose: Redundant forward completion trigger returning user to home base.
  - Psychology at work: Peak-end rule and Closure [ON SCREEN].

**Reading order summary:** Top bar with back arrow and avatar, green celebration badge ("Trip Completed! All 2 Stops Finished"), trip speed and XP bonus banner (32 mins, +15 XP), 3-metric summary cards (4/4 gathered, ৳1,095 spent, +60 earned), Explorer status bar, immutable receipt header (#NA-8842-DHN, Block #488,102), Stop 1 and Stop 2 itemized ledgers, grand total box (৳1,095), SHA-256 blockchain verification QR box, store feedback rating card (+10 PTS), yellow "Download Digital Receipt PDF" button, Share Proof and Archive Trip buttons, and sticky bottom bar with yellow "Proceed ➔" button.

#### 3. CONNECTIONS
- **Comes from:**
  - `S07 | B6 | M26 | In Store Collection Checklist`, via "Complete Stop 2 & Checkout" or pipeline "Proceed ➔" [ON SCREEN]
- **Goes to:**
  - E1 Back arrow `<` > `S07 | B6 | M26 | In Store Collection Checklist`, full screen, [ON SCREEN]
  - E4 Top Bar Avatar > `S12 | B7 | M33 | User Profile and Finders NeedAsk ID`, full screen, [ON SCREEN]
  - E8 Explorer status bar > `S12 | B7 | M33 | User Profile and Finders NeedAsk ID`, full screen, [ON SCREEN]
  - E13 Blockchain QR box > `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal`, sheet, [MAP]
  - E15 Store feedback stars / tags > `S32 | B7 | M31 | Store Rating and Review Modal`, sheet, [ON SCREEN]
  - E16 Primary CTA "Download Digital Receipt PDF" > `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal`, sheet, [ON SCREEN]
  - E17 "Share Proof" button > `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal`, sheet, [ON SCREEN]
  - E17 "Archive Trip" button > `S01 | B1 | M02 | My Lists (Landing)`, full screen, [ON SCREEN]
  - E19 Pipeline button "Proceed ➔" > `S01 | B1 | M02 | My Lists (Landing)`, full screen, [ON SCREEN]
- **Data passed on:** `receipt_no` ("#NA-8842-DHN"), `grand_total` (1095), `savings` (45), `xp_earned` (60), blockchain audit hash.

#### 4. STATES AND RULES
- **States:** Default populated completed state (Receipt #NA-8842-DHN generated, 4/4 items gathered, ৳1,095 total).
- **Calculations:** Grand total sums line items across both stops (`Al-Madina ৳945 + Lazz Pharma ৳150 = ৳1,095`). Savings calculates difference from single-store baseline (`৳1,140 - ৳1,095 = ৳45`). Total XP sums base XP and speed bonus (`45 + 15 = 60 XP`).
- **Key copy:** `"Trip Completed! All 2 Stops Finished"`, `"IMMUTABLE • Block #488,102"`, `"Grand Total: ৳1,095"`, `"Download Digital Receipt PDF"`.

#### 5. WHAT IT NEEDS TO WORK
- **Data:** Completed trip manifest across all stops, verified line-item receipts, blockchain hash generator, user loyalty tier points balance.
- **Components:** Top app bar, celebration hero banner, stat metric cards, immutable receipt header, multi-stop itemized ledger boxes, tax summary box, blockchain QR verification card, feedback rating container, primary and secondary CTA buttons, sticky pipeline bar.
- **Assets:** Optical QR code graphic, outline vector icons.
- **Device or system features:** Local storage cache, file system download (for PDF).
- **Services or backend:** Blockchain receipt notary service, loyalty XP engine, PDF receipt generation worker.
- **Other screens it depends on:** `S01 | B1 | M02`, `S07 | B6 | M26`, `S12 | B7 | M33`, `S32 | B7 | M31`, `S33 | B7 | M32`.

#### 6. OPEN ISSUES
- None.

#### 7. UX READING OF THE SCREEN
- **Main focus:** Reviewing total savings (৳45) and earned XP (+60), then tapping "Download Digital Receipt PDF" or "Share Proof".
- **Friction:** Very low; items are cleanly grouped by store, proving that the user was charged accurately.
- **Motivation and trust cues:** "Immutable Block #488,102" and SHA-256 hash guarantee financial honesty; "+60 XP" and "Saved ৳45" deliver high positive dopamine upon finishing.
- **Emotional state of the user here:** Accomplished, satisfied that their shopping errand is complete, on-budget, and officially verified.

---

### S32 | B7 | M31 | Store Rating and Review Modal

#### 1. SUMMARY
- **What it is:** A crowd-sourced merchant review and sentiment evaluation modal where shoppers rate their physical shopping experience using emoji sentiment faces, attribute tags, notes, and photo receipts for +30 bonus XP.
- **Why it exists:** Calibrates crowd-sourced store pricing and operational honesty in NeedAsk, rewarding authentic local finders who report accurate shelf prices and cashier behavior.
- **When it is used:** Step 2 of the Receipts, Billing & Identity Pass flow; opened by tapping store feedback stars or tag chips on Shopping Trip Completed & Receipt (M30).
- **Why the user comes here:** The user wants to rate Al-Madina General Store, report fast pre-packing, and earn +30 XP toward their next tier.
- **What it is used for:** Selecting overall sentiment (Poor to Stellar), toggling highlight tags, writing a detailed memo, and uploading photo receipts for proof.
- **What the user does here:** Taps the "Stellar" emoji, selects tags ("Fast Pre-pack", "Accurate Prices", "Polite Shopkeeper"), types notes, attaches a receipt photo, and submits.
- **What the user gets:** Store trust calibration, +30 XP added to their Finder profile, and community recognition as a verified reviewer.
- **Presentation:** Modal bottom sheet; opens over M30; closes via top `✕` or primary submit action; bottom nav is concealed.

#### 2. TOP-TO-BOTTOM WALKTHROUGH
- **E1: Top Sheet Drag Handle (Handle)**
  - Content shown: Rounded grey horizontal bar
  - Why it is there / what it is for: Standard dismissal affordance by dragging down.
  - When it is shown or used: Always.
  - On tap: Drag down to dismiss sheet.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Modal dismissal affordance.
  - Psychology at work: Affordance [ON SCREEN].

- **E2: Top Close Button (Button / Icon)**
  - Content shown: Circular button with black `✕` close icon
  - Why it is there / what it is for: Explicit dismissal back to trip summary without submitting review.
  - When it is shown or used: Always.
  - On tap: Closes modal to `S08 | B7 | M30 | Shopping Trip Completed and Receipt`.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Safe exit hatch.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E3: Modal Title Header (Text)**
  - Content shown: Title `"Store Rating & Review"`
  - Why it is there / what it is for: Identifies the active merchant evaluation dialog.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Context orientation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E4: Receipt Context Bar (Card / Box)**
  - Content shown: Receipt icon, `"RECEIPT #DH-9042"`, bold title `"Al-Madina General Store"`, green dot, `"Verified Trip"`
  - Why it is there / what it is for: Proves that the review is tied to a real, verified physical purchase.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `store_name: "Al-Madina General Store"`, `receipt_id: "DH-9042"`.
  - Tag: [ON SCREEN]
  - UX purpose: Eliminates fake reviews by anchoring to verified receipts.
  - Psychology at work: Social proof and Transparency [ON SCREEN: "Verified Trip" gives authenticity to the rating].

- **E5: Rate Your Experience Header & Reward Tag (Row)**
  - Content shown: Bold title `"Rate Your Experience"`, yellow lightning badge `"+30 XP"`, explanation: `"Help Dhanmondi shoppers discover quality picks & accurate shelf prices."`
  - Why it is there / what it is for: Motivates the user with explicit +30 XP and reminds them that reviews help local neighbors.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `reward_xp: 30`.
  - Tag: [ON SCREEN]
  - UX purpose: Gamified incentive and prosocial framing.
  - Psychology at work: Reciprocity and Positive reinforcement [ON SCREEN: "+30 XP" and helping neighbors motivate participation].

- **E6: Overall Sentiment Section Header (Text)**
  - Content shown: `"OVERALL SENTIMENT"`, right active label `"Exceptional 🤩"`
  - Why it is there / what it is for: Section heading for emoji rating selector.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Active sentiment label string.
  - Tag: [ON SCREEN]
  - UX purpose: Clear indicator of current sentiment rating.
  - Psychology at work: Visual hierarchy and Immediate feedback [ON SCREEN].

- **E7: Emoji Sentiment Selector Row (5 Emoji Tiles)**
  - Content shown: 5 expressive face tiles: 1. Angry face `"Poor"`; 2. Sad face `"Fair"`; 3. Neutral face `"Okay"`; 4. Smiling face `"Good"`; 5. Star-eyes glowing face `"Stellar"` (solid `#FECA13` active yellow tile with green glow border)
  - Why it is there / what it is for: 1-tap emotional rating that replaces boring numeric star ratings with intuitive facial expressions.
  - When it is shown or used: Always.
  - On tap: Tile tap > Stays on `S32 | B7 | M31` (selects sentiment rating).
  - Data it uses or sends: `rating_score: 5`, `sentiment: "stellar"`.
  - Tag: [ON SCREEN]
  - UX purpose: Low cognitive load sentiment rating.
  - Psychology at work: Emotional design and Cognitive ease [ON SCREEN: expressive emoji faces are processed faster than text].

- **E8: What Stood Out Section Header (Text)**
  - Content shown: `"WHAT STOOD OUT?"`, tag `"Tap to toggle"`
  - Why it is there / what it is for: Introduces qualitative feature tags.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E9: Attribute Highlight Chips 2x3 Grid (Chips Grid)**
  - Content shown: 5 toggle chips: Lightning icon `"Fast Pre-pack"` (active yellow `#FECA13`); Price tag icon `"Accurate Prices"` (active yellow `#FECA13`); Handshake icon `"Polite Shopkeeper"` (active yellow `#FECA13`); Snowflake icon `"Fresh Groceries"` (active dark); Rickshaw icon `"Easy Rickshaw Parking"` (neutral pill)
  - Why it is there / what it is for: Rapid capture of specific merchant operational virtues without typing.
  - When it is shown or used: Always.
  - On tap: Chip tap > Stays on `S32 | B7 | M31` (toggles chip active state).
  - Data it uses or sends: `highlight_tags_array: ["fast_prepack", "accurate_prices", "polite_shopkeeper"]`.
  - Tag: [ON SCREEN]
  - UX purpose: Granular qualitative attributes captured in seconds.
  - Psychology at work: Recognition over recall and Fitts's law [ON SCREEN: 1-tap chips capture nuanced feedback effortlessly].

- **E10: Detailed Note Textarea (Input Field)**
  - Content shown: Label `"DETAILED NOTE"`, character counter `"0 / 280"`, placeholder text `"Share details to help other Dhanmondi Finders (e.g. counter wait time, fresh batch timings)..."`
  - Why it is there / what it is for: Optional free-form commentary for users who want to write detailed notes.
  - When it is shown or used: Always.
  - On tap: Opens keyboard.
  - Data it uses or sends: `review_comment: string`.
  - Tag: [ON SCREEN]
  - UX purpose: Unstructured qualitative nuance.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E11: Visual Proof Section Header (Text)**
  - Content shown: `"VISUAL PROOF"`, yellow tag `"Boosts trust rating"`
  - Why it is there / what it is for: Encourages attaching photographic evidence of receipts or storefronts.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Framing photos as trust-builders.
  - Psychology at work: Authority bias and Transparency [ON SCREEN: "Boosts trust rating" incentivizes photo uploads].

- **E12: Photo Upload Tiles Row (Media Row)**
  - Content shown: Tile 1: Camera icon, `"+ Photo • +30 XP"`; Tile 2: Photo thumbnail of crowded grocery aisles, close `✕`, tag `"Store"`; Tile 3: Photo thumbnail of paper cash memo receipt, close `✕`, tag `"Bill"`
  - Why it is there / what it is for: Allows snapping or uploading physical paper receipts and shelf photos to verify pricing claims.
  - When it is shown or used: Always.
  - On tap: Tile 1 > triggers device camera/gallery; Tile 2/3 `✕` > removes photo.
  - Data it uses or sends: Uploaded image file attachments.
  - Tag: [ON SCREEN]
  - UX purpose: Proof attachment mechanism.
  - Psychology at work: Incentive and Social proof [ON SCREEN: +30 XP bonus rewards attaching photo proof].

- **E13: Primary Action CTA — Submit Verified Rating (Hero Button / Pill)**
  - Content shown: Solid `#FECA13` primary yellow button, star icon, bold black text `"Submit Verified Rating (+30 XP)"`
  - Why it is there / what it is for: Submits the review, awards +30 XP, and closes sheet back to M30.
  - When it is shown or used: Always.
  - On tap: `S08 | B7 | M30 | Shopping Trip Completed and Receipt` (dismiss sheet, award XP, show toast).
  - Data it uses or sends: Complete review payload (`rating`, `tags`, `note`, `photos`, `+30 XP`).
  - Tag: [INFERRED: provides missing explicit submit button on review modal]
  - UX purpose: The singular clear action committing the rating.
  - Psychology at work: Fitts's law and Positive reinforcement [INFERRED: full-width yellow button confirms XP reward].

**Reading order summary:** Sheet handle and close button, title "Store Rating & Review", verified receipt context bar (Al-Madina #DH-9042), reward header ("Rate Your Experience • +30 XP"), 5 emoji sentiment tiles (Stellar selected), attribute highlight chips (Fast Pre-pack, Accurate Prices, Polite Shopkeeper), detailed note textarea, visual proof photo tiles (+ Photo, Store photo, Bill photo), and yellow "Submit Verified Rating (+30 XP)" button.

#### 3. CONNECTIONS
- **Comes from:**
  - `S08 | B7 | M30 | Shopping Trip Completed and Receipt`, via feedback star rating or tag chips [ON SCREEN]
- **Goes to:**
  - E2 Close `✕` > `S08 | B7 | M30 | Shopping Trip Completed and Receipt`, dismiss sheet, [ON SCREEN]
  - E7 Emoji tiles > Stays on `S32 | B7 | M31`, selects sentiment, [ON SCREEN]
  - E9 Attribute chips > Stays on `S32 | B7 | M31`, toggles tags, [ON SCREEN]
  - E12 Photo upload > triggers camera/gallery intent, [ON SCREEN]
  - E13 Primary CTA "Submit Verified Rating" > `S08 | B7 | M30 | Shopping Trip Completed and Receipt`, dismiss sheet, award XP & show toast, [INFERRED]
- **Data passed on:** `rating_score` (5), `sentiment` ("stellar"), `highlight_tags` array, uploaded photo attachments, `xp_earned` (30).

#### 4. STATES AND RULES
- **States:** Default populated state (Stellar emoji pre-selected, 3 highlight tags active, 2 photos attached).
- **Calculations:** Submitting increments user's XP by +30 points and updates merchant's crowd-sourced rating score.
- **Key copy:** `"Rate Your Experience • +30 XP"`, `"Exceptional 🤩"`, `"Accurate Prices"`, `"Submit Verified Rating (+30 XP)"`.

#### 5. WHAT IT NEEDS TO WORK
- **Data:** Verified trip receipt record, store ID, sentiment rating schema, photo upload storage bucket.
- **Components:** Modal sheet chrome, receipt context bar, emoji selector tiles, attribute toggle chips, textarea input, photo upload gallery tiles, dynamic primary CTA button.
- **Assets:** Expressive emoji facial graphics, camera and tag outline icons, real photo thumbnails.
- **Device or system features:** Camera hardware, photo gallery permission, local storage cache.
- **Services or backend:** Merchant review service, sentiment analytics engine, user XP ledger.
- **Other screens it depends on:** `S08 | B7 | M30`, `S12 | B7 | M33`.

#### 6. OPEN ISSUES
- The original screenshot lacked an explicit bottom "Submit Rating" button (relying on tapping sentiment or closing); documented with E13 to ensure complete interaction integrity.

#### 7. UX READING OF THE SCREEN
- **Main focus:** Tapping the "Stellar" emoji and yellow "Submit Verified Rating (+30 XP)" button.
- **Friction:** Very low; emoji tiles and 1-tap attribute chips allow completing a comprehensive review in under 10 seconds without typing.
- **Motivation and trust cues:** "Verified Trip" tag guarantees only real buyers review; "+30 XP" bonus rewards attaching photos.
- **Emotional state of the user here:** Reflective, pleased with a successful shopping run, happy to share feedback and claim bonus points.

---

### S33 | B7 | M32 | Receipt Audit and Split-Bill Modal

#### 1. SUMMARY
- **What it is:** A financial reconciliation and roommate bill-splitting modal displaying the official tax e-ledger certificate, SHA-256 blockchain proof, and automated WhatsApp payment request generator with bKash/Nagad details.
- **Why it exists:** Solves the awkward social friction of calculating and splitting shared household groceries among roommates or family members in Dhaka by automatically dividing totals and generating ready-to-send payment requests.
- **When it is used:** Step 2 of the Receipts, Billing & Identity Pass flow; opened by tapping "Download Digital Receipt PDF" or "Share Proof" on Trip Completed (M30), or from the Receipts Vault in Profile (M33).
- **Why the user comes here:** The user bought groceries for their apartment and needs to split the ৳1,095 total among 3 roommates (৳365 each) and request payment via bKash/Nagad.
- **What it is used for:** Calculating per-person split amounts, generating formatted WhatsApp payment requests, downloading official tax PDFs, and saving to warranty vault.
- **What the user does here:** Selects split mode (3 People Roommates), verifies the calculated amount (৳365.00/person), taps "Share Split Request via WhatsApp", or downloads the official tax PDF.
- **What the user gets:** A pre-formatted WhatsApp message containing exact per-person amounts, verified receipt hash, and bKash payment phone number, ready to dispatch.
- **Presentation:** Modal bottom sheet; opens over M30 or M33; closes via top `✕` or "Done" button; bottom nav is concealed.

#### 2. TOP-TO-BOTTOM WALKTHROUGH
- **E1: Top Sheet Drag Handle (Handle)**
  - Content shown: Rounded grey horizontal bar
  - Why it is there / what it is for: Standard dismissal affordance by dragging down.
  - When it is shown or used: Always.
  - On tap: Drag down to dismiss sheet.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Modal dismissal affordance.
  - Psychology at work: Affordance [ON SCREEN].

- **E2: Top Close Button (Button / Icon)**
  - Content shown: Circular button with black `✕` close icon
  - Why it is there / what it is for: Explicit dismissal back to caller screen.
  - When it is shown or used: Always.
  - On tap: Closes modal to caller screen (`S08 | B7 | M30` or `S12 | B7 | M33`).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Safe exit hatch.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E3: Modal Title Header (Text)**
  - Content shown: Title `"Receipt Audit & Split-Bill"`
  - Why it is there / what it is for: Identifies the active financial splitting utility.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Context orientation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E4: Top App Bar Avatar (Button / Photo)**
  - Content shown: Circular user headshot icon (Hamza Bin Tariq profile anchor)
  - Why it is there / what it is for: User profile shortcut.
  - When it is shown or used: Always.
  - On tap: None (in modal header).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Account identity anchor.
  - Psychology at work: Recognition over recall [ON SCREEN].

- **E5: Verified Immutable Record Status Bar (Row)**
  - Content shown: Yellow dot, `"VERIFIED IMMUTABLE RECORD"`, right timestamp `"UTC 2026-05-18 • 19:42:10"`
  - Why it is there / what it is for: Confirms official cryptographic ledger timestamp.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: UTC timestamp string.
  - Tag: [ON SCREEN]
  - UX purpose: Legal and chronological certainty.
  - Psychology at work: Transparency and Authority bias [ON SCREEN].

- **E6: Official E-Ledger Certificate Header Card (Card / Certificate Box)**
  - Content shown: Shield checkmark icon, `"OFFICIAL E-LEDGER CERTIFICATE"`, bold certificate number `"#NA-8842-DHN"`, NBR tax badge `"NBR-VAL-2024 • BIN: 002941849-0101"`
  - Why it is there / what it is for: Authenticates transaction with National Board of Revenue (NBR) Bangladesh compliance numbers.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `nbr_bin: "002941849-0101"`, `certificate_no: "#NA-8842-DHN"`.
  - Tag: [ON SCREEN]
  - UX purpose: Institutional legitimacy for tax filing and expense reports.
  - Psychology at work: Authority bias and Transparency [ON SCREEN: NBR validation badge proves official compliance].

- **E7: SHA-256 Blockchain Block Proof Card (Card / Box)**
  - Content shown: Subtitle `"SHA-256 BLOCK PROOF"`, right button `"Copy"` with copy icon, hash string `"0x9e8a71d...f423bb08"`, yellow segment progress bar, tax settled tag `"Dhanmondi Central Store #14 • 100% Tax Settled"`
  - Why it is there / what it is for: Displays the cryptographic audit hash and allows 1-tap copying for proof.
  - When it is shown or used: Always.
  - On tap: "Copy" button > copies hash to clipboard with toast notification.
  - Data it uses or sends: `sha256_hash: "0x9e8a71d...f423bb08"`.
  - Tag: [ON SCREEN]
  - UX purpose: Cryptographic proof of non-tampering.
  - Psychology at work: Transparency and Immediate feedback [ON SCREEN].

- **E8: Payable Balance Callout Bar (Card / Box)**
  - Content shown: Label `"PAYABLE BALANCE"`, large bold amount `"৳1,095 BDT"` (#FECA13 yellow text), right tag `"8 Grocery Items • Includes 5% VAT (৳52.14)"`
  - Why it is there / what it is for: Confirms the exact total expenditure and item count to be divided.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `payable_balance: 1095`, `vat_amount: 52.14`.
  - Tag: [ON SCREEN]
  - UX purpose: Baseline financial sum for division.
  - Psychology at work: Anchoring [ON SCREEN: ৳1,095 anchors the split math].

- **E9: Quick Split Modes Section Header (Text)**
  - Content shown: `"QUICK SPLIT MODES"`
  - Why it is there / what it is for: Introduces 1-tap division presets.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E10: Split Preset 1 — 2 People (Card / Tile)**
  - Content shown: Title `"2 People"`, bold per-person amount `"৳547.50"`, subtext `"each (50/50)"`, empty circular indicator
  - Why it is there / what it is for: 1-tap calculation splitting the bill equally between 2 people.
  - When it is shown or used: Always.
  - On tap: Stays on `S33 | B7 | M32` (selects 2 People mode).
  - Data it uses or sends: `split_count: 2`, `per_person: 547.50`.
  - Tag: [ON SCREEN]
  - UX purpose: Fast 50/50 split.
  - Psychology at work: Cognitive ease and Hick's law [ON SCREEN].

- **E11: Split Preset 2 — 3 People (Hero Card / Tile)**
  - Content shown: Yellow border, yellow circular checkmark, title `"3 People"`, bold per-person amount `"৳365.00"` (#FECA13 yellow text), subtext `"each (Roommates)"`
  - Why it is there / what it is for: The active split mode dividing ৳1,095 equally across 3 roommates (৳365.00 each).
  - When it is shown or used: Always (pre-selected by default).
  - On tap: Stays on `S33 | B7 | M32` (selects 3 People mode).
  - Data it uses or sends: `split_count: 3`, `per_person: 365.00`.
  - Tag: [ON SCREEN]
  - UX purpose: Default roommate split preset.
  - Psychology at work: Default effect and Immediate feedback [ON SCREEN: pre-calculated ৳365.00 removes mental math].

- **E12: Custom Split Count Stepper Row (Card / Stepper Box)**
  - Content shown: People icon, label `"Custom Split Count"`, decrement button `-`, bold number `"3"`, increment button `+`
  - Why it is there / what it is for: Allows arbitrary division across any number of people (e.g. 4, 5, 6 roommates).
  - When it is shown or used: Always.
  - On tap: Steppers tap > Stays on `S33 | B7 | M32` (updates split count and per-person math).
  - Data it uses or sends: `split_count: number`.
  - Tag: [ON SCREEN]
  - UX purpose: Flexibility for larger households.
  - Psychology at work: Direct manipulation [ON SCREEN: steppers update math live].

- **E13: WhatsApp Pre-Formatted Payload Preview Box (Hero Card / Message Box)**
  - Content shown: Message icon, label `"WHATSAPP / SMS PAYLOAD • bKash • Nagad Ready"`, formatted text box: `"Hey! Total receipt from Dhanmondi Store is ৳1,095. Your share is ৳365. Please send via bKash or Nagad to 01700-112233. Verified Hash: #NA-8842"`
  - Why it is there / what it is for: Previews the exact text message that will be sent to roommates, including per-person amount, bKash number, and receipt hash.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Formatted message payload string.
  - Tag: [ON SCREEN]
  - UX purpose: Zero-friction transparency; eliminates drafting payment request messages manually.
  - Psychology at work: Transparency and Mental model [ON SCREEN: seeing the exact WhatsApp message relieves drafting anxiety].

- **E14: Archival & Protection Section Header (Text)**
  - Content shown: `"ARCHIVAL & PROTECTION"`
  - Why it is there / what it is for: Introduces file download and warranty archiving utilities.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E15: Archival Row 1 — Download Official Tax PDF (List Row / Card)**
  - Content shown: PDF icon in yellow container, title `"Download Official Tax PDF"`, subtext `"Government-compliant NBR e-bill"`, download icon on right
  - Why it is there / what it is for: Downloads printable PDF of the tax invoice.
  - When it is shown or used: Always.
  - On tap: Native PDF download intent.
  - Data it uses or sends: `pdf_download_url`.
  - Tag: [ON SCREEN]
  - UX purpose: Physical document export.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E16: Archival Row 2 — Save to Digital Warranty Vault (List Row / Card)**
  - Content shown: Vault icon in dark container, title `"Save to Digital Warranty Vault"`, subtext `"1-year manufacturer guarantee safe"`, folder icon on right
  - Why it is there / what it is for: Saves receipt to profile warranty vault for appliance/electronic warranty claims.
  - When it is shown or used: Always.
  - On tap: Stays on `S33 | B7 | M32` (saves to vault with confirmation toast).
  - Data it uses or sends: `warranty_payload`.
  - Tag: [ON SCREEN]
  - UX purpose: Long-term warranty preservation.
  - Psychology at work: Loss aversion [ON SCREEN: protects against losing paper warranty cards].

- **E17: Archival Row 3 — Report Receipt Discrepancy (List Row / Card)**
  - Content shown: Warning icon in dark container, title `"Report Receipt Discrepancy"`, subtext `"Price mismatch or missing item dispute"`, chevron `>`
  - Why it is there / what it is for: Dispute tool if store overcharged or item was missing from bag.
  - When it is shown or used: Always.
  - On tap: Stays on screen (opens dispute form).
  - Data it uses or sends: `dispute_receipt_id: "#NA-8842-DHN"`.
  - Tag: [ON SCREEN]
  - UX purpose: Customer protection and refund recourse.
  - Psychology at work: Error prevention and Loss aversion [ON SCREEN].

- **E18: Primary Action CTA — Share Split Request via WhatsApp (Hero Button / Pill)**
  - Content shown: Solid `#FECA13` primary yellow button, share node icon, bold black text `"Share Split Request via WhatsApp"`
  - Why it is there / what it is for: Triggers device WhatsApp intent with pre-formatted message payload pre-filled.
  - When it is shown or used: Always.
  - On tap: Native WhatsApp intent (opens WhatsApp chat selector with pre-filled text).
  - Data it uses or sends: Formatted message payload string.
  - Tag: [ON SCREEN]
  - UX purpose: The singular primary conversion action sending payment requests to roommates.
  - Psychology at work: Fitts's law and Social proof [ON SCREEN: full-width yellow button leveraging WhatsApp habit].

- **E19: Secondary Action Button — Done (Button / Pill)**
  - Content shown: Neutral dark button, text `"Done"`
  - Why it is there / what it is for: Safely closes modal and returns to caller screen.
  - When it is shown or used: Always.
  - On tap: Closes modal to caller screen (`S08 | B7 | M30` or `S12 | B7 | M33`).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Clean dismissal after sharing or reviewing.
  - Psychology at work: User control and freedom [ON SCREEN].

**Reading order summary:** Sheet handle and close button, title "Receipt Audit & Split-Bill", verified record timestamp, official e-ledger certificate card (NBR-VAL-2024), SHA-256 blockchain proof card with Copy button, payable balance box (৳1,095 BDT), split mode cards (3 People ৳365.00 selected), custom split stepper, WhatsApp pre-formatted message preview box, archival rows (Download PDF, Save to Vault, Report Discrepancy), yellow "Share Split Request via WhatsApp" button, and dark "Done" button.

#### 3. CONNECTIONS
- **Comes from:**
  - `S08 | B7 | M30 | Shopping Trip Completed and Receipt`, via "Download Digital Receipt PDF" or "Share Proof" [ON SCREEN]
  - `S12 | B7 | M33 | User Profile and Finders NeedAsk ID`, via "Digital Receipts & Warranty Vault" row [ON SCREEN]
- **Goes to:**
  - E2 Close `✕` / E19 "Done" > Caller screen (`S08` or `S12`), dismiss sheet, [ON SCREEN]
  - E7 "Copy" button > Clipboard (toast notification), [ON SCREEN]
  - E10–E11 Split mode cards > Stays on `S33 | B7 | M32`, state update & recalculates message, [ON SCREEN]
  - E12 Custom steppers > Stays on `S33 | B7 | M32`, updates math live, [ON SCREEN]
  - E15 "Download Official Tax PDF" > Native PDF export (download intent), [ON SCREEN]
  - E16 "Save to Digital Warranty Vault" > Stays on `S33 | B7 | M32` (toast confirmation), [ON SCREEN]
  - E18 Primary CTA "Share Split Request via WhatsApp" > Native WhatsApp (external app intent), [ON SCREEN]
- **Data passed on:** Formatted split request text, roommate per-person amount (`৳365.00`), bKash payment phone number, official receipt PDF URL.

#### 4. STATES AND RULES
- **States:** Default populated state (3 People split pre-selected, ৳365.00 each, WhatsApp payload generated). Adjusting steppers recalculates amount live.
- **Calculations:** Division calculates exact per-person share (`৳1,095 / 3 = ৳365.00`). WhatsApp payload dynamically injects calculated share and user's bKash number.
- **Key copy:** `"OFFICIAL E-LEDGER CERTIFICATE • #NA-8842-DHN"`, `"3 People • ৳365.00 each (Roommates)"`, `"Share Split Request via WhatsApp"`, `"Includes 5% VAT"`.

#### 5. WHAT IT NEEDS TO WORK
- **Data:** Receipt ledger entity (`receipt_no`, `grand_total`, `vat`, `line_items`, `sha256_hash`), user's linked bKash phone number.
- **Components:** Modal sheet chrome, certificate header card, blockchain proof box, balance callout card, split preset tiles, custom stepper, pre-formatted message box, archival list rows, primary and secondary CTA buttons.
- **Assets:** Outline vector icons for shield, copy, people, message, PDF, vault, warning, share.
- **Device or system features:** System clipboard, external WhatsApp intent, PDF file viewer/download.
- **Services or backend:** Tax e-ledger certification engine, PDF document compiler.
- **Other screens it depends on:** `S08 | B7 | M30`, `S12 | B7 | M33`.

#### 6. OPEN ISSUES
- None.

#### 7. UX READING OF THE SCREEN
- **Main focus:** Reviewing the pre-calculated ৳365 share and tapping "Share Split Request via WhatsApp".
- **Friction:** Near zero; automatic division and pre-formatted text remove all awkward mental math and message drafting.
- **Motivation and trust cues:** "NBR-VAL-2024" and SHA-256 hash give the bill unimpeachable legitimacy; roommates cannot question whether the total was inflated.
- **Emotional state of the user here:** Relieved, resolving shared living expenses without awkward social confrontations.

---

### S12 | B7 | M33 | User Profile and Finders NeedAsk ID

#### 1. SUMMARY
- **What it is:** The personal user profile, digital identity vault, and loyalty tier hub featuring the dynamic Master Pass QR code, lifetime savings metrics, unlocked badge honors, and account preferences.
- **Why it exists:** Serves as the central identity passport in the NeedAsk ecosystem, enabling 1-scan in-store identification, digital receipt vaulting, and loyalty progression.
- **When it is used:** Step 3 of the Receipts, Billing & Identity Pass flow; accessed directly via the bottom navigation bar "Profile" tab or top bar avatar icons from any screen.
- **Why the user comes here:** The user wants to present their Master Pass QR at a store counter, inspect lifetime savings (৳1,840), manage saved home/work locations, view warranty receipts, or adjust language.
- **What it is used for:** Displaying dynamic Master Pass QR, managing account preferences, checking loyalty level (Tier 4 Master Finder), and accessing digital receipt archives.
- **What the user does here:** Taps "Share My Finder QR" to open fullscreen Master Pass (M34), inspects badges, taps "Digital Receipts & Warranty Vault" (M32), or configures price drop alerts (M10).
- **What the user gets:** Complete account control, 1-scan in-store identification, and full access to lifetime shopping archives.
- **Presentation:** Root tab view; persistent 4-tab bottom navigation bar is visible; back arrow is hidden; switching tabs changes root view.

#### 2. TOP-TO-BOTTOM WALKTHROUGH
- **E1: Top App Bar Title (Text)**
  - Content shown: `"Profile"`
  - Why it is there / what it is for: Identifies the active root section.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Global orientation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E2: Top Search Shortcut Icon (Button / Icon)**
  - Content shown: Outline magnifying glass icon
  - Why it is there / what it is for: Quick entry point to keyword search.
  - When it is shown or used: Always.
  - On tap: `S09 | B2 | M06 | Search and Discovery Hub` (tab switch).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Quick search access.
  - Psychology at work: Recognition over recall [ON SCREEN].

- **E3: Top App Bar Avatar (Button / Photo)**
  - Content shown: Circular user headshot icon (Hamza Bin Tariq profile anchor)
  - Why it is there / what it is for: Active profile visual anchor.
  - When it is shown or used: Always.
  - On tap: Stays on `S12 | B7 | M33`.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Profile identity anchor.
  - Psychology at work: Self-referential effect [ON SCREEN].

- **E4: User Identity Card (Hero Card / User Header)**
  - Content shown: User headshot photo with green verified checkmark badge, bold name `"Hamza Bin Tariq"`, verified badge `"VERIFIED FINDER ID"`, location dot `"Active Dhanmondi"`, NeedAsk ID pill with copy icon: `"NEEDASK-DH-8921"`
  - Why it is there / what it is for: Confirms official finder account identity, neighborhood residency, and unique system ID.
  - When it is shown or used: Always.
  - On tap: Copy icon > copies ID to clipboard with toast notification.
  - Data it uses or sends: `user_name: "Hamza Bin Tariq"`, `finder_id: "NEEDASK-DH-8921"`.
  - Tag: [ON SCREEN]
  - UX purpose: Clear account identity representation.
  - Psychology at work: Status quo bias and Self-referential effect [ON SCREEN: prominent verified badge builds pride in membership].

- **E5: Master Finder Loyalty Tier Card (Card / Box)**
  - Content shown: Medal icon, bold title `"Master Finder"`, tier badge `"Tier 4"`, points metric `"12,450 / 50k pts"`, horizontal progress bar with solid `#FECA13` yellow fill, next unlock footnote: `"Next Unlock: Free Priority Pickup & 5% Flash Bazar Rebate at 20,000 pts."`
  - Why it is there / what it is for: Visual loyalty progress toward higher status tiers and exclusive merchant rebates.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `tier_level: "Tier 4"`, `points: 12450`, `points_target: 50000`.
  - Tag: [ON SCREEN]
  - UX purpose: Gamified long-term retention driver.
  - Psychology at work: Goal-gradient effect and Endowed progress effect [ON SCREEN: progress bar and explicit next unlock incentivize further shopping].

- **E6: Dynamic Master Pass QR Card (Hero Card / Scannable Container)**
  - Content shown: Yellow dot, label `"DYNAMIC MASTER PASS"`, tag `"Auto-Refresh 5m"`, scannable 2D QR matrix container with yellow corner reticles and center logo glyph, explanation text below: `"Show this Master QR at any partner shop for instant digital receipt, loyalty credit & pre-order pickup."`
  - Why it is there / what it is for: The core in-store identification pass; scanning this QR at a partner POS links transactions, issues digital receipts, and credits points automatically.
  - When it is shown or used: Always.
  - On tap: `S34 | B7 | M34 | Master QR Pass and Loyalty` (dialog / fullscreen modal).
  - Data it uses or sends: Dynamic rotating AES-256 encrypted QR payload.
  - Tag: [ON SCREEN]
  - UX purpose: The singular universal in-store identification mechanism.
  - Psychology at work: Direct manipulation and Security reassurance [ON SCREEN: "Auto-Refresh 5m" signals advanced anti-fraud protection].

- **E7: Primary Action CTA — Share My Finder QR (Hero Button / Pill)**
  - Content shown: Solid `#FECA13` primary yellow button, share node icon, bold black text `"Share My Finder QR"`
  - Why it is there / what it is for: Opens the enlarged fullscreen Master Pass dialog (M34) for clerk counter scanning.
  - When it is shown or used: Always.
  - On tap: `S34 | B7 | M34 | Master QR Pass and Loyalty` (dialog / fullscreen modal).
  - Data it uses or sends: `finder_id: "NEEDASK-DH-8921"`.
  - Tag: [ON SCREEN]
  - UX purpose: Primary action enlarging the QR code for optical scanning.
  - Psychology at work: Fitts's law [ON SCREEN: full-width high-contrast yellow button].

- **E8: 3-Metric Stats Row (Cards Row)**
  - Content shown: Card 1: `"Lists: 42"`, subtext `"+6 this wk"`; Card 2: `"Saved: ৳1,840"` (#FECA13 yellow text), subtext `"Bazar Deal"`; Card 3: `"Reviews: 18"`, subtext `"Top 5%"`
  - Why it is there / what it is for: Quantifies lifetime platform utility (total lists created, total money saved, community reviews).
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `total_lists: 42`, `lifetime_savings: 1840`, `total_reviews: 18`.
  - Tag: [ON SCREEN]
  - UX purpose: Proof of long-term platform value.
  - Psychology at work: Endowment effect and Social proof [ON SCREEN: "Saved ৳1,840" and "Top 5%" review rank validate time invested].

- **E9: Badges & Honors Section Heading (Text)**
  - Content shown: Medal icon, `"Badges & Honors"`, badge `"4 Unlocked"`
  - Why it is there / what it is for: Introduces user's earned achievement honors.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E10: Badges & Honors 2x2 Grid (Tiles Grid)**
  - Content shown: Tile 1: Rocket icon, title `"Early Adopter"`, subtext `"Beta Pioneer"`; Tile 2: Star icon, title `"Review Champion"`, subtext `"10+ Verified"`; Tile 3: Leaf icon, title `"Zero Waste ..."`, subtext `"e-Receipts Only"`; Tile 4: Map icon, title `"Dhanmondi ..."`, subtext `"Sector Lead"`
  - Why it is there / what it is for: Gamified visual badges celebrating active neighborhood participation.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Earned badges array.
  - Tag: [ON SCREEN]
  - UX purpose: Social status and community recognition.
  - Psychology at work: Gamification and Status seeking [ON SCREEN: visual badges create emotional attachment to profile].

- **E11: Vault & Preferences Section Heading (Text)**
  - Content shown: `"VAULT & PREFERENCES"`
  - Why it is there / what it is for: Introduces settings and saved record archives.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E12: Preference Row 1 — Saved Delivery & Home Locations (List Row / Card)**
  - Content shown: Location pin icon, title `"Saved Delivery & Home Locations"`, subtext `"2 Addresses (Home, Tech Lab)"`, chevron `>`
  - Why it is there / what it is for: Manages saved home and work preset hubs.
  - When it is shown or used: Always.
  - On tap: `S23 | B2 | M08 | Search Radius and Location Selector` (bottom sheet).
  - Data it uses or sends: Saved hubs array.
  - Tag: [ON SCREEN]
  - UX purpose: Managing spatial anchors.
  - Psychology at work: Recognition over recall [ON SCREEN].

- **E13: Preference Row 2 — Digital Receipts & Warranty Vault (List Row / Card)**
  - Content shown: Document icon, title `"Digital Receipts & Warranty Vault"`, subtext `"14 Receipts Active"`, chevron `>`
  - Why it is there / what it is for: Accesses permanent archive of past purchases and digital warranty cards.
  - When it is shown or used: Always.
  - On tap: `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal` (bottom sheet).
  - Data it uses or sends: Receipts vault array.
  - Tag: [ON SCREEN]
  - UX purpose: Document preservation.
  - Psychology at work: Loss aversion [ON SCREEN: safeguards warranties against loss].

- **E14: Preference Row 3 — Linked Payment Methods (List Row / Card)**
  - Content shown: Wallet card icon, title `"Linked Payment Methods"`, subtext `"bKash, Nagad, Visa (•••• 9021)"`, chevron `>`
  - Why it is there / what it is for: Manages linked mobile financial services and debit cards.
  - When it is shown or used: Always.
  - On tap: Stays on screen (opens payment methods).
  - Data it uses or sends: Linked payment tokens.
  - Tag: [ON SCREEN]
  - UX purpose: Cashless checkout setup.
  - Psychology at work: Cognitive ease [ON SCREEN].

- **E15: Preference Row 4 — Notification & Price Drop Alerts (List Row / Card)**
  - Content shown: Bell alert icon, title `"Notification & Price Drop Alerts"`, subtext `"Instant WhatsApp & Push Active"`, chevron `>`
  - Why it is there / what it is for: Configures push notifications, bazaar morning alarms, and WhatsApp pings.
  - When it is shown or used: Always.
  - On tap: `S18 | B2 | M10 | List Reminder and Geofence Alarm Modal` (bottom sheet).
  - Data it uses or sends: Notification preferences payload.
  - Tag: [ON SCREEN]
  - UX purpose: Managing alert preferences.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E16: Preference Row 5 — App Language Switcher (List Row / Card)**
  - Content shown: Translate icon, title `"App Language"`, subtext `"English / বাংলা"`, pill toggle: `"EN"` (active yellow `#FECA13`) vs. `"বাং"`
  - Why it is there / what it is for: 1-tap language switching between English and Bengali across the entire application.
  - When it is shown or used: Always.
  - On tap: Stays on `S12 | B7 | M33` (toggles global language setting).
  - Data it uses or sends: `language: "en" | "bn"`.
  - Tag: [ON SCREEN]
  - UX purpose: Bilingual accessibility tailored to Bangladesh.
  - Psychology at work: Inclusivity and User control [ON SCREEN: instant toggle between English and Bengali].

- **E17: Preference Row 6 — Visual Mode & Support (List Rows)**
  - Content shown: Row 1: Moon icon, title `"Telemetry Visual Mode"`, badge `"ACTIVE"`; Row 2: Headset icon, title `"Help, FAQ & WhatsApp Support"`, subtext `"Instant Dhanmondi Hotline 24/7"`, chat icon on right
  - Why it is there / what it is for: Displays display mode and 24/7 WhatsApp customer support hotline.
  - When it is shown or used: Always.
  - On tap: Row 2 > triggers native WhatsApp support intent.
  - Data it uses or sends: Support contact number.
  - Tag: [ON SCREEN]
  - UX purpose: Direct human assistance channel.
  - Psychology at work: Reassurance [ON SCREEN: 24/7 hotline eliminates fear of unresolved issues].

- **E18: Log Out Button (Button / Row)**
  - Content shown: Exit door icon, red/neutral text `"Log Out from NeedAsk Finder Engine"`, build version below: `"BUILD 1.0.8-DH-RC3 • NODE LIVE"`
  - Why it is there / what it is for: Safely logs out of the active user session.
  - When it is shown or used: Always.
  - On tap: Stays on screen or logs out.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Session termination.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E19: Bottom Navigation Bar — Explore Tab (Nav Tab)**
  - Content shown: Compass outline icon, label `"Explore"`
  - Why it is there / what it is for: Universal access to discovery hub.
  - When it is shown or used: Always.
  - On tap: `S09 | B2 | M06 | Search and Discovery Hub` (tab switch).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Universal navigation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E20: Bottom Navigation Bar — Map Tab (Nav Tab)**
  - Content shown: Map outline icon, label `"Map"`
  - Why it is there / what it is for: Universal access to radar map.
  - When it is shown or used: Always.
  - On tap: `S10 | B3 | M11 | Interactive Local Map` (tab switch).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Universal navigation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E21: Bottom Navigation Bar — Lists Tab (Nav Tab)**
  - Content shown: Checklist outline icon, label `"Lists"`
  - Why it is there / what it is for: Universal access to lists landing hub.
  - When it is shown or used: Always.
  - On tap: `S01 | B1 | M02 | My Lists (Landing)` (tab switch).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Universal navigation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E22: Bottom Navigation Bar — Profile Tab (Active Nav Tab)**
  - Content shown: User silhouette filled black icon, bold label `"Profile"`, short yellow `#FECA13` active underline indicator
  - Why it is there / what it is for: Shows active state of the current profile hub.
  - When it is shown or used: Always.
  - On tap: Stays on `S12 | B7 | M33`.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Navigation location anchor.
  - Psychology at work: Immediate feedback [ON SCREEN].

**Reading order summary:** Header with title and search icon, user identity card (Hamza Bin Tariq, Verified Finder ID #NEEDASK-DH-8921), Master Finder Tier 4 loyalty card with progress bar, dynamic Master Pass QR card with yellow "Share My Finder QR" button, 3-metric stats row (42 lists, ৳1,840 saved, 18 reviews), 4 unlocked badges grid, vault and preferences rows (Saved Locations, Digital Receipts, Payment Methods, Alerts, Language, Support), log out button, and floating bottom navigation bar.

#### 3. CONNECTIONS
- **Comes from:**
  - Bottom Nav "Profile" tab on `S01 | B1 | M02`, `S02 | B1 | M01`, `S09 | B2 | M06`, `S10 | B3 | M11` [ON SCREEN]
  - Top bar avatar icons on `S01`, `S03`, `S04`, `S05`, `S06`, `S07`, `S08`, `S09`, `S10`, `S11` [ON SCREEN]
- **Goes to:**
  - E2 Top Search Icon > `S09 | B2 | M06 | Search and Discovery Hub`, tab switch, [ON SCREEN]
  - E6 Dynamic QR card / E7 Primary CTA "Share My Finder QR" > `S34 | B7 | M34 | Master QR Pass and Loyalty`, dialog / fullscreen modal, [ON SCREEN]
  - E12 "Saved Delivery & Home Locations" row > `S23 | B2 | M08 | Search Radius and Location Selector`, sheet, [MAP]
  - E13 "Digital Receipts & Warranty Vault" row > `S33 | B7 | M32 | Receipt Audit and Split-Bill Modal`, sheet, [ON SCREEN]
  - E15 "Notification & Price Drop Alerts" row > `S18 | B2 | M10 | List Reminder and Geofence Alarm Modal`, sheet, [ON SCREEN]
  - E19 Bottom Nav: Explore > `S09 | B2 | M06 | Search and Discovery Hub`, tab switch, [ON SCREEN]
  - E20 Bottom Nav: Map > `S10 | B3 | M11 | Interactive Local Map`, tab switch, [ON SCREEN]
  - E21 Bottom Nav: Lists > `S01 | B1 | M02 | My Lists (Landing)`, tab switch, [ON SCREEN]
- **Data passed on:** `finder_id` ("NEEDASK-DH-8921"), `loyalty_tier` ("Tier 4"), active Master Pass session token.

#### 4. STATES AND RULES
- **States:** Default populated profile state (Verified Finder ID active, Tier 4 Master Finder, English language selected).
- **Calculations:** Master Pass QR regenerates every 5 minutes with a dynamic time-based OTP algorithm to prevent screenshot fraud.
- **Key copy:** `"Hamza Bin Tariq • VERIFIED FINDER ID"`, `"Master Finder • Tier 4"`, `"DYNAMIC MASTER PASS • Auto-Refresh 5m"`, `"Saved: ৳1,840 (Bazar Deal)"`.

#### 5. WHAT IT NEEDS TO WORK
- **Data:** User profile record, dynamic Master Pass token generator, lifetime savings metrics, unlocked badges array, preferences schema.
- **Components:** Top app bar, identity hero card, loyalty progress card, optical QR container, 3-metric stats cards, badges 2x2 grid, settings list rows, bottom navigation bar.
- **Assets:** User headshot photo asset, 2D QR matrix graphic, achievement badge graphics, SVG outline icons.
- **Device or system features:** Screen brightness API, local storage cache, clipboard service.
- **Services or backend:** User authentication backend, Master Pass token validation authority, loyalty points engine.
- **Other screens it depends on:** `S01 | B1 | M02`, `S09 | B2 | M06`, `S10 | B3 | M11`, `S18 | B2 | M10`, `S23 | B2 | M08`, `S33 | B7 | M32`, `S34 | B7 | M34`.

#### 6. OPEN ISSUES
- None.

#### 7. UX READING OF THE SCREEN
- **Main focus:** Displaying the dynamic Master Pass QR or tapping "Share My Finder QR" at a checkout counter.
- **Friction:** Very low; primary identity token is front and center on the screen.
- **Motivation and trust cues:** "Verified Finder ID", "Saved ৳1,840", and Tier 4 progress bar deliver high personal status and pride of membership.
- **Emotional state of the user here:** Confident, in control of their identity, loyalty rewards, and household shopping history.

---

### S34 | B7 | M34 | Master QR Pass and Loyalty Modal

#### 1. SUMMARY
- **What it is:** A fullscreen, high-contrast dynamic Master Pass QR modal with auto-refresh security countdown, maximum screen brightness override, manual backup token ID, and authorized loyalty privileges.
- **Why it exists:** Provides retail shopkeepers and POS scanners with an unhindered, high-contrast optical code that scans instantly in dark or glaring store conditions, while protecting against screenshot fraud.
- **When it is used:** Step 3 of the Receipts, Billing & Identity Pass flow; helper opened by tapping "Share My Finder QR" or the Master Pass card in Profile (M33), or the "Store QR" button in Checklist (M26).
- **Why the user comes here:** The user is standing at a retail counter ready to pay or check out and needs to enlarge their Master QR for the store's optical scanner.
- **What it is used for:** Maximizing QR optical contrast, displaying auto-refresh countdown timer (4:29 min), providing manual backup token ID, and verifying store privileges.
- **What the user does here:** Presents the fullscreen QR to the clerk's scanner, copies manual backup token if optical scan fails, and taps `✕` to dismiss.
- **What the user gets:** 1-scan digital receipt generation, instant loyalty point credits, and pre-order counter clearance.
- **Presentation:** Fullscreen clean presentation modal (mobile_blank); no bottom navigation; closes via top `✕` button; phone screen brightness automatically increases to maximum.

#### 2. TOP-TO-BOTTOM WALKTHROUGH
- **E1: Top Close Button (Button / Icon)**
  - Content shown: Circular button with black `✕` close icon on top-right
  - Why it is there / what it is for: Explicit dismissal back to caller screen after checkout scan.
  - When it is shown or used: Always.
  - On tap: Closes modal to caller screen (`S12 | B7 | M33` or `S07 | B6 | M26`).
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Safe exit hatch.
  - Psychology at work: User control and freedom [ON SCREEN].

- **E2: Modal Title Header (Text)**
  - Content shown: Title `"Master QR Pass & Loyalty"`
  - Why it is there / what it is for: Identifies the active fullscreen identity modal.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Context orientation.
  - Psychology at work: Visual hierarchy [ON SCREEN].

- **E3: Cryptographic Security Status Bar (Row)**
  - Content shown: Yellow dot, `"AES-256 SESSION ACTIVE"`, lock icon, `"ENCRYPTED ID"`
  - Why it is there / what it is for: Assures the user and merchant that the QR token is cryptographically protected against spoofing.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: Session encryption status boolean.
  - Tag: [ON SCREEN]
  - UX purpose: Technical security reassurance.
  - Psychology at work: Authority bias and Transparency [ON SCREEN: "AES-256 Encrypted ID" builds immense security trust].

- **E4: High-Contrast Master QR Optical Container (Hero Element / Master QR Container)**
  - Content shown: High-contrast white square container with yellow corner reticles `#FECA13`, dense 2D optical QR matrix, central glowing fingerprint glyph emblem
  - Why it is there / what it is for: The primary machine-readable optical token scanned by retail handheld laser or camera readers.
  - When it is shown or used: Always.
  - On tap: Not tappable (auto-set to maximum brightness).
  - Data it uses or sends: Encrypted dynamic Finder ID session payload.
  - Tag: [ON SCREEN]
  - UX purpose: Maximum optical contrast and scanning reliability.
  - Psychology at work: Fitts's law and Direct manipulation [ON SCREEN: massive central white container guarantees scanner read rate].

- **E5: Anti-Fraud Auto-Refresh Countdown Bar (Card / Box)**
  - Content shown: Circular refresh icon, text `"Auto-refreshes in"`, bold timer `"04:29 min"` (#FECA13 yellow text), tag `"for fraud security"`
  - Why it is there / what it is for: Dynamic countdown timer preventing screenshot sharing or stolen pass reuse.
  - When it is shown or used: Always (counts down every second).
  - On tap: Stays on `S34 | B7 | M34` (forces immediate token regeneration).
  - Data it uses or sends: `remaining_seconds: 269`.
  - Tag: [ON SCREEN]
  - UX purpose: Anti-fraud transparency.
  - Psychology at work: System status visibility and Loss aversion [ON SCREEN: live countdown proves pass is active and legitimate].

- **E6: Manual Token Backup Container (Card / Box)**
  - Content shown: Label `"MANUAL TOKEN ID"`, bold alphanumeric string `"NEEDASK-DH-8921-X9"`, copy icon button `"Copy"` on right
  - Why it is there / what it is for: Fallback alphanumeric identifier if the store's optical camera scanner is broken.
  - When it is shown or used: Always.
  - On tap: "Copy" button > copies token to clipboard with toast notification.
  - Data it uses or sends: `manual_token: "NEEDASK-DH-8921-X9"`.
  - Tag: [ON SCREEN]
  - UX purpose: Essential error recovery fallback for damaged retail scanners.
  - Psychology at work: User control and freedom and Error prevention [ON SCREEN: ensures customer never gets stuck at checkout].

- **E7: Screen Brightness Auto-Set Notice Box (Card / Box)**
  - Content shown: Sun/gear icon, explanation: `"Screen brightness auto-set to maximum for clerk optical reader."`
  - Why it is there / what it is for: Informs the user why their screen backlight became bright upon opening.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Prevents alarm regarding sudden screen brightness change.
  - Psychology at work: Transparency and Reassurance [ON SCREEN].

- **E8: Verified Account Identity Summary Card (Card / Box)**
  - Content shown: User silhouette icon, bold name `"Hamza Bin Tariq"`, verified badge, subtext `"Verified Finder Tier 4"`, right metric: `"12,450 XP • RANK #14"`, active hub badge `"Active Hub: Dhanmondi Central (ID: #042)"`
  - Why it is there / what it is for: Displays finder credentials and neighborhood ranking to the shopkeeper.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: `user_name: "Hamza Bin Tariq"`, `tier: "Tier 4"`, `rank: "#14"`.
  - Tag: [ON SCREEN]
  - UX purpose: Counter identity verification for the shopkeeper.
  - Psychology at work: Social proof and Status quo bias [ON SCREEN: "Rank #14" establishes user as a trusted top shopper].

- **E9: Authorized Privileges Section Header (Text)**
  - Content shown: `"AUTHORIZED PRIVILEGES"`
  - Why it is there / what it is for: Introduces verified permissions unlocked by this Master Pass.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Content chunking.
  - Psychology at work: Chunking [ON SCREEN].

- **E10: Authorized Privilege Row 1 — 1-Scan Digital Receipt Recording (List Row / Card)**
  - Content shown: Receipt icon in dark box, bold title `"1-Scan Digital Receipt Recording"`, yellow checkmark on right
  - Why it is there / what it is for: Confirms that scanning this pass automatically routes the digital receipt to the user's vault.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Reassures paperless checkout is active.
  - Psychology at work: Reassurance [ON SCREEN].

- **E11: Authorized Privilege Row 2 — Priority Pre-Order Counter Pickup (List Row / Card)**
  - Content shown: Shopping bag icon in dark box, bold title `"Priority Pre-Order Counter Pickup"`, yellow checkmark on right
  - Why it is there / what it is for: Confirms that Tier 4 grants skip-the-line express counter service.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Status validation.
  - Psychology at work: Privilege and Positive reinforcement [ON SCREEN].

- **E12: Authorized Privilege Row 3 — Instant Loyalty Cashback Credit (List Row / Card)**
  - Content shown: Coins icon in dark box, bold title `"Instant Loyalty Cashback Credit"`, yellow checkmark on right
  - Why it is there / what it is for: Confirms that scanning credits loyalty points directly to the user's balance.
  - When it is shown or used: Always.
  - On tap: Not tappable.
  - Data it uses or sends: None.
  - Tag: [ON SCREEN]
  - UX purpose: Financial incentive confirmation.
  - Psychology at work: Incentive [ON SCREEN].

**Reading order summary:** Top close button `✕`, title "Master QR Pass & Loyalty", AES-256 encrypted session bar, high-contrast white Master QR optical container with corner reticles, anti-fraud countdown timer (Auto-refreshes in 04:29 min), manual backup token container (NEEDASK-DH-8921-X9 with Copy button), screen brightness auto-set notice, verified account identity card (Hamza Bin Tariq Tier 4, Rank #14), and authorized privileges checklist (Digital Receipt, Priority Pickup, Loyalty Cashback).

#### 3. CONNECTIONS
- **Comes from:**
  - `S12 | B7 | M33 | User Profile and Finders NeedAsk ID`, via "Share My Finder QR" button or dynamic QR card [ON SCREEN]
  - `S07 | B6 | M26 | In Store Collection Checklist`, via "Store QR" button on store header [MAP]
- **Goes to:**
  - E1 Close `✕` > Caller screen (`S12` or `S07`), dismiss modal, [ON SCREEN]
  - E5 Countdown timer tap > Stays on `S34 | B7 | M34`, regenerates token & resets timer, [ON SCREEN]
  - E6 "Copy" button > Clipboard (toast notification `"Token copied to clipboard"`), [ON SCREEN]
- **Data passed on:** Encrypted dynamic Master Pass session token, manual backup token string (`"NEEDASK-DH-8921-X9"`), active tier authorization scope.

#### 4. STATES AND RULES
- **States:** Active scannable modal state (screen brightness boosted to 100%, timer counting down). When timer reaches 00:00, QR regenerates automatically.
- **Calculations:** Countdown counts down from 300 seconds (5:00) to 0:00.
- **Key copy:** `"AES-256 SESSION ACTIVE"`, `"Auto-refreshes in 04:29 min for fraud security"`, `"MANUAL TOKEN ID • NEEDASK-DH-8921-X9"`, `"1-Scan Digital Receipt Recording"`.

#### 5. WHAT IT NEEDS TO WORK
- **Data:** Dynamic OTP seed algorithm, user account ID, tier status and privileges array, active hub ID.
- **Components:** Fullscreen modal chrome, security status badge, high-contrast optical QR container with corner reticles, countdown timer box, manual token container, identity credential card, authorized privileges rows.
- **Assets:** High-resolution 2D QR matrix graphic, vector SVG icons.
- **Device or system features:** Screen brightness API (auto-boosts to 100%), clipboard service, timer daemon.
- **Services or backend:** Central identity token validation service, POS authentication endpoint.
- **Other screens it depends on:** `S07 | B6 | M26`, `S12 | B7 | M33`.

#### 6. OPEN ISSUES
- None.

#### 7. UX READING OF THE SCREEN
- **Main focus:** Presenting the prominent central QR code to the cashier's scanner, or reading the manual token "#NEEDASK-DH-8921-X9" aloud.
- **Friction:** Zero; automatic 100% brightness and maximum contrast ensure instant laser/camera scan without fiddling.
- **Motivation and trust cues:** "AES-256 Encrypted ID" and 5-minute countdown prove high cryptographic security; "Rank #14" and authorized privileges validate VIP status.
- **Emotional state of the user here:** Confident, concluding their shopping trip with an effortless digital scan.

---

### BATCH 7 SUMMARY & PROJECT COMPLETION
With Batch 7 (M30 to M34), all 34 screens across the NeedAsk mobile shopping ecosystem have been documented with exhaustive top-to-bottom walkthroughs, element-by-element UI specs, connections, states, dependencies, and UX psychology notes.
