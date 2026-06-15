# ERPNext Sales Process — A Beginner's Guide

> **Who this is for:** Someone brand new to ERPNext who needs to understand how a
> sale travels through the system — from a first contact with a potential buyer all
> the way to receiving their money. No prior ERPNext knowledge is assumed. Every term
> is explained the first time it appears.

---

## 1. Introduction

ERPNext records a sale as a **chain of documents**. Each document captures one stage of
the deal, and each one flows into the next. You rarely re-type anything: you create the
next document *from* the previous one, and ERPNext copies the details forward and keeps a
link back so you always have a full history.

This guide walks through that chain in order, explains the words you'll see along the way,
and tells you exactly what to set up first so the whole thing works without errors.

---

## 2. The Big Picture

Here is the full journey of a sale:

```
  Lead   →  Opportunity  →  Quotation  →  Sales Order  →  Delivery Note  →  Sales Invoice  →  Payment Entry
(a contact)  (a deal)       (an offer)     (the order)    (the shipment)    (the bill)       (the cash)
```

| Document        | One-line meaning                                            |
|-----------------|-------------------------------------------------------------|
| **Lead**        | Someone who *might* buy from you.                           |
| **Opportunity** | That interest turned into a tracked deal with a value.     |
| **Quotation**   | A formal, priced offer you send to the buyer.              |
| **Sales Order** | The buyer said yes — a confirmed order.                    |
| **Delivery Note**| Proof you shipped the goods (stock leaves your warehouse).|
| **Sales Invoice**| The bill — the buyer now owes you money.                  |
| **Payment Entry**| You received the money.                                    |

You do **not** have to use every stage. Service businesses skip the Delivery Note. Retail
(point of sale) collapses several steps into one. More on that in section 11.

---

## 3. Key Terms Glossary

Read this once; refer back as needed.

- **Doctype** — A *type* of record in ERPNext (e.g. "Customer", "Sales Order"). Each
  record you create is one document of that type.
- **Master vs Transaction** — A **master** is reference data you set up once and reuse
  (Customer, Item, Warehouse). A **transaction** is an event that happens (Sales Order,
  Invoice). Transactions point at masters.
- **Draft vs Submit** — Every transaction starts as a **Draft** (editable, no real-world
  effect). When you **Submit** it, it locks and takes effect: stock moves, accounting
  entries are created, and earlier documents update. Internally ERPNext calls this
  *docstatus*: `0 = Draft`, `1 = Submitted`, `2 = Cancelled`.
- **Item** — A product or service you sell. Can be a **stock item** (physical, tracked in
  a warehouse) or a **non-stock / service item** (no inventory).
- **Customer** — The person or company that buys from you.
- **Warehouse** — A location where stock (inventory) is held.
- **UOM (Unit of Measure)** — How you count an item: "Nos" (numbers/each), "Kg", "Box".
- **Price List** — A named list of item prices (e.g. "Standard Selling"). ERPNext fills in
  rates from here automatically.
- **Pricing Rule** — An automatic discount or special price triggered by conditions
  (customer, quantity, date, etc.).
- **Chart of Accounts** — Your bookkeeping accounts (sales income, bank, tax, etc.).
- **Debtors / Accounts Receivable** — The account that tracks money customers owe you.
- **COGS (Cost of Goods Sold)** — The cost of the inventory you delivered, recorded as an
  expense when goods ship.
- **`per_delivered` / `per_billed`** — Two progress meters on the Sales Order showing the
  percentage of the order that has been shipped and invoiced. They climb from 0% to 100%
  as you create Delivery Notes and Invoices.

---

## 4. Stage 0 — One-Time Setup

These must exist before any sales document will save. A fresh ERPNext install creates most
of them through the **Setup Wizard**, but here's what each thing is for.

| Setup item | Why it's needed | Where |
|---|---|---|
| **Company** | Holds your default accounts and currency; every transaction belongs to one. | Setup Wizard |
| **Chart of Accounts** | Auto-created with the Company. You need a Debtors, Sales/Income, Tax, and Bank/Cash account (plus Stock & COGS accounts if you sell physical goods). | Auto |
| **Warehouse** | A place to hold stock. Needed only if you sell physical items. | `Stock > Warehouse > New` |
| **UOM** | Unit of measure for items (e.g. Nos). | Usually pre-exists |
| **Item Group** | A category every item must belong to (e.g. "Products"). | Pre-exists |
| **Customer Group** | A category every customer needs (e.g. "Commercial"). | Pre-exists |
| **Territory** | A sales region (e.g. "All Territories"). | Pre-exists |
| **Price List** | A "Standard Selling" list exists out of the box. | Pre-exists |
| **Sales Taxes and Charges Template** *(optional)* | Defines tax lines (e.g. 20% VAT) auto-applied to sales documents. | `Accounts > Sales Taxes and Charges Template` |

> 💡 **Tip:** If you only sell services, you can ignore Warehouse, Stock accounts, and COGS
> entirely.

---

## 5. Stage 1 — Create a Sellable Item

**Where:** `Stock > Item > New` (also reachable from `Selling > Item`).

**Mandatory / important fields:**
- **Item Code / Item Name** — the identifier.
- **Item Group** — pick one (e.g. Products).
- **Default Unit of Measure** — e.g. Nos.
- **Maintain Stock** (checkbox):
  - ✅ ticked = **stock item** (physical goods → uses a warehouse, needs Delivery Notes,
    records COGS).
  - ⬜ unticked = **service / non-stock item** (no inventory, no Delivery Note).
- **Is Sales Item** — ✅ must be ticked, or the item won't appear in sales documents.

**Recommended:**
- **Standard Selling Rate** — set a price here and ERPNext auto-creates an **Item Price**
  in the Standard Selling list. (Otherwise add prices via `Stock > Item Price > New`.)
- **Item Defaults → Income Account** — overrides the company default if needed.
- **Max Discount** — caps how much can be discounted on this item.

> ⚠️ **Gotcha:** For a *stock* item you must get inventory **in** before you can deliver it
> — using a **Purchase Receipt**, a **Stock Entry (Material Receipt)**, or opening stock.
> You cannot deliver an item that has a zero balance in the warehouse.

---

## 6. Stage 2 — Create a Customer

**Where:** `Selling > Customer > New`.

> You can skip this and let ERPNext create the Customer automatically when a Lead/Prospect
> confirms a Quotation or Sales Order — but you can also make it directly.

**Mandatory fields:**
- **Customer Name**
- **Customer Group** (e.g. Commercial)
- **Territory** (e.g. All Territories)

**Useful optional fields:**
- **Customer Type** — Company or Individual.
- **Default Price List / Currency / Payment Terms** — auto-filled onto their orders.
- **Credit Limit** — blocks orders beyond a set amount.
- **Address & Contact** — needed for correct invoices and shipping.

---

## 7. Stage 3 — Lead (the first contact)

**Where:** `CRM > Lead > New`.

A **Lead** is just a contact who might buy from you. No money or products are involved yet.

- **Minimum:** a name (a person's first/last name, or an organization's company name).
- Add **email** and **phone** so you can follow up.
- Set the **Status** (Open, Replied, etc.) and a **Lead Owner**.
- **Save.**

---

## 8. Stage 4 — Opportunity (qualify the deal)

**Where:** From the Lead, click **Create > Opportunity** (this pre-fills the contact), or
`CRM > Opportunity > New`.

An **Opportunity** is the interest turned into a tracked deal.

**Key fields:**
- **Opportunity From** — Lead or Customer.
- **Party** — the actual Lead/Customer.
- **Opportunity Type** — e.g. Sales.
- **Items** — the products/services they're interested in (optional, but they carry into
  the Quotation if you add them).
- **Sales Stage, Probability, Expected Closing, Opportunity Amount** — for pipeline
  tracking.
- **Save.**

---

## 9. Stage 5 — Quotation (the formal offer)

**Where:** From the Opportunity, click **Create > Quotation**, or `Selling > Quotation > New`.

A **Quotation** is your itemized, priced proposal.

**Key fields:**
- **Quotation To** — Customer / Lead / Prospect, then pick the party.
- **Items** — add each item; the rate auto-fills from the Price List, and any matching
  Pricing Rules apply discounts automatically. Set quantities.
- **Valid Till** — the expiry date of the offer.
- **Taxes and Charges** — pick your tax template; totals calculate automatically.

**Save**, then **Submit**. The status moves Draft → Open. You can now **Print / Email** it
to the customer.

---

## 10. Stages 6–9 — From Confirmed Order to Cash

### Stage 6 — Sales Order (the buyer commits)

**Where:** From the submitted Quotation, click **Create > Sales Order**.

The **Sales Order** is the confirmed agreement and the hub for everything after it.

- If the buyer was still a Lead/Prospect, ERPNext **creates the Customer automatically** now.
- **Delivery Date** is required.
- Add the **Customer's Purchase Order No** if they gave you one.
- **Save**, then **Submit**. The order now shows a status like "To Deliver and Bill", with
  `per_delivered` and `per_billed` both at 0%. (Submitting also runs the credit-limit check.)

### Stage 7 — Delivery Note (ship the goods)

> Skip this stage entirely for services / non-stock items.

**Where:** From the Sales Order, click **Create > Delivery Note**.

- Check the **items**, the **quantities** (you can ship part of the order), and the source
  **Warehouse** (it must hold enough stock).
- **Save**, then **Submit**. On submit:
  - Stock is **deducted** from the warehouse.
  - COGS and inventory accounting are recorded (if inventory tracking is on).
  - The Sales Order's `per_delivered` climbs toward 100%.

### Stage 8 — Sales Invoice (bill the customer)

**Where:** Create it from the **Delivery Note** (`Create > Sales Invoice`) for goods, or
directly from the **Sales Order** for services.

- **Items** are pre-filled from the source.
- **Update Stock** checkbox — tick this *only* if you're invoicing directly with no
  Delivery Note (it reduces stock here instead).
- Set **Payment Terms / Due Date**.
- **Is POS** — for retail; lets you take payment on the same screen.
- **Save**, then **Submit**. On submit:
  - Debits **Accounts Receivable** (the customer owes you), credits **Sales/Income** and
    **Tax** accounts.
  - The Sales Order's `per_billed` climbs toward 100%.
  - The invoice's status becomes **Unpaid**.

### Stage 9 — Payment Entry (record the cash)

**Where:** From the submitted Sales Invoice, click **Create > Payment**, or
`Accounts > Payment Entry > New`.

- **Payment Type** — Receive.
- **Party Type / Party** — Customer / the customer.
- **Paid To** — your Bank or Cash account.
- **References** — the invoice is auto-linked with its outstanding amount; allocate full or
  partial.
- **Save**, then **Submit**. On submit:
  - Debits **Bank/Cash**, credits **Receivable** (clearing the debt).
  - The invoice status flips to **Paid** (or Partly Paid).
  - Once everything is delivered, billed, and paid, the Sales Order shows **Completed**.

---

## 11. Prerequisite Checklist

| To create… | You first need… |
|---|---|
| **Item (stock)** | Item Group, UOM, a Warehouse + inventory to deliver |
| **Customer** | Customer Group, Territory |
| **Quotation** | An Item with a price, and a Lead or Customer |
| **Sales Order** | A submitted Quotation (or create it directly), a Customer |
| **Delivery Note** | A stock Item with an available balance in a Warehouse |
| **Sales Invoice** | Company default accounts (Debtors, Income, Tax) |
| **Payment Entry** | A Bank/Cash account and an unpaid Invoice |

---

## 12. The Shortest Viable Path (to test end-to-end)

If you just want to see the whole chain work once:

1. Create **one Item** (with a selling rate).
2. *(If it's a stock item)* load inventory with a **Stock Entry → Material Receipt**.
3. Create **one Customer**.
4. Either go the full CRM route (**Lead → Opportunity → Quotation**) or jump straight to a
   **Sales Order**.
5. **Sales Order → Delivery Note → Sales Invoice → Payment Entry**, submitting each one.

When the Payment Entry is submitted, the Sales Order shows **Completed**. 🎉

---

## 13. Common Variations

- **Service business (no inventory):** Sales Order → Sales Invoice → Payment. No Delivery
  Note, no stock or COGS entries.
- **Retail / Point of Sale:** A single Sales Invoice marked **Is POS** handles billing,
  stock reduction, and cash collection at once — no separate order, delivery, or payment.
- **Direct invoice (no Delivery Note):** Sales Order → Sales Invoice with **Update Stock**
  ticked, so the invoice reduces stock itself.
- **Returns / Credit Notes:** A Delivery Note or Sales Invoice flagged as a *return*
  reverses the original — stock comes back in and the accounting entries flip.

---

## 14. What Happens Behind the Scenes (for the curious)

Two mechanisms make the chain work:

1. **Conversion functions.** Each "Create > …" button runs a `make_*` function that copies
   the right fields into the next document and stores a back-reference, giving you a full
   audit trail from the final payment back to the original Lead. Examples in this codebase:
   - `erpnext/crm/doctype/lead/` and `erpnext/crm/doctype/opportunity/` (Lead/Opportunity → Quotation)
   - `erpnext/selling/doctype/quotation/` (Quotation → Sales Order)
   - `erpnext/selling/doctype/sales_order/` (Sales Order → Delivery Note / Sales Invoice)
   - `erpnext/stock/doctype/delivery_note/` (Delivery Note → Sales Invoice)
   - `erpnext/accounts/doctype/payment_entry/` (Invoice → Payment Entry)

2. **The percentage trackers.** `per_delivered` and `per_billed` on the Sales Order are
   recalculated automatically every time a downstream document is submitted or cancelled.
   They drive the Sales Order's status and tell you at a glance how complete each order is.

---

*This document describes the standard ERPNext selling flow. The exact field labels you see
may vary slightly with your ERPNext version and any customizations on your site.*
