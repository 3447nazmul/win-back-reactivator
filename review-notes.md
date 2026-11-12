# win-back-reactivator — review notes (2026-11-12)

Independent review of the research and the build plan, before building.

## What the research got right

- The closest competitor (LeadMagic re-engagement) was read in full, not
  judged by its description. Its scope is now known: SaaS/GTM, prompt-only,
  sequences and offers, no data, no scoring, no tracking.
- The benchmark search was honest about quality: Klaviyo 3-12% is the only
  range used, Bain and "5-7x cheaper" were caught and excluded, Opensend's
  vendor numbers were recorded so they are not quoted by accident.
- The GitHub repo searches were done three ways (win-back, winback, lapsed
  customer re-engagement) and the code search separately, so the "no
  dedicated tool" claim rests on four queries, not one.

## Problems found in the plan — fixed before building

1. **A win-back skill can become a spam machine.** Two touches per
   customer sounds small, but a 2,000-row customer list run weekly becomes
   a campaign. FIX: the tool caps one run at the top 50 customers by score
   (configurable), and the report says plainly how many were left
   uncontacted and why. The cap is a constant, tested.
2. **"Win back" can mean chasing people who left for a good reason.**
   Someone who had a bad experience, moved away, or asked not to be
   contacted must not get a win-back offer. FIX: the CSV carries
   `left_reason` (bad_experience / moved / price / drifted / unknown) and
   `opted_out`. Bad experience goes to a recovery track (fix first, no
   offer). Moved and opted out are never contacted. The tier table shows
   every count, so the business cannot pretend the let-go list does not
   exist.
3. **An offer on the first touch trains customers to wait for discounts.**
   FIX: touch 1 never contains an offer. It names the last service and
   the specific reason to return. Touch 2 (7-14 days later, only if the
   customer was contacted once and did not return) may carry a small,
   honest offer the business supplies, or none at all.
4. **The expected-return table can become a promise.** A row that says
   "10% return = $4,200" reads as guaranteed income. FIX: the table shows
   three rates (3%, 5%, 10%) side by side, each labelled
   "scenario, not a forecast", with the lapsed segment's own total value
   beside it. No single number is ever presented alone.
5. **RFM scoring can be gamed by one huge old purchase.** A customer who
   spent 10,000 once, 18 months ago, is not worth more than one who spent
   1,000 five times in the last year. FIX: the score decays recency
   first: anyone lapsed more than 365 days scores zero and lands in LET
   GO, however much they once spent. Frequency and value only order
   customers inside the win-back window.
6. **A tracking CSV the tool writes must be mergeable.** If the tool
   overwrote the user's CSV, one bad run would lose their data. FIX: the
   tool never overwrites the input. It writes a separate tracking CSV
   (or `--update` writes a new file with the same columns plus tracking
   columns), and the input is read-only.

## Gaps still open (do not ship without closing them)

- Google Trends result pending (browser task 106f77d8). Add the outcome to
  research-notes.md when it returns; if Trends shows no data, say so.
- The Klaviyo 3-12% range was verified through a secondary (conversion
  .studio citing Klaviyo). It is quoted as "Klaviyo benchmarks, as
  reported by conversion.studio". If the primary Klaviyo page is ever read,
  the citation can be tightened; do not present the secondary as primary.
- The LeadMagic skill's "5-7x less than new acquisition" line is in its
  overview. It is not used in this skill, for the same reason Bain is not.

## Honest limits to state in the README

- The skill picks who to chase and drafts the message. It does not send
  anything. Sending is the user's job, in their own email or SMS tool.
- `left_reason` is whatever the business recorded. With no reason data,
  every customer is treated as "drifted", and the draft says so by not
  guessing a reason.
- The expected-return table is a scenario calculation from the business's
  own lapsed value. It is not a forecast of what this campaign will earn.
- No live CRM, email or SMS connection in v0.1.0. The user exports a CSV.
- The skill is not legal advice. Email and SMS rules (consent, opt-out)
  differ by country; the compliance doc lists the checks, not the law.
