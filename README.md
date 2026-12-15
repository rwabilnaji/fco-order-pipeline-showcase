# Order-to-FCO Pipeline

**In one line:** a no-code sales pipeline that turns a website order into a ready-to-sign offer (FCO, Full Corporate Offer) within minutes, then follows it up on its own.

> This repository explains the project. The full implementation (Make scenarios, Apps Script, templates and sample data) is kept in a private repository and is available on request.

## The problem

A small sales team in a wholesale trading business received order requests through its website. For every request someone had to:

1. Check whether the customer already existed, and add them if not.
2. Create a deal in the tracker.
3. Prepare an offer document with a reference number, price, quantity, packaging, payment terms and a validity window.
4. Email it and remember to chase the customer before it expired.
5. Spot customers who sent the same request twice.
6. Tell the customer when an offer was cancelled.

With requests arriving at any hour, offers went out late and follow-ups were easy to forget.

## How it works

Five automations in Make share one Google Sheet that also serves as the sales tracker:

| # | Automation | Runs | What it does |
|---|------------|------|--------------|
| 1 | Order to offer | Instantly, when the form is sent | Finds or creates the client, creates the deal, generates the PDF offer, emails it and logs the send time |
| 2 | Reminder | Hourly | Emails a reminder when 72 hours have passed and the offer is still unsigned |
| 3 | Duplicate check | A few times a day | An AI step compares a new offer with recent offers to the same client and product, then cancels or flags it |
| 4 | Stage update | A few times a day | Moves deals that received an offer to the next stage |
| 5 | Cancellation email | Hourly | Tells the customer once when a deal is cancelled, replying in the original email thread |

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

## Tools

Make, Google Sheets, Google Docs, Google Apps Script, Gmail, an AI step inside Make, and a Make Data Store.

## Lessons learned

1. **The PDF is not always ready.** The scenario waits, checks, waits again, and emails only when the file really exists.
2. **Never tell a customer twice.** A Data Store remembers which cancellations were already emailed.
3. **Keep the conversation in one thread.** The cancellation email replies in the thread of the original offer.
4. **Double submissions.** Some forms fire twice, so the first step checks whether the same request already exists.
5. **Customers type "N/A".** Free-text answers like "N/A" or "not available" are cleaned up before they reach the document.
6. **Use AI for judgement only.** Everything that can be a rule is a rule; AI only answers "is this the same order?", in a strict one-line format.
7. **Test with fake data.** Every change was tested with clearly fake orders, and the test rows were removed afterwards.

## Results

- Offers reach customers within minutes, day or night.
- Every request is in the tracker with its offer number, send time and stage.
- Reminders, duplicates and cancellations no longer depend on someone remembering.
