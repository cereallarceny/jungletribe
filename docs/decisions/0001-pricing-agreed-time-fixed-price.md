# ADR 0001: Pricing model, "Agreed Time, Fixed Price"

- **Status:** Accepted
- **Date:** 2026-11-07
- **Amended:** 2026-12-22
  - Custom visit times round to the nearest 15 minutes (2.2).
  - A visit has a date and suggested time windows, not an exact start time. The sitter can start it at any time on the visit's day. This replaces the earlier rule "Start unlocks 15 minutes before the scheduled start" (2.3, 2.7).
  - Sitters are paid once, 48 hours after the booking ends. Bookings longer than 14 days are paid weekly (2.6).
  - Collection access at request time, previously ADR 0002, is merged in (2.9). ADR 0002 is retired.
  - Sitter updates are visible to the owner and to sitters with request or booking access, not to invited people (2.9).
  - The app has no meet & greet feature and no re-estimate. Owners and sitters arrange any meeting themselves in messages (2.5).
  - Decisions outside pricing are recorded in 2.11. First: the first collection is optional in onboarding.
- **Deciders:** Patrick Cason, Bia
- **Supersedes:** Fixed visit lengths (30/60 min tiers with per-plant add-ons) used in design v2. Also changes request expiry (72 hours → 14 days) and payout timing (after each visit → 48 hours after the booking ends, or weekly for long bookings), and collection access (from 3 days before the first visit → from the moment the request is sent).
- **Affects:** Sitter rates, booking requests, visit logging, payments, payouts, collection privacy, Manage Access, notifications, marketing copy
- **Scope:** until development officially starts, this is the single record of the app's agreed final state. New decisions amend this document; separate ADRs begin with development.

---

## 1. Context

Jungle Tribe connects plant owners with plant sitters. The pricing model decides how a sitter sets prices, how an owner books, and what gets charged and paid out. We judged every option against three goals:

1. **Transparency.** Owners and sitters can both see exactly how a price was produced. No hidden math.
2. **Value.** The price tracks the work a visit really takes.
3. **Ease of use.** Sitters set prices in under a minute. Owners can schedule specific dates across long trips (for example, weekly for three months) without negotiating each visit.

### Problems with the models we considered

| Model | Why it falls short |
|---|---|
| **Fixed visit lengths** (current, Rover-style 30/60 min) | Owners overpay when a visit takes 15 minutes but the shortest tier is 30. Add-ons only apply to some plants. Plants rarely need care more often than weekly, so pet-sitting cadences and lengths don't fit. |
| **Base fee + per-plant** (Bia's proposal) | Most value-aligned on paper, but sitters struggle to price "one plant" when a fern and a 6 ft fiddle-leaf need very different effort. Owners find choosing plants for pricing too granular. |
| **Quote-and-response** | Slow, pushes people to negotiate off-platform, and makes it hard to compare sitters. |
| **Hidden derived estimate** (the app computes time from the plant list) | Not transparent. Neither party can see or check how the number was produced. |
| **Per-minute billing with refunds** (charge the estimate up front, refund unused minutes after each visit) | Accurate, but it turns every visit into a billing event, pushes sitters to pad time, and confuses owners with partial refunds. It's also unfamiliar from other platforms. |

## 2. Decision

**The owner and sitter agree on a time per visit before the booking is confirmed. Each visit's price is fixed from the sitter's published rate and that agreed time. Time logged during the visit is shown for transparency but never changes the price.**

### 2.1 Sitter rate settings

A sitter sets three values (on 05 Sitters → Services & Rates):

| Field | Meaning | Example |
|---|---|---|
| **Base visit fee** | Covers travel and the first **15 minutes** of care. | $15 |
| **Hourly rate** | Charged per minute for agreed time beyond the included 15 minutes. | $32/hr |
| **Care hours per day** | Most agreed care time the sitter will take on in one calendar day, in 15-minute steps. | 4 h |

- The 15 included minutes are a platform constant, not a sitter setting. That keeps sitters comparable.
- **No platform limits on rates.** Sitters can set any price. The only validation is that the base fee and hourly rate are positive amounts and care hours are at least 15 minutes.
- **Local rates (2026-12-24):** when an area has at least **10 active sitters**, the rate fields show what sitters nearby usually charge, as a range for the base fee and for the hourly rate. The range is the middle half of local rates, so one typo can't distort it. Below 10 sitters the app shows only the worked example, never an invented number. The app never fills in a rate for the sitter. A lawyer checks this feature before it's released, because a platform that guides independent sellers' prices can raise legal questions.
- **Capacity counts agreed minutes only.** Travel is already covered by the base fee, and sitters choose their care hours with travel in mind. The settings screen says so in one line of helper text.

### 2.2 Price formula

```
extra_minutes = max(0, agreed_minutes − 15)
visit_price   = base_fee + round_half_up(hourly_rate × extra_minutes / 60)   // in cents
booking_total = Σ visit_price over all visits
```

- All money is stored and computed as **integer cents**.
- Each visit has its own `agreed_minutes`, picked in **15-minute increments**: 15m, 30m, 45m, 1h, 1h 15m, and so on. The minimum is 15 minutes. There's no platform maximum; the sitter's care hours per day is the practical limit.
- **Custom times:** owners (and sitters, when suggesting a time) can choose **Custom** and type any number of minutes. The app rounds it to the **nearest 15 minutes** and shows the result before saving (50 → 45, 53 → 60, anything under 15 → 15). Only the rounded value is stored as `agreed_minutes`. Because minutes are whole numbers, there are no ties to break.
- Agreed times are in 15-minute steps, but the **visit clock records time to the second** (2.7). The two never mix: the price uses the agreed minutes, and the clock only gates Finish.
- Price is **locked when the owner confirms** the booking (see 2.4). Later changes to the sitter's rate never affect confirmed bookings or responses already sent.

**Worked examples** (base $15, $32/hr):

| Visit | Agreed time | Calculation | Price |
|---|---|---|---|
| Full watering, 42 plants | 45 min | $15 + $32 × 30/60 | **$31.00** |
| Top-up check, 9 plants | 15 min | $15 + $0 | **$15.00** |
| Repot day | 1h 30m | $15 + $32 × 75/60 | **$55.00** |
| 8-visit booking: 4 full + 4 top-ups | — | 4 × $31 + 4 × $15 | **$184.00** |

### 2.3 Building a request (owner)

1. **Dates.** The owner picks any set of dates, at any cadence. The owner can also mark the time windows that suit them (morning, afternoon, evening). Windows are suggestions, not commitments: the owner and sitter agree on the exact arrival time in messages, and the app doesn't store it.
   - **Where (2026-12-24):** an owner has one saved home. When searching for care, they can choose "Home" or "Use another address" for that request only. With another address, the entry, parking and household notes start empty, so a sitter never gets the wrong door code. The address and notes unlock only at confirmation, as always. Everywhere this document says "the owner's home" for time zones, days and weeks, it means the address on the request or booking. Saving more than one address isn't in the first release.
2. **Plants per visit.** For each visit the owner chooses which plants need care. Tools:
   - Filters: genus/species, collection, location in the home.
   - Select all, and **Copy to all visits**.
   - This selection is a **care instruction**, not a price input. It's shared with sitters so they can judge the time.
3. **Time per visit.** The owner picks a time for each visit from the 15-minute increments, or types a custom number of minutes that rounds to the nearest 15 (2.2), with "apply to all". The app doesn't compute or suggest a time. If the owner's pick is off, the sitter corrects it with a counter (2.4).
4. **Live price preview.** Each sitter's card shows the price at that sitter's rate for the chosen times.
5. **Send to up to 5 sitters.** The limit of 5 request slots stays. Requests now **expire after 14 days** (previously 72 hours), or at the start of the first visit date if that's sooner.
6. **Rebooking** the same sitter pre-fills the previous booking's address, plants and times. The owner can see how long past visits actually took on those visit reports (2.7).

### 2.4 Responding and confirming (two-step)

1. **Sitter responds** to each request after seeing the dates, selected plants (with photos and care details), and proposed times. The sitter can also browse the owner's private collections from the moment the request arrives (2.9), so they know what they're taking on. The sitter chooses one of:
   - **Decline**
   - **Accept** as proposed
   - **Accept with changes.** The sitter counters the time **per visit**, in the same 15-minute increments (custom values round to the nearest 15), with "apply to all" for the common case. The owner sees each changed visit marked with its old and new time, plus the old and new total. Sitters can only change times, not dates or plants. Date or plant changes go through the request thread as a message, and the owner edits and resends the request.
2. **The owner confirms exactly one** sitter who opted in. Acceptance is **not** first-come, first-served. The owner can compare acceptances and counters side by side.
3. When the owner confirms:
   - The price is locked (rate snapshot + agreed minutes per visit).
   - The owner is charged the full booking total.
   - The other open requests for the same care are released, and those sitters are notified. Requests for other care stay open (see step 6).
   - The sitter's capacity is reserved for those dates.
4. **Capacity is reserved at confirmation**, not when the sitter accepts. If the sitter's capacity filled in the meantime, confirmation fails with a clear message and the owner can choose another sitter. Search and the request flow hide or flag sitters who can't fit the request on one or more dates.

5. **No payment, no booking (2026-12-24).** The four effects in step 3 happen together, and only when the payment succeeds. If the card is declined:
   - The booking doesn't exist yet. The address stays locked, the price isn't locked and the sitter's dates aren't held.
   - The owner's other open requests stay open.
   - The owner is told immediately and can use another card until the request expires. An extra check that the bank asks for happens on the same screen.
   - The sitter isn't told about the declined card and still sees that the owner hasn't confirmed.
   - If another owner books the sitter first, confirmation fails as in step 4. The owner isn't charged and can choose another sitter.

6. **Requests for the same care (2026-12-24).** Requests belong together when the owner sends the same care request to more than one sitter; "Request another sitter" adds a sitter to that group. Confirming one sitter releases only that group.
   - The limit of 5 open requests is a total for all groups together.
   - A slot is free again immediately when a request is declined, withdrawn, expired, released or confirmed.
   - If the owner starts a new request for the same address on a day that's already requested or booked, the app warns them. They can continue anyway.

### 2.5 Meeting before the booking, and changes to a response

- **No meet & greet feature.** The app doesn't schedule, track or know about meetings between an owner and a sitter. If they want to meet before the booking, they arrange it themselves in messages. There are no rules for it.
- **No re-estimate.** A sitter responds to a request once (Decline, Accept or Accept with changes) and can't change that response. If the times need to change after the sitter has responded, the sitter tells the owner in messages, and the owner edits and resends the request. The sitter then responds to the new request.
- Messages open when the request is sent, so both sides can work this out before the owner confirms.

### 2.6 Charging and payouts

- **Charge:** the full booking total is charged to the owner's payment method at confirmation.
- **Service fee:** 20%, deducted from the sitter's side (the sitter keeps 80%, the same split as Rover).
- **What gets paid:** a visit is payable only once it has **both a start and a finish** (2.7). A visit that was never started, or started but never finished, is not paid.
- **How much:** each payable visit pays `visit_price × 0.80`. Example: a $31.00 visit pays out $24.80. The sitter's share is rounded to the nearest cent for each visit, and the service fee is the remainder (`fee = visit_price − payout`). Example: a $15.33 visit pays out $12.26, and the fee is $3.07.
- **When it's paid:** it depends on the booking's length, counted in calendar days from the first scheduled visit date to the last, both included. The length is set at confirmation and later cancellations of single visits don't change it.

| Booking length | Payout |
|---|---|
| **14 days or less** | **One payout, 48 hours after the booking ends**, covering every payable visit. |
| **More than 14 days** | **Weekly.** Each Monday–Sunday week is paid 48 hours after that Sunday ends. The week in which the booking ends is paid by a final payout, 48 hours after the booking ends. |

- **When a booking ends:** when its last visit that wasn't cancelled is finished. If that visit isn't finished, the booking ends at the end of that visit's day. A cancelled booking ends at the moment it's cancelled. Days and weeks use the time zone of the owner's home.
- **Unfinished visits never block a payout.** The payout runs on time without them. If a visit is finished after its payout was due, it goes into the booking's next payout, or is paid 48 hours after it was finished if no payout is left.
- **Missed visits (2026-12-24):** a visit is missed when its day ends and no start was recorded.
  - At 6 pm on the visit's day, the sitter gets a reminder if the visit hasn't started. The next morning, the owner and the sitter are told that no visit was recorded, and that a sitter who was offline may still send it.
  - **48 hours after the day ends, the owner gets a full refund for that visit** automatically, including the service fee. The sitter isn't paid for it.
  - If a start and finish sync before then, the visit counts and nothing is refunded.
  - **The sitter can add the visit** until the refund is sent, by entering the start and finish times. The visit then counts, and the report says "Added later by" and the sitter's name. Photos are optional, but the app asks for them. The owner is told immediately and has 48 hours to report a problem; the visit isn't paid before that time ends.
  - Once the refund is sent, it's final. A record that arrives later stays in the visit history but isn't paid.
  - If the sitter answers "I couldn't get in", the refund waits and support decides who was responsible.
  - After one missed visit, the owner can cancel all remaining visits for a full refund.
  - A visit that was started but not finished isn't missed; the sitter can still finish it (2.7).
- **Problem reports:** the 48-hour window gives owners time to report a problem. Only the reported visits are held until support resolves them; the rest of the payout goes out on time.
- **Late cancellations:** when the cancellation policy lets the sitter keep part of the price, the 20% service fee applies to that amount and the rest is paid 48 hours after the cancellation. Any finished visits not yet paid go out in the same payout.
- **Bank timing:** these times are when Jungle Tribe starts the payout. The bank can take a few more days.

**Payout examples:**

| Booking | Payouts |
|---|---|
| Nov 12–20 (9 days), $130 total, last visit finished Fri, Nov 20 at 9:30 am | One payout of **$104.00** on Sun, Nov 22 at 9:30 am |
| One $31 visit each Wednesday, Jan 6 – Mar 31 (85 days), last visit finished at 10:00 am | **$24.80** for each week, 48 hours after Sunday ends; the last $24.80 on Fri, Apr 2 at 10:00 am |
| $130 booking cancelled inside the 50% window, sitter keeps $65 | One payout of **$52.00**, 48 hours after the cancellation |

This follows Rover: one payout 48 hours after a booking with fixed dates, and weekly payouts for repeating care. Rover pays the weekly ones on the Tuesday after the week of service.

- **Cancellations, refunds and no-shows** follow the existing cancellation policy, applied per unperformed visit at its locked price. This ADR leaves the refund rules unchanged and only sets how the sitter's share is paid out.

### 2.7 The visit clock

- The sitter taps **Start visit** on arrival, which records `started_at`. On the sitter dashboard, **Start visit** both opens the visit page and starts the clock in one tap; tapping the visit card itself only opens the visit page without starting it.
- **When a visit can start:** at any time on the visit's day (midnight to midnight in the time zone of the owner's home). There's no scheduled start time and no early-start limit. Before the visit's day the button is disabled and says when it opens (for example, "Start opens Tue, Nov 3"). The start and finish times are visible in the time log.
- The clock measures elapsed time **to the second**. The Finish gate compares that against `agreed_minutes` × 60 seconds.
- **Finish is disabled until elapsed time ≥ `agreed_minutes`**, the same rule Rover uses for walks. The button shows the time remaining (for example, "Finish available in 12 min"). The remaining time is also announced to screen readers, not just shown greyed out.
- **One visit at a time.** A sitter can't start a visit while another visit (on any booking) is still in progress. The Start button explains why and links to the open visit so the sitter can finish it.
- **Overruns are absorbed by the sitter.** If care takes longer than agreed, the price does not change.
- **Forgotten timers:** if the sitter forgets to tap Finish, the clock keeps running. That never changes the price, but the visit isn't payable until it's finished, and the sitter can't start their next visit until they finish it. These two rules make the sitter close the visit; there's no auto-close. The sitter also gets one push reminder at the agreed time + 60 minutes: "Still at your visit? Tap Finish when you leave."
- **Leaving early:** there's no in-app way to end a visit before the agreed time. A sitter who has to leave (emergency, can't get in) contacts support, which can close the visit and decide on payment and refunds case by case.
- **Time logs are informational.** The owner sees start time, finish time, and elapsed time on the visit report, so both sides can calibrate future bookings.
- **Offline:** the clock runs from device timestamps, and the Finish gate and the one-visit-at-a-time rule are enforced locally, so they work without a connection. The visit-day rule is enforced the same way. Start and finish events sync through the offline queue.
- **The server trusts the app's record (2026-12-24).** The app enforces the visit rules; the server accepts the times it sends and doesn't check the rules again. Nobody reviews a record because its times look unusual. If the phone's clock is wrong, the app compares it with the server's clock and corrects the times. If the sitter used two phones, the first Start and the first Finish count, and photos and notes from both are kept. The server still checks that the sender is the booked sitter and never counts the same record twice. The app warns the sitter when a record has waited on the phone for 24 hours. The owner sees the times on the visit report and can report a problem as usual (2.6).

### 2.8 No mid-booking repricing

**Remaining visits are never repriced**, even if logs show visits taking much longer or shorter than agreed. That kind of repricing is complicated, and owners and sitters don't know it from other platforms. Calibration happens **between bookings**: once a relationship exists, both sides know how long the care really takes and book the next time accordingly.

**Changes after confirmation (2026-12-24, first release):** a visit that hasn't started can move to another day, at the same agreed time and price, if both people agree.

- **Who can ask:** the owner or the sitter, in the booking's messages. The other person accepts or declines. Each visit has at most one open move request.
- **Until it's accepted, the old date stays valid.** No answer means no change. A move request ends after 3 days, or when the day of the old or the new date starts, if that's sooner.
- **Capacity:** the app checks that the sitter has time on the new day, when the request is made and again when it's accepted.
- **Removing a visit** is cancelling it, under the cancellation policy.
- **Adding a visit** is a new request to the same sitter with "Book again", which pre-fills the address, plants and times (2.3).
- **The cancellation deadline stays with the original date,** so moving a visit never earns a better refund.
- **The payout schedule** (single or weekly) stays as set at confirmation. The booking's end, and the access that depends on it, follow the moved visit.

**Planned for later:** owners and sitters can change a booking more freely, also after it has started: add visits, extend it, or change the agreed time of visits that haven't started, with the extra charge or refund handled in the same booking. This is a known inconvenience of the first release, not a permanent limit. It needs its own decision on charges, refunds and payouts. To keep it possible, the first release stores each visit's price separately, keeps a history of agreed changes, and doesn't assume that a booking has only one charge.

**Extra visit from a flag (2026-12-24):** a sitter who flags a plant problem can propose an extra visit.

- The sitter chooses a day and an agreed time in 15-minute steps. The app calculates the price from the rates of the current booking (2.2); the sitter can't type a price.
- The owner approves with one tap. The card is charged and the visit is booked immediately. It doesn't use a request slot. If the payment fails or the sitter has no time left that day, there's no extra visit (2.4).
- The extra visit is a small booking of its own, linked to the original one, with its own payment, payout and cancellation. The app shows it next to the original booking.
- A proposal ends after 3 days, or when the proposed day starts, if that's sooner. If the owner declines, nothing changes and the flag stays on the visit report.
- Extra work during a visit that's already booked has no extra charge. Prices for extra services are a later decision (2.10).

### 2.9 Collection access for requested and booked sitters

**When an owner sends a booking request to a sitter, that sitter immediately gets view-only access to all of the owner's private collections. Access lasts while the request is open and, if the sitter is confirmed, until the booking ends.**

The plant picks tell the sitter *which* plants need care, but not their size, condition, pots, pests or care notes. Sitters absorb underestimated times (2.7), so they need to inspect the collection **before** they decide whether to accept and how much time to ask for.

| Event | Sitter's access to private collections |
|---|---|
| Owner sends a request to the sitter | **Starts immediately**, view-only |
| Sitter declines | Ends immediately |
| Request expires (14 days, or at the first visit) | Ends at expiry |
| Owner withdraws the request | Ends immediately |
| Owner confirms another sitter (request released) | Ends immediately |
| Owner confirms this sitter | Continues through the booking |
| Booking ends (last visit finished) or is cancelled | Ends |

- **Scope:** all of the owner's private collections, account-wide, view-only. That's the same scope a booked sitter had before; only the start time moves earlier. Public collections are visible to everyone anyway.
- **What a requested sitter can see:** plants, photos, photo timeline, care details (watering needs, light, soil, pot size, pet safety, temperature and humidity, fertilizing, pruning, notes) and earlier sitter updates.
- **Who can see sitter updates:** the owner, and sitters who have request or booking access. People the owner invites by email can't see sitter updates. Sitter updates never appear on public pages. Copy says "Only you and sitters you request or book can see sitter updates."
- **What waits for confirmation:** the street address, entry and access notes, and household notes. These unlock only once the owner confirms the sitter, as before.
- **What a requested sitter can't do:** post sitter updates, add visit photos, or flag issues. Those need a confirmed booking with a started visit.
- **Several requested sitters at once:** up to 5 sitters (the request-slot limit) can see the collections at the same time. Each one's access follows their own request.
- **Owner control:** the owner sees who can view their collections on Manage Access, grouped as "Requested · until the request closes" and "Booked · until the booking ends". Withdrawing a request is how an owner removes a requested sitter's access early, and cancelling the booking is how an owner removes a booked sitter's access early (2026-12-24). Both stop access immediately. There's no separate control: a booked sitter always sees the plants they're caring for. Rows for booked sitters link to the booking ("View booking").
- **More than one reason for access (2026-12-24):** each request, booking and invitation gives access on its own. A person loses access to a collection only when the last one that covers it ends. A later request or booking gives access again.
- **Disclosure:** the request flow tells the owner, before they send, that the sitter will be able to see their private collections right away. The Private visibility option says "you, people you invite, and sitters you request or book".
- **Invites are unchanged:** people the owner invites by email keep long-term, view-only access until removed.
- **What invited people can see (2026-12-22):** in the collection they're invited to, the plants, photos, care details and private notes. They can't see sitter updates, the street address, entry and access notes, or household notes.
- **How an email invitation works (2026-12-24):** only a person who signs in to an account with the invited email address, verified, can accept it. A forwarded invitation doesn't work for anyone else. An invitation expires after **14 days** if it isn't accepted. The owner can send it again; the new link replaces the old one and starts a new 14 days. Removing the person, or cancelling the invitation, ends their access and any unused invitation immediately. Someone signed in with a different address sees that the invitation is for another email, without the collection name or the full invited address. Accepted access has no expiry (see above).
- **No auto-grant toggle.** Access follows the request; owners don't switch it on or off per request.

**Alternatives considered:**

| Option | Why not |
|---|---|
| Keep "3 days before the first visit" | The sitter commits before seeing the plants. That's the problem this ADR fixes. |
| Access from acceptance | The sitter still accepts blind, which is exactly the decision they need the collection for. |
| Share only the plants picked for the visits | Simpler privacy story, but sitters lose context (the rest of the collection, past sitter updates) and owners would have to keep picks perfectly accurate. Could be revisited if owners push back. |
| Owner chooses per request | Adds a decision to every request, and owners who say no leave sitters guessing again. |

### 2.10 Out of scope

- **Add-ons** (repotting, pest treatment, pruning sessions) will be decided later and added here. Until then, extra work is handled through the agreed time.
- **Plant problems** found during a visit: the sitter flags the problem and can propose an extra visit (2.8). A visit's price never changes because of a flag.
- **Refund amounts** for cancellations and no-shows stay under the existing policy (2.6).

### 2.11 Other agreed product rules

Until development starts, agreed rules outside pricing are recorded here.

- **Trust people and keep support small (2026-12-24):** rules assume that owners and sitters are honest. Where possible, the app settles a problem automatically instead of sending it to support. Support is for safety and real disputes.
- **First collection in onboarding (2026-12-22):** the first collection is optional. Onboarding step 3 keeps "Create collection" and adds "Skip for now". A user who skips goes to the "no collections" empty state. A user can book care with no plants in the catalog.
- **Public note on a plant (2026-12-22):** each plant has two separate text fields. "Notes" is private: the owner, people the owner invites to the collection, and sitters with request or booking access can read it. The Notes field says so in its helper text. "Public note" is optional and is the only plant text shown on a public plant page. Private notes, care details and sitter updates never appear on public pages. There's no switch that makes the private notes public.
- **Photos on public pages (2026-12-22, changed 2026-12-24):** a public plant page shows only the photos on the plant's timeline, each with its date and no other text. Photos a sitter takes during a visit go to the plant's private sitter updates, never to the timeline automatically. The owner can tap **Add photo to timeline** on a sitter update. That copies the photo and its date, and the copy is then a normal timeline photo: it's public if the plant is public. The sitter's note and name aren't copied, and the original update stays private. The button's helper text says "If this plant is public, the photo will be too." The sitter terms must say that owners can keep and share visit photos.
- **Unsorted (2026-12-24):** plants left without a collection go to Unsorted, which is always private. It shows only when it has plants, and the owner can't rename it, delete it, share it or invite people to it. Sitters with request or booking access can see it, like every other private collection. It stays private for active sitters too: it's the one exception to the rule that all of an active sitter's collections are public, and its plants don't count toward the sitter minimum. The public pages of a plant that moves to Unsorted stop working. The delete screen says "Plants in Unsorted are private."
- **Deleting a plant that's on a booking or request (2026-12-24):** the owner can delete it at any time. It's removed from every visit that hasn't started and from open requests, and the sitters involved are notified. Agreed times and prices don't change (2.8), and the owner doesn't resend the request; this is the one plant change that skips edit and resend (2.4). A visit left with no plants stays booked, and the owner can cancel it under the usual cancellation rules. Before deleting, the app names the upcoming visits and the sitter and says the price doesn't change. Reports for visits that have started or finished keep the plant's name and visit photos, because the owner or support may need them for a problem report. The plant's own page, timeline, care details and sitter updates are deleted.
- **Collections after a sitter stops (2026-12-24):** when a sitter uses Stop sitting, each collection goes back to the visibility it had before they became a sitter. Collections created while sitting go to private. The app shows the full list with the new settings first, and the sitter can change any of them before confirming. Public pages for collections that become private stop working immediately; search engines can take a few days to remove them. If the person becomes a sitter again, all collections except Unsorted become public again, and the app says so first. This rule covers Stop sitting only: pausing, suspension and open bookings are decided with the sitter lifecycle (issue #6).
- **Becoming a sitter (2026-12-24):** the application has six steps: About you, Contact & address, Public collections, Rates & schedule, Payout, Verification. Rates & schedule asks for the base fee, hourly rate, care hours per day and the usual weekly hours; single dates are blocked later in the calendar, and the Moderate cancellation policy applies until the sitter changes it. An application can't be submitted without every step, so every sitter who goes live has a price and a schedule. The background check stays optional.
- **Staying in search (2026-12-24):** a sitter shows in search only while all of these are true: ID and selfie passed, photo, confirmed phone, address and radius, at least one public plant, rates, weekly hours, and a payout account that works. If one stops being true, the sitter leaves search until it's fixed, and the app says what's missing. Confirmed bookings continue.
- **When a sitter stops taking bookings (2026-12-24):**
  - **Taking new requests, off (sitter's choice):** the sitter leaves search and gets no new requests. Booked visits continue, and their collections stay public.
  - **Stop sitting (sitter's choice):** the sitter finishes or cancels active bookings first.
  - **Paused by us (smaller problems, such as an expired document):** same effect as turning requests off, until the problem is fixed.
  - **Suspended (safety, theft or a false identity):** visits that haven't started are cancelled, and access to addresses, notes and collections stops immediately. The sitter profile is hidden. Affected owners get a full refund for those visits and a list of other sitters. They're told the sitter isn't available, not why, because a report isn't proof. Visits named in the report are held; other finished visits are paid as usual. The sitter is told the reason and can answer within **7 days**.
  - Only the product owner pauses or suspends at launch, and every decision is recorded with a reason.
- **Search engines (2026-12-22):** every public collection and public plant page can be indexed by search engines. There's no setting to turn this off; making the collection private is the only way to take it out. This includes sitter collections, which are public while the sitter is active (except Unsorted). Copy for the Public option says "Anyone, including search engines". Reason: public collections bring new people to Jungle Tribe. Risk accepted: an owner who shares a link with a few people is also in search results, so the copy has to say so before they choose Public.
- **Sign-in methods (2026-12-24):** Apple, Google and six-digit email codes, with no passwords. Apple sign-in must be ready before the first iPhone release, because App Store guideline 4.8 asks for a privacy-protecting option next to Google. The web version can go live earlier. Until Apple sign-in works, the app hides its button instead of saying "coming soon". Someone who hides their email with Apple has Apple's private relay address on their account, so they can't accept an invitation sent to their real address until they add and verify it (2.9).
- **Lost access to email (2026-12-24):** the person signs in with another connected method if they have one. If not, support checks who they are and changes the email on the account. The check is questions about the account plus a code to the phone on file, if there is one; sitters repeat the ID and selfie check. A phone code alone is never enough. The change takes effect after **7 days**. The old email and the phone are told immediately, and either can stop it. During the wait, payouts are held and the bank account can't be changed; for an urgent visit, support helps with the booking without opening the account. When the email changes, all devices are signed out. To prevent this, Profile suggests adding a second sign-in method when an account has only one.
- **Usernames and public addresses (2026-12-24):** public collection pages use `jungletribe.app/<username>/<collection-id>/<collection-name>`, for example `jungletribe.app/patrick-c/k7m2x9qd/grow-tent`. The app finds the collection by its ID only. The username and name are there for people to read: if either is old or wrong, the address redirects to the current one, so renaming a collection or changing a username never breaks a link. The ID is short, random and never reused. It isn't a secret: a private collection stays private even if someone has its ID, and the response doesn't reveal its name or owner. Public plant pages follow the same pattern with the plant's own ID and name. Because the username is the first part of the address, every route the site uses (such as `faq` or `help`) is a reserved word. The app suggests a username from the first name and last initial (`patrick-c`, or `patrick-c-2` if that's taken), and the user can choose their own in Profile. The app shows whether a username is taken before saving, and the server checks again when saving, so two people can't get the same one. Reserved words, offensive words and names that pose as Jungle Tribe are blocked. Availability checks, saves and username changes are rate limited per account and per IP address. Starting values, which can be tuned without a new decision: 3 to 30 characters (lowercase letters, numbers and hyphens), 20 availability checks a minute, and 2 username changes in 30 days. After a change, nobody else can take the old username for 90 days. The public name stays first name and last initial.
- **Photo and link rules (2026-12-24):**
  - Uploads: JPG, PNG or HEIC, up to 20 MB each and 20 at a time. If the same photo is already on the plant, the app says so and the owner can still add it.
  - Location data is removed from every photo at upload. The date taken is kept as a suggestion the owner can edit.
  - Smaller or converted copies of a photo always have the same access rules as the original.
  - A deleted photo leaves the app immediately, and storage and backups within 30 days.
  - When someone loses access, pages stop opening immediately, and photo links that were already loaded stop within 15 minutes. When a page goes from public to private, it stops within 1 minute. Copies that people already saved can't be recalled.
- **Account deletion (2026-12-22):** when a user deletes their account, the account closes immediately and the user has **30 days** to restore it by signing in again. After 30 days, collections, plants and photos are deleted. Receipts and payout records are kept as long as the law requires. Copy never says "can't be undone" for the first 30 days.
  - **What blocks deletion (2026-12-24):** bookings that aren't finished or cancelled, payouts that haven't been sent, and open problem reports. The delete screen lists each one with a link and the date it clears. Open requests don't block: they're withdrawn or declined automatically, and the other person is told.
  - **What stays (2026-12-24):** reviews the person wrote, messages and visit reports stay with the other person, under the name "Former member". Reviews about the person are removed with their profile.
  - **To confirm before launch:** a lawyer or accountant checks how long money records must be kept, and that blocking deletion fits state privacy laws.
- **Reviews (2026-12-22):** a review has star ratings in three areas, tags, a public text and an optional private note. Reviews have no photos.
- **Background check and ranking (2026-12-22):** a sitter who passes the optional, sitter-paid background check gets the "Background checked" badge, appears in the owner's background-check filter, and is ranked higher in the default (Recommended) search order. Jungle Tribe promotes these sitters on purpose: the price of the check is set to cover its cost, but checked sitters are good for trust in the brand and lower the legal risk. The boost is disclosed to owners where they sort and filter, and to sitters where the check is offered. Copy never says that a check proves plant skill. The size of the boost is in "Search order" below.
- **Background check terms (2026-12-24):** the sitter pays a flat **$20**, shown before paying. The $35 placeholder is retired. The check is a national criminal records search. If it finds a possible record, Jungle Tribe pays for the county court search and any court fee that confirms it; the sitter is never charged more. The price is set to cover the average cost, not to make money, and it's reviewed after the first 50 checks. Copy calls it a "national criminal records search" and never says "fully vetted", because a national search can miss records that courts don't share. A passed check is valid for **12 months**; the app reminds the sitter 30 days before it ends, and the badge comes off until they renew. If a report shows a record, a person reviews it, and the sitter gets a copy and can answer before a decision. Owners see only the badge, never the report or that someone didn't pass. The app charges the sitter first and then orders the check. The first-choice provider is Certn, ordered through its API with automatic result messages; SentryLink is second, if it has an API. Before building, ask Certn when a county search starts and what it adds. A lawyer checks the process first, because the Fair Credit Reporting Act (FCRA) controls how these reports are used.
- **Search order (2026-12-24):** the default order is Recommended. Sitters who can do all of the requested dates always come before sitters who can do only some. Within each group, sitters are ordered by a score of 100 points: distance 35, rating 25, background check 15, answer time 15, Elite 10. A sitter with fewer than 3 published reviews gets the area's average rating points, so new sitters aren't last. Equal scores change order each day. The points are starting values and can be tuned without a new decision. "Elite sitter" is also a filter. A short "How we order results" text lists these factors for owners and sitters. Nobody can pay for a position.
- **Elite status (2026-12-24):** a sitter is Elite while all four requirements are met: a passed background check, an average rating of 4.7 or higher, an average answer time under 24 hours, and at least 3 completed bookings in the last 3 months.
  - **Checking:** every day. A sitter gets the badge the day they meet all four. If they miss one, they have **30 days** to get back before the badge comes off. The app tells them what to fix; owners don't see this. The badge comes off immediately if the background check fails or the sitter is suspended.
  - **Rating:** needs at least **3 published reviews**, and all published reviews count. The exact number is compared, so 4.69 doesn't qualify and is never shown as 4.7.
  - **Answer time:** from the request to the sitter's first message or decision, averaged over requests in the last 3 months. An ignored request counts for its full open time. A request that closes unanswered within 24 hours doesn't count.
  - **Bookings:** a booking counts on the day of its last visit. Cancelled bookings don't count.
- **Empty plant details (2026-11-06):** all care details are optional. A detail the owner leaves blank isn't shown on the plant page or on any other view.

## 3. Consequences

### Positive

- **Transparent:** two published numbers plus an agreed time yield one fixed price. Either party can check it.
- **Value-aligned:** a 15-minute top-up costs less than a 45-minute full watering. Owners no longer pay for unused time.
- **Easy for sitters:** three fields to fill in, and the sitter sees the plants before committing.
- **Easy for owners:** time is a simple 15-minute picker, and sitters correct it if needed.
- **Familiar:** fixed price, upfront charge, a minimum-duration clock, one visit at a time, and paid-only-when-finished all mirror patterns users know from Rover. So do the payout rules.
- **Fits long trips:** any set of dates, with per-visit plants and times and copy-to-all. Weekly payouts mean sitters don't wait months for their money.
- **One simple payout for most bookings:** the sitter sees one amount for one booking.
- **No surprises for sitters.** They see the real collection before deciding and before suggesting a time, so estimates get better.
- **Fewer cancellations and disputes** from sitters who discover a job is bigger than expected.
- **Simpler rule to explain:** "if you request a sitter, they can see your plants".

### Negative and trade-offs

- **Estimation risk sits with the sitter.** Sitters who underestimate absorb the overrun on that booking. Mitigations: plant visibility before accepting, per-visit counters, and the owner's option to edit and resend the request.
- **The Finish gate can feel restrictive** on a visit that is genuinely done early. We accept this to protect owners and keep "agreed time" meaningful. Real exceptions go to support.
- **Payouts wait for the booking to end.** On a 14-day booking, the first visit is paid about 16 days after it happens.
- **A step at 14 days.** A 15-day booking gets its first payout after its first week ends, sooner than a 14-day booking gets its only one. We accept this to keep one payout for most bookings.
- **Money is held for longer on long bookings.** Owners pay the full total up front, so part of it waits weeks or months. This isn't escrow and must never be described as escrow. The Stripe funds flow must be confirmed before launch.
- **Longer expiry ties up sitters.** With 14-day requests, a sitter's acceptance can sit unconfirmed for up to two weeks. Capacity isn't reserved until confirmation, so it doesn't block their calendar, but it can mean more "Released: owner chose another sitter" outcomes.
- **No rate limits** means a typo (for example, $320/hr) isn't caught by the app. The live price preview on the settings screen is the safeguard.
- **Two-step confirmation adds a step** for owners compared with auto-booking on first acceptance. We accept it in exchange for owner choice and comparable offers.
- **Price can't track reality within a booking.** This is intentional (see 2.8).
- **Wider exposure of private collections.** Up to 5 sitters can see an owner's private collections at once, including sitters who decline. Mitigations: the address and access notes stay locked until confirmation, every grant ends when its request closes, and owners are told before sending.
- **Private no longer means "only people I've chosen to book".** Copy has to be clear that requesting a sitter shares the collections.
- **More grant churn** to track and audit, since most requests end without a booking.

## 4. Data model sketch

Suggested shapes, not final schema:

```ts
SitterRate {
  sitterId
  baseFeeCents: int            // > 0, covers travel + first 15 min
  hourlyRateCents: int         // > 0
  dailyCapacityMinutes: int    // ≥ 15, multiple of 15; counts agreed minutes only
  updatedAt
}

BookingRequest {
  id, ownerId, sitterIds[≤5], sentAt
  expiresAt                                 // min(sentAt + 14 days, start of the first visit's day in the owner's home time zone)
  visits: RequestVisit[]
}
RequestVisit { date, plantIds[], proposedMinutes }   // ≥ 15, multiple of 15

SitterResponse {
  requestId, sitterId
  status: 'pending' | 'declined' | 'accepted' | 'accepted_with_changes' | 'expired' | 'released'
  counterMinutes?: { [visitDate]: int }    // multiples of 15
  rateSnapshot: SitterRate                 // basis of the shown price
}

Booking {
  id, ownerId, sitterId, confirmedAt
  rateSnapshot: SitterRate                 // locked at confirmation
  totalCents: int
  chargeIds[]                              // one in the first release; more when bookings can be extended (2.8)
  originalBookingId?, flagId?              // set for an extra visit proposed from a flag (2.8)
  payoutSchedule: 'single' | 'weekly'      // set at confirmation; weekly if longer than 14 days
  endedAt?                                 // last visit finished, end of its day, or cancelledAt
  cancelledAt?
}

Visit {
  bookingId, date, plantIds[]
  originalDate                             // set at confirmation; cancellation deadlines use this
  addedLaterAt?                            // sitter added an unrecorded visit; payable 48h after this at the earliest
  suggestedWindows: ('morning' | 'afternoon' | 'evening')[]   // from the request; informational only. No exact start time is stored
  agreedMinutes: int                       // multiple of 15; custom input rounded to nearest 15
  priceCents: int                          // locked
  startedAt?, finishedAt?                  // second precision; informational for price; required for payout
  status: 'scheduled' | 'in_progress' | 'completed' | 'cancelled' | 'missed'   // missed: refunded 48h after the day ends
  payoutCents: int                         // round(priceCents × 0.80) to the nearest cent, per visit; fee = priceCents − payoutCents; unless support adjusts
  payoutStatus: 'not_payable' | 'pending' | 'held' | 'paid' | 'adjusted'
  payoutId?
}

Payout {
  id, sitterId, bookingId
  kind: 'final' | 'weekly' | 'late_visit' | 'cancellation'
  runAt                                    // 48h after booking end, Sunday's end, late finish or cancellation
  visitIds[]                               // completed, not held, not already paid
  cancellationShareCents?: int             // sitter's kept share × 0.80
  totalCents: int
}

VisitMove {
  visitId, requestedBy
  fromDate, toDate
  status: 'open' | 'accepted' | 'declined' | 'expired' | 'withdrawn'
  expiresAt                                // min(createdAt + 3 days, start of fromDate, start of toDate)
}

CollectionAccessGrant {
  ownerId, granteeId
  source: 'request' | 'booking' | 'invite'
  requestId?, bookingId?
  startsAt                       // request.sentAt for source = 'request'
  endsAt?                        // set when the request closes or the booking ends
  revokedReason?: 'declined' | 'expired' | 'withdrawn' | 'released' | 'booking_ended' | 'booking_cancelled' | 'removed'
}
```

**Invariants:**

- `Visit.priceCents` never changes after `Booking.confirmedAt`. Any refund support decides on is a separate refund record against the visit, not an edit to its price.
- A visit becomes `completed` only through Finish, or when the sitter adds a visit that wasn't recorded (2.6), and only when `finishedAt − startedAt ≥ agreedMinutes`. Support can override this. The app enforces the rule; the server trusts the app's times (2.7).
- A sitter has at most one visit `in_progress` at any time, across all bookings. The app enforces this.
- `startedAt` falls on the visit's `date` in the time zone of the owner's home. The app enforces this, after correcting a wrong clock.
- `agreedMinutes` and `proposedMinutes` are always multiples of 15; rounding happens before they're saved.
- A visit is included in a payout only if `status = completed`, `finishedAt ≤ runAt − 48h`, it isn't held, and it isn't in another payout.
- A `single` booking has one `final` payout. A `weekly` booking has at most one `weekly` payout for each Monday–Sunday week, plus one `final` payout. If the booking is cancelled, a `cancellation` payout replaces the `final` one. Visits finished after the last payout was due get a `late_visit` payout.
- An unfinished or held visit never delays the other visits in a payout. Released held visits are paid when support resolves them.
- A payout with a total of zero isn't created.
- Time fields are never used to calculate a price or payout amount. They only gate *whether* a visit is payable and *which* payout it falls into.
- Capacity checks sum `agreedMinutes` of confirmed, non-cancelled visits per sitter per calendar day.
- Sending a request creates a `request` grant for that sitter in the same transaction.
- Every request state change to declined, expired, withdrawn or released closes the grant in the same transaction.
- Confirming a sitter turns their grant into a `booking` grant (or closes the request grant and opens a booking grant) with no gap.
- Address, entry notes and household notes are checked against a **booking** grant, never a request grant.
- The server checks grants on every read; nothing is cached on the client past the grant's end.

## 5. Impacts

### Designs (Figma)

| Page | Change |
|---|---|
| 03 Collections | Create/Edit Collection Private description, Manage Access (requested vs booked groups, new explanation), and "who can see" copy. |
| 04 Find care | Replace visit-length search with dates + plants per visit + a 15-minute time picker. Add the price preview per sitter. Review Request shows the per-visit breakdown. Requests list: the owner compares acceptances and counters (old vs new time per visit), then confirms one. Expiry copy becomes 14 days. Care Details privacy line, Review Request and Request Sent: the sitter can see private collections as soon as the request is sent. |
| 05 Sitters | Services & Rates becomes base fee, hourly rate, and care hours/day, with helper text and a live price example (no rate limits). Booking Request: plants, proposed times, and Decline / Accept / Accept with changes (per-visit counter in 15-minute steps + apply to all). Booking Request: "View Jordan's collections" available while deciding; address and notes still locked until confirmed. Apply · Payout, Booking Request and the dashboard: new payout timing copy, no shared Friday payout. |
| 06 Log Visit | Start/Finish timer, Finish disabled with the remaining-time countdown, a blocked Start state when another visit is in progress, "Contact support" for leaving early, informational time log. |
| 07 Onboarding | First Collection Private description. |
| 08 Account | Home & Access copy (address and notes only after confirmation). Payout Methods: new payout schedule copy. |
| 09 Bookings & Payments | Price breakdown (base + extra time) per visit, charged at confirmation. Earnings and Payout Detail are grouped by booking: one payout 48 hours after the booking ends, or a weekly schedule for bookings longer than 14 days, with the next payout date and visit states (not payable, pending, held, paid). Payout Detail = visit price − 20% (remove add-on lines). Status steps: access starts at request, not 3 days before. |
| 11 Notifications & Messages | Request thread shows counters. New notifications: "Sitter countered", "Released: owner chose another sitter", "Still at your visit?", "Payout sent", "Plant removed from your visits". "Marcus can now see your private collections" fires when the request is sent. |
| 13 Marketing site | Become a Sitter estimator uses base fee, hourly rate, and care hours. FAQ explains agreed time, the Finish rule, payouts 48 hours after the booking ends (weekly for long bookings), and no mid-booking repricing. FAQ "What can a sitter see?" answer. |

### GitHub issues

- **#17** Two-step confirmation replaces auto-withdrawing other requests when one sitter accepts. Requests are released only when the owner confirms. Add per-visit counters and change expiry from 72 hours to 14 days.
- **#16, #18, #8** Booking and request flows, rate settings, capacity (agreed minutes only), and the 15-minute time picker. Update them to the new fields and formula.
- **#30** Offline visit logging: enforce the Finish gate and one-visit-at-a-time locally from device timestamps. The server trusts the synced record (2.7).
- **#27** Marketing site: update the estimator inputs and the FAQ copy.
- **#18** (with #8, #26, #27, #28, #30, #31 and #44) Payouts: one payout 48 hours after the booking ends, weekly payouts for bookings longer than 14 days, late-visit and cancellation payouts, and support holds on single visits.
- **#57** Closed as not planned: the app has no meet & greet feature and no re-estimate (2.5).

For collection access (2.9):

- **#13** Private collections and access window: replace the 3-day window with request-time access and the grant lifecycle above.
- **#17** Booking requests: create and close grants with request state changes.
- **#16, #15** Sitter request review and public profiles: let a requested sitter open the owner's collections.
- **#28** Notifications: the access notification timing.
- **#27** Marketing FAQ copy.
- **#29** States: what a sitter sees when a request closes while they're browsing the collections ("This request has closed").

## 6. Resolved questions

Kept as a record of what was decided and why. Each answer is reflected in the sections above.

| Question | Decision | Section |
|---|---|---|
| How does a sitter end a visit early for a real reason? | No in-app early exit. The sitter contacts support, which handles it case by case. | 2.7 |
| What happens to forgotten timers? | No auto-close. A visit is only payable once finished, and a sitter can't start another visit until they finish the open one. One reminder at agreed time + 60 min. | 2.6, 2.7 |
| When are sitters paid? | Once, 48 hours after the booking ends. Bookings longer than 14 days are paid weekly (Monday–Sunday), 48 hours after Sunday ends, with a final payout 48 hours after the booking ends. (Changed 2026-12-22.) | 2.6 |
| What if a visit is unfinished or reported when the payout is due? | Only that visit waits. The rest is paid on time. (Added 2026-12-22.) | 2.6 |
| How is the sitter's share of a late cancellation paid? | Minus the 20% fee, 48 hours after the cancellation. (Added 2026-12-22.) | 2.6 |
| How is the sitter's 80% rounded? | To the nearest cent for each visit. The fee is the remainder. (Added 2026-12-22.) | 2.6 |
| Should the app suggest a visit time? | No. Owners pick from 15-minute increments (15m, 30m, 45m, 1h, …), and sitters correct with counters. | 2.2, 2.3 |
| Can an owner use an address other than their home? | Yes, typed for that request only. One home is saved. (Added 2026-12-24.) | 2.3 |
| Per-visit or uniform counters? | Per visit, with "apply to all". Times only; dates and plants change through the owner. | 2.4 |
| Which requests close when the owner confirms a sitter? | Only the ones sent for the same care. Requests for other dates or another address stay open. (Added 2026-12-24.) | 2.4 |
| What happens if the card is declined at confirmation? | There's no booking until a payment succeeds. Nothing is held, and the owner can use another card until the request expires. (Added 2026-12-24.) | 2.4 |
| What if an offline visit record looks wrong? | It counts. The app corrects a wrong clock, and the server trusts the record without a review. (Added 2026-12-24.) | 2.7 |
| How is extra care for a plant problem paid? | As an extra visit at the sitter's rates, which the owner approves with one tap. It's a small booking of its own. (Added 2026-12-24.) | 2.8 |
| What happens when a sitter misses a visit? | The owner gets an automatic full refund for it 48 hours after the day ends, unless the visit syncs or the sitter adds it. After that, the refund is final. (Added 2026-12-24.) | 2.6 |
| Can a confirmed booking change? | In the first release, a visit that hasn't started can move to another day if both agree, at the same time and price. Adding visits, extending and changing times inside a booking come later. (Added 2026-12-24.) | 2.8 |
| Does the app manage meet & greets? | No. Owners and sitters arrange them in messages, with no rules and no record. There's no re-estimate; the owner edits and resends the request if times must change. (Changed 2026-12-22.) | 2.5 |
| Does capacity include travel? | No, it counts agreed minutes only. Travel is priced into the base fee. | 2.1 |
| When does a new sitter show in search? | When the application is approved. It includes rates and weekly hours, so every sitter in search has a price. (Added 2026-12-24.) | 2.11 |
| What happens to bookings when a sitter is suspended? | For safety problems, visits that haven't started are cancelled and refunded in full. For smaller problems the sitter is only paused and booked visits continue. (Added 2026-12-24.) | 2.11 |
| Does the app suggest rates? | It shows a local range once an area has 10 active sitters. It never fills in a rate. (Added 2026-12-24.) | 2.1 |
| Should rates have bounds? | No platform limits. Only basic validation (positive amounts). | 2.1 |
| Can owners or sitters set a custom visit time? | Yes. Custom minutes round to the nearest 15 (minimum 15) before saving. The clock still tracks to the second. (Added 2026-12-22.) | 2.2 |
| When can a sitter start a visit? | At any time on the visit's day. There's no exact start time; windows are suggestions and timing is agreed in messages. Start visit on the dashboard opens the visit and starts the clock; tapping the card only opens it. (Changed 2026-12-22.) | 2.7 |
| When can a requested sitter see the owner's private collections? | From the moment the request is sent. (Added 2026-12-22.) | 2.9 |
| Who can see sitter updates? | The owner, and sitters with request or booking access. Invited people can't. (Added 2026-12-22.) | 2.9 |
| Can invited people read private notes and care details? | Yes, in the collection they're invited to. They still can't see sitter updates. (Added 2026-12-22.) | 2.9, 2.11 |
| Who can accept an email invitation, and for how long? | Only someone signed in with the invited, verified email address. An unaccepted invitation expires after 14 days; sending it again replaces the link. (Added 2026-12-24.) | 2.9 |
| Can an owner end a booked sitter's access without cancelling? | No. Cancelling the booking ends it immediately. (Added 2026-12-24.) | 2.9 |
| Is the first collection mandatory in onboarding? | No. Step 3 has "Skip for now". (Added 2026-12-22.) | 2.11 |
| Where does the text on a public plant page come from? | A separate, optional "Public note" field. Private notes are never public. (Added 2026-12-22.) | 2.11 |
| Which photos show on a public plant page? | Only photos on the plant's timeline. A sitter's photo is there only if the owner adds it from a sitter update. (Changed 2026-12-24.) | 2.11 |
| Who can see plants in Unsorted? | The owner, and sitters with request or booking access. It's always private, for active sitters too. (Added 2026-12-24.) | 2.11 |
| What happens to a booking when the owner deletes one of its plants? | The plant comes off visits that haven't started, and the sitter is notified. Time and price don't change. (Added 2026-12-24.) | 2.11 |
| What happens to a sitter's public collections when they stop sitting? | They go back to their earlier visibility; ones created while sitting become private. The sitter sees the list first and can change it. (Added 2026-12-24.) | 2.11 |
| Is Apple sign-in in the first release? | Yes, before the first iPhone release. The web version can go live without it. (Added 2026-12-24.) | 2.11 |
| What if someone can't get into their email? | They use another sign-in method, or support checks who they are and changes the email after a 7-day wait. (Added 2026-12-24.) | 2.11 |
| Can people choose their public address? | Yes, with a username in Profile. It's checked before saving, filtered for abuse and rate limited. (Added 2026-12-24.) | 2.11 |
| Do links break when a collection or username changes? | No. The address contains the collection's ID, and the app looks it up by ID only. (Added 2026-12-24.) | 2.11 |
| Can search engines index public collections? | Yes, always. No off switch; private is the only way out. (Added 2026-12-22.) | 2.11 |
| Can a deleted account be restored? | Yes, for 30 days, by signing in again. Then the data is deleted. (Added 2026-12-22.) | 2.11 |
| What blocks deleting an account, and what stays? | Unfinished bookings, unsent payouts and open problem reports block it. Reviews the person wrote, messages and visit reports stay under "Former member". (Added 2026-12-24.) | 2.11 |
| Can a review contain photos? | No. (Added 2026-12-22.) | 2.11 |
| How are search results ordered? | By a score: distance, rating, background check, answer time and Elite, after sitters who can do all dates. The factors are published. (Added 2026-12-24.) | 2.11 |
| How does a sitter get and lose Elite? | Checked daily. The badge comes off if a requirement is missed for 30 days, or immediately for a failed background check or suspension. (Added 2026-12-24.) | 2.11 |
| What does a sitter pay for a background check, and how long is it valid? | A flat $20, shown before paying. Jungle Tribe pays any court fees. Valid for 12 months. (Changed 2026-12-24.) | 2.11 |
| Does a background check change search ranking? | Yes. Checked sitters rank higher in the default order, and this is disclosed. (Added 2026-12-22.) | 2.11 |
