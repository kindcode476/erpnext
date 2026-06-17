# CRM & Sales Manager's Manual — ERPNext (Button by Button)

> **Who this is for:** A CRM / sales manager who will operate ERPNext day to day and
> needs to know exactly where to click, what to type, and what each action does — from
> the first sign of interest all the way to money in the bank.
>
> **Companion document:** For the concepts and the big-picture flow in plain English,
> read [`sales-process-beginners-guide.md`](./sales-process-beginners-guide.md) first.
> This manual is the hands-on, click-by-click version with the extra day-to-day tasks.

---

## Table of Contents
1. [How to use this manual](#1-how-to-use-this-manual)
2. [Navigation basics (the things you do on every screen)](#2-navigation-basics)
3. [One-time setup checklist](#3-one-time-setup-checklist)
4. [Creating items: stock product & service](#4-creating-items)
5. [Pricing & discounts](#5-pricing--discounts)
6. [Generating interest: the Lead](#6-generating-interest-the-lead)
7. [Lead admin & follow-ups (daily CRM work)](#7-lead-admin--follow-ups)
8. [Opportunity: qualifying the deal](#8-opportunity-qualifying-the-deal)
9. [Quotation (deep-dive)](#9-quotation-deep-dive)
10. [Sales Order](#10-sales-order)
11. [Delivery Note](#11-delivery-note)
12. [Sales Invoice (deep-dive)](#12-sales-invoice-deep-dive)
13. [Payment Entry](#13-payment-entry)
14. [Pipeline & reporting](#14-pipeline--reporting)
15. [Common variations](#15-common-variations)
16. [Daily / weekly manager checklist](#16-daily--weekly-manager-checklist)
17. [Prerequisite quick-reference table](#17-prerequisite-quick-reference-table)
18. [Glossary](#18-glossary)

---

## 1. How to use this manual

Work straight through it to set up and run a full sale, or jump to the section you need.
Each procedure is written as numbered clicks. **Bold** text is a button, menu, field, or
checkbox you'll see on screen. Watch for:

- 💡 **Tip** — a shortcut or good habit.
- ⚠️ **Gotcha** — a common mistake that blocks you.

The whole sale follows one chain of documents. Keep this picture in mind:

```
  Lead → Opportunity → Quotation → Sales Order → Delivery Note → Sales Invoice → Payment Entry
(interest)  (the deal)    (the offer)  (the order)   (the shipment)   (the bill)      (the cash)
```

---

## 2. Navigation basics

These five things repeat on almost every screen — learn them once.

**a) Find anything fast — the Awesomebar.**
The search box at the very top. Type a doctype name (e.g. `Customer`) and press Enter to
open its list; type `New Customer` to jump straight to a blank form; type a record's name
to open it directly.

**b) Workspaces (the left menu).**
Modules are grouped into workspaces: **CRM**, **Selling**, **Stock**, **Accounting**.
Each lists its documents and reports. You can reach everything from the Awesomebar too.

**c) The create-and-submit rhythm.** Every transaction follows the same beat:
1. **+ New** (top-right of a list, or via Awesomebar) to open a blank form.
2. Fill in the fields.
3. **Save** — button top-right, or **Ctrl + S**. The record is now a **Draft**.
4. **Submit** — appears after saving on transactional documents. This *locks* the record
   and makes it take effect (stock moves, accounting posts, linked documents update).

> 💡 **Draft vs Submit:** a Draft changes nothing in the real world and can be edited or
> deleted freely. Submitting is the commit. To undo a submitted document you **Cancel** it
> (then optionally **Amend** to make a corrected copy).

**d) The "Create >" menu and Connections.**
Once a document is **saved/submitted**, two things appear:
- A **Create >** (also shown as **>** / "Connections") dropdown at the top — this is how
  you build the *next* document in the chain without re-typing. ERPNext copies the details
  forward and links back.
- A **Connections** tab/section showing every related document, so you can see, at a
  glance, what has been delivered, billed, and paid against this record.

**e) The right sidebar — your CRM workbench.**
On a saved record the right-hand panel gives you:
- **Assign To** — hand the record to a colleague; this creates a **ToDo** and a
  notification (the heart of follow-up management).
- **Tags** — free labels for filtering (e.g. `hot-lead`, `vip`).
- **Comments / Activity** — internal notes and the full history of who did what.
- **New Email** — send an email that is logged against the record (a **Communication**).
- **Assignment / Follow-up date** — schedule the next touch.

---

## 3. One-time setup checklist

Do these once (most are created by the **Setup Wizard** at install). A document that
refuses to save is almost always missing one of these.

| # | Set up | Where | Why |
|---|--------|-------|-----|
| 1 | **Company** | Setup Wizard / `Company` list | Holds default accounts & currency; every transaction belongs to one. |
| 2 | **Chart of Accounts** | Auto with Company | Needs Debtors, Sales/Income, Tax, Bank/Cash (+ Stock & COGS for goods). |
| 3 | **Warehouse** | `Stock > Warehouse > + New` | A place to hold stock (physical items only). |
| 4 | **Item Group, UOM, Customer Group, Territory** | Each has a list view | Mandatory categories on items/customers. Defaults exist. |
| 5 | **Price List** | `Price List` list | "Standard Selling" exists by default; holds item rates. |
| 6 | **Sales Taxes and Charges Template** | `Accounts > Sales Taxes and Charges Template` | The tax lines (e.g. 20% VAT) auto-applied to sales docs. |
| 7 | **Lead Source** | `Lead Source > + New` | Where leads come from (Website, Referral, Campaign) — for reporting. |
| 8 | **Sales Person / Sales Team** | `Sales Person` (tree) | Assign owners and track commission/targets. |
| 9 | **CRM Settings** | search `CRM Settings` | Defaults: auto-create Prospect, carry-forward of communications, campaign naming, close-by reminders. |

---

## 4. Creating items

You'll create two kinds of item. The difference is **just a couple of checkboxes**, but it
changes the whole downstream flow (a service has no warehouse, no delivery note, no COGS).

### 4a. A stock product (physical goods)

1. Awesomebar → **New Item** (or `Stock > Item > + New`).
2. **Item Code / Item Name** — the identifier (e.g. `Widget-A`).
3. **Item Group** — pick one (e.g. *Products*).
4. **Default Unit of Measure** — e.g. *Nos*.
5. **Maintain Stock** — ✅ **leave ticked**. (This is what makes it a stock item — ERPNext
   will keep a stock ledger for it.)
6. **Allow Sales (Is Sales Item)** — ✅ ticked (so it appears in quotes/orders/invoices).
7. *(Optional)* **Allow Purchase** — ✅ ticked if you also buy it in.
8. **Standard Selling Rate** — type a price here. 💡 On **Save**, ERPNext automatically
   creates an **Item Price** in the Standard Selling list for you.
9. *(Optional, new stock items only)* **Opening Stock** + **Valuation Rate** — fills in
   starting inventory and value on save.
10. **Save (Ctrl + S)**.

⚠️ **Gotcha:** A stock item with a **zero balance cannot be delivered.** Before you can put
it on a Delivery Note you must get inventory into a warehouse — see next box.

#### Getting stock into a warehouse
Pick one:
- **Stock Entry — Material Receipt** *(simplest for opening/found stock):*
  `Stock > Stock Entry > + New` → **Stock Entry Type = Material Receipt** → leave **Source
  Warehouse** blank, set **Target Warehouse** → add the item, **Qty** and **Basic Rate**
  (cost) → **Save** → **Submit**.
- **Purchase Receipt** — when goods arrive against a supplier/Purchase Order
  (`Buying > Purchase Receipt`).
- **Opening Stock** field on the Item (step 9 above).

### 4b. A service item (no inventory)

1. Awesomebar → **New Item**.
2. **Item Code / Item Name** — e.g. `Consulting-Hour`.
3. **Item Group** — e.g. *Services*.
4. **Default Unit of Measure** — e.g. *Nos* or *Hour*.
5. **Maintain Stock** — ⬜ **UNTICK this.** (No stock ledger, no warehouse, no delivery.)
6. **Allow Sales (Is Sales Item)** — ✅ ticked.
7. **Include Item In Manufacturing** — ⬜ untick (not a raw material).
8. **Standard Selling Rate** — set the price (auto-creates the Item Price on save).
9. **Save**.

That's the only real difference. A service item flows **Quotation → Sales Order → Sales
Invoice → Payment** and simply skips the Delivery Note.

| Field | Stock product | Service item |
|---|:---:|:---:|
| **Maintain Stock** | ✅ ticked | ⬜ unticked |
| **Allow Sales** | ✅ | ✅ |
| **Include in Manufacturing** | ✅ (if raw material) | ⬜ |
| **Needs warehouse / inventory** | Yes | No |
| **Uses Delivery Note** | Yes | No |
| **Creates COGS on delivery** | Yes | No |

---

## 5. Pricing & discounts

**How a price reaches a quote:** Item → **Item Price** (a rate tied to a **Price List**) →
the Price List on the customer/quote → the line **Rate** fills in automatically. You can
always type over the rate on the line.

**Set or change a price manually:** `Stock > Item Price > + New` → choose **Item**,
**Price List** (e.g. *Standard Selling*), **Rate**, optional **Valid From/Upto** and a
specific **Customer** for customer-only pricing.

**Automatic discounts — Pricing Rule:** `Accounts > Pricing Rule > + New`.
- **Apply On** — Item Code / Item Group / Brand.
- **Conditions** — e.g. **Min Qty** 10, a **Customer** or **Customer Group**, a date range.
- **Price or Product Discount** — set **Discount %** (or a fixed rate, or a free "buy X get
  Y" item).
- **Priority** — higher numbers win when rules overlap.

> 💡 **Worked example — "10% off when buying 10+":** New Pricing Rule → **Apply On = Item
> Group**, pick *Products* → **Min Qty = 10** → **Rate or Discount = Discount Percentage**,
> **Discount % = 10** → **Save**. Now any quote/order line for that group with qty ≥ 10
> auto-applies a 10% discount.

⚠️ **Gotcha:** The **Max Discount** field on the *Item* caps how much discount can be given;
if a Pricing Rule or manual entry exceeds it, ERPNext blocks the save.

---

## 6. Generating interest: the Lead

A **Lead** is anyone who *might* buy. No money or products yet.

1. `CRM > Lead > + New`.
2. Choose **Person** or **Organization**, then fill the **First/Last Name** or
   **Company Name**.
3. **Email** and **Mobile/Phone** — so you can follow up (and email from the record).
4. **Lead Source** — where it came from (Website, Referral…). Great for later reporting.
5. **Lead Owner** — the salesperson responsible.
6. **Status** — starts at *Lead*/*Open*; you'll move it along (Open → Replied →
   Opportunity → Quotation → Converted, or *Do Not Contact* / *Lost Quotation*).
7. **Save**.

From a saved Lead, the **Create >** menu offers: **Opportunity**, **Quotation**,
**Customer**, **Prospect** (and you can log a Call/Email). Use **Create > Customer** to
convert a Lead into a Customer directly when they're ready to buy.

---

## 7. Lead admin & follow-ups

This is the daily heartbeat of the CRM. All of it lives on the saved Lead (and works the
same on Opportunity/Customer).

- **Assign a lead to someone:** right sidebar → **Assign To** → pick a user → optionally set
  a **Complete By** date → **Assign**. This creates a **ToDo** for them and a notification.
  Reassign or close the ToDo as work progresses.
- **Log a call/email/meeting:** use **New Email** in the sidebar to send + record an email,
  or the **Comment** box to jot an internal note. Everything appears in the **Activity**
  timeline with a timestamp and author — your audit trail.
- **Schedule the next touch:** set a follow-up/**Next Contact** date (or a ToDo with a due
  date) so nothing goes cold.
- **Tag for filtering:** add **Tags** like `hot` or `vip`; you can filter the Lead list by
  tag later.
- **Mark a dead lead:** set **Status** to *Do Not Contact* (or *Lost Quotation* once a quote
  was rejected) so it leaves your active pipeline.
- **Convert:** when qualified, **Create > Opportunity** (to keep nurturing) or **Create >
  Customer / Quotation** (ready to transact).

> 💡 **Manager habit:** filter the Lead/Opportunity list by **Assigned To** and **Status**
> to see each rep's open work and anything stalled.

---

## 8. Opportunity: qualifying the deal

An **Opportunity** turns interest into a tracked deal with a value and a stage.

1. From the Lead, **Create > Opportunity** (pre-fills the contact), or `CRM > Opportunity >
   + New`.
2. **Opportunity From** — Lead or Customer; then pick the **Party**.
3. **Opportunity Type** — e.g. *Sales*.
4. **Items** — add the products/services they're interested in (these carry into the quote).
5. **Sales Stage**, **Probability (%)**, **Expected Closing**, **Opportunity Amount** — your
   forecasting fields.
6. **Save.** Then **Create > Quotation** when you're ready to make a formal offer.

**Losing a deal:** open the Opportunity → set **Status = Lost** → choose a **Lost Reason**
(e.g. *Price*, *Timing*). This keeps your win/loss reporting honest.

> **Prospect** (optional): a company-level container that groups several Leads/contacts and
> Opportunities for one organisation. Create via **Create > Prospect** from a Lead if you
> deal with big accounts that have many contacts.

---

## 9. Quotation (deep-dive)

The **Quotation** is your itemised, priced offer.

1. From the Opportunity (or Lead), **Create > Quotation**, or `Selling > Quotation > + New`.
2. **Quotation To** — *Customer*, *Lead*, or *Prospect* — then pick the party.
3. **Items** — add each item. The **Rate** auto-fills from the Price List; matching
   **Pricing Rules** apply discounts automatically. Set **Qty**.
4. **Valid Till** — the date the offer expires.
5. **Taxes and Charges** — choose your tax template; totals recalculate automatically.
6. **Terms** — optional terms & conditions.
7. **Save**, then **Submit** (status Draft → **Open**).
8. **Print / Email:** use the **Print** icon for a PDF, or sidebar **New Email** to send it
   (the quote can be attached) — this is logged on the record.

**Revisions:** to change a submitted quote, **Cancel** then **Amend** (creates a new
version), or just start a fresh quotation. **Losing it:** set **Status = Lost** with a
reason. **Winning it:** **Create > Sales Order**.

⚠️ **Gotcha:** You can only convert a quotation to an order if it's **Submitted** and not
**Expired** (past *Valid Till*).

---

## 10. Sales Order

The **Sales Order** is the confirmed deal and the hub for fulfilment + billing.

1. From the submitted Quotation, **Create > Sales Order**.
2. If the buyer was a Lead/Prospect, ERPNext **creates the Customer automatically** now.
3. **Delivery Date** — required.
4. *(Optional)* **Customer's Purchase Order No**.
5. Check items, quantities, and the **Set Warehouse**.
6. **Save**, then **Submit.** Status becomes e.g. *To Deliver and Bill*; the meters
   **`per_delivered`** and **`per_billed`** sit at 0%. Submitting also runs the customer's
   **credit-limit** check.

From the submitted order, **Create >** offers (among others): **Delivery Note**,
**Sales Invoice**, **Pick List**, **Payment Entry**, **Payment Request**, **Material
Request**, **Purchase Order**, **Project**, **Work Order**.

---

## 11. Delivery Note

> Skip this section entirely for **service items** — there's nothing to ship.

1. From the Sales Order, **Create > Delivery Note**.
2. Check the **Items**, the **Qty** (you may ship part of the order), and the source
   **Warehouse** (it must hold enough stock).
3. **Save**, then **Submit.** On submit:
   - Stock is **deducted** from the warehouse (a Stock Ledger Entry).
   - **COGS** and inventory accounting post (if perpetual inventory is on).
   - The Sales Order's **`per_delivered`** climbs toward 100%.

From the Delivery Note, **Create >** offers **Sales Invoice**, **Packing Slip**, **Delivery
Trip**.

---

## 12. Sales Invoice (deep-dive)

The **Sales Invoice** is the bill. There are three ways to raise it.

**A — From a Delivery Note** (goods already shipped):
From the Delivery Note, **Create > Sales Invoice**. Items pre-fill; leave **Update Stock**
**unticked** (stock already moved at the delivery).

**B — From a Sales Order** (typical for services, or goods you bill before/without a DN):
From the Sales Order, **Create > Sales Invoice**.

**C — Standalone** (walk-in / ad-hoc, no prior order):
`Accounts > Sales Invoice > + New` → pick **Customer** → add **Items**, **Qty**, **Rate**.

**Key checkboxes:**
- **Update Stock** — tick **only** when you're invoicing stock items *without* a separate
  Delivery Note (the invoice then reduces inventory itself). Set the **Warehouse**.
  ⚠️ If a Delivery Note already moved the stock, leave this **unticked** or you'll
  double-count.
- **Include Payment (POS)** (`is_pos`) — tick for retail to record payment on the same
  screen (choose a **POS Profile**).

**Finish:** set **Payment Terms / Due Date** → **Save** → **Submit.** On submit:
- Debits **Accounts Receivable** (the customer owes you); credits **Sales/Income** and
  **Tax** accounts.
- The Sales Order's **`per_billed`** climbs toward 100%.
- The invoice status becomes **Unpaid**.

**Returns / credit notes:** open the original invoice → **Create > Sales Invoice** and tick
**Is Return** (or use the **Return** action). Quantities and accounting reverse.

From a submitted invoice, **Create >** offers **Payment Entry**, **Payment Request**,
**Dunning** (payment reminders), **Journal Entry**.

---

## 13. Payment Entry

1. From the submitted Sales Invoice, **Create > Payment** (or `Accounts > Payment Entry >
   + New`).
2. **Payment Type** — *Receive*.
3. **Party Type / Party** — *Customer* / the customer.
4. **Paid To** — your **Bank** or **Cash** account.
5. **References** — the invoice is auto-linked with its **Outstanding Amount**; allocate the
   full or a partial amount.
6. **Save**, then **Submit.** On submit:
   - Debits **Bank/Cash**, credits **Receivable** (clears the debt).
   - The invoice flips to **Paid** (or *Partly Paid*).
   - Once everything is delivered, billed and paid, the Sales Order shows **Completed**. 🎉

---

## 14. Pipeline & reporting

What a manager watches:

- **Lead / Opportunity Kanban:** open the **Opportunity** (or Lead) list → switch the view
  (top-right) to **Kanban**, grouped by **Status** or **Sales Stage**. Drag cards between
  columns to update stage — this *is* your visual pipeline.
- **Sales Funnel:** `CRM > Sales Funnel` — a funnel chart of how many deals sit at each
  stage and the conversion between them.
- **List filters & "Assigned To":** filter any list by **Status**, **Owner / Assigned To**,
  **Territory**, or **Tag** to review each rep's workload and spot stalled records.
- **Key selling reports** (Awesomebar → type the name):
  - **Sales Analytics** — sales by customer/item/territory over time.
  - **Sales Order Analysis** — pending delivery/billing per order.
  - **Item-wise Sales History** — what's selling.
  - **Customer Credit Balance** — who's near their credit limit.
  - **Sales Person Commission Summary** — commissions by rep.
- **Customer dashboard:** open any **Customer** → the dashboard tab shows linked
  Opportunities, Quotations, Orders, Invoices, and Payments in one place.

---

## 15. Common variations

- **Service business (no inventory):** Sales Order → Sales Invoice → Payment. No Delivery
  Note, no stock/COGS.
- **Retail / Point of Sale:** one Sales Invoice with **Include Payment (POS)** ticked
  handles billing, stock reduction, and cash at once.
- **Direct invoice (skip the DN):** Sales Order → Sales Invoice with **Update Stock**
  ticked.
- **Returns / credit notes:** a Delivery Note or Sales Invoice flagged **Is Return**
  reverses the original.

---

## 16. Daily / weekly manager checklist

**Daily**
- Clear your **ToDo / Assigned To** list; reassign anything stuck.
- Work new **Leads** (assign an owner, log first contact, set a follow-up date).
- Move **Opportunities** along their **Sales Stage**; record **Lost** reasons promptly.
- Send/track **Quotations**; chase ones nearing **Valid Till**.

**Weekly**
- Review the **Sales Funnel** and **Sales Analytics** for trends.
- Check **Sales Order Analysis** for orders awaiting **delivery** or **billing**.
- Check **Customer Credit Balance** before approving large new orders.
- Tidy data: dedupe leads, close dead records (*Do Not Contact* / *Lost*), confirm owners.

---

## 17. Prerequisite quick-reference table

| To create… | You first need… |
|---|---|
| **Item (stock)** | Item Group, UOM, a Warehouse + inventory loaded |
| **Item (service)** | Item Group, UOM |
| **Customer** | Customer Group, Territory |
| **Quotation** | An Item with a price, and a Lead/Prospect/Customer |
| **Sales Order** | A submitted Quotation (or make it directly), a Customer |
| **Delivery Note** | A stock Item with available balance in a Warehouse |
| **Sales Invoice** | Company default accounts (Debtors, Income, Tax) |
| **Payment Entry** | A Bank/Cash account and an unpaid Invoice |

---

## 18. Glossary

- **Doctype** — a type of record (Customer, Sales Order…).
- **Master / Transaction** — masters are reusable reference data (Item, Customer);
  transactions are events (Order, Invoice).
- **Draft / Submit / Cancel / Amend** — Draft = editable, no effect; Submit = locked and
  live; Cancel = reverse a submitted doc; Amend = make a corrected copy.
- **Lead → Opportunity → Quotation → Sales Order → Delivery Note → Sales Invoice → Payment
  Entry** — the seven-document sales chain.
- **Prospect** — a company-level grouping of Leads/Opportunities for one account.
- **Stock vs Service item** — *Maintain Stock* ticked vs unticked; only stock items use
  warehouses, delivery notes, and COGS.
- **Warehouse / Stock Ledger** — where inventory lives / its running record.
- **Price List / Item Price / Pricing Rule** — named rate list / a specific item rate /
  automatic discount logic.
- **Accounts Receivable (Debtors)** — money customers owe you.
- **COGS** — cost of the goods you delivered, booked as an expense.
- **`per_delivered` / `per_billed`** — the Sales Order's shipped% and invoiced% meters.
- **ToDo / Assign To** — the task + ownership mechanism that drives follow-ups.
- **Lead Source / Sales Stage / Lost Reason** — reporting dimensions for where deals come
  from, how far they've progressed, and why they were lost.

---

*This manual describes the standard ERPNext CRM and selling flow. Exact field labels may
vary slightly with your ERPNext version and any customisations on your site.*
