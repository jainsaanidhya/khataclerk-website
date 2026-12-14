---
layout: article
title: "How to Record Contract Note Entries in TallyPrime"
seo_title: "Contract Note Entry in TallyPrime: Step-by-Step Guide"
description: "Learn how to record a broker contract note in TallyPrime with a worked journal entry, charge ledgers and settlement checks, and how KhataClerk automates it."
date: 2026-12-14
categories:
  - Tally Tutorials
author: "KhataClerk Team"
permalink: /resources/contract-note-entry-in-tally/
faq:
  - q: "Which voucher is used for a contract note entry in TallyPrime?"
    a: "A Journal voucher is commonly used because one contract note can contain purchases, sales, several charges and a single net amount payable to or receivable from the broker. The purchase and sales lines carry stock item allocations when shares are maintained as stock-in-trade. Some businesses use Purchase and Sales vouchers instead; follow the method your accountant has approved."
  - q: "How do I record brokerage, STT and other charges from a contract note?"
    a: "Each charge on the contract note, such as brokerage, securities transaction tax (STT), exchange transaction charges, SEBI turnover fees, stamp duty and GST, can be debited to its own ledger in the same Journal. Whether a charge is expensed or added to the cost of the shares is an accounting decision your accountant should confirm."
  - q: "Can I import a password-protected contract note PDF into KhataClerk?"
    a: "Yes. When KhataClerk cannot open a contract note PDF, it asks for the PDF password during extraction. The password is used only for that extraction request. It is not saved or logged, and the original file stays stored as uploaded."
  - q: "Does KhataClerk support futures and options (F&O) contract notes?"
    a: "KhataClerk recognises F&O rows and records them as accounting-only Journal lines without stock allocations. It does not calculate futures mark-to-market or option profit and loss, so the entries must reconcile with the settlement printed on the contract note before they can be pushed."
  - q: "What happens if the journal does not match the net amount on the contract note?"
    a: "KhataClerk blocks the push. The broker line must match the printed net amount payable or receivable exactly, to the paise. It does not add an automatic balancing or rounding entry; the difference has to be corrected in review."
  - q: "Do I need stock items in Tally before posting contract notes?"
    a: "For delivery equity, yes. Each security must map to an existing stock item in the Tally company, and earlier holdings, including opening stock, must already be in Tally before a sale can be posted. Tally then calculates stock valuation."
---

Every time you buy or sell shares through a stockbroker, you receive a **contract note**. For a business that trades in shares, or an accountant who keeps books for one, each contract note has to become an accounting entry in TallyPrime.

That entry is more involved than a normal purchase bill. One contract note can contain several trades, half a dozen statutory charges and a single net amount that must match what the broker actually debits or credits.

**To record a contract note in TallyPrime, create a Journal voucher dated on the trade date. Debit the purchase ledger (with stock item allocations) for shares bought, credit the sales ledger for shares sold, debit a separate ledger for each charge, and credit or debit the broker with the net amount printed on the note.** The broker line should match the contract note exactly.

This guide explains each step with a worked example, the mistakes that usually cause mismatches, and how KhataClerk automates the entry while keeping the accountant in control.

## What Is a Contract Note?

A contract note is the confirmation a SEBI-registered stockbroker issues for trades executed on your behalf. Most brokers send it as an electronic contract note, usually a password-protected PDF, at the end of the trading day.

A typical equity contract note contains:

- **Contract note number and trade date**
- **Trade details:** order and trade numbers, security name or ISIN, exchange, buy or sell, quantity and rate
- **Charges:** brokerage, securities transaction tax (STT), exchange transaction charges, SEBI turnover fees, stamp duty and GST on applicable charges
- **Net amount** payable to the broker, or receivable from the broker, for that settlement

Some contract notes show a security-wise summary as well as an execution-wise annexure listing every individual fill. Both describe the same trades, so only one of them should be used for the entry. That detail matters later.

## Before You Start: How Are the Shares Treated in Your Books?

The entry depends on how your business treats the shares:

- **Stock-in-trade:** shares bought and sold as a trading business are recorded through purchase and sales ledgers, with each security maintained as a stock item. Tally then tracks quantities and stock valuation.
- **Investments:** shares held as investments are usually recorded against investment ledgers rather than purchases and sales.

The tax and accounting treatment is a decision for your accountant. **This guide, and KhataClerk's contract note feature, follow the stock-in-trade approach.** If you hold shares as investments, confirm the treatment you want before automating anything.

## Set Up These Masters in TallyPrime First

Create the following masters once. The ledger groups below are common choices; follow your company's chart of accounts.

| Master | Typical group or setting | Used for |
|---|---|---|
| Broker ledger | Sundry Creditors | Net amount payable to, or receivable from, the broker |
| Purchase ledger, for example "Purchase of Shares" | Purchase Accounts | Shares bought |
| Sales ledger, for example "Sale of Shares" | Sales Accounts | Shares sold |
| Charge ledgers: Brokerage, STT, Exchange Charges, SEBI Fees, Stamp Duty, GST on Brokerage | As decided by your accountant | Each charge on the contract note |
| Stock item for each security | With a unit such as Nos | Quantity and rate of shares |

If your business holds shares from before it started recording them in Tally, enter them as **opening stock** first. A sale cannot be valued correctly if Tally does not know the shares were held.

## How to Record a Contract Note in TallyPrime: Step by Step

### Step 1: Open a Journal voucher

Go to **Gateway of Tally > Vouchers** and press **F7 (Journal)**. Set the voucher date to the **trade date** on the contract note, not the date you received it.

### Step 2: Debit the purchase ledger for shares bought

Select the purchase ledger as a debit. In the stock item allocation, select the stock item for the security and enter the quantity and rate from the contract note. The amount should be **quantity × rate**.

### Step 3: Credit the sales ledger for shares sold

If the contract note includes sales, select the sales ledger as a credit and allocate the outgoing quantity and rate to the stock item.

### Step 4: Debit each charge ledger

Enter each charge on a separate line: brokerage, STT, exchange transaction charges, SEBI turnover fees, stamp duty and GST. Separate lines make it easier to check the entry against the contract note and to report on charges later.

### Step 5: Credit or debit the broker with the net amount

Select the broker ledger for the balancing line:

- **Credit** the broker if you owe the broker money for the settlement.
- **Debit** the broker if the broker owes you, for example when sales exceed purchases.

Then compare this amount with the **net amount on the contract note**. If it does not match to the paise, something is missing or wrong. Do not force a rounding line to make it balance.

### Step 6: Add a narration and save

Record the contract note number and trade date in the narration so the entry can be traced back to the document, then save with **Ctrl+A**. The payment to or from the broker is recorded separately, as a Payment or Receipt voucher, when the money actually moves.

## Worked Example: A Delivery Purchase

Suppose a contract note shows one delivery purchase: **100 shares of ABC Ltd at ₹250.00**. The charges below are illustrative; statutory rates change, so always use the figures printed on your contract note.

| Item on contract note | Amount (₹) |
|---|---:|
| 100 shares of ABC Ltd at ₹250.00 | 25,000.00 |
| Brokerage | 20.00 |
| Securities transaction tax (STT) | 25.00 |
| Exchange transaction charges | 0.81 |
| SEBI turnover fees | 0.03 |
| Stamp duty | 3.75 |
| GST at 18% on brokerage, exchange charges and SEBI fees | 3.75 |
| **Net amount payable to broker** | **25,053.34** |

The Journal voucher in TallyPrime would be:

| Ledger | Debit (₹) | Credit (₹) |
|---|---:|---:|
| Purchase of Shares (ABC Ltd: 100 Nos @ ₹250.00) | 25,000.00 | |
| Brokerage | 20.00 | |
| Securities Transaction Tax | 25.00 | |
| Exchange Transaction Charges | 0.81 | |
| SEBI Turnover Fees | 0.03 | |
| Stamp Duty | 3.75 | |
| GST on Brokerage | 3.75 | |
| Broker | | 25,053.34 |
| **Total** | **25,053.34** | **25,053.34** |

The broker credit of ₹25,053.34 equals the net amount payable printed on the contract note, so the entry is complete.

If the same contract note also contained a sale, the sale would appear as a credit to the sales ledger, and the broker line would carry the **net** of all purchases, sales and charges. When that net is in your favour, the broker is debited instead of credited.

## Why Contract Note Entries Go Wrong

Contract notes are dense documents, and small slips cause mismatches that take time to trace:

- **Counting trades twice.** When a contract note includes both a security-wise summary and an execution-wise annexure, entering both doubles the trade.
- **Missing a charge.** Stamp duty, SEBI fees and exchange charges are small and easy to overlook, but the broker's net amount will not match without them.
- **Rounding differences.** Calculating each trade as quantity × rate and rounding inconsistently can leave a difference of a few paise.
- **Using the wrong date.** Entries should follow the trade date. Posting notes out of date order can also affect stock valuation for later sales.
- **Selling shares Tally does not know about.** If opening stock or an earlier purchase is missing, the sale cannot be valued correctly.
- **Mixing equity delivery and derivatives.** Futures and options trades are not stock movements and should not be recorded as stock item allocations.

For a few notes a month, careful manual entry works. For an active trading account, or an accountant handling several clients' brokers, it quickly becomes repetitive work where every mistake shows up as a reconciliation problem. For a broader comparison, see [Manual vs Automated Accounting Entries in TallyPrime](/resources/manual-vs-automated-accounting-tally/).

## How KhataClerk Automates Contract Note Entries

KhataClerk reads the contract note, prepares the Journal for review and sends the approved entry to TallyPrime through its App Bridge, a small Windows application that connects KhataClerk to your Tally company.

### 1. Upload the contract note

In KhataClerk, open **Upload**, choose **Contract Note** as the document type and upload the file. Contract notes are supported as **PDF, PNG, JPEG and WebP** files.

If the PDF is password-protected, KhataClerk asks for the **PDF password** when extracting it. The password is used only for that request; it is never saved or logged.

### 2. Review trades and charges beside the original

KhataClerk extracts the trades and charges and shows them next to the original document. When a contract note has both a summary and an execution-wise annexure, **the individual executions are used and the summary is kept only as evidence**, so trades are not counted twice.

Trade amounts are calculated as quantity × rate and rounded once to the paise. The amount printed on the contract note is kept alongside for comparison.

### 3. Map stock items and ledgers once

Select the existing stock item for each security and the broker, purchase, sales and charge ledgers from your Tally company. **KhataClerk remembers these mappings**, so the next contract note from the same broker needs far less work.

### 4. Check the journal preview

Before anything is sent to Tally, KhataClerk shows the debit and credit preview of the Journal. Posting is blocked until the essentials are right:

- Trade date and contract note reference are present.
- Every line maps to a valid ledger, and delivery equity rows map to stock items.
- Quantities, rates and amounts are valid, and no execution appears twice.
- **The broker line matches the printed net amount exactly, to the paise.** There is no automatic balancing entry.

### 5. Push to Tally

Click **Push to Tally**. KhataClerk sends the Journal to TallyPrime through the App Bridge and shows Tally's import result, including Tally's own message if it rejects the entry. When you push several contract notes together, **they are posted in order of trade date, oldest first**.

Edits save automatically as you review, so work is not lost if you step away midway.

## What KhataClerk Does Not Do

Being clear about the limits matters as much as the features:

- **INR only.** Contract notes in other currencies are not supported.
- **Delivery equity and recognised F&O.** Equity delivery trades are recorded with stock allocations. F&O trades are recorded as accounting-only lines; **futures mark-to-market and option profit or loss are not calculated.**
- **Charges are separate ledger lines.** They are not automatically added to the cost of the shares, and KhataClerk does not decide GST input tax credit eligibility.
- **Tally owns stock valuation.** KhataClerk does not maintain its own purchase lots or calculate cost. FIFO is the recommended costing method in Tally for this workflow.
- **Payments are separate.** The money paid to or received from the broker is still recorded as a separate Payment or Receipt entry.

As with any accounting automation, your accountant should approve the treatment for your company before you start posting. [Tally Data Entry Automation: What Can Be Automated?](/resources/tally-data-entry-automation/) covers where human judgement still matters in general.

## Who Is This For?

- **Businesses that trade in shares** as stock-in-trade and receive contract notes every trading day
- **Accountants and CA firms** that record brokers' contract notes for several clients, each in its own KhataClerk workspace
- **Teams already using KhataClerk** for purchase invoices who want contract notes in the same review and push workflow. See [How to Automate Purchase Entries in TallyPrime](/resources/automate-purchase-entry-tally-prime/).

{% include faq.html %}

## Record Contract Notes Without Retyping Them

A contract note entry is a balanced Journal: trades at quantity × rate, every charge on its own line and a broker line that matches the printed net amount. Doing it by hand is manageable for a few notes, but it does not scale with daily trading or with many clients.

KhataClerk extracts the trades and charges, remembers your mappings, refuses to post anything that does not reconcile with the contract note, and pushes approved Journals to TallyPrime in date order.

**[Try KhataClerk free](https://app.khataclerk.com/signup)**. The free plan includes 20 pages, with no card required.

---

## Further Reading

- [How to Automate Purchase Entries in TallyPrime](/resources/automate-purchase-entry-tally-prime/)
- [Manual vs Automated Accounting Entries in TallyPrime](/resources/manual-vs-automated-accounting-tally/)
- [Tally Data Entry Automation: What Can Be Automated?](/resources/tally-data-entry-automation/)
- [TallyHelp: Accounting Entries in TallyPrime](https://help.tallysolutions.com/tally-prime/accounting/accounting-entry-tally/)
