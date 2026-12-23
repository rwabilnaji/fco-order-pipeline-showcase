# Order-to-FCO Pipeline

I built this to stop handling every order request by hand. A customer fills in the order form on the website, and a few minutes later they have a ready-to-sign offer (FCO, Full Corporate Offer) in their inbox. After that the system follows up on its own.

This repo only explains the project. The Make scenarios, the Apps Script, the templates and the sample data are in a private repo, and I can share them on request.

## Why I built it

We are a small sales team in a wholesale trading business. Every order request from the website meant the same routine: check if the customer is already in our sheet, add them if not, open a deal, write the offer with a reference number, price, quantity, packaging, payment terms and an expiry time, email it, and then remember to chase them before it expired.

Some customers sent the same request twice. Sometimes an offer got cancelled and someone had to remember to tell the customer. Requests came in at all hours, so offers went out late and follow-ups slipped.

## How it works

There are five scenarios in Make, all reading and writing the same Google Sheet. The sheet is also our sales tracker.

The first one runs the moment the form is sent. It checks whether we already got that exact request, finds or adds the client, opens the deal, builds the PDF offer through a small Apps Script, waits until the file is actually ready, and emails it. It saves the offer number, the send time and the email thread in the deal row.

The other four run on a schedule:

- Reminder (hourly): if 72 hours have passed and the offer is still not signed, the customer gets one reminder.
- Duplicate check (every 4 hours, 8 AM to 8 PM): an AI step compares a new offer with recent offers to the same client for the same product. If it's identical, the older deal is cancelled. If something is different, it gets flagged for us to look at.
- Stage update (a few times a day): deals that received an offer move to the next stage.
- Cancellation email (hourly): when a deal is cancelled, the customer is told once, as a reply in the same email thread as the offer.

```mermaid
flowchart TD
    A[Website order form] -->|instant| B{{1. Order to offer}}
    B --> C{Already received?}
    C -->|yes| X[Stop: double submission]
    C -->|no| D{Client exists?}
    D -->|yes| E[Add deal]
    D -->|no| F[Add client] --> E
    E --> G[Fill template and export PDF]
    G --> H{PDF ready?}
    H -->|wait and check again| H
    H -->|yes| I[Email the offer]
    I --> J[(Tracker: offer number, send time, email thread)]
    J --> K{{2. Reminder<br/>after 72 h, unsigned}}
    J --> L{{3. Duplicate check<br/>AI compares recent offers}}
    L -->|identical| M[Cancel older deal]
    L -->|different| N[Flag for review]
    J --> O{{4. Stage update}}
    M --> P{{5. Cancellation email<br/>same thread, once}}
```

Tools: Make, Google Sheets, Google Docs, Google Apps Script, Gmail, the AI module in Make and a Make Data Store.

## What went wrong and how I fixed it

The PDF wasn't always ready when the email went out. The document service sometimes needs a few extra seconds, so an early version could send an email before the file existed. Now the scenario waits, checks, waits once more, and only sends if the file is really there.

Cancelled deals kept showing up in every hourly run, so the same customer could have been told twice. I added a Data Store that remembers which deals were already emailed. The scenario checks it before sending and adds the deal after.

I wanted the whole conversation with a customer in one place. So I save the Gmail thread ID with the deal, and the cancellation goes out as a reply in that thread. If there's no thread ID, it sends a new email.

Some forms fire twice. The very first step looks for a deal with the same submission time and product and stops if it finds one.

Customers write "N/A", "n/a" or "not available" in free-text fields. Those get cleaned up before they reach the document, so the offer doesn't look messy.

I only use AI where a rule can't do the job. Deciding whether two orders are "the same" is fuzzy, so that part goes to the AI step, but it has to answer in one strict line (OK, CANCEL|id or REVIEW|id|reason) that the router can read. Everything else is plain rules.

I tested every change with obviously fake orders, checked the PDF and the emails, and deleted the test rows after.

## Result

Offers now go out within minutes, even at night. Every request sits in the tracker with its offer number, send time and stage, and nobody has to remember the reminders, duplicates or cancellations.
