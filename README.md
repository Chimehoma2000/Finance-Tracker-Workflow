# PROJECT AIM

1. Extract details from each transaction invoice that comes in as mails and log details of each transaction into a prepared google sheet. (Automatic data entry)
2. Check for a given monthly budget threshold overshoot and immediately send a critical level alert (Mail).

---

## WORKFLOW/NODES

### Gmail (Trigger)
Workflow is activated when email that matches criterion/criteria is received.

**Criterion:** The sender email should match `reply@kuda.com`, which is the reply email for Kuda Bank.

### Filter
Email subject must contain **"Transaction Notification"** OR **"POS"**

### Gmail (Assign label)
Any mail that passes the former node gets assigned a label for identification and sorting purposes.

### IF (Debit/Credit)
If Mail body contains **"Just sent you"** then `TRUE` (CREDIT) ELSE `FALSE` (DEBIT)

### DEBIT < IF (Classify Airtime) >
If Mail body contains **"Airtime"** then `TRUE` (AIRTIME) ELSE `FALSE` (IF NODE)

### IF (Classify POS)
If Mail body contains **"POS"** then `TRUE` (POS WITHDRAWAL) ELSE `FALSE` (SENT FUNDS)

### Merge
Takes the output of all the populated columns as input and summarizes details.

---

## Overview

Details such as:
- Date
- Status (Credit/Debit)
- Transaction amount
- Beneficiary Name
- Recharge Number
- Transaction description

Were extracted and logged into an already prepared google sheet for database.

**JSON Expressions** were used to log Dynamic inputs.
