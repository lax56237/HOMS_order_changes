# Order Approval & Limit Exceed Approval — Complete Change Summary

> **Branch:** `eris-production-08072025` (Production)  
> **HEAD Commit Inspected:** `194a547b` (22 Dec 2026)  
> **Change Window Covered:** 25 Nov 2026 – 22 Dec 2026  
> **Core Commits Covered:** 8 core rule/logic commits + 1 related display commit  
> **Audience:** Business Stakeholders, Sales Leadership, Operations, QA/UAT, and Developers

---

## 1. Executive Summary (1-Minute Read)

Between **25 Nov 2026** and **22 Dec 2026**, several production updates changed how HOMS **calculates monthly sales limits**, **decides who can approve limit exceeds**, **caps Cluster Head (CH) approvals at 110%**, and **gives limits back when orders are rejected or deleted**.

In plain business terms, the changes do **four big things**:

1. **Fairer & Accurate Limit Math:** Limits are now tracked using **PTS** (Price to Stockist, without free quantity or discounts) instead of PTR. Updates add/subtract only the difference (`_inc`) so two users saving at the same time never wipe out each other's amounts. Over-limit checks now use the **latest live meter** at the moment of final submission, and editing an order no longer wrongly flags untouched divisions.
2. **Tighter Approval Control:** Users can now only approve/reject limits in the **specific divisions** they are assigned to (not every division on a multi-division order). **RBM, SM, and DSM** can still open and edit/approve orders when an FM decision already exists (for example, to clear a pending customer-limit exceed).
3. **110% Approval Cap for Cluster Head (CH):** A CH can approve or reject a division-limit exceed only when the division's **effective usage is 110% or less** of that month's allocated limit (counting settled orders + the current order, while setting aside other waiting orders so CH can pick which order to approve first).
4. **Stop Double Refunds & Final Decisions:** Once a division-limit exceed is Approved or Rejected, that decision is **final** (it cannot be changed again). Rejecting a second time or deleting an already-rejected order **no longer gives the limit back twice**. Deleting an order now gives the limit back to the **order's own month**, and refuses to run if the hospital ID is missing.

> [!NOTE]
> **Separate recent commit noted for clarity:** Commit `0121226c` (22 Dec 2026) adds Pre-Order (DC 10) logs, Approval Matrix dialogs, and Rate Contract approval matrix features. It is **not** part of the standard order approval / limit exceed rule changes above (listed briefly in [Section 8](#8-related--separate-recent-commits-context-only)).

---

## 2. Simple Glossary (For Non-Technical Readers)

| Term | Plain-English Meaning |
|---|---|
| **PTS (Price to Stockist)** | The standard stockist billing price before discounts/free goods. **Used for all limit meters now.** |
| **PTR (Price to Retailer)** | The retailer-level price / order billing value (`order_amount`). **Kept for order value display, no longer used to calculate limits.** |
| **Limit Meter** | A monthly running counter of "how much limit has been used so far" (`utilised_limit_in_amount`). There are **3 meters** per month & division: **Customer/Hospital**, **HQ**, and **Division**. |
| **Allocated Limit** | The total monthly budget allowed for a hospital, HQ, or division (`allocated_limit_in_amount`). |
| **Over-Limit / Exceed** | The amount by which orders go past the allocated limit. Triggers approval (or auto-approval if within the hospital's auto-approval %). |
| **Settled Order** | An order that is within the division limit, or whose division-limit exceed is already approved. |
| **Waiting Order** | Another order in the same division & month that went over the division limit and is **still waiting** for someone to approve or reject it. |
| **Give Back Limit (Restore)** | Reducing the "used" meter when an order is rejected or deleted so that budget becomes available again. |
| **Cumulative Rule** | When a hospital/HQ/division is already over its limit, any **new** over-limit order stores the **total excess above the limit**, not only that order's own size. |
| **Division 34** | A special division that follows a separate 3-level approval chain (**RBM → SM → NSM/HO**) and therefore keeps its old rule on certain delete/reject checks. |
| **FM / RBM / SM / DSM / CH / HO** | Approval roles: Field Manager (`FM`), Regional Business Manager (`RBM`), Sales Manager (`SM`), Divisional Sales Manager (`DSM`), Cluster Head (`CH`), Head Office (`HO` / `HO1`). |

---

## 3. Master Summary Table (All 11 Change Points at a Glance)

| # | Change Point | Business Area | What Was Wrong Before | New Rule Now | Affected Users | Date & Commit |
|---|---|---|---|---|---|---|
| **1** | **Limits calculated on PTS** | Limit Math | Limits used PTR (after schemes/discounts); edits subtracted *all* order items; rejects refunded the *whole order* value. | Every limit uses **`qty × PTS`** (no free qty/discount). PTR (`order_amount`) stays only for display. | All order placers, approvers, HO | 26 Nov 2026 (`43f0b4fc`, `4fdb3b4c`) |
| **2** | **Delete restores the order's month** | Limit Give-Back | Deleting a November order in December subtracted the amount from **December's** meter. | Deleting restores the meter for the **order's own `order_date` month** (skips if date missing). | HO, FF (who delete orders) | 25 Nov 2026 (`0df8af19`) |
| **3** | **Atomic `_inc` meter updates** | Limit Accuracy | System read meter → calculated in browser → overwrote total (`_set`). Two simultaneous saves lost one order's amount. | Sends only the **change (`+` / `−`)** via `_inc`; the database applies it safely without overwriting. | All users placing/editing/rejecting/deleting orders | 07 Dec 2026 (`b2411b16`) |
| **4** | **RBM / SM / DSM can still open FM-decided orders** | Approval Access | Once an FM approved/rejected, the Edit button disappeared for non-HO users — blocking SM/DSM from clearing pending limit exceeds. | **RBM, SM, and DSM** bypass the FM-decided lock (as long as they have edit permission and order is not auto-rejected/auto-closed). | RBM, SM, DSM | 13 Dec 2026 (`db756dc4`) |
| **5** | **Combined save & live over-limit check** | Limit Accuracy | Popup read limits when *opened*. If another order was saved before clicking final Submit, the order slipped through with `exceed = 0`. | Rows + 3 meters save together in **one request**. Returned live totals recalculate exceed values and auto-correct rows if changed. | All order placers & approvers | 14 Dec 2026 (`9eb77a8d`) |
| **6** | **Untouched divisions not flagged on edit** | Order Editing | Editing Division B on an old order re-checked Division A against today's higher meter and wrongly flagged Division A as over-limit. | On edit, if a division's amount is **same**, keep saved exceed; if **lower**, it can only drop; only if **higher/new** recalculate cumulatively. | Users editing orders | 14 Dec 2026 (`9eb77a8d`) |
| **7** | **Missing hospital ID guard on delete** | Safety Guard | Deleting an order with an empty `customer_id` risked dropping the hospital filter and updating every hospital's limit row. | Delete stops limit restoration (and logs a warning) if `customer_id` is missing. | HO, FF (delete flow) | 14 Dec 2026 (`00540028`) |
| **8** | **Division-wise approval rights** | Approval Security | Approval rights were stored as a flat list (e.g., `['divisionLimit']`). Approving one division accidentally approved **other divisions** too. | Rights are mapped **per division** (e.g., `{ 12: ['divisionLimit'] }`). Only rows with actual changes are saved; empty saves show a warning instead of fake success. | HO, CH, NSM, RBM, SM, DSM | 15 Dec 2026 (`21ef9697`) |
| **9** | **CH division-limit cap at 110%** | Approval Matrix | CH could approve a division-limit exceed no matter how far past 100% the division went (e.g., 130% or 200%). | CH can approve/reject a division exceed only when **effective usage ≤ 110%** (`(live used − other waiting orders) ÷ allocated`). | Cluster Head (CH) | 22 Dec 2026 (`bad421e9`) |
| **10** | **Division-limit decision is final** | Approval Integrity | After a division limit was already Approved or Rejected, Approve/Reject could stay visible and overwrite the decision. | Once Approved or Rejected, the division-limit decision is **locked**: hidden for that trigger and skipped on save. | CH, HO, NSM, all limit approvers | 22 Dec 2026 (`bad421e9`) |
| **11** | **Give limits back only once** | Limit Accuracy | Rejecting a division and later **deleting** the order (or **rejecting twice**) refunded the same amount twice. | Delete skips any row already rejected (FM or Customer/HQ/Division limit Rejected). Second reject skips if first row was already rejected. *(Division 34 keeps old rule.)* | Approvers, HO, FF | 14 Dec (`9eb77a8d`) & 22 Dec (`bad421e9`) |

---

## 4. Visual Business Workflows

### A. CH 110% Division-Limit Approval Check

```mermaid
flowchart TD
    A["CH clicks Approve or Reject on a Division-Limit Exceed"] --> B{"Already Approved or Rejected?"}
    B -- Yes --> C["Skip row (decision is final)"]
    B -- No --> D["Fetch live division meter AND all other waiting over-limit orders in same division & month"]
    D --> E{"Data loaded AND allocated limit > 0?"}
    E -- No --> F["Block & show warning message"]
    E -- Yes --> G["Calculate: Effective Used = Live Used − Other Waiting Orders"]
    G --> H["Compare: Effective Used ≤ 110% of Allocated Limit"]
    H -- "Yes (≤ 110%)" --> I["Save Approved / Rejected decision"]
    H -- "No (> 110%)" --> J["Block this division & show warning (e.g., used 116.00%, above 110%)"]
```

### B. New / Edit Order Submit & Live Limit Check

```mermaid
flowchart TD
    A["User clicks Submit to open Summary Popup"] --> B["Preview popup calculates PTS limit & exceed values"]
    B --> C{"Is this an Edit?"}
    C -- Yes --> D["Apply Edit Rule per division: Same = keep old; Lower = only go down; Higher/New = cumulative"]
    C -- No --> E["Use cumulative over-limit formula"]
    D --> F["User clicks final Submit in Popup"]
    E --> F
    F --> G["Single Request: Save order division rows + Add delta (_inc) to 3 meters"]
    G --> H["Database returns fresh live meter values"]
    H --> I["Recalculate exceed & utilised (plus auto-approve on new rows)"]
    I --> J{"Any figure different from saved row?"}
    J -- Yes --> K["Update only differing rows (retries once if network fails)"]
    J -- No --> L["Done — show Limits submitted successfully"]
    K --> L
```

### C. Limit Give-Back Protection (Reject & Delete)

```mermaid
flowchart TD
    A["Order is Deleted or Rejected"] --> B{"Contains Division 34?"}
    B -- "Yes (Div 34)" --> C["Keep old rule: skip only FM-rejected rows on delete"]
    B -- "No (Regular Div)" --> D{"Already rejected? (FM reject OR Cust/HQ/Div limit = Rejected)"}
    D -- Yes --> E["Skip! Limit was already given back"]
    D -- No --> F{"Customer ID & Order Date present? (on Delete)"}
    F -- No --> G["Skip & log warning (protect meters & other hospitals)"]
    F -- Yes --> H["Subtract PTS amount from the ORDER'S OWN month using _inc"]
```

---

## 5. Detailed Explanation of Every Change Point (Business Examples)

Each point below uses a real-world story showing **Before → Why it was wrong → What we changed → After**.

---

### Change Point 1: Limit Calculation Switched From PTR to PTS (`order_amount_at_pts`)
*Commits: `43f0b4fc` (26 Nov 2026) & `4fdb3b4c` (26 Nov 2026)*

- **In plain words:** Sales limits now measure the **PTS value of ordered quantity** (`ordered qty × PTS`), regardless of scheme (quantity/free, percentage discount, or special rate).
- **What happened BEFORE (Example):**
  - A hospital orders **12 units** of a product on a "Buy 10, Free 2" scheme where **PTR = ₹120** and **PTS = ₹90**.
  - Effective supply rate (PTR with scheme) = `(10 × ₹120) ÷ 12 = ₹100`, so the order value = **₹1,200**.
  - The hospital's limit meter went up by **₹1,200** (PTR).
  - Worse: on **Edit**, the system subtracted the sum of *all* items (including non-scheme/normal items); on **FM Reject**, it subtracted the *entire order's total value* from the first division row!
- **Why that was WRONG:**
  - Limits are budget controls based on company stockist value (**PTS**), not discounted retailer rates (**PTR**).
  - Subtracting the whole order value on reject or edit pushed meters **below zero** or drifted them away from actual stockist exposure.
- **What we CHANGED:**
  - Added `order_amount_at_pts` to track the limit amount separately (`order_amount` stays at PTR).
  - Formula simplified to **`ordered quantity × PTS`** for every offer item (`frs`, `additional-offer`, `general-scheme`) — free quantity and discounts are **not** applied.
  - Added a standard helper (`getLimitAmountForOrderRow`) that reads `order_amount_at_pts`, and safely falls back to `order_amount` for old orders placed before 26 Nov 2026.
- **What happens NOW (Same Example):**
  - The order still displays **`order_amount = ₹1,200`** (PTR) for billing/order value.
  - The limit meter goes up by **`12 × ₹90 = ₹1,080`** (`order_amount_at_pts`).
  - Editing subtracts the saved row's `₹1,080` (not unrelated items). Rejecting/deleting subtracts `₹1,080` (not the entire multi-division order value).

---

### Change Point 2: Deleting an Order Restores the Order's Original Month
*Commit: `0df8af19` (25 Nov 2026)*

- **In plain words:** A limit must always be returned to the **same monthly bucket** it was taken from.
- **What happened BEFORE (Example):**
  - An order of **₹20,000** (at PTS) was placed on **20 November 2026** (added to **November's** meter).
  - On **3 December 2026**, HO deleted that order.
  - The system used **today's month** (`December`) and subtracted ₹20,000 from **December's** meter.
- **Why that was WRONG:**
  - December started at `₹0`, so December's meter dropped to **`−₹20,000`** (giving the hospital ₹20,000 of fake extra limit in December), while November's meter stayed wrongly inflated.
- **What we CHANGED:**
  - Delete now reads the order's `order_date` and uses the first day of **that month** (e.g., `2026-11-01`).
  - If `order_date` is missing, it skips restoring and logs a warning instead of touching the current month.
- **What happens NOW (Same Example):**
  - Deleting the 20 Nov order on 3 Dec subtracts **₹20,000 from November**. **December is untouched.**

---

### Change Point 3: Atomic Meter Updates (`_inc`) Prevent Overwrites
*Commit: `b2411b16` (07 Dec 2026)*

- **In plain words:** Instead of telling the database "set the total to ₹45,000", the app now tells the database "add ₹5,000 to whatever is in there right now".
- **What happened BEFORE (Example):**
  - Rajkot HQ's shared meter is at **₹40,000**.
  - At the exact same moment, User A submits a **₹5,000** order and User B submits a **₹3,000** order.
  - Both browsers read `₹40,000`. User A calculates `40,000 + 5,000 = 45,000` and saves it. Half a second later, User B calculates `40,000 + 3,000 = 43,000` and overwrites the meter with `₹43,000`.
- **Why that was WRONG:**
  - User A's **₹5,000 disappeared** from the HQ meter! The same race happened on division meters, rejects, and deletes.
- **What we CHANGED:**
  - Create/edit (when limit is ON), FM Reject, and Order Delete now send only the **delta** (`+5000`, `new − old`, or `−rejectedAmount`) using Hasura's atomic `_inc`.
  - For FM Reject on the customer meter, replaced the old `_set`-based mutation (`DecrementCustomerLimit`) with `updateLimitsById` using `_inc` — plus a hard error guard if `customerId` is missing.
  - *(Note: When a limit type is switched **OFF** for a division, the meter is still intentionally reset to `0.00` as before.)*
- **What happens NOW (Same Example):**
  - User A sends `+5,000`; User B sends `+3,000`.
  - The database adds both sequentially and atomically → meter ends at **`₹48,000`**. Zero money lost!

---

### Change Point 4: RBM / SM / DSM Can Still Open Orders After an FM Decision
*Commit: `db756dc4` (13 Dec 2026)*

- **In plain words:** Even after an FM/RBM has already approved (or rejected) an order division, **RBM, SM, and DSM** can still open the order screen to act on remaining approvals (like customer-limit exceed).
- **What happened BEFORE (Example):**
  - An order goes over the **customer limit**.
  - The **RBM** approves the order at the division level (marking the order as `Partially Approved By FM` or FM-decided).
  - Now the **SM** logs in to approve the pending **customer-limit exceed**.
  - Because `orderApprovedOrRejected` was now `true`, the **Edit** button disappeared for non-HO users!
- **Why that was WRONG:**
  - The SM was locked out of the order and could not clear the limit exceed, forcing HO intervention.
- **What we CHANGED:**
  - On the order listing table, `RBM`, `SM`, and `DSM` now **bypass** the `!orderApprovedOrRejected` check when computing `canEditOrder`.
  - They still must have `edit` permission, and the order must still pass the status check (`Pending by FM` or `Partially Approved By FM`, and **not** `AutoRejected` / `AutoClosed`).
- **What happens NOW (Same Example):**
  - After RBM approves the division, **SM** still sees the Edit button on `Partially Approved By FM` orders, opens it, and approves/rejects the customer-limit exceed.

---

### Change Point 5: Combined Save & Live Over-Limit Check on Order Submit
*Commit: `9eb77a8d` (14 Dec 2026)*

- **In plain words:** The system no longer trusts an old limit reading from when the summary popup first opened — it checks the **real live meter** at the moment the order is actually saved.
- **What happened BEFORE (Example):**
  - Hospital limit = **₹50,000**, used = **₹44,000**, auto-approval ratio = **5% (₹2,500)**.
  - **Window 1:** User starts **Order A (₹5,000)** and opens the summary popup. Popup says: `₹44,000 + ₹5,000 = ₹49,000` → **Within limit (`₹0` over)**. User leaves the popup open for 2 minutes.
  - **Window 2:** Another user places **Order B (₹3,000)** and submits → meter becomes **₹47,000** (`₹0` over).
  - **Window 1:** First user finally clicks **Submit** in the popup. The app saved Order A's old popup numbers (`₹0` over) and updated the meter to **₹52,000** in a *separate* request.
- **Why that was WRONG:**
  - The meter was now **₹52,000** (₹2,000 over!), yet Order A was saved with **₹0 over-limit** — completely bypassing approval!
  - Also, because saving the order rows and updating the meters were separate calls, one could succeed while the other failed.
- **What we CHANGED:**
  - Created a single combined GraphQL mutation **`saveOrderLimitRowsAndMeters`** that saves the order's division rows **and** applies all 3 meter `_inc` updates in **one single transaction**, returning each meter's fresh `utilised_limit_in_amount`, `allocated_limit_in_amount`, and `auto_approval_ratio`.
  - Immediately compares those live returned values against what was saved. If anything differs, it calls `updateOrderDivisionWiseSalesLimits` (with 1 automatic retry) to correct **only the differing rows** (and on new rows, updates `auto_approved_amount`, `approval_type` = `auto`/`manual`, and `allocated_limit`).
  - Also handles Hasura returning a single object instead of a list when a meter array is empty (e.g., when HQ or division limits are turned off).
- **What happens NOW (Same Example):**
  - Window 1 submits Order A → single request saves row + adds ₹5,000 → database returns live meter **`₹52,000`**.
  - App recalculates: `₹52,000 − ₹50,000 = ₹2,000 over` (≤ ₹2,500 auto-approval cap) → updates Order A's row to **`₹2,000` over, type `auto`, auto-approved `₹2,000`**.
  - *(If Order A were ₹8,000 → meter `₹55,000`, `₹5,000` over > `₹2,500` → updated to **`manual`**, auto-approved `₹0`!)*
  - Order B remains `₹0` over (correctly unaffected). No confusing extra popup appears to the user.

---

### Change Point 6: Editing an Untouched Division Does Not Flag It as Over-Limit
*Commit: `9eb77a8d` (14 Dec 2026)*

- **In plain words:** When you edit an order and only touch **Division B**, the system leaves **Division A's** old over-limit amount alone.
- **What happened BEFORE (Example):**
  - Hospital limit = **₹50,000**, used = **₹44,000**.
  - **Order X** was placed first for **Adura ₹4,000** (meter = `₹48,000`, **X's Adura exceed = ₹0**).
  - Later, **Order Y** was placed for **Adura ₹5,000** (meter = `₹53,000`, **Y's Adura exceed = ₹3,000**).
  - Now someone edits **Order X** to add an **Inspira** product — **Adura stays ₹4,000** (untouched).
  - Previously, the app re-checked Adura against today's `₹53,000` meter and updated **Order X's Adura row to ₹3,000 over-limit**!
- **Why that was WRONG:**
  - Order X was placed *before* the limit was exceeded. Blaming Order X for Order Y's spend wrongly pushed an already-good order into "limit exceed" approval!
- **What we CHANGED:**
  - Added `applyEditExceedRule` (used in **both** the popup preview and the post-save live correction step):
    1. **Division amount unchanged** (`new === old` to 2 decimals) → keep saved over-limit **exact same**.
    2. **Division amount lowered** (`new < old`) → over-limit **can only drop or stay the same** (`Math.min(previousExceed, calculatedExceed)`).
    3. **Division amount increased** (`new > old`) or **brand-new division / new order** → normal cumulative formula applies.
- **What happens NOW (Same Examples):**
  - **Untouched:** Order X adds Inspira, Adura stays `₹4,000` → X's Adura stays **`₹0` over**.
  - **Lowered (no other order):** Order X was `₹8,000` (`₹2,000` over) → lowered to `₹7,000` → drops to **`₹1,000` over**.
  - **Lowered (others pushed meter up):** Order X was `₹4,000` (`₹0` over); Y pushed meter to `₹53,000`; X lowered by `₹500` → stays **`₹0` over** (never goes up on a decrease!).
  - **Increased:** Meter at `₹53,000`; X raised by `+₹1,000` → becomes **`₹4,000` over** (normal cumulative rule).

---

### Change Point 7: Missing Hospital ID Safety Guard on Delete
*Commit: `00540028` (14 Dec 2026)*

- **In plain words:** Before deleting an order and subtracting from a hospital's meter, make sure we actually know **which hospital** it is.
- **What happened BEFORE:**
  - If `row.customer_id` ever came through empty/missing during delete, Hasura could treat an empty filter loosely and potentially update **every hospital** in that division & month instead of just one hospital.
- **What we CHANGED:**
  - In `handleLimitAddOrSubForOrder`, added an explicit check: if `!customerID`, log a warning with `row.order_code` and **return immediately** without running any meter update.
- **What happens NOW:**
  - Missing hospital IDs can never accidentally wipe out or adjust other hospitals' monthly limits.

---

### Change Point 8: Division-Specific Limit Approval Rights (No Cross-Division Leakage)
*Commit: `21ef9697` (15 Dec 2026)*

- **In plain words:** If a user is allowed to approve limits in **Division A** but **not** in **Division B**, clicking Approve/Reject on a mixed order only acts on **Division A**.
- **What happened BEFORE (Example):**
  - An order contains two divisions over their division limit: **Division 12 (Adura)** and **Division 15 (Inspira)**.
  - A user has `divisionLimit` approval authority in **Division 12 only** (not in Division 15).
  - Previously, the app stored permissions as a flat list: `['divisionLimit']` — with **no division code attached**!
  - When that user clicked **Approve**, the system checked `limitsApprovalList.includes('divisionLimit')` and approved **both Division 12 AND Division 15**!
  - Also, HO designation lookup didn't filter by `employee_id`, cached results could be stale, and even when *no row* had changes, the app still sent empty update calls and showed `"Order successfully approved!"`.
- **Why that was WRONG:**
  - A manager could accidentally approve (or reject!) limits for a division they don't own, and users saw fake success messages when nothing actually saved.
- **What we CHANGED:**
  - Changed `limitsApprovalList` from `string[]` to **`Record<number, string[]>`** (e.g., **`{ 12: ['divisionLimit'] }`**).
  - For **HO** users, `designation_master` is now filtered by `employee_id`, and the app tracks `designationDivisionCodes` — limit approval is allowed **only** in divisions where that user has a `designation_master` row.
  - Added `fetchPolicy: 'no-cache'` on designation and config fetches so fresh permissions are always used.
  - Empty row updates are skipped. If **nothing** is left to save, the app shows **`"You have nothing to approve or reject on this order."`**, returns `false`, **does not** give back any limit, and **does not** show a success toast.
- **What happens NOW (Same Example):**
  - `limitsApprovalList` = `{ 12: ['divisionLimit'] }`.
  - Clicking Approve updates **Division 12 only**. **Division 15 stays pending** for Division 15's approver.
  - If a user clicks Approve on an order where they have no eligible action, no DB update runs, no limit is refunded, and they see a clear warning instead of fake success.

---

### Change Point 9: Cluster Head (CH) Division-Limit Approval Capped at 110%
*Commit: `bad421e9` (22 Dec 2026)*

- **In plain words:** A **Cluster Head (CH)** can approve (or reject) a division-limit exceed only while the division's settled usage **plus this order** stays at or below **110%** of the month's allocated division limit. Other orders still waiting for division-limit approval do **not** unfairly block this order, so the CH can choose **which** waiting order to approve first.
- **The exact formula:**
  ```text
  Effective Used     = Live Division Utilised − (Sum of PTS amounts of OTHER orders still waiting for division-limit approval)
  Effective Usage %  = (Effective Used ÷ Division Allocated Limit) × 100
  Allowed for CH?    = Effective Usage % ≤ 110%   (compared exactly in paise so rounding decimals cannot flip the result)
  ```
- **What is excluded from "Other Waiting Orders" (not subtracted from the live total)?**
  - Rows of **this same order** (never subtracted)
  - Orders within the division limit (`division_wise_limit_exceed_amount ≤ 0`)
  - Orders whose division-limit exceed is already `Approved` or `Rejected`
  - Orders rejected at **any** level (first/second/third approval, customer limit, or HQ limit starting with `rejected`)
  - Orders with an `auto_closure_status` (auto-rejected / auto-closed)
- **What happened BEFORE:**
  - There was no percentage ceiling — a CH could approve division-limit exceeds even at **116%**, **140%**, or **200%** of the monthly division budget.
- **What happens NOW (Real-Life Example):**
  - **Setup:** Division allocated limit for the month = **₹50,00,000** → **110% cap = ₹55,00,000.00** (₹55,00,000.00 is **allowed**; ₹55,00,000.01 is **blocked**).
  - Settled orders (within limit + already approved) = **₹48,00,000**.
  - Waiting **Order A** = **₹4,00,000** (over division limit, pending).
  - Waiting **Order B** = **₹6,00,000** (over division limit, pending).
  - Live division meter in DB = `₹48,00,000 + ₹4,00,000 + ₹6,00,000` = **₹58,00,000 (116%)**.

  | Scenario | Calculation | Result |
  |---|---|---|
  | CH opens **Order A** first | `₹58L − ₹6L (Order B waiting) = ₹52L` → `52 ÷ 50 = 104.00%` | **ALLOWED** (≤ 110%) |
  | Instead, CH opens **Order B** first | `₹58L − ₹4L (Order A waiting) = ₹54L` → `54 ÷ 50 = 108.00%` | **ALLOWED** (≤ 110%) — CH can pick B first! |
  | CH approves **Order B** first, then opens **Order A** | Order B is now **settled** (no longer subtracted!) → `₹58L − ₹0 = ₹58L` → `58 ÷ 50 = 116.00%` | **BLOCKED** (> 110%)! Warning: *"`<division>`: division limit used 116.00%, above your approval limit of 110%."* |
  | Division limit missing or `allocated ≤ 0` | Cannot compute % | **BLOCKED**! Warning: *"division limit for this month was not found, so it can't be checked against your approval limit of 110%."* |
  | Network/DB query fails | Cannot verify live usage (fail-closed) | **BLOCKED**! Warning: *"division limit could not be checked. Please try again."* |

- **Note on Designations:** Currently hard-coded as `{ ch: 110 }` matched against `designation_master.designation_value` (case-insensitive). Any designation **not** listed has no cap (`null`). Code comment notes this can be moved into `module_wise_action_configs` later.

---

### Change Point 10: Division-Limit Approve / Reject Decision Is Final
*Commit: `bad421e9` (22 Dec 2026)*

- **In plain words:** Once someone Approves or Rejects a division-limit exceed on an order row, **that decision cannot be undone or repeated**.
- **What happened BEFORE (Example):**
  - A division-limit exceed was **Rejected** (giving the limit back to the meters).
  - The Approve/Reject button could remain visible for that division limit.
  - If someone clicked **Reject a second time** → the limit could be given back **twice**!
  - If someone clicked **Approve after Reject** → status changed to Approved, **without adding the limit back** to the meters (free budget!).
- **What we CHANGED:**
  - Added `isDivisionLimitActionTaken(row)` (true when `division_wise_limit_exceed_approval_status` is `'approved'` or `'rejected'`).
  - **UI (`OrderActions`):** Division limit only counts toward showing Approve/Reject while `!isDivisionLimitActionTaken(row)`.
  - **Save (`forms/orders`):** Skips updating the division-limit fields if `isDivisionLimitActionTaken(row)` is already true.
- **What happens NOW (Same Example):**
  - After Approve or Reject on a division limit, the button disappears (unless another pending limit/level still needs action), and even if clicked for another reason, the already-decided division limit is **never overwritten**.

---

### Change Point 11: Limits Are Given Back Only Once (Reject & Delete Protection)
*Commits: `9eb77a8d` (14 Dec 2026) & `bad421e9` (22 Dec 2026)*

- **In plain words:** Once an order division's budget has been returned by a **reject**, neither **deleting** the order nor **rejecting it again** can return that money a second time.
- **What happened BEFORE (Example):**
  - Order **393643** had two divisions: **Adura (₹2,508.30)** and **Inspira (₹747.40)**.
  - Adura was **rejected** → `₹2,508.30` was given back to Adura's meters.
  - Later, the order was **deleted** → Delete gave back **both** rows, taking `₹2,508.30` off Adura **a second time** (`−₹5,016.60` total!).
  - Same risk existed if a row was rejected at Customer/HQ/Division limit level and later deleted, or if a second Reject click ran on a row already rejected.
- **What we CHANGED:**
  - **`9eb77a8d`:** Delete started skipping rows where `approval_status_by_rbm_sm === 'rejected_by_FM'`.
  - **`bad421e9`:** Added `isLimitGivenBackByReject(row)`, which returns **true** if ANY of these already happened:
    - `approval_status_by_rbm_sm === 'rejected_by_FM'`
    - `customer_wise_limit_exceed_approval_action_status` = `'Rejected'`
    - `hq_wise_limit_exceed_approval_status` = `'Rejected'`
    - `division_wise_limit_exceed_approval_status` = `'Rejected'`
  - **On Delete (`handleLimitAddOrSubForOrder`):** Skips every row where `isLimitGivenBackByReject(row)` is true.
  - **On Reject (`handleSelectStatus`):** Checks the row to be given back (`order_division_wise_sales_limits[0]`) *before* this action; if `isLimitGivenBackByReject` is already true, it skips the give-back.
  - **Division 34 Exception:** Orders containing `division_code === 34` keep the **old rule** (delete skips only `rejected_by_FM`; reject skips this guard) because Division 34 uses a separate 3-level RBM → SM → NSM/HO flow.
- **What happens NOW (Same Example):**
  - Adura rejected → `₹2,508.30` given back **once**.
  - Order deleted later → Adura is **skipped** (`₹0` more given back). Inspira (not yet rejected) gets `₹747.40` given back **once**.
  - Clicking Reject a second time on a regular division row → **no second refund**.

---

## 6. Role-by-Role Quick Guide ("What Changes For Me?")

| Role | What Changes Day-to-Day |
|---|---|
| **Field Force (BE / ABM / TM)** | Limits use **PTS** (`qty × PTS`), not PTR. Over-limits are checked on the **latest live meter** at Submit. Editing one division won't wrongly flag untouched divisions. Delete restores the order's **original month** and won't double-refund rejected divisions. |
| **RBM / SM / DSM** | You can now **still open/edit** orders after an FM decision (e.g., `Partially Approved By FM`) to act on pending customer-limit exceeds. Approval actions apply **only to your allowed divisions/limits**. |
| **Cluster Head (CH)** | You can approve/reject division-limit exceeds **only up to 110%** of the division's allocated monthly limit (excluding other waiting orders so you can pick which to approve first). Above 110%, you'll see a clear warning message. Your decision is **final** once saved. |
| **Head Office (HO / HO1)** | Limit approval rights are strictly tied to your **`employee_id` + `division_code`** rows in `designation_master`. Deleting old-month orders fixes that old month only (never current month). Double refunds on rejected orders are stopped (except Div 34 keeps old rule). |
| **QA / UAT & Support** | Test multi-division orders, concurrent saves, popup left open while another order submits, edit untouched division, cross-month delete, CH 109.99% / 110.00% / 110.01% boundary, and double-reject/reject-then-delete. |

---

## 7. Important Notes, Exceptions & Known Watch-Outs

To keep this document 100% transparent, here are the deliberate exceptions and known gaps visible in the current code (and historical `ORDER_LIMIT_FIXES.md` tracker):

> [!IMPORTANT]
> **Deliberate Exceptions in Production Code**
> - **Division 34** keeps the old reject/delete give-back rule (skip only `rejected_by_FM` on delete; no `isLimitAlreadyGivenBack` guard on reject) because Division 34 uses a separate 3-level RBM → SM → NSM/HO flow.
> - **CH 110% cap applies to BOTH Approve and Reject** on division-limit exceeds (the same `checkDivisionLimitApprovalCap` gate runs regardless of `status`).
> - **CH 110% cap is currently hard-coded** (`{ ch: 110 }`) by `designation_master.designation_value` in `src/utils/limit-utils/index.tsx` (planned to move to `module_wise_action_configs` later).
> - **Limit-OFF divisions** still intentionally run `_set: { utilised_limit_in_amount: '0.00' }`.
> - **Partial save on multi-division orders:** If CH approves an order where Division A is at 104% (≤ 110%) and Division B is at 116% (> 110%), **Division A IS saved**, Division B is skipped, and a warning toast appears for Division B.

> [!WARNING]
> **Pre-Existing / Open Watch-Outs (Not Yet Changed in Frontend)**
> - **First-row give-back on Reject:** `handleSelectStatus` still gives back `order_division_wise_sales_limits[0]` (the first row) rather than matching the exact rejected division row on multi-division orders. (Was tracked as Bug #17 in the historical `ORDER_LIMIT_FIXES.md`.)
> - **`submitRejection` return check:** `handleApprove` awaits `isSaved` before showing success toast; `submitRejection` does not await the return value (though blocked/empty saves still won't write or refund and will show a warning toast).
> - **Button vs Save mismatch (pre-existing):** `OrderActions.isUserAllowedToApprove()` checks `isRoleAllowed || isDesignationAllowed`, while `getUserAllowedLimitTypes()` requires `roleList && designationList`. If a user sees Approve/Reject but gets *"You have nothing to approve or reject on this order."*, this is the reason.
> - **Other items previously listed as open/backend in `ORDER_LIMIT_FIXES.md`** (file was removed in `00540028` and is available in git history at `00540028^:ORDER_LIMIT_FIXES.md`):
>   - Invoice screen writing limit tables (`tables/order-update-stockiest`)
>   - Order list navigation running before limit save finishes / silent failure
>   - Non-atomic 3-step delete (mark order deleted → restore limit → mark division rows deleted)
>   - Backend auto-reject cron (`hom_apis` `reduce-utilized-limits.service.ts`) reading `order_amount` (PTR) instead of `order_amount_at_pts`

---

## 8. Technical Reference (For Developers & QA)

### 8.1 Commit Timeline (`eris-production-08072025`)

| Date | Commit | Author | Summary | Change Points |
|---|---|---|---|---|
| 2026-11-25 | `0df8af19` | mitsu7 | `fix: handle missing order_date in limit restoration logic` | #2 |
| 2026-11-26 | `43f0b4fc` | mitsu7 | `feat: add calculateOrderValueAtPts function and getLimitAmountForOrderRow utility` | #1 |
| 2026-11-26 | `4fdb3b4c` | mitsu7 | `refactor: simplify calculateOrderValueAtPts function for limit calculation` | #1 |
| 2026-12-07 | `b2411b16` | mitsu7 | `fix: update limit meters with _inc instead of read-calculate-_set` | #3 |
| 2026-12-07 | `53cc695e` | mitsu7 | `docs: add order limit fixes tracker` *(added `ORDER_LIMIT_FIXES.md`)* | Tracker |
| 2026-12-08 | `8f967c88` | lax56237 | `fixed limit exceed status, div. status column, replaced POB with HQ` | Related UI |
| 2026-12-13 | `db756dc4` | mitsu7 | `enhance order editing logic to allow RBM/SM/DSM users to bypass FM approval checks...` | #4 |
| 2026-12-14 | `9eb77a8d` | mitsu7 | `feat: enhance GraphQL types and add market access bill to parties functionality` *(also contained #5, #6, and initial #11!)* | #5, #6, #11 |
| 2026-12-14 | `00540028` | mitsu7 | `fix: prevent limit restoration for orders with missing customer ID on delete order` *(also deleted `ORDER_LIMIT_FIXES.md`)* | #7 |
| 2026-12-15 | `21ef9697` | mitsu7 | `feat: update limits approval logic to use Record type for division-specific limits` | #8 |
| 2026-12-22 | `bad421e9` | mitsu7 | `feat: cap CH division-limit approval at 110%, give limits back once` | #9, #10, #11 |

> **Important Developer Note:** Commit `9eb77a8d` has a commit message mentioning GraphQL types and Market Access Bill-to-Parties, **but it also introduced** `saveOrderLimitRowsAndMeters`, `prepareLimitUpdates`, `applyEditExceedRule`, and the initial rejected-row skip on delete.

### 8.2 File-by-File & Function-by-Function Map

| File | Functions / Symbols Changed | What Changed |
|---|---|---|
| [src/utils/calculate-prices/index.ts](file:///c:/HOMS/hom_frontend/src/utils/calculate-prices/index.ts#L33-L39) | `calculateOrderValueAtPts` | Simplified to `(Number(item.orderQty) \|\| 0) * (Number(item.pts) \|\| 0)` (no free qty or discounts). |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `getLimitAmountForOrderRow` (L13–21) | Returns `Number(row?.order_amount_at_pts ?? row?.order_amount ?? 0) \|\| 0`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `DIVISION_LIMIT_APPROVAL_CAP_PERCENT` (L28–30) | Hard-coded `{ ch: 110 }`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `getDivisionLimitApprovalCapPercent` (L33–38) | Looks up cap by `designationValue?.trim().toLowerCase()`. Returns `number \| null`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `isLimitGivenBackByReject` (L58–69) | True if `approval_status_by_rbm_sm === RejectedByFm` OR customer/HQ/division limit status is `'rejected'` (case-insensitive). |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `isDivisionLimitActionTaken` (L74–80) | True if `division_wise_limit_exceed_approval_status` is `'approved'` or `'rejected'`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `isWaitingForDivisionLimitApproval` (L86–103) | Over division limit (`> 0`), not taken, not rejected at any approval/limit level, and no `order_master.auto_closure_status`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `checkDivisionLimitApprovalCap` (L111–169) | Computes `usedAmount = liveUtilised − waitingAmount` (excluding same `order_id`). Blocks if `allocated <= 0`. Compares in paise: `Math.round(usedAmount * 100) <= Math.round(allocated * capPercent)`. |
| [src/utils/limit-utils/index.tsx](file:///c:/HOMS/hom_frontend/src/utils/limit-utils/index.tsx) | `handleLimitAddOrSubForOrder` (L171–325) | Skips rows already rejected (`!isLimitGivenBackByReject`, or Div 34 keeps `!== RejectedByFm`); guards missing `customer_id` and `order_date`; restores `order_date` month using `_inc` (`-amountToGiveBack`). |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx) | `getDivisionLimitsForApprovalCheck`, `getOrderLimitRowsForApprovalCheck` (L353–356) | Dedicated lazy query hooks so approval cap reads don't overwrite order limit UI state. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L398-L983) | `newValidateDivisionWiseOrderLimit` (L398–983) | `limitsApprovalList` changed to `Record<number, string[]>`; `fetchPolicy: 'no-cache'`; CH live division limit + waiting rows fetch & cap check; skips decided division rows (`!isDivisionLimitActionTaken`); skips empty `_set` updates; shows blocked warnings / `"You have nothing to approve or reject on this order."`; returns `boolean`. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L985-L1285) | `handleSelectStatus` (L985–1285) | Checks `hasUpdates`; stops if `false`. Checks `isLimitAlreadyGivenBack` for non-Div-34 orders before giving back row `[0]`. Uses `getLimitAmountForOrderRow` (PTS), `_inc` for all 3 meters, and `customerId` guard on customer limit via `updateLimitsById`. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L1287-L1306) | `handleApprove` (L1287–1306) | Awaits `handleSelectStatus` and shows success toast only if `isSaved === true`. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L3942) | `prepareLimitUpdates` (L3942+) | Replaces `updateLimits`; builds `_inc` updates (`orderLimitAmount - divisionPrevSales`) for limit-ON divisions and `_set: '0.00'` for limit-OFF divisions; returns updates without writing. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L5563-L5575) | `applyEditExceedRule` (L5563–5575) | Same amount (`.toFixed(2)`) → keep `previousExceed`; lower → `Math.min(previousExceed, calculatedExceed)`; higher/new → `calculatedExceed`. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L5577) | `calculateExceedLimitsDetails` (L5577+) | Calculates PTS sums (`groupedDivisionWiseSalesValueAtPts`), reads `oldOrderValue` via `getLimitAmountForOrderRow`, records `previousExceedAmounts`, applies `applyEditExceedRule`. |
| [src/forms/orders/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/index.tsx#L6080) | `handleRequestForApprovalSubmitClick` (L6080+) | Writes `order_amount_at_pts`; executes `saveOrderLimitRowsAndMeters`; normalizes response arrays with `asList`; recalculates & sends `updateOrderDivisionWiseSalesLimits` (1 retry) only for differing rows. |
| [src/forms/orders/order-actions/index.tsx](file:///c:/HOMS/hom_frontend/src/forms/orders/order-actions/index.tsx) | `designationDivisionCodes`, `isUserAllowedToApprove`, `getUserAllowedLimitTypes`, `buildUpdatesFromLimits`, `buildOrderDivisionWiseExceedLimitUpdates` | Filters HO designations by `employee_id`; `fetchPolicy: 'no-cache'`; tracks `designationDivisionCodes`; returns `Record<number, string[]>`; hides decided division limit trigger via `!isDivisionLimitActionTaken`; uses `getLimitAmountForOrderRow` for auto-closure reset `_inc` updates. |
| [src/forms/orders/queriesAndMutations.ts](file:///c:/HOMS/hom_frontend/src/forms/orders/queriesAndMutations.ts) | `useGraphQL` | Wired `saveOrderLimitRowsAndMeters` and `updateOrderDivisionWiseSalesLimits`. |
| [src/tables/order/ff/new/headers-of-order/index.tsx](file:///c:/HOMS/hom_frontend/src/tables/order/ff/new/headers-of-order/index.tsx#L165-L171) | `canEditOrder` | Added `Boolean(isRBMorSM) \|\|` bypass around `!orderApprovedOrRejected` while preserving `userPermissions.edit` and `canEditBasedOnAutoStatus`. |
| [src/tables/order-update-stockiest/types.ts](file:///c:/HOMS/hom_frontend/src/tables/order-update-stockiest/types.ts#L251-L257) | `customerWiseExceedLimitsValues` | Added optional `totalSalesValueAtPts`, `previousLimitAmount`, and `previousExceedAmounts`. |

### 8.3 GraphQL Queries & Mutations Reference

| Operation Name | Type | File | Role in These Changes |
|---|---|---|---|
| `saveOrderLimitRowsAndMeters` | **Mutation (New)** | [index.gql](file:///c:/HOMS/hom_frontend/src/api/save-order-limit-rows-and-meters/index.gql) | Atomic single-request save of `newRows` + `existingRows` in `order_division_wise_sales_limits` **and** `_inc` updates on `customer_wise_sales_limits`, `division_wise_sales_limits`, and `hq_wise_sales_limits`, returning live `utilised_limit_in_amount`, `allocated_limit_in_amount`, and `auto_approval_ratio`. |
| `updateOrderDivisionWiseSalesLimits` | Mutation | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-order-division-wise-sales-limits/index.gql) | Post-save correction of only those `order_division_wise_sales_limits` rows whose calculated exceed/utilised (or new-row auto-approval/allocated) differed from the live meter returned by `saveOrderLimitRowsAndMeters`. |
| `updateLimitsById` | Mutation | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-sales-limits-by-id/index.gql) | Now called with `_inc` (instead of `_set`) for order delete (`handleLimitAddOrSubForOrder`) and for customer-limit give-back on FM Reject (replacing `DecrementCustomerLimit`). |
| `updateDivisionWiseSalesLimit` | Mutation | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-division-wise-sales-limit/index.gql) | On FM Reject, sends `_inc: { utilised_limit_in_amount: -rejectedLimitAmount }`. |
| `updateHQWiseSalesLimit` | Mutation | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-hq-wise-sales-limit/index.gql) | On FM Reject, sends `_inc: { utilised_limit_in_amount: -rejectedLimitAmount }`. |
| `UpdateOrderDivisionWiseSaleLimitByPK` | Mutation | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-order-division-wise-sales-limits-by-pk/index.gql) | Saves approval/rejection statuses per row; now skipped when `updatedObj` is empty or when division limit was already decided / blocked by CH 110% cap. |
| `DecrementCustomerLimit` | Mutation *(Replaced on reject)* | [index.gql](file:///c:/HOMS/hom_frontend/src/api/update-customer-wise-limit/index.gql) | Hardcoded `_set`; no longer used in FM Reject flow (`forms/orders/index.tsx`). |
| `insertOrUpdateOrderDivisionWiseExceedLimits` | Mutation *(Replaced on submit)* | [index.gql](file:///c:/HOMS/hom_frontend/src/api/insert-or-update-order-division-wise-exceed-limits/index.gql) | Replaced in `handleRequestForApprovalSubmitClick` by `saveOrderLimitRowsAndMeters`. |
| `getDivisionWiseSalesLimits` | Query | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-division-wise-sales-limits/index.gql) | Called with `fetchPolicy: 'no-cache'` for CH live cap check, prepareLimitUpdates, reject, and delete. |
| `getOrderDivisionWiseSalesLimits` | Query (Updated) | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-order-division-wise-sales-limits/index.gql) | Added `order_amount_at_pts`. Used with `fetchPolicy: 'no-cache'` to fetch other waiting orders (`division_wise_limit_exceed_amount > 0`, `status` null or not in `['Approved', 'Rejected']`, order & row not deleted). |
| `GetOrderDetailsForEdit` | Query (Updated) | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-order-details-for-edit/index.gql) | Added `order_amount` and `order_amount_at_pts` on `order_division_wise_sales_limits`. |
| `GetOrdersForHO` | Query (Updated) | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-orders-for-ho/index.gql) | Added `order_amount_at_pts` (also carries `customer_id`, `order_date`, `hq`, and approval/limit statuses used by both HO & FF `optimizedOrderList` delete). |
| `getEmployeeDesignationId` | Query | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-designation-master-employee/index.gql) | Called with `fetchPolicy: 'no-cache'` and (for HO) `employee_id: { _eq: employeeId }` to populate `designationDivisionCodes`. |
| `GetModuleWiseActionConfigs` | Query | [index.gql](file:///c:/HOMS/hom_frontend/src/api/get-module-wise-action-configs/index.gql) | Called with `fetchPolicy: 'no-cache'` in both `OrderActions` and `newValidateDivisionWiseOrderLimit`. |

### 8.4 Quick UAT / QA Verification Checklist

- [ ] **PTS math:** Place an offer order with free qty or discount → verify `order_amount` is PTR and `order_amount_at_pts` is `orderQty × PTS`, and all 3 meters increase by `order_amount_at_pts`.
- [ ] **Cross-month delete:** Delete a previous-month order → confirm previous month's meters drop and current month's meters stay unchanged.
- [ ] **Concurrent save (`_inc`):** Submit 2 orders in the same HQ/division at the same time → next order sees **both** amounts in the meter.
- [ ] **Live check (popup gap):** Window 1 opens Order A popup (within limit), leave open; Window 2 submits Order B pushing meter near/over limit; Window 1 submits A → A's row updates with the true exceed (and `auto`/`manual` type for new orders).
- [ ] **Edit untouched division:** Place Order X (within limit), place Order Y (pushes meter over), edit X adding a second division while leaving first untouched → first division stays `₹0` over. Lowering X's amount never raises its over-limit.
- [ ] **RBM / SM / DSM edit access:** After RBM approves a division leaving a customer-limit exceed pending (`Partially Approved By FM`), confirm SM/DSM still sees the Edit button.
- [ ] **Division-scoped approval:** Log in as HO/CH with rights in Division A only on a mixed Division A + B order → Approve updates **only** Division A; Division B stays pending.
- [ ] **CH 110% cap:** Test at 104% (allowed), 108% choosing second order first (allowed), 110.00% exact (allowed), >110% after first order settles (blocked with warning), and missing division limit (blocked with warning).
- [ ] **Final decision:** After Approve or Reject on a division-limit exceed, verify Approve/Reject disappears for that limit and cannot change it again.
- [ ] **Give back once:** Reject an order → delete it (and test rejecting a second time) → meters drop **only once**. Confirm Division 34 still follows its legacy rule.
- [ ] **Missing customer ID guard:** Confirm delete skips hospital meter restore if `customer_id` is absent.

---

## 9. Related & Separate Recent Commits (Context Only)

| Date | Commit | Author | Scope | Relation to Core Rules |
|---|---|---|---|---|
| 2026-12-08 | `8f967c88` | lax56237 | `order-approval`, `OrderViewSummary`, `tables/order/utils.tsx` | **Display scoping only:** Uses `scopeByEmployeeDivisions` so one division's limit/approval status never leaks into another division's view, and replaces POB tile with HQ / Div. Status column. |
| 2026-12-22 | `0121226c` | Dhruv | V2 Pre-Order (DC 10), Approval Matrix dialogs, Rate Contracts | **Separate module:** Adds pre-order logs, approval matrix reporting dialogs, and pre-approved offer revision sync. Does **not** modify standard order approval or limit exceed rules. |
