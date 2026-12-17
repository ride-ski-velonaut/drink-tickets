# Drink Tickets backlog

## To do

### Before sharing with friends (beta)
- [ ] **Beta instrumentation.** Record app opens, refusals (a No the user saw), borrows (pours that take the balance below zero), and erases ("Erase all history"). Store locally and include the counts in the backup file. Not shown to the user.
- [ ] **Go/no-go threshold.** Write it down before any data comes in. Draft: at least half of testers still pouring or opening weekly at week 8.
- [ ] **Enrollment question.** Ask each tester before they start: have you used a drink-counting app, and how long did you stick with it?
- [ ] **Backup check-ins.** Testers send a backup file at weeks 2, 4, and 8.
- [ ] **Custom domain decision.** Decide before sending the link. Switching later strands everyone's history at the old address.
- [ ] **21+ confirmation screen** and a short privacy statement (nothing leaves the phone).
- [ ] **Name and icon.** "Drink Tickets" and the ticket icon predate the refill model. Decide whether to keep them before sharing.

### Open questions
- [ ] **Week view at an allowance of 7.** Every day shows +1, so it says little. Rethink what it should show.
- [ ] **Fresh start balance.** A new user (or "Erase all history") starts with a full bank, at the savings cap. Revisit for the beta.

## Ground rules
- **Changes never rewrite saved history.** Any change that alters how existing entries count, display or return gets flagged for a decision before it's built.
- The storage name `drink-tickets-v1` never changes. Old drink keys stay in the code so old entries still read.

## Done
- 2026-10-29: Sample banner, drink picker, and messages now hide properly.
- 2026-10-29: `sw.js` always checks GitHub for fresh files.
- 2026-10-29: Over-allowance wording: "You're 1¾ pours over. You're back within your allowance Thu, Nov 5 11:12 AM."
- 2026-10-30: App opens instantly from the phone's saved copy on any signal (found in a basement bar on day one). Updates now appear on the second launch after publishing. Fonts no longer block the screen from drawing.
- 2026-11-20 (v4): Pull button opens a price list by size (1, 1¼, 1½, 1¾) with examples. Social pour button: no ticket, 3 per week, logged in the ledger. Tickets return at 5 PM; 4 AM day boundary. Tap "Next return" for the week's return schedule. Restore now keeps each entry's saved amount. Version label in the footer.
- 2026-12-17 (v5): **Refill model replaces ticket loans.** The bank refills by one day's share (1 pour at the default) every day at 5 PM, up to a savings cap of 4. A pour can take the balance down to a borrow limit of −2; refills pay it back first. Number line from −2 to 4 replaces the ticket roll. Social pour and 4 AM day boundary removed. "See the week" shows projected refills and balance. Settings for cap and limit; any setting change applies from that moment on. History shows the last two weeks; old entries display but can't be removed, since they're part of the starting balance.
- 2026-12-17 (v5.1): Refills are whole quarters with the remainder carried forward. An allowance of 8 arrives as 1 or 1¼ a day, exactly 8 a week. No change at 7.

## Decisions so far
- **Pour** = one 12 oz beer at 5.5% ABV (0.66 oz ethanol, 1.95 UK units). Other drinks are fractions of a pour, rounded to quarters.
- **Price list, not drink list.** Tiers of 1, 1¼, 1½, 1¾ pours, each with examples.
- **Default allowance** = 7 pours per week, about 14 UK units. User can change it.
- **Refill, not loans (v5).** The bank refills by allowance ÷ 7 every day at 5 PM. Over any long stretch, consumption can't exceed the allowance, and no future week gets more than its share. Replaces the rolling 7-day ticket return, whose return schedule locked in the first week's pattern.
- **Refills in whole quarters (v5.1).** Each day earns allowance × 4 ÷ 7 quarter-pours; the whole part is credited and the remainder carries forward. The balance is always an exact quarter, so what's shown is what the app decides with. The carry restarts at zero when a setting changes.
- **Savings cap 4, borrow limit 2.** The cap stops hoarding; a refill that would pass it is lost. The limit allows "two today, dry tomorrow." Together they bound one night at 6 pours and any 7 days at about 10.
- **Borrowing is in; the social pour is out.** This reverses the original "no deficit" rule, deliberately: borrowing is bounded and repaid in order, while the social pour added free drinks.
- **Cutover (v5).** The refill model started from the balance the v4 rules gave at the moment v5 first loaded. Refills replace the returns of tickets that were out, so the first week's total matches what those returns would have given.
- **Late entries always accepted,** even past the borrow limit, so the record stays honest. One dated before the v5 cutover counts at the cutover.
- **Web app (PWA) on GitHub Pages,** plain HTML and JavaScript, no build tools. Native iOS app only if the thesis holds.
- **First thesis:** an allowance-based, low-friction, no-judgment system gets higher and longer engagement than drink counting.
