# WaitTime

**Design document for a real-time queue and wait-time platform.**

> **Status: design only. No application code or build pipeline is committed.**

## Repository contents

| File | Contents |
|---|---|
| [`Waittimecompletedesigndoc.md`](Waittimecompletedesigndoc.md) | Complete product and technical design for the consumer Android app, merchant/staff Android tablet app, and backend. |

## Intended product

WaitTime is a two-sided walk-in queue system:

- **Consumer app:** discover nearby venues with current wait estimates, join a
  remote waitlist, track position/ETA, receive “you’re up soon” and “ready”
  notifications, request more time, or cancel.
- **Merchant/staff app:** manage queue state (open/paused/full), add walk-ins,
  track arrivals and service status, recompute ETAs, and notify customers.
- **Backend:** REST APIs for CRUD and history, WebSocket/SSE for live queue
  updates, notification service (FCM push and optional Twilio SMS), heuristic
  wait-time prediction, and optional connectors to queue platforms.

The design covers product scope, user journeys, architecture, data model,
estimation logic, offline behavior, accessibility, observability, privacy, and
rollout phases.

## Security and privacy notes

- Do not place medical intake data, protected health information, or real
  customer phone/name data in the repository or demo fixtures. Use synthetic
  test data.
- Keep Firebase, Twilio, connector, and backend credentials in environment
  secrets or a managed secret store; commit only `.env.example` placeholders.
- Authenticate every merchant/staff action and enforce venue-level
  authorization on queue reads, writes, and notifications.
- Validate phone numbers and rate-limit ticket creation, check-in, and SMS
  notifications to prevent abuse and messaging cost spikes.
- Serve venue discovery through controlled APIs. Do not scrape third-party wait
  times or bypass platform terms.
- No live secrets were found in the committed design document during this
  review.

## Next steps

Create the Android projects and backend from the design, add synthetic seed
data, write unit and integration tests for queue transitions and ETA updates,
and add CI before publishing builds.
