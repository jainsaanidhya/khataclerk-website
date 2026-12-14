---
layout: article
title: "How to Check GSTR-1 and GSTR-3B Reports in TallyPrime Before Filing"
seo_title: "GSTR-1 and GSTR-3B in TallyPrime: Pre-Filing Checklist"
description: "Check GSTR-1 and GSTR-3B in TallyPrime before filing: open the reports, fix uncertain transactions, compare Return and Nature View, and review them remotely."
date: 2026-12-14
categories:
  - Tally Tutorials
author: "KhataClerk Team"
permalink: /resources/gstr-1-gstr-3b-report-in-tally/
faq:
  - q: "Where do I find the GSTR-1 and GSTR-3B reports in TallyPrime?"
    a: "The quickest way in any TallyPrime release is to press **Alt+G (Go To)** and type GSTR-1 or GSTR-3B. The menu path under Display More Reports differs between releases, so Go To is the most reliable option."
  - q: "What is the difference between Return View and Nature View?"
    a: "Return View arranges the figures in the sections of the GST return, such as GSTR-3B sections 3.1, 3.2 and 4. Nature View groups the same transactions by their nature in your books. In TallyPrime, press **F5** to switch between the two views."
  - q: "What are uncertain transactions in the GSTR-1 report?"
    a: "Uncertain transactions are vouchers that TallyPrime cannot place in a return section because GST information is missing or inconsistent, for example when the tax entered does not match the computed tax. Drill down from the section, correct the vouchers and they move into the right section."
  - q: "Can KhataClerk file GSTR-1 or GSTR-3B?"
    a: "No. KhataClerk's GST Reports only reads TallyPrime's own GSTR-1 and GSTR-3B reports so they can be reviewed, printed and exported. It does not file returns, and its Excel, CSV and JSON downloads are review copies, not files for uploading to the GST portal."
  - q: "Does the KhataClerk GST report include entries made directly in Tally?"
    a: "Yes. The report is fetched from TallyPrime for the selected company and period, so it includes every voucher in that company, whether it was posted through KhataClerk or entered directly in Tally."
  - q: "What do I need for KhataClerk to fetch GST reports from Tally?"
    a: "The KhataClerk App Bridge must be running and up to date where it can reach TallyPrime, whether Tally is on a local computer, an office server or a hosted cloud server. TallyPrime must be open with the company loaded, and the company must be connected to your KhataClerk workspace. TallyPrime 5.0 or later is supported."
  - q: "Does KhataClerk reconcile GSTR-3B with GSTR-2B?"
    a: "Not currently. GST Reports shows the GSTR-1 and GSTR-3B figures from your books in TallyPrime. Compare the input tax credit in GSTR-3B with GSTR-2B on the GST portal as part of your filing review."
---

Before every GST filing, someone has to answer one question: **do the figures in Tally match what we are about to file?**

In TallyPrime, the answer lives in two reports. **GSTR-1** shows your outward supplies, and **GSTR-3B** summarises tax liability and input tax credit for the period. Checking them carefully, and fixing what they flag, is what prevents notices, mismatches and revised returns later.

**To check GSTR-1 and GSTR-3B in TallyPrime, press Alt+G and open each report for the return period. Resolve every uncertain transaction, confirm the GST registration and party GSTINs, then compare GSTR-1's outward supplies with section 3.1 of GSTR-3B before filing.** Switch between Return View and Nature View with F5 to check the figures both by return section and by books.

This guide covers that review step by step, the checks worth doing every month, and how KhataClerk lets you review the same TallyPrime reports from a browser, without opening Tally on every client's computer.

## GSTR-1 and GSTR-3B: What Each Report Shows

| | GSTR-1 | GSTR-3B |
|---|---|---|
| What it reports | Details of outward supplies: sales, credit and debit notes, exports, advances | Summary of outward tax liability, inward supplies under reverse charge and eligible input tax credit |
| Level of detail | Invoice and section level, including B2B, B2C, credit/debit notes, HSN summary and document summary | Section totals, such as 3.1 outward supplies, 3.2 inter-state supplies and 4 eligible ITC |
| What to check it against | Your sales register and party GSTINs | GSTR-1 for outward supplies, and GSTR-2B on the portal for input tax credit |

Filing deadlines and the return form itself are governed by GST law and the GST portal. TallyPrime's reports prepare and summarise the data from your books; they do not replace the review.

## How to Check the GSTR-1 Report in TallyPrime

### Step 1: Open GSTR-1 for the right period

Press **Alt+G (Go To)**, type **GSTR-1** and press Enter. Press **F2** to set the period to the return month or quarter.

If the company has more than one GST registration, press **F3** to select the correct company or registration before reviewing anything else.

### Step 2: Check the voucher statistics first

The top of the report shows how TallyPrime has treated the vouchers in the period: those **included** in the return, those **excluded by user**, and **uncertain transactions** that need correction.

Uncertain transactions are the most important number on the screen. These are vouchers with missing or inconsistent GST information, for example a tax amount that does not match the computed tax, or a missing GSTIN.

### Step 3: Fix every uncertain transaction

Drill down into the uncertain transactions, open each voucher and correct the cause: a party GSTIN, a place of supply, a tax rate or a ledger configuration. Corrected vouchers move into the right return section automatically.

Do not move on while uncertain transactions remain. They are vouchers your books contain but your return would not report correctly.

### Step 4: Review the return sections

Go through the sections that apply to your business:

- **B2B invoices:** sales to registered parties, by GSTIN
- **B2C (Large) and B2C (Small):** sales to unregistered customers
- **Credit and debit notes:** for registered and unregistered parties
- **Exports and SEZ supplies,** if applicable
- **HSN/SAC summary:** quantities, values and tax by HSN or SAC code
- **Document summary:** the invoice number series used in the period

Look for anything that seems out of place, such as a large B2C value from a customer you know is registered.

## How to Check the GSTR-3B Report in TallyPrime

### Step 1: Open GSTR-3B for the same period

Press **Alt+G**, type **GSTR-3B** and set the same period with **F2**. Select the registration with **F3** if needed.

### Step 2: Review it in Return View

**Return View** arranges figures in the sections of the GSTR-3B form. Check:

- **3.1 Outward supplies and inward supplies liable to reverse charge:** taxable value and tax by component
- **3.2 Inter-state supplies** to unregistered persons, composition taxpayers and UIN holders
- **4 Eligible ITC:** input tax credit available, reversed and net

### Step 3: Cross-check in Nature View

Press **F5** to switch to **Nature View**. It groups the same transactions by their nature in your books, which makes it easier to spot a transaction that landed in the wrong place. Press **F5** again to return to Return View.

### Step 4: Compare GSTR-3B with GSTR-1

Section 3.1 of GSTR-3B should agree with the outward supplies in GSTR-1 for the same period, after allowing for amendments, advances and other items that legitimately differ. An unexplained difference usually means a voucher was changed after one report was checked, or a transaction was classified differently.

## Pre-Filing Checklist

Run through this list every period, for every GST registration:

| Check | Why it matters |
|---|---|
| Uncertain transactions are zero | Every voucher in your books is reported in a return section |
| The correct registration is selected | Multi-registration companies report each GSTIN separately |
| Party GSTINs are valid | Invalid GSTINs push B2B sales into the wrong section and affect your customers' credit |
| B2B and B2C classification looks right | Registered customers should not appear under B2C |
| HSN summary is complete | HSN reporting requirements apply based on turnover |
| GSTR-1 outward supplies agree with GSTR-3B 3.1 | Differences between the two returns can lead to notices |
| ITC in GSTR-3B agrees with GSTR-2B on the portal | Credit should be claimed only where it is available and eligible |
| The period has not changed since review | Later edits to vouchers change the reports |

Most of these problems start when the voucher is entered. Clean GST data at the point of entry, with correct GSTINs, rates and ledgers, is what keeps the monthly review short. [How to Automate Purchase Entries in TallyPrime](/resources/automate-purchase-entry-tally-prime/) covers how GST details are checked as invoices are processed.

## The Problem for CA Firms and Remote Teams

TallyPrime's reports can only be viewed inside TallyPrime, whether it runs on a local computer, an office server or a hosted cloud server. For a business owner checking one company, that is fine.

For a CA firm or an accounts team, it means:

- Opening each client's Tally, logging in to each hosted server, or asking the client to share their screen, every return period
- Copying figures into spreadsheets to keep a review file
- Partners or reviewers who are not at the client's computer seeing nothing until someone sends a screenshot

## How KhataClerk Shows TallyPrime's GST Reports in Your Browser

KhataClerk's **GST Reports** page fetches the GSTR-1 and GSTR-3B reports directly from TallyPrime through the KhataClerk App Bridge, the small Windows application that connects your workspace to Tally. You review the same figures Tally calculated, from any browser.

### 1. Choose the report, period and view

Open **GST Reports** in your workspace and choose a report:

- **GSTR-1**
- **GSTR-3B**, in Return View with the statutory sections expanded
- **GSTR-3B Summary**, in Nature View

Select **This month**, **Previous month** or a **Custom** date range, and switch between **Return View** and **Nature View**, matching the views in TallyPrime.

### 2. Fetch from Tally

Click **Fetch from Tally**. KhataClerk asks TallyPrime for its own report for that company and period, and shows the result:

- **GSTR-1:** voucher counts with Tally's summary count, taxable value, tax components, total tax amount and invoice amount, section by section
- **GSTR-3B Return View:** the section 3.1 figures read directly from Tally, including taxable value, tax amount, IGST, CGST, SGST/UTGST and cess, followed by the detailed sections

The figures are TallyPrime's own. KhataClerk does not add up rows or recalculate tax, and **blank values stay blank** instead of being shown as zero. If Tally returns a completely blank report, KhataClerk highlights it so you can check the period, GST registration and uncertain transactions in Tally.

### 3. Spot registration problems

KhataClerk also reads the GST registration details in the Tally company and warns you when a **GSTIN is invalid or does not match**, before you rely on the report.

### 4. Print or export for your review file

**Print** the report, or download it as **Excel**, **CSV** or **JSON** to keep with your working papers. Downloads and printouts identify the report, view and period.

### It includes everything in the Tally company

The report covers **every voucher in the selected Tally company** for the period, whether it was posted through KhataClerk or entered directly in Tally. You are reviewing your books, not just KhataClerk's part of them.

### It changes nothing in Tally

Fetching a report is **read-only**. It does not change vouchers, masters, company settings or saved report configurations in TallyPrime.

## What KhataClerk's GST Reports Does Not Do

- **It does not file returns.** Filing still happens on the GST portal or through your usual filing process.
- **Downloads are review copies.** The Excel, CSV and JSON files are not in a format for uploading to the GST portal.
- **No voucher drill-down yet.** To correct an uncertain transaction, open the voucher in TallyPrime.
- **No GSTR-2A or GSTR-2B reconciliation.** Compare input tax credit with GSTR-2B on the portal.
- **Multiple registrations are left to Tally.** In a company with several GST registrations, KhataClerk does not yet select or verify a particular GSTIN.

## Who Is This For?

- **CA firms** reviewing GSTR-1 and GSTR-3B for many clients, each in its own KhataClerk workspace, without visiting each client's computer
- **Accounts teams** where the person reviewing GST is not the person entering vouchers
- **Business owners** who want to check this month's GST position from a browser before their accountant files

{% include faq.html %}

## Review GST From Your Books, Not From Screenshots

A good GST review is the same every month: open GSTR-1 and GSTR-3B for the right period and registration, clear every uncertain transaction, check GSTINs and classification, and confirm the two returns agree before filing.

KhataClerk brings TallyPrime's own reports into your browser, unchanged, so you and your team can do that review, print it and keep a record for every client, without opening each company's Tally.

**[Try KhataClerk free](https://app.khataclerk.com/signup)**. The free plan includes 20 pages, with no card required.

---

## Further Reading

- [How to Automate Purchase Entries in TallyPrime](/resources/automate-purchase-entry-tally-prime/)
- [Tally Data Entry Automation: What Can Be Automated?](/resources/tally-data-entry-automation/)
- [How to Record Contract Note Entries in TallyPrime](/resources/contract-note-entry-in-tally/)
- [TallyHelp: GSTR-1 Report in TallyPrime](https://help.tallysolutions.com/gstr-1-report-in-tallyprime/)
- [TallyHelp: GSTR-3B Report in TallyPrime](https://help.tallysolutions.com/gstr-3b-report/)
