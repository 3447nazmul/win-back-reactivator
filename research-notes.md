# win-back-reactivator — research notes (2026-11-12)

## What it is

A Claude skill + Python CLI (stdlib only, offline) that turns a customer
list into a win-back routine for a local service business: which lapsed
customers are worth chasing, in what order, what to say to each of them,
and when to stop. It scores every lapsed customer on recency, frequency
and value, drafts one personal message per customer, and tracks contacts
so nobody is chased forever.

## The research (verified 2026-11-12)

### Win-back benchmarks — what is actually known

All figures below are secondary. None was read at its primary source, so
every one is quoted in the skill as a scenario range, with its source
named, and never as a promise.

- **Klaviyo ecommerce benchmarks** (reported by conversion.studio): win-back
  flows recover **3-12%** of lapsed customers, depending on offer and
  timing. This is the range the skill uses for its scenario table.
- **Eightx + Klaviyo benchmarks** (compiled by farabiulder, July 2026):
  a healthy program reactivates 12-20% of lapsed customers, top quartile
  20-35%. Per-recipient flow conversion 1-2.5% baseline.
- **Experian research** (reported by conversion.studio): 45% of subscribers
  who receive win-back emails go on to read subsequent messages.
- **Opensend** (vendor stats, self-serving): automated win-back sequences
  42.51% open rate, 10.34% conversion. Quoted nowhere in the skill; kept
  here so nobody quotes it by accident.
- **Bain "5-25% to win back vs 5-20% new" / "25-95% cheaper to retain":**
  old, repeatedly recycled, origin unclear. The replacements file already
  flagged it as caveated. It is NOT used anywhere in the skill.
- **"5-7x cheaper to retain than acquire" (Invesp):** widely repeated,
  old, vendor-adjacent. Not used as a claim. Noted here only.

### What makes a win-back work (from the LeadMagic skill + guides)

- Lead with what has changed since they left, not "we miss you" (the
  LeadMagic skill's core principle, and the guides agree).
- Name the customer's actual last service and date. Generic messages
  respond at roughly half the rate of specific ones (vendor claim,
  untested here; the skill names the service anyway because it is the
  honest thing to do).
- Separate the reason they left: price, a bad experience, moved away,
  or simply drifted. The draft changes with the reason; a bad experience
  gets a fix first, not an offer.
- Offer only on the second touch, never the first. A discount offered to
  someone who left over a product gap does not bring them back.
- Sunset: two touches, then stop. Re-check in six months, or never.

## Lane check (GitHub API + Agensi site search, 2026-11-12)

### GitHub — repo search "win-back", total 3919

Noise. Windows backup scripts, a WinBack game port, a "WinBackdoor" library.
No win-back tool for customers.

### GitHub — repo search "winback", total 191

Same noise (backup scripts, WinBack game). Nothing customer-related.

### GitHub — repo search "lapsed customer re-engagement", total 2

- A clustering project that labels an "At-Risk/Lapsed" segment (0 stars).
- A POS loyalty app (0 stars).
- Neither is a win-back tool.

### GitHub — code search "re-engagement in:path SKILL.md", total 62

- **LeadMagic/gtm-skills `skills/lifecycle/re-engagement/SKILL.md`**
  (repo 78 stars) — the closest thing. Read in full. A prompt-only skill
  for SaaS/GTM: dormant leads and inactive customers, win-back sequences
  (3 touches over 14 days for leads, 21 days for customers), win-back
  offers (1 month free, waived setup, grandfathered pricing), sunset
  policy, deliverability (Google/Yahoo bulk sender 0.3% spam rate),
  GDPR deletion after 24 months. It has references, templates and a
  check-output.py validator, but no customer CSV, no scoring, no value
  ranking, no drafts from data, and no tracking.
- **komunite/kalfa** — `sales/re-engagement-email` and
  `email/re-engagement-sequence` SKILL.md files. Email-sequence drafting
  skills, no data, no scoring, no tracking.
- majiayu000/claude-skill-registry `culture-engagement` — employee
  engagement, not customers.

### Agensi — site search "win-back lapsed customer reactivation"

- No dedicated win-back tool for local businesses. Adjacent:
  **Customer Retention** (free, Khatri Automations solopreneur library) —
  a retention playbook that includes win-back campaigns and re-engagement
  among lifecycle stages; a strategy document, not a data tool.
  **nex retainer churn saver** ($19) — a 3-step reactivation sequence for
  retainer clients. **Membership Manager Retention** persona — renewal
  nudges for gyms, clubs and associations, including "we miss you"
  outreach for lapsed members.

## Verdict: BUILDABLE with a sharpened angle

The lane has SaaS sequence-design skills and retention playbooks, but no
local-business win-back tool that works from the business's own customer
data. This skill is different because:

1. **It is built for local service businesses** (clinic, cleaning,
   trades), not SaaS. Lapsed means "has not booked in 90 days", not
   "cancelled a subscription". The drafts name the actual last service
   and date, and the reason to return is a due service, not a feature.
2. **It scores with the business's own numbers.** Recency, frequency and
   value (RFM-lite) rank who is worth chasing. A customer who spent
   3,000 and visited 6 times is chased first; a one-time 200 customer
   from 18 months ago is let go.
3. **It drafts from data, not templates.** One message per customer with
   their name, last service, last date and the specific next step.
4. **It stops.** Two touches, then sunset for six months. The skill
   tracks contacts so the next run never chases the same person again.
5. **It never promises a return rate.** The expected-return table shows
   scenarios at 3%, 5% and 10% (Klaviyo range), computed from the lapsed
   segment's own value, labelled as scenarios.

## Google Trends

- Browser Trends check completed 2026-11-12 13:00 Dhaka (task 106f77d8,
  read from the live Trends page): "win back customers" vs "win-back",
  past 12 months, worldwide, weekly points Nov 9 2025 - Nov 8 2026.
- "win-back": average 43 on the 0-100 scale, about 3 times "win back
  customers" (14). Peak 100 in the week of Apr 5, 2026. Falling since
  June (27-47 in September, 0-33 in October, 16 in the Nov 1 and Nov 8
  weeks).
- "win back customers": flat at a low level, mostly 0-27. Peak 36 in the
  week of Mar 1, 2026. Lowest 0 in many weeks.
- Related queries: none shown for either term ("not enough data").
- Use: "win-back" is the searched word, which supports the skill name,
  but the term is ambiguous (the WinBack game, Windows backup tools), so
  the interest is not purely customer win-back. Both terms are falling.
  Trends is not the demand case. The demand case rests on the benchmark
  ranges and the visible lane.
