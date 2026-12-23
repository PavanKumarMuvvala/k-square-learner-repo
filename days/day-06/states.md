# The new claim flow, as a state machine

A **state** is where a claim is right now (like the status of a food order: placed, preparing, out for delivery, delivered).
A **move** takes a claim from one state to the next. Each move is triggered by a person, plain code, or AI.

## States

Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected, Paid

## Moves

Fill in who or what triggers each move: **person**, **code** or **AI**.

| From | To | When | Triggered by |
|---|---|---|---|
| Received | Documents incomplete | a required document is missing | code, AI |
| Received | Ready for assessment | all required documents are there | code, AI |
| Documents incomplete | Ready for assessment | the customer sends the missing document | code |
| Ready for assessment | Approved | amount up to Rs 1 lakh, handler agrees | person |
| Ready for assessment | Awaiting supervisor | amount above Rs 1 lakh | code |
| Awaiting supervisor | Approved | supervisor agrees | person |
| Awaiting supervisor | Ready for assessment | supervisor sends it back | person |
| Ready for assessment | Rejected | not covered by the policy | person |
| Approved | Paid | payment confirmed by Finance | code |

**Why these triggers:** whether a document is missing can be a plain checklist (code) or AI reading the customer's email and suggesting what is missing — but the suggestion is only that, a suggestion. Money and accountability (approve, reject, send back) always stay with a person. Plain facts (the document arrived, the amount is above Rs 1 lakh, Finance confirmed payment) are fixed rules in code.

**One move that must never happen:** Received → Paid. A claim that just arrived has had no document check, no assessment and no approval — nobody has looked at it, so no one can have decided to pay it. This is why the flow lists allowed moves only: anything not on the list is refused.
