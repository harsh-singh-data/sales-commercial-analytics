# Sales & commercial analytics

Sales boards and report automation: decision board, sales flash, E-Com MIS, NPD tracking, AR hygiene

> Case study. The work was done at Sundrop Brands; code and data belong to the company, so this repo covers the problem, the design and the results.

**Stack:** SQL, Python, Apache Superset, Excel automation (openpyxl templates), SharePoint + Power Automate, WhatsApp API

## The problem
Sales and marketing teams lived on hand-built Excel files and morning mails that arrived late and disagreed with each other. I rebuilt them as live boards and scheduled reports that match the originals to the paisa, so teams kept their familiar format and got it earlier.

## How it works
```mermaid
flowchart LR
  ERP[(Oracle ERP<br/>invoices, orders)] --> M[(Sales model<br/>7-level SKU key)]
  T[Targets / AOP<br/>demand plans] --> M
  M --> DB[Decision board<br/>29 months vs FY27]
  M --> SF[Customer Sales Flash]
  M --> MIS[E-Com MIS workbooks<br/>analyst's own templates]
  MIS -->|08:00 daily| L[OneDrive links by mail]
  SP[SharePoint launch list] --> NPD[NPD launch tracker]
```

<!--AUTO-->
## Results
- Put **29 months** of sales vs **FY27 targets** in one board, reconciled to **₹2,210 Cr** to the paisa
- Showed each **area and customer's** billing vs **last month and last year to date** by building Customer Sales Flash
- Replaced Marketing's hand-made **'Total IPC' sheet** with a live **Index / Increment / % contribution** report on the Decision Board
- Replaced **manual Popz/IPC volume mails** to the sales head with a **live SKU / sub-brand volume report**
- Replaced **3 manual daily E-Com MIS mails** (Sales Tracker, Primary Sales Report, Potential Loss) by automating them from the VM twice a day (08:00 and 20:00 IST, each right after a fresh OTIF + Fill Rate refresh, now 4x daily) for 6 marketplace accounts and 4 KAMs, with sales and AOP matching the manual report exactly; rebuilt the analyst's full Excel tracker (7 sheets, **421,861 invoice lines x 58 columns**, 4,694 open-PO lines joined to Oracle orders) and fixed open orders to the Fill Rate board's definition (**₹305-311 L**, not the 401 L that also counted part-billed PO balances); both workbooks now regenerate daily from the analyst's own files as templates (his formulas, pivots and filters intact; closed months match his to **₹0.1 L**) and go out as OneDrive links like his; reverse-engineered his manual stock-allocation sheet (Fresh/Old split, shortfall, lead time, reservations, MSP flag) from **4,294 PO lines**, with most rules reproducing his values on **98-100%** of rows; settled a **₹32 L open-order gap** against the manual report by tracing all **1,543 PO lines** behind it to live Oracle status and proving all **258 part-billed POs** were already billed in primary sales, so they count as closed (a PO is fulfilled once)
- Rebuilt 3 manual daily E-Com MIS mails (Sales Tracker, Primary Sales Report, Potential Loss across **26 depots, 6 accounts**) as one Pulse pipeline that matches the manual sales and AOP figures **to the paisa** (₹356.10 L Dec MTD, ₹2,568 L AOP) while valuing **₹309 L of open orders** on the fill-rate board's own logic; LIVE 8 Dec 2026: Sales Tracker + Primary Sales Report auto-mailed daily at 08:00 IST to the E-Com leads, replacing a manual report that went out at a median of 10:06–10:16 IST and as late as 13:44. *(in progress)*
- Rebuilt **19 months** of E-Com fill rate (from Apr-25) by backfilling missing PO numbers from Oracle to **99.4-100%**
- Flagged **E-Com DSO 37 days (red)** by automating **AR ageing + DSO RAG** across 12 E-Com and 18 MT parties, then extended it to **1,870+ HFS distributors** (30-day sales within 0.2% of the warehouse)
- Load every month's **demand plan for 4 channels** (Dec-26: 4.28 Cr units, 17,406 lines; Jan-27: 4.11 Cr units, 16,704 lines across the first 3 channels) into coverage and fill-rate boards
- Replaced a hand-refreshed **E-Com plan vs run-rate Excel** with a live board rebuilt **every night in ~4 s**, by porting its 5 views (customer, category, SKU and combinations; value, volume or quantity) to a self-contained HTML app, matching the original on **537 of 537 rows**; shows expected month-end sales, gap to plan and sales needed per day
- Cut **Modern Trade plan error from 64% to 48%** and lost sales on orders above plan by **20%** (Sep-Dec back-test) by building a **chain x depot x product-family forecast** that never plans below open customer orders and adds a fill-rate-driven safety buffer; Jan-27 plan covers **3,980 lines**
- Replaced a **hand-built monthly NPD workbook** with a board refreshing **every 15 min** at 0.15% residual
- Tracked **65 launch steps** with owners and escalations by wiring **SharePoint + Power Automate** to Pulse
- Generated **194 field-force incentive messages** with an **approve-before-send** step by building a WhatsApp pipeline
- Cut sales-report turnaround from **days to same-day** by automating recurring reports in **Python**
<!--/AUTO-->
