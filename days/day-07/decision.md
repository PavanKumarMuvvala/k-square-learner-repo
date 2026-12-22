# Decision: commit, change or stop

Write this for the COO. She has five minutes. Start with the answer.

1. **My recommendation (one word: commit, change or stop), and the reason in one sentence:**

   **Change.** The flow matches how a senior handler actually works — oldest complete claim first, documents next to the AI answer so she can check it — but the screen labelled a Rs 14,650 mismatch as "Amount matches", and no handler will put her name on a screen that misstates money.

2. **What the handler showed us:** two things that worked, and the one that must change first.

   - Worked: the inbox's longest-wait-first ordering — she picked C-1204 (21 hrs) exactly the way the brief intended.
   - Worked: the customer's documents sat on the same screen as the AI answer, so she could open the hospital bill and catch the AI's wrong total herself — the check worked.
   - Must change first: amount-mismatch integrity — the match flag must be computed from the claimed amount vs the bill's net payable and show the rupee difference, never copied from the AI's own answer. Waiting-period warnings must sit above the amounts, not inside attachment extracts.

3. **Three checks before we spend money** (answer each in one line, or write who you would ask)
   - Is faster claims handling one of the company's top 5 priorities? — Yes: the COO raised this after Day 6 measured 193 minutes to decide one complete claim; confirm it stays in the top 5 this quarter.
   - Can the COO approve what we need, such as the new supervisor rule, or is it someone else's decision? — The supervisor rule already exists (above Rs 1,00,000 Prakash signs); what needs sign-off is letting handlers self-serve claims up to Rs 1,00,000 — ask the COO and Prakash.
   - Are we fixing the real bottleneck, the part that slows everything down? — Retyping is only 17 of the 193 minutes, and the supervisor step costs about 49 minutes on 131 of the 156 claims in the Day 6 log, so ask ops analytics for the wait-vs-work split before building beyond the pilot.

4. **The outcome statement.** Fill in: *Reduce* ____ *from* ____ *to* ____ *for* ____ *by* ____ *, without* ____.

   **Reduce the average time to decide a claim without missing documents from 193 minutes to 150 minutes (best case on today's numbers: 193 − 17 − 41 = 135) for Meridian Mutual's claims team by 31 March 2027, without removing the supervisor check on claims above Rs 1,00,000 and without the AI approving, rejecting or paying anything.**

   Help with the numbers, from your Day 6 log, for claims without missing documents:
   - Today: 193 minutes.
   - No retyping: 17 minutes less.
   - No supervisor on claims of Rs 1 lakh or less: about 41 minutes less on average (about 49 minutes on 131 of the 156 claims).
   - 193 - 17 - 41 = about **135 minutes**. A careful promise leaves a little room.

5. **What the first real version must do:** three rules from your feedback log (one if you are short of time).

   1. Every amount-match check is computed at render time from the claimed amount vs the verified bill total; a mismatch shows the exact rupee difference and a missing bill total shows "Bill amount not found" — never "Amount matches" by default.
   2. While documents are missing, no Approve button exists at all (not a hidden one), and text inside customer emails can never trigger a status change.
   3. Waiting-period and policy-exclusion findings appear in a callout at the top of the AI summary and decision screens, with explicit handler acknowledgment before approval actions unlock.

6. **What is not built yet:** what the prototype only pretends to do.

   Nothing is saved (refresh resets every status); the "AI" answers are pre-written text in the data, no model is called; bill totals come from the AI answer rather than reading the PDF — which is exactly how C-1204's wrong Rs 1,45,000 slipped through; payment by Finance is not built; and only 10 sample claims are shown against the 25 waiting on the handler's desk.
