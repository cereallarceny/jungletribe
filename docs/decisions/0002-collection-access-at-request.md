# ADR 0002: Sitters can see private collections from the moment they're requested

- **Status:** Accepted
- **Date:** 2026-12-22
- **Deciders:** Patrick Cason, Bia
- **Supersedes:** The design v2 rule "a booked sitter can view the owner's private collections from 3 days before the first visit until the booking ends"
- **Affects:** Collection privacy, booking requests, sitter request review, Manage Access, notifications, marketing and FAQ copy
- **Related:** [ADR 0001](0001-pricing-agreed-time-fixed-price.md) (booking requests, two-step confirmation, 14-day expiry)

---

## 1. Context

Under ADR 0001 a sitter prices a request by agreeing to a time per visit. The owner's plant picks tell the sitter *which* plants need care, but not what those plants are like: their size, condition, pots, pests or care notes. Under the old rule the sitter only saw the owner's private collections 3 days before the first visit, so a sitter could accept a booking and then find a collection much larger or harder than expected.

That's a bad surprise for the sitter and leads to underestimated times, which ADR 0001 makes the sitter absorb. Sitters need to inspect the collection **before** they decide whether to take on the client and how much time to ask for.

## 2. Decision

**When an owner sends a booking request to a sitter, that sitter immediately gets view-only access to all of the owner's private collections. Access lasts while the request is open and, if the sitter is confirmed, until the booking ends.**

### 2.1 Rules

| Event | Sitter's access to private collections |
|---|---|
| Owner sends a request to the sitter | **Starts immediately**, view-only |
| Sitter declines | Ends immediately |
| Request expires (14 days, or at the first visit, per ADR 0001) | Ends at expiry |
| Owner withdraws the request | Ends immediately |
| Owner confirms another sitter (request released) | Ends immediately |
| Owner confirms this sitter | Continues through the booking |
| Booking ends (last visit finished) or is cancelled | Ends |

- **Scope:** all of the owner's private collections, account-wide, view-only. That's the same scope a booked sitter had before; only the start time moves earlier. Public collections are visible to everyone anyway.
- **What a requested sitter can see:** plants, photos, photo timeline, care details (watering needs, light, soil, pot size, pet safety, temperature and humidity, fertilizing, pruning, notes) and earlier sitter updates.
- **What waits for confirmation:** the street address, entry and access notes, and household notes. These unlock only once the owner confirms the sitter, as before.
- **What a requested sitter can't do:** post sitter updates, add photos to the timeline, or flag issues. Those need a confirmed booking with a started visit.
- **Several requested sitters at once:** up to 5 sitters (the request-slot limit) can see the collections at the same time. Each one's access follows their own request.
- **Owner control:** the owner sees who can view their collections on Manage Access, grouped as "Requested · until the request closes" and "Booked · until the booking ends". Withdrawing a request is how an owner removes a requested sitter's access early; there's no separate toggle.
- **Disclosure:** the request flow tells the owner, before they send, that the sitter will be able to see their private collections right away. The Private visibility option says "you, people you invite, and sitters you request or book".
- **Invites are unchanged:** people the owner invites by email keep long-term, view-only access until removed.
- **No auto-grant toggle.** Access follows the request; owners don't switch it on or off per request.

### 2.2 Data model sketch

```ts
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

- Sending a request creates a `request` grant for that sitter in the same transaction.
- Every request state change to declined, expired, withdrawn or released closes the grant in the same transaction.
- Confirming a sitter turns their grant into a `booking` grant (or closes the request grant and opens a booking grant) with no gap.
- Address, entry notes and household notes are checked against a **booking** grant, never a request grant.
- The server checks grants on every read; nothing is cached on the client past the grant's end.

## 3. Alternatives considered

| Option | Why not |
|---|---|
| Keep "3 days before the first visit" | The sitter commits before seeing the plants. That's the problem this ADR fixes. |
| Access from acceptance | The sitter still accepts blind, which is exactly the decision they need the collection for. |
| Share only the plants picked for the visits | Simpler privacy story, but sitters lose context (the rest of the collection, past sitter updates) and owners would have to keep picks perfectly accurate. Could be revisited if owners push back. |
| Owner chooses per request | Adds a decision to every request, and owners who say no leave sitters guessing again. |

## 4. Consequences

### Positive

- **No surprises for sitters.** They see the real collection before deciding and before suggesting a time, so estimates under ADR 0001 get better.
- **Fewer cancellations and disputes** from sitters who discover a job is bigger than expected.
- **Simpler rule to explain:** "if you request a sitter, they can see your plants".

### Negative and trade-offs

- **Wider exposure of private collections.** Up to 5 sitters can see an owner's private collections at once, including sitters who decline. Mitigations: the address and access notes stay locked until confirmation, every grant ends when its request closes, and owners are told before sending.
- **Private no longer means "only people I've chosen to book".** Copy has to be clear that requesting a sitter shares the collections.
- **More grant churn** to track and audit, since most requests end without a booking.

## 5. Impacts

### Designs (Figma)

| Page | Change |
|---|---|
| 03 Collections | Create/Edit Collection Private description, Manage Access (requested vs booked groups, new explanation), and "who can see" copy. |
| 04 Find care | Care Details privacy line, Review Request and Request Sent: the sitter can see private collections as soon as the request is sent. |
| 05 Sitters | Booking Request: "View Jordan's collections" available while deciding; address and notes still locked until confirmed. |
| 07 Onboarding | First Collection Private description. |
| 08 Account | Home & Access copy (address and notes only after confirmation). |
| 09 Bookings | Status steps: access starts at request, not 3 days before. |
| 11 Notifications | "Marcus can now see your private collections" fires when the request is sent. |
| 13 Marketing | FAQ "What can a sitter see?" answer. |

### GitHub issues

- **#13** Private collections and access window: replace the 3-day window with request-time access and the grant lifecycle above.
- **#17** Booking requests: create and close grants with request state changes.
- **#16, #15** Sitter request review and public profiles: let a requested sitter open the owner's collections.
- **#28** Notifications: the access notification timing.
- **#27** Marketing FAQ copy.
- **#29** States: what a sitter sees when a request closes while they're browsing the collections ("This request has closed").
