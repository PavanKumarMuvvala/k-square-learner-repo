# Day 7 field report: would a handler use it?

Copy this template, fill it in with your own words, and hand it in as `days/day-07/report.md` in your fork.

Write it for the COO of Meridian Mutual and her claims team. They know claims very well. They did not see your test.

**Rules:**

- Plain words first. Explain a technical term the first time you use it.
- Every number comes from your Day 6 queries or today's worksheet. No guesses.
- Say clearly what is real and what is only a prototype.
- You may use AI to check your understanding. You must be able to explain every sentence without it.

---

## 1. Summary for the COO (4 to 6 lines)

**Change — not commit yet.** A senior handler (played by an AI chat set up with Sunita's rules: oldest complete claim first, every amount must match the bill, nobody approves while a document is missing) clicked through the three screens. The flow matched how she works: she picked C-1204 first, the complete claim that had waited longest. But the screen told her the amounts matched when the Sahyadri Hospital bill says Rs 14,650 less, and she refused to risk her name on it: "You will not be sitting next to me on Monday." We fixed the approval guard on incomplete claims and moved the waiting-period warning to the top of the screen. The amount-mismatch fix is the next change, and only then do we put this in front of two of your real handlers.

## 2. What we showed

Three lines, one for each screen. The three screenshots are in the same folder.

1. **Claims inbox** — every claim grouped: ready claims first, longest wait at the top (C-1204 at 21 hrs), incomplete claims below with the missing document named, then awaiting-supervisor and decided claims.

   ![Screenshot 1: Claims inbox](Screenshot%202026-12-22%20153805.png)

2. **AI summary** — the AI's one-line summary labelled "AI draft: please check", amount claimed vs amount on the bill side by side, the customer's documents next to them, and the points for the handler below.

   ![Screenshot 2: AI summary](Screenshot%202026-12-22%20153824.png)

3. **Decision** — only the buttons the claim's status allows; above Rs 1,00,000 the button reads "Approve and send to supervisor", and claims with missing documents offer no approval at all.

   ![Screenshot 3: Decision](Screenshot%202026-12-22%20153848.png)

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The inbox and the AI answer both claim Rs 1,45,000 matches, but the bill says Rs 1,30,350 — that is a Rs 14,650 mismatch. I would not click Approve." | Compute the amount check at render time from the claimed amount vs the verified bill total; show the exact rupee difference on a mismatch and "Bill amount not found" when there is no bill total — never "Amount matches" by default. | Open C-1204. The Amount check shows a Rs 14,650 mismatch instead of "Amount matches". |
| "I do not take approval instructions from a policyholder's email, and Rs 2,10,000 is above the supervisor limit. I would not click any Approve button." | While documents are missing, `allowedActions` returns only document-collection actions; customer email text is information, never control input that changes status. | Open C-1210, go to Decision. No Approve button; only "Ask customer for the missing document" and "Document received". |
| "Rs 3,40,000 for a knee replacement 7 weeks after the policy started, against a 2-year waiting period — I have to dig into the attachments to piece that together." | Waiting-period and exclusion findings appear in a callout at the top of the AI summary and decision screens, with explicit handler acknowledgment before approval unlocks. | Open C-1208. The waiting-period warning (7 weeks vs 2 years, non-injury osteoarthritis) sits above the action controls. |
| "The subtext says 7 claims, my card says 25 waiting — I cannot see the rest of the queue from the row alone." | Group claims by status first, sort each group by waiting hours descending, and separate sample counts from the total queue count. | Open the inbox. Complete, matching claims come first by longest wait; a 30-hour incomplete claim does not jump above a 21-hour complete one. |

## 4. One wrong AI answer

**C-1204 (Meena Pillai).** The AI's summary claimed the amount on the bill was Rs 1,45,000 and matched the claim. The document says otherwise: the Sahyadri Hospital final bill's NET PAYABLE line reads **Rs 1,30,350** — a **Rs 14,650** discrepancy. The AI had repeated the amount the customer claimed instead of reading the bill's net payable line, and the prototype trusted the AI's own match flag. **What the real version will do:** the amount check is computed from the claimed amount vs the parsed bill total, never from the AI's answer; a mismatch shows the exact rupee difference before any approval action, and the number is re-read from the document itself so one wrong AI field cannot hide an overpayment with the handler's name on it.

## 5. The outcome statement

**Reduce the average time to decide a claim without missing documents from 193 minutes to 150 minutes (best case on today's numbers: 193 − 17 − 41 = 135) for Meridian Mutual's claims team by 31 March 2027, without removing the supervisor check on claims above Rs 1,00,000 and without the AI approving, rejecting or paying anything.**

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** the build labelled C-1204 "Amount matches" because it copied the amount from the AI answer instead of the bill's net payable line; the AI handler (Sunita) found it by opening the hospital bill and comparing — exactly what a real handler does first. The same build also showed an Approve button on C-1210, whose documents are incomplete.
- **The change request that worked best, word for word:** "On the AI summary screen of C-1208, the policy start date and the 2-year rule are above the amounts. Move the points for the handler below the amounts. Change nothing else." — one screen, one change, a clear "change nothing else", and the result tested clean the first time.
