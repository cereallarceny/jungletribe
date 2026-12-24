# Jungle Tribe - Product specification (MVP)

## Vision
A nationwide, two-sided marketplace for in-home plant care, paired with a completely free digital plant collection manager. Initial marketing targets serious and rare-houseplant collectors, starting in Nashville, with city-by-city expansion and optional city waitlists. No geographic product lockout.

## Actors
- Collector/owner: can use collections without booking; can book without cataloging plants.
- Sitter: verified individual with a public plant collection and selectable expertise.
- Admin: manages safety, users, bookings, disputes, moderation, and marketplace operations.

## Collections
- Unlimited free collections and plants, private by default for ordinary users.
- Multiple collections (e.g. greenhouse, living room), photos, acquired date, notes, genus/species, optional watering interval/instructions, and longitudinal photo timeline.
- Each plant has a current pot size (inches). Every photo-timeline entry records the pot size at that time. A sitter can update pot size while logging a visit (for example after repotting), and the owner is notified.
- Deleting a collection: the owner moves each plant (individually or in bulk, with filters) to another collection or a new one. Plants that aren't reassigned go to an Unsorted collection. Plants are only deleted if the owner chooses to delete the collection and everything in it.
- Private collections are visible to the owner, people they invite, and sitters they request or book. A requested sitter gets view-only access to all of the owner's private collections as soon as the request is sent, so they can inspect the plants before deciding. Access ends when the request is declined, expires, is withdrawn or is released; for the confirmed sitter it lasts until the booking ends or is cancelled. Requested sitters can't post updates. See [ADR 0001, section 2.9](decisions/0001-pricing-agreed-time-fixed-price.md).
- AI-assisted plant identification from images with suggested genus/species, confidence/uncertainty, manual override; batch photo intake and review.
- Public collections share via web URL; mobile universal/app links open installed app, otherwise web with optional install prompt.
- Sitter collections must be public while offering sitting services. Privacy transition must be explicitly confirmed before sitter activation.
- No automated watering reminders, expert Q&A, or premium collection subscription in MVP.

## Sitter onboarding and trust
- Government ID and selfie/liveness match required before activation, via specialist provider; avoid storing raw IDs when feasible.
- Public documented plant collection required: at least one collection with one plant.
- Optional experience questions, specialties (orchids, anthuriums, monstera, pest treatment, etc.) and lightweight knowledge assessment as soft quality signals rather than hard exclusion.
- Auto-approve if hard checks pass; admin can suspend/review. Optional sitter-paid background checks, with a clearly differentiated badge, a search filter and a higher position in the default search order (ADR 0001 section 2.11), subject to provider and legal review.
- Reviews, collections and specialties appear on sitter profile. Do not imply ID checks certify expertise.

## Location and discovery
- Both parties enter an address, kept private and used for location matching. Sitter sets service radius and available windows.
- Owner's service address (and entry and household notes) is disclosed to selected sitter only after booking confirmation; sitter residential address is never shown to owner. Protect precise location in search responses and logs; use approximate public distance.
- Browse and filter sitters by geography, availability, services, specialties, price, reviews, and verification status. No bidding or automatic matching. Sponsored placement deferred.

## Availability and bookings
- Sitter defines recurring availability, blackout dates, lead time, visit capacity, time zone and morning/afternoon/evening windows.
- Owner specifies requested dates, the plants that need care on each visit, an agreed time per visit in 15-minute increments (custom minutes round to the nearest 15; minimum 15), and suggested time windows (including anytime). Windows are suggestions, not commitments; the owner and sitter agree on the exact timing in messages. Add-ons such as repotting or pest treatment are pending a separate decision; until then extra work is handled through the agreed time. See [ADR 0001](decisions/0001-pricing-agreed-time-fixed-price.md).
- Sitter publishes a base visit fee (covers travel and the first 15 minutes), an hourly rate for agreed time beyond 15 minutes, and care hours per day. Each visit's price is fixed from these rates and the agreed time and locked when the owner confirms; time logged during a visit never changes the price.
- One booking may contain multiple visits, with a single checkout. Exact arrival times can be negotiated in messages.
- Booking requests go to up to 5 selected sitters. Each sitter can decline, accept, or accept with per-visit time changes; the owner then confirms exactly one, and the other requests for the same care are released. No instant booking in MVP.
- Owner can have up to 5 open request slots; no paid messaging tier. Declined, expired, withdrawn or released requests free slots. Requests expire after 14 days, or at the start of the first visit if that's sooner.
- Messaging opens after request is sent, for access instructions and optional meet-and-greet arrangements. No separate lockbox module.
- Visits use a Start/Finish clock that records time to the second. A visit can be started at any time on its day, and there is no exact start time; Finish unlocks once the agreed time has elapsed; a sitter can have only one visit in progress. On the sitter dashboard, Start visit opens the visit and starts the clock, while tapping the visit card only opens it.
- After each visit prompt sitter for optional photo and notes; completion state tracked separately.

## Payments, cancellation and reviews
- Stripe Connect intended for marketplace charges and sitter payouts. Charge the whole booking when the owner confirms a sitter. A visit is payable once it has been started and finished; the sitter is paid once, 48 hours after the booking ends, at each visit's price less the 20% service fee; bookings longer than 14 days are paid weekly (see [ADR 0001, section 2.6](decisions/0001-pricing-agreed-time-fixed-price.md)). All of this is subject to actual Stripe capabilities, payout timing, refunds, and regulatory review. Never promise escrow or unrestricted fund holding.
- Sitter selects flexible/moderate/strict cancellation policy; moderate default. Precise refund windows, partial booking refunds and payout reconciliation require policy design.
- Full refund when sitter cancels or qualifying failure is confirmed, subject to dispute rules and payment feasibility.
- Airbnb-inspired blind, two-way review process: 14 days after booking completion, one review per party per booking; reveal after both submit or period ends. Five-star ratings, tags, a written public review and an optional private note; reviews have no photos (ADR 0001 section 2.11); owner can rate quality, communication, reliability; sitter can rate instruction clarity, access and communication. Include moderation and review appeals.

## Insurance and claims
- Goal: optional third-party coverage for both rare-plant damage and accidental household damage, ideally one simple checkout choice.
- Do not activate or advertise coverage before a licensed insurance partner confirms policy wording, covered property, exclusions, valuation, claims handling, regulatory obligations and integration.
- Insurer handles coverage decisions and insurance claims; Jungle Tribe handles platform booking/refund disputes only. No platform guarantee of plant replacement or self-insurance in MVP.
- Investigate Cover Genius/XCover and Thimble, including partner/API availability and product fit; neither is yet confirmed to cover rare plants in this use case.

## Admin
- Admin authentication/authorization separated from consumer privileges; suspend sitters/users, moderate photos/reviews, inspect booking status, handle platform disputes and support requests, manage verification states and city campaigns.
- Record auditable actions and minimum necessary personal data.

## Core metrics
- Qualified sitters per active city, bookable sitter density, search-to-request, request-to-accept, acceptance-to-payment, completed bookings, repeat bookings, gross booking value, take rate, contribution margin, cancellations, disputes, incident rate, collection creation and collection-to-booking conversion.

## MVP exclusions
- Plant trading/sales, premium collections, expert forum, automatic watering notifications, sitter bidding, mandatory meet-and-greets, automatic booking, internal insurance underwriting, open developer API, sponsored rankings.

## Open policy questions
- Final cancellation windows; minimum sitter collection size; insurance partner; background-check geography/compliance; provider verification cost; exact Stripe funds flow; review moderation rules; sitter taxes and jurisdiction-specific obligations.
