WaitTime — Complete design document (Android-first, ops-heavy, high value when it works)
This design treats WaitTime as a two-sided system:

Consumer Android app (“Where should I go, and how long will I wait?”)
Merchant/Staff Android tablet app (“Manage the queue, quote accurate ETAs, notify people, reduce no-shows”)
…and a backend that provides real-time queue state, notifications, and optional connectors to existing queue platforms (where partnerships/APIs exist).

I’m writing this in the mindset of a senior Android developer: strict about state handling, offline behavior, performance, accessibility, observability, and reliability.

1) Product definition and scope
1.1 What WaitTime is
WaitTime is a real-time wait time + remote check-in + status tracking platform for walk-in services:

Restaurants (walk-in waitlist)
Urgent care / permit offices / government desks
Salons/spas
Any venue where “arrive → join queue → wait → be called” happens
Competitors exist and validate the value:

Yelp Waitlist: customers can see live wait times, join remotely, track place, and get a text when ready. 
1
QLess: virtual queue via mobile; users can join, see estimated wait, and receive texts. 
2
Google sometimes shows “popular times / live” and can show wait-time estimates in Maps/Business profiles (but this isn’t reliably usable as a third‑party integration). 
3
1.2 What WaitTime is not (non-goals for MVP)
Not a reservations system (walk-ins first; optional appointments later)
Not a full POS replacement
Not a “scrape Google wait times” product (not dependable or ToS-friendly)
Not a medical intake system (avoid PHI in MVP; see compliance section)
2) Core user journeys (end-to-end)
Journey A — Consumer: Discover and decide
Open app → sees nearby venues with current estimated wait
Filters by service type (“Urgent Care”, “Walk-in dining”, “Haircut”)
Taps venue → sees details + join remotely (if supported)
Gets “best time to go” suggestions (based on WaitTime’s own historical data)
Journey B — Consumer: Join queue (“On my way”)
Tap “Join waitlist”
Enter party size + name + phone (or sign-in)
Receive ticket with:
position / ETA range (truthful, not overly precise)
arrival/check-in rule (QR scan, geofence, or “check in when you arrive”)
Journey C — Consumer: While waiting
Push notification / SMS at:
“You’re up soon” (e.g., 10 minutes)
“Ready now—please check in within X minutes”
Consumer can:
“Need more time” (move back / snooze)
cancel
(QLess explicitly supports managing your spot in line and seeing forecast wait time and position; the concept is proven. 
4
)

Journey D — Merchant: Run the queue
Staff sets queue mode: open/paused/full
Staff adds walk-ins + remote joins appear automatically
Staff marks customers:
arrived / not arrived
seated / started service / completed
System recomputes ETAs and updates consumers in real time
Staff sends “ready” notifications (in-app push + SMS optional)
(Yelp Waitlist similarly centers around live wait times + remote join + texts. 
1
)

3) System architecture (high-level)
3.1 Components
Consumer Android app (Kotlin, Jetpack Compose, offline caching)
Merchant Android tablet app (Kotlin, Compose, kiosk-friendly)
Backend API (REST for CRUD + WebSocket for real-time)
Realtime service (WebSocket fanout; Redis pub/sub)
Notification service
Push: Firebase Cloud Messaging (FCM)
SMS: Twilio (or equivalent) — optional but extremely valuable
Prediction service (initial heuristics + later ML)
Connector service (integrations with third-party queue systems)
Example: Yelp has documented waitlist endpoints for partners (join waitlist / on-my-way). 
5
Example: Waitwhile has strong SMS-based waitlist workflows (even if you start with your own stack, you’ll likely want parity). 
6
3.2 Data plane choice (realtime)
REST for:
venue/service discovery
ticket creation
history
WebSocket (or SSE for web) for:
live queue state
ticket status changes
“you’re next” events
Push notifications as the “wake up” mechanism for backgrounded app
4) Data model (backend canonical entities)
Venue
venue_id
name, address, geo (lat/lng), timezone
categories: restaurant, urgent_care, salon, etc.
opening hours + special closures
queue configuration
Service (per venue)
service_id (e.g., “Walk-in dining”, “X-Ray”, “Haircut”)
avg service time distribution (initial baseline)
capacity model (staff count, seats, stations)
eligibility rules (party size max, cutoffs)
Queue
queue_id (per service per day, usually)
status: OPEN | PAUSED | FULL | CLOSED
SLA configuration: “hold time” when called, no-show policy
Ticket (customer’s place in queue)
ticket_id
queue_id, service_id, venue_id
customer identity: name + phone (PII minimized)
party size
source: WALK_IN | REMOTE | STAFF_ADDED | CONNECTOR
state: CREATED | CONFIRMED | ARRIVED | WAITING | CALLED | IN_SERVICE | COMPLETED | NO_SHOW | CANCELED
ETA fields:
eta_low_minutes, eta_high_minutes
position (human-friendly)
notification state (what was sent)
Staff action log (audit)
every state change, who did it, when, device id
Connector mapping
if integrated to third-party:
external_provider (YELP, QLESS, WAITWHILE, CUSTOM)
external ids, sync timestamps, conflict policy
5) Consumer Android app — product design and navigation
5.1 Tab structure
Bottom navigation (Material 3):

Discover (Map/List)
My Tickets
Updates
Profile
Primary entry action: “Join” is contextual (venue screen), not a global FAB (because joining depends on venue/service).

5.2 Screen-by-screen PRD (Consumer)
A) Discover (Map/List)
Goal: answer: “Where can I go now and how long will it take?”

UI

Search bar (name, category)
Map with pins showing wait range (“10–20m”)
Toggle: Map / List
Filters: category, open now, max wait, remote join only
States

Loading: skeleton cards + map visible
Empty: “No venues found” + broaden radius
Error: show retry + cached results
Location denied: fallback to manual city selection
Accessibility

Map alternative: List view always available
Pins have accessible labels (venue name + wait)
Analytics

discover_view
filter_apply
venue_open_from_discover
search_submit
B) Venue Detail
Goal: build trust and drive join conversion.

UI

Venue header (name, rating optional)
Current wait + confidence label (“Estimated”, “Updated 2m ago”)
Services list (some venues have multiple lines)
“Join waitlist” button (per service)
Policies: hold time, arrival requirement, cutoffs
“Best time to go” chart (from WaitTime data)
States

Loading venue
Queue paused/full/closed state banners
Error state: venue unavailable
Accessibility

Policies are plain text (not only icons)
Buttons large and thumb-reachable
Analytics

venue_view
join_click
best_time_chart_expand
C) Join Flow
C1) Join — Details
Party size
Name
Phone (OTP optional; can be deferred but recommended)
Optional: accessibility needs
States

Validation errors inline
Rate limit message if too many joins
Accessibility

Proper input labels; OTP supports autofill
Analytics

join_details_view
join_submit_attempt
join_submit_success / join_submit_fail
C2) Ticket Created (My Ticket Detail)
Goal: reduce anxiety; set expectations.

UI

Big ETA range (e.g., “25–40 min”)
Position + “updated just now”
“Directions” button
“Check in” method display:
“Scan QR on arrival” OR
“Check in when you arrive” OR
“Auto-check-in when near” (only if you choose to support background location)
Actions:
“Need more time” (snooze)
“Cancel”
“Share ticket” (optional)
States

Live updates via WebSocket
Offline: show last known ETA + “reconnecting”
If called: full-screen “You’re up—please arrive in X minutes”
Accessibility

Status changes announced
Don’t rely on color for urgency; use text + vibration (optional)
Analytics

ticket_view
ticket_snooze
ticket_cancel
ticket_called_open
D) My Tickets tab
Goal: a reliable home for active and past tickets.

UI

“Active” section (usually 0–1)
“Past” section (history)
Each card: venue, service, status, outcome
States

Empty: “No active tickets”
Error loading history: show cached
Analytics

my_tickets_view
ticket_open_from_list
E) Updates tab
Goal: notifications in a controllable timeline (push + in-app).

UI

List of events:
ETA changed
called
no-show warning
completed
Tap event → ticket detail
States

Empty
Error
Analytics

updates_view
update_open
F) Profile tab
UI

Account: guest vs verified
Notification preferences
Privacy controls (phone visibility)
Help/support
Analytics

profile_view
notifications_pref_change
verify_phone_start/success/fail
6) Merchant tablet app — product design and navigation
This is where the ops “truth” is generated. If the merchant UI is slow or confusing, ETAs will be wrong and the whole consumer experience collapses.

6.1 Tab structure (Merchant)
Queue
Add Walk-in
Call / Seat
Insights
Settings
Kiosk mode considerations:

Keep screen awake
Large touch targets
Fast single-hand operation
Minimal typing (use presets, sliders, quick buttons)
6.2 Screen-by-screen PRD (Merchant)
A) Queue tab (live)
UI

Service selector (if multiple queues)
Queue status: OPEN / PAUSED / FULL / CLOSED
“Quoted wait” control:
either computed automatically
or staff-adjustable bias (“+10m today”)
Ticket list with sections:
Remote (not arrived)
Arrived
Waiting
Called (holding)
Each ticket row:
name/party size
wait time so far
actions: Arrived, Call, Seat/Start, No-show, Notes
States

Realtime updates
Offline: banner + disable risky actions (call) unless local mode supported
Analytics

merchant_queue_view
merchant_queue_status_change
merchant_ticket_state_change
B) Add Walk-in tab
UI

Party size quick selector
Name (optional for “anonymous walk-in”)
Phone (optional but recommended for SMS)
Add to queue button
States

Validation
Duplicate detection (same name + phone recently)
Analytics

merchant_add_walkin
merchant_add_walkin_success/fail
C) Call/Seat tab (action-focused)
UI

“Next recommended” button (based on fairness rules)
Batch call option (for restaurants with multiple tables opening)
“Hold time” countdown UI
“Send reminder” button
No-show mechanics

If called and not checked in within hold window:
mark as no-show
optionally allow “grace” once
(Real-world systems explicitly warn that forecasts change and depend on staffing/emergencies; your UI should reflect this reality in wording, like QLess does. 
4
)

Analytics

merchant_call_ticket
merchant_mark_no_show
merchant_extend_hold
D) Insights tab
UI

Today:
avg quoted vs actual wait
abandonment (cancels/no-shows)
throughput per hour
Week trends:
busiest hours
staffing impact (manual input initially)
Analytics

merchant_insights_view
E) Settings tab
UI

Queue rules:
hold time (minutes)
remote join radius rule
max party size
close queue automatically at X minutes before closing
Notification templates (SMS/push wording)
Staff accounts + roles
Hardware:
QR code poster generation (for arrival check-in)
Analytics

merchant_settings_change
7) Wait time estimation (ETA) engine
7.1 MVP algorithm (robust and explainable)
You want something predictable and debuggable before ML.

Core model

Compute service rate from recent completions:
service_rate = completed_per_minute (rolling window)
Estimate remaining time ahead:
sum expected durations of tickets ahead adjusted by capacity
Output range:
low = 40th percentile
high = 80th percentile
Add bias adjustments:
staff can apply “today we are slower” knob (+/- minutes)
Important: show ranges, not exact times Exact ETAs create mistrust when they slip. Ranges set expectation properly.

7.2 V1 improvements
Separate distributions by:
day of week / hour
staff count (manual input)
party size bucket
Model lateness/no-show probability to reduce “called but not arrived” chaos
8) Notifications: push + SMS + in-app events
8.1 Push (FCM)
Use push for:

“ETA updated materially” (only when change > threshold)
“You’re up soon”
“Ready now” (high priority)
Android constraints:

Don’t rely on background services for timing; use server-triggered push and local scheduling only as a UX enhancement.
Use Notification Channels:
Ticket Updates
Ready Now (high importance)
8.2 SMS (optional but high impact)
Many queue systems lean heavily on SMS (QLess, Waitwhile, Yelp Waitlist). 
7

Implement:

opt-in consent
quiet hours handling
message templates per venue
8.3 In-app updates feed
All notifications should also appear in “Updates” tab so users can reference history.

9) Arrival confirmation (“remote join” anti-abuse)
Remote join is valuable but creates operational pain if unmanaged (no-shows, fake joins). Your system must implement at least one of:

Option A (MVP recommended): QR check-in on arrival
Merchant app displays QR code at entrance
Consumer app: “Scan to confirm arrival”
If not scanned by call time → deprioritize or no-show
Option B: “I’m here” button with location gating
Allow check-in only if device within X meters of venue (foreground location OK)
Option C: Background geofence auto-arrival
Requires careful handling of background location permissions and user trust
Better as V1+ (not MVP)
10) Connector / integration architecture (the “hard ops” part)
You need a clean abstraction so your product can:

run “native WaitTime queues” for SMBs immediately
connect to existing systems later where partnership/APIs exist
10.1 Connector interface (backend)
Define a common interface:

text

Connector {
  listServices(venue)
  getQueueState(service)
  createRemoteTicket(service, customer)
  markArrived(ticket)
  callTicket(ticket)
  completeTicket(ticket)
  cancelTicket(ticket)
  subscribeEvents(service)  // webhook or polling adapter
}
10.2 Yelp Waitlist connector (example)
Yelp describes Waitlist as letting customers see live waits, join remotely, track place, get a text when ready. 
1

Yelp’s developer docs also describe partner endpoints for creating an “On My Way” visit and joining the waitlist via /waitlist/... endpoints (OAuth/partner access required). 
5

Design implication

This connector is feasible for partners, but not as a generic “any Yelp restaurant” integration.
Treat Yelp as a partner integration with explicit onboarding.
10.3 QLess connector (example)
QLess is used by government offices and others; the user experience includes joining a virtual queue and receiving automated texts, with estimated wait time and place in line. 
2

Whether you can integrate depends on QLess enterprise APIs/partnership.

Design implication

Build QLess connector as a polling + event mapping adapter if API exists; otherwise don’t promise it.
10.4 Waitwhile parity (SMS-first waitlist)
Waitwhile provides SMS-based registration/settings and arrival-related messaging flows. 
6

Design implication

Even if you do not integrate with Waitwhile, implement comparable SMS workflows so merchants feel it’s “industry standard.”
10.5 “No connector” fallback: Merchant tablet is the system of record
For MVP: the merchant tablet app is the queue system. This is the fastest way to deliver reliable waits.

11) Android technical design (consumer + merchant)
11.1 Tech stack (Android)
Kotlin
Jetpack Compose + Material 3
Navigation Compose
MVI-ish state management (e.g., ViewModel + StateFlow + UiState sealed classes)
Retrofit + OkHttp
Kotlinx Serialization or Moshi
Coroutines + Flow
Paging 3 (venue list, updates)
Room (offline caching: venues, active ticket, updates)
DataStore (settings, tokens, last known location)
Hilt (DI)
WorkManager (retries for failed uploads / ticket sync)
Google Maps SDK (Compose integration) + clustering
FCM for push
ML Kit barcode scanning (QR check-in)
11.2 App modularization (recommended)
:core:network
:core:database
:core:designsystem
:core:location
:feature:discover
:feature:venue
:feature:ticket
:feature:updates
:feature:profile
Merchant app similarly:

:feature:queue
:feature:addwalkin
:feature:callseat
:feature:insights
:feature:settings
11.3 Realtime implementation on Android
WebSocket client with:
exponential backoff reconnect
foreground-aware lifecycle
local caching of last known queue/ticket
Push as fallback:
when socket disconnected, rely on push to bring user back
12) Reliability, SLOs, and operational guardrails
12.1 SLOs (what you build toward)
Realtime queue update propagation: P95 < 2 seconds
Ticket “called” notification delivery: P95 < 10 seconds
API availability: 99.9% monthly (for production)
12.2 Guardrails to protect merchant operations
Hard limits:
max remote joins per minute (spam)
max party size
queue full mode
Truthful UI:
show “estimates can change” disclaimers (QLess explicitly notes forecasts are estimates and can change due to staffing/emergencies). 
4
Observability:
track “quoted vs actual” to detect venues that need configuration help
13) Security + privacy + compliance notes
13.1 Data minimization (MVP)
Store only what you need:

name (first name ok)
phone for notifications (optional but valuable) Avoid collecting:
medical symptoms, diagnoses, insurance (PHI) in MVP
13.2 Basic security
TLS everywhere
JWT auth for consumers
Role-based access for staff
Audit logs for staff actions
Rate limiting on join endpoints
14) Testing strategy (Android + backend)
Android
Unit tests:
ETA range rendering, state reducers
offline caching logic
Instrumentation:
join flow
ticket updates
QR scan check-in
Network tests with MockWebServer
Realtime tests with fake WebSocket server
Backend
Load tests for:
peak join bursts (lunch rush)
push notification fanout
Chaos testing:
WebSocket drops
SMS provider delays
15) MVP rollout plan (practical)
Choose one vertical (restaurants OR urgent care). Restaurants are often easier (less compliance).
Pilot with 3–5 venues:
train staff
adjust queue rules
tune ETA model
Add SMS once queue is stable (SMS changes behavior dramatically)
Only then build connectors (Yelp/QLess/others) as explicit partnerships, not “universal integrations.”



Full screen-by-screen PRD + wireframe checklist for Consumer and Merchant Android apps (states, empty/error/loading, accessibility, analytics).
OpenAPI 3.0 draft for REST endpoints + a WebSocket event contract (documented alongside OpenAPI using an x-websocket extension + explicit message schemas).
Concrete Android module/package structure with sample UiState and navigation graphs (Compose).
1) Screen-by-screen PRD + wireframe checklist (Consumer + Merchant)
1A) Consumer App PRD (Android)
Consumer App: global requirements (apply everywhere)
Non-functional

Fast startup, reliable state: all critical screens must be resilient to intermittent connectivity.
Realtime is “best effort”: WebSocket for live updates; push notifications as fallback; UI must clearly show “Last updated X seconds ago”.
Global UI

Bottom nav (Material 3):
Discover
My Tickets
Updates
Profile
Deep links:
waittime://ticket/{ticketId}
waittime://venue/{venueId}
Global top-level components:
Network banner: “Reconnecting…” / “Offline”
Location banner if denied: “Enable location for nearby venues”
Snackbars for transient errors (“Couldn’t refresh—showing saved results”)
Analytics base properties

user_id (nullable), device_id, session_id, app_version
network_state (online|offline|poor)
location_permission (granted|denied|approx)
city_id or geo_hash_prefix (privacy-safe location bucket)
0) App Start & Setup (Consumer)
0.1 Splash / Bootstrap
Purpose: restore session, preload config/city, route user. Wireframe checklist

Logo, small progress indicator
Optional “Retry” on hard failure
States

Loading: restore tokens, load cached city, warm up DB
Error (blocking): can’t reach API and no cache → show Retry
Offline (non-blocking): allow cached Discover view (if present), disable join until online
Accessibility

No flashing; respect reduced motion
Analytics

waittime_app_open (props: cold_start)
waittime_bootstrap_success
waittime_bootstrap_fail (error_code)
0.2 Permission Primer (Location, Notifications)
Purpose: explain value before OS prompt. Wireframe checklist

Two cards: Location + Notifications
Buttons: “Continue”, “Not now”
States

Standard
Previously denied: show “Open Settings”
Accessibility

Clear labels, large tap targets
Analytics

waittime_permission_primer_view
waittime_permission_primer_continue
waittime_permission_primer_skip
0.3 Auth (Optional / Soft Gate)
Assumption preserved: allow guest use, but encourage verification for ticket reliability. Wireframe checklist

“Continue as guest”
“Verify phone” (OTP)
Benefit bullets: “Get texts/push updates, manage tickets”
States

Loading: sending OTP
Error: invalid phone, rate limit
Success: verified
Accessibility

OTP autofill, error text announced
Analytics

waittime_auth_view
waittime_auth_guest_continue
waittime_auth_phone_start
waittime_auth_phone_success
waittime_auth_phone_fail (reason)
1) Discover Tab (Consumer)
1.1 Discover — Map/List (Default)
Purpose: “Where should I go now? What’s the wait?” Data

GET /v1/venues:search (by lat/lng/radius + filters)
cached venues + last wait snapshot
Wireframe checklist

Search bar (venue name/category)
Toggle: Map/List
Filter button
“Open now” chip
Venue cards or map pins showing wait range (e.g., “10–20m”)
Each card shows:
venue name, distance
service(s) chips (if multiple)
“Remote join” badge
last updated time (“Updated 2m ago”)
States

Loading: skeleton cards + map visible
Empty: “No venues nearby” + expand radius / change filters
Error: show cached results + “Retry”
Location denied: city picker or manual area selection
Poor network: “Showing last known waits” banner
Accessibility

Always provide list view as alternative to map
Pins/cards have accessible summaries
Analytics

waittime_screen_view (screen=discover)
waittime_discover_search_submit
waittime_discover_filter_open
waittime_discover_filter_apply
waittime_venue_card_open (venue_id)
waittime_discover_toggle_map_list
1.2 Discover Filters (Bottom Sheet)
Purpose: refine results. Wireframe checklist

Category multi-select
Max wait slider (e.g., up to 120m)
Remote join only toggle
Open now toggle
Sort: nearest / shortest wait / best predicted
Apply/Reset
States

Loading categories
Error loading categories → fallback to basic toggles only
Accessibility

Slider discrete values; announced changes
Analytics

waittime_filter_sheet_view
waittime_filter_apply
waittime_filter_reset
1.3 Venue Detail
Purpose: build trust + join conversion. Data

GET /v1/venues/{venueId}
GET /v1/venues/{venueId}/services
(optional) GET /v1/services/{serviceId}/queueSnapshot
Wireframe checklist

Header: name, address, hours
Live wait section:
wait range + confidence label
“Updated X ago”
Service list (cards):
service name (“Walk-in Dining”, “General Visit”)
current wait for that service
join button per service
Policies section:
remote join rules (must arrive within X minutes)
hold time when called
“Best time to go” chart (simple bar chart from historical data)
States

Loading: skeleton
Queue paused/full/closed: banner + disable join + explanation
Error: “Couldn’t load venue” + Retry
Stale data: show “May be outdated”
Accessibility

Policies are text, not icon-only
Chart has accessible summary (“Typically busiest 12–2pm”)
Analytics

waittime_screen_view (screen=venue_detail, venue_id)
waittime_service_join_click (service_id)
waittime_best_time_expand
2) Join Flow (Consumer)
2.1 Join — Details
Purpose: create ticket. Data

POST /v1/services/{serviceId}/tickets
Wireframe checklist

Party size selector (stepper)
Name field
Phone field (if guest, prompt; allow skip if venue allows)
Consent checkbox for SMS (if SMS enabled)
Primary button: “Join waitlist”
States

Validation errors inline
Submitting spinner
Error:
network
queue full/closed
rate limited
Accessibility

Inputs labeled; errors announced
Analytics

waittime_screen_view (screen=join_details, service_id)
waittime_join_submit_attempt
waittime_join_submit_success (ticket_id)
waittime_join_submit_fail (reason)
2.2 Ticket Detail (Active Ticket)
Purpose: reduce uncertainty, drive correct arrival behavior. Data

GET /v1/tickets/{ticketId}
WebSocket subscription: ticket:{ticketId}
Wireframe checklist

Big ETA range (low–high)
Position/approx place in line (if supported)
Status chip (WAITING / CALLED / etc.)
“Updated just now / Xs ago”
Arrival requirements block:
“Scan QR on arrival” OR
“Tap ‘I’m here’ when you arrive”
Actions:
Directions
Snooze (“Need more time”)
Cancel
Event timeline: joined, ETA updated, called, etc.
States

Loading initial ticket
Live update state:
“Connected” vs “Reconnecting…”
Offline:
show last known ETA + disable actions requiring server (snooze/cancel) but allow “Directions”
Called state:
Full-screen emphasis: “Ready now—check in within X minutes”
No-show warning state:
“We’ll release your spot in 2 minutes unless you confirm”
Accessibility

Status changes announced
Large CTA in called state
No reliance on red/green only
Analytics

waittime_screen_view (screen=ticket_detail, ticket_id)
waittime_ticket_snooze_click
waittime_ticket_cancel_click
waittime_ticket_called_view
waittime_ticket_checkin_start
waittime_ticket_checkin_success/fail
2.3 Arrival Check-in — QR Scanner (if venue uses QR)
Purpose: confirm arrival reliably. Data

POST /v1/tickets/{ticketId}/arrive (with scanned token)
Wireframe checklist

Camera scanner view
Torch toggle
“Enter code manually” fallback
“Having trouble?” help link
States

Camera permission denied
Scanning…
Success (haptic + confirmation)
Error:
invalid/expired QR
wrong venue/service
network error (allow retry)
Accessibility

Manual code entry
Scanner controls labeled
Analytics

waittime_checkin_scanner_view
waittime_checkin_scan_success
waittime_checkin_scan_fail (reason)
waittime_checkin_manual_entry_used
2.4 Arrival Check-in — “I’m here” Button (geo-gated)
Purpose: confirm arrival if no QR. Data

POST /v1/tickets/{ticketId}/arrive (with lat/lng)
server validates distance to venue
Wireframe checklist

“I’m here” primary button
Show current distance / “Move closer to check in” hint
States

Location denied: allow manual check-in? (venue policy)
Too far: show error + directions
Success
Accessibility

Clear text feedback; no tiny map required
Analytics

waittime_checkin_button_view
waittime_checkin_button_success/fail (reason=too_far|denied|network)
3) My Tickets Tab (Consumer)
3.1 My Tickets (Active + History)
Purpose: reliable list of tickets. Data

GET /v1/me/tickets?status=active
GET /v1/me/tickets?status=history
Wireframe checklist

Active card(s) at top
History list grouped by month
Status outcome labels (completed, canceled, no-show)
States

Loading skeleton
Empty: “No active tickets”
Error: show cached + retry
Accessibility

Large list rows, status text
Analytics

waittime_screen_view (screen=my_tickets)
waittime_ticket_open_from_list
4) Updates Tab (Consumer)
4.1 Updates List
Purpose: in-app record of notifications. Data

GET /v1/me/updates
Wireframe checklist

Items: “You were called”, “ETA changed”, “Check in reminder”
Unread indicator
Tap → ticket detail
States

Loading
Empty: “No updates yet”
Error + retry
Accessibility

Unread conveyed via text as well, not only dot
Analytics

waittime_screen_view (screen=updates)
waittime_update_open (ticket_id, type)
5) Profile Tab (Consumer)
5.1 Profile Home
Purpose: settings, notifications, verification. Wireframe checklist

Identity section (guest/verified)
Notification preferences
Privacy info
Help & support
Legal (terms/privacy)
States

Loading
Error: show cached
Accessibility

Standard settings list items
Analytics

waittime_screen_view (screen=profile)
waittime_profile_verify_start
waittime_notifications_pref_change
1B) Merchant Tablet App PRD (Android)
Merchant global requirements
Optimized for speed + large touch targets
Always-on display (optional “keep awake”)
Strong audit trail for staff actions
Realtime must be ultra reliable (this is the source of truth)
Bottom nav:

Queue
Add Walk-in
Call/Seat
Insights
Settings
0) Merchant Setup
M0.1 Merchant Login
Purpose: staff authentication + venue selection. Data

POST /v1/merchant/auth/login
GET /v1/merchant/venues
Wireframe checklist

Email/password or code login
Venue selector (if staff has multiple)
Role display (manager vs staff)
States

Loading
Error: invalid credentials, locked out
Offline: show “Can’t sign in”
Accessibility

Form labels, focus order
Analytics

waittime_m_screen_view (screen=login)
waittime_m_login_success/fail
1) Queue Tab (Merchant)
M1.1 Queue (Live)
Purpose: operate the line. Data

GET /v1/merchant/services/{serviceId}/queue
WebSocket subscription: queue:{serviceId}
Wireframe checklist

Service switcher (if multiple)
Queue status control: OPEN/PAUSED/FULL/CLOSED
“Quoted wait bias” slider (optional)
Ticket list segmented:
Remote (not arrived)
Arrived
Waiting
Called (holding timer)
Ticket row quick actions:
Mark Arrived
Call
Start/Seat
Complete
No-show
Notes
States

Loading initial snapshot
Realtime connected/reconnecting banner
Empty: “No tickets”
Error fetching snapshot: retry + show cached
Offline: lock risky actions, show “Offline mode—actions disabled”
Accessibility

Large buttons, color + text states
TalkBack labels include name + party size + status
Analytics

waittime_m_screen_view (screen=queue, service_id)
waittime_m_queue_status_change
waittime_m_ticket_action (action=call|arrive|start|complete|noshow)
2) Add Walk-in Tab (Merchant)
M2.1 Add Walk-in
Purpose: fast entry. Data

POST /v1/merchant/services/{serviceId}/tickets (source=WALK_IN)
Wireframe checklist

Party size stepper
Name (optional)
Phone (optional; for SMS)
“Add to queue” button
Quick presets (2, 4, 6)
States

Submitting
Error: queue closed/full, validation, network
Accessibility

Numeric steppers with accessible increment/decrement labels
Analytics

waittime_m_screen_view (screen=add_walkin)
waittime_m_add_walkin_success/fail
3) Call/Seat Tab (Merchant)
M3.1 Call/Seat (Action-focused)
Purpose: reduce staff friction. Data

same queue WS + ticket actions endpoints
Wireframe checklist

“Next recommended” CTA
Called list with hold countdown timers
Buttons:
Send reminder
Extend hold once
Mark no-show
States

Empty: no one to call
Offline: disable
Accessibility

Countdown not only visual; include text “2 min remaining”
Analytics

waittime_m_screen_view (screen=call_seat)
waittime_m_call_next_recommended
waittime_m_extend_hold
waittime_m_mark_no_show
4) Insights Tab (Merchant)
M4.1 Insights Dashboard
Purpose: improve accuracy + operations. Data

GET /v1/merchant/insights?venueId&range=...
Wireframe checklist

Today:
tickets created
avg actual wait
abandonment/no-show rate
throughput/hr
Week chart:
busy hours
quoted vs actual delta
“Data quality” warnings:
“Staff didn’t mark completes—ETAs less accurate”
States

Loading
Empty: “Not enough data yet”
Error + retry
Accessibility

Charts have accessible summaries
Analytics

waittime_m_screen_view (screen=insights)
waittime_m_insights_range_change
5) Settings Tab (Merchant)
M5.1 Queue Rules
Purpose: configure behaviors. Data

PATCH /v1/merchant/venues/{venueId}/settings
Wireframe checklist

Hold time (minutes)
Remote join allowed toggle
Remote join arrival rule:
QR required / “I’m here” allowed
Max party size
Auto-close schedule
Notification templates (SMS/push)
QR poster generator (shows code to print)
States

Saving
Error save → rollback UI + message
Accessibility

Controls labeled; destructive changes confirm
Analytics

waittime_m_screen_view (screen=settings)
waittime_m_settings_save_success/fail
waittime_m_qr_poster_generate
2) OpenAPI 3.0 draft (REST + WebSocket contracts)
OpenAPI doesn’t natively model WebSockets like AsyncAPI does, but you asked for OpenAPI 3.0 plus WebSocket event contracts—so this draft:

Provides a complete REST surface in OpenAPI 3.0
Adds an x-websocket section describing WS endpoint and message schemas
This is a draft; you will likely refine responses, paging, and error shapes.

YAML

openapi: 3.0.3
info:
  title: WaitTime API
  version: 0.1.0
  description: >
    Backend API for WaitTime consumer and merchant apps.
servers:
  - url: https://api.waittime.example.com
    description: Production
  - url: https://staging-api.waittime.example.com
    description: Staging
  - url: http://localhost:8080
    description: Local

tags:
  - name: Auth
  - name: Consumer
  - name: Venues
  - name: Tickets
  - name: Updates
  - name: Devices
  - name: Merchant
  - name: Insights

security:
  - bearerAuth: []

paths:
  /v1/health:
    get:
      security: []
      tags: [Consumer]
      summary: Health check
      responses:
        "200":
          description: OK

  /v1/auth/start:
    post:
      tags: [Auth]
      security: []
      summary: Start phone OTP authentication
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/AuthStartRequest"
      responses:
        "200":
          description: OTP sent
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/AuthStartResponse"
        "429":
          description: Rate limited

  /v1/auth/verify:
    post:
      tags: [Auth]
      security: []
      summary: Verify OTP and create session
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/AuthVerifyRequest"
      responses:
        "200":
          description: Verified, returns JWT
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/AuthVerifyResponse"
        "401":
          description: Invalid code

  /v1/me:
    get:
      tags: [Auth]
      summary: Get current user profile
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"

  /v1/devices/register:
    post:
      tags: [Devices]
      summary: Register device token for push notifications
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/DeviceRegisterRequest"
      responses:
        "204":
          description: Registered

  /v1/venues:search:
    get:
      tags: [Venues, Consumer]
      summary: Search venues near a location
      parameters:
        - in: query
          name: lat
          required: true
          schema: { type: number, format: double }
        - in: query
          name: lng
          required: true
          schema: { type: number, format: double }
        - in: query
          name: radius_m
          required: false
          schema: { type: integer, default: 5000 }
        - in: query
          name: category
          required: false
          schema: { type: string, description: "restaurant|urgent_care|salon|..." }
        - in: query
          name: open_now
          required: false
          schema: { type: boolean }
        - in: query
          name: remote_join_only
          required: false
          schema: { type: boolean }
        - in: query
          name: max_wait_minutes
          required: false
          schema: { type: integer }
        - in: query
          name: limit
          required: false
          schema: { type: integer, default: 50, maximum: 200 }
      responses:
        "200":
          description: Venue search results
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/VenueSearchResponse"

  /v1/venues/{venueId}:
    get:
      tags: [Venues, Consumer]
      summary: Get venue details
      parameters:
        - in: path
          name: venueId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Venue
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Venue"

  /v1/venues/{venueId}/services:
    get:
      tags: [Venues, Consumer]
      summary: List services for a venue
      parameters:
        - in: path
          name: venueId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Services
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ServicesResponse"

  /v1/services/{serviceId}/queueSnapshot:
    get:
      tags: [Consumer]
      summary: Get current queue snapshot (non-realtime)
      parameters:
        - in: path
          name: serviceId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Snapshot
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/QueueSnapshot"

  /v1/services/{serviceId}/tickets:
    post:
      tags: [Tickets, Consumer]
      summary: Create a remote ticket (join waitlist)
      parameters:
        - in: path
          name: serviceId
          required: true
          schema: { type: string }
        - in: header
          name: Idempotency-Key
          required: false
          schema: { type: string }
          description: Prevent duplicate joins on retries.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateTicketRequest"
      responses:
        "201":
          description: Created ticket
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Ticket"
        "409":
          description: Duplicate active ticket (policy dependent)
        "423":
          description: Queue closed/full/paused
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Problem"

  /v1/tickets/{ticketId}:
    get:
      tags: [Tickets, Consumer]
      summary: Get ticket
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Ticket
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Ticket"
        "404":
          description: Not found

  /v1/tickets/{ticketId}/arrive:
    post:
      tags: [Tickets, Consumer]
      summary: Mark ticket arrived / checked-in
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ArriveRequest"
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Ticket"
        "422":
          description: Too far / invalid token / policy violation
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Problem"

  /v1/tickets/{ticketId}/snooze:
    post:
      tags: [Tickets, Consumer]
      summary: Request more time (snooze)
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/SnoozeRequest"
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Ticket"

  /v1/tickets/{ticketId}/cancel:
    post:
      tags: [Tickets, Consumer]
      summary: Cancel ticket
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Ticket"

  /v1/me/tickets:
    get:
      tags: [Tickets, Consumer]
      summary: List my tickets
      parameters:
        - in: query
          name: status
          required: true
          schema:
            type: string
            enum: [active, history]
        - in: query
          name: limit
          required: false
          schema: { type: integer, default: 50, maximum: 200 }
        - in: query
          name: cursor
          required: false
          schema: { type: string }
      responses:
        "200":
          description: Tickets
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/TicketListResponse"

  /v1/me/updates:
    get:
      tags: [Updates, Consumer]
      summary: List in-app updates (notification inbox)
      parameters:
        - in: query
          name: limit
          required: false
          schema: { type: integer, default: 50, maximum: 200 }
        - in: query
          name: cursor
          required: false
          schema: { type: string }
      responses:
        "200":
          description: Updates
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/UpdateListResponse"

  # ------------------- MERCHANT -------------------

  /v1/merchant/auth/login:
    post:
      tags: [Merchant, Auth]
      security: []
      summary: Merchant login
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/MerchantLoginRequest" }
      responses:
        "200":
          description: Merchant JWT
          content:
            application/json:
              schema: { $ref: "#/components/schemas/MerchantLoginResponse" }

  /v1/merchant/venues:
    get:
      tags: [Merchant]
      summary: List venues the staff user can manage
      responses:
        "200":
          description: Venues
          content:
            application/json:
              schema:
                type: object
                properties:
                  venues:
                    type: array
                    items: { $ref: "#/components/schemas/Venue" }
                required: [venues]

  /v1/merchant/services/{serviceId}/queue:
    get:
      tags: [Merchant]
      summary: Get live queue snapshot for staff (includes internal fields)
      parameters:
        - in: path
          name: serviceId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Queue snapshot
          content:
            application/json:
              schema: { $ref: "#/components/schemas/QueueSnapshot" }

  /v1/merchant/services/{serviceId}/tickets:
    post:
      tags: [Merchant]
      summary: Add walk-in ticket (staff-created)
      parameters:
        - in: path
          name: serviceId
          required: true
          schema: { type: string }
        - in: header
          name: Idempotency-Key
          required: false
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/MerchantCreateTicketRequest" }
      responses:
        "201":
          description: Created ticket
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Ticket" }

  /v1/merchant/tickets/{ticketId}/call:
    post:
      tags: [Merchant]
      summary: Call ticket (ready now)
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Ticket" }

  /v1/merchant/tickets/{ticketId}/start:
    post:
      tags: [Merchant]
      summary: Start service / seated
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Ticket" }

  /v1/merchant/tickets/{ticketId}/complete:
    post:
      tags: [Merchant]
      summary: Complete service
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Ticket" }

  /v1/merchant/tickets/{ticketId}/noshow:
    post:
      tags: [Merchant]
      summary: Mark no-show
      parameters:
        - in: path
          name: ticketId
          required: true
          schema: { type: string }
      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              properties:
                reason: { type: string }
      responses:
        "200":
          description: Updated ticket
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Ticket" }

  /v1/merchant/queues/{queueId}/status:
    post:
      tags: [Merchant]
      summary: Change queue status (OPEN/PAUSED/FULL/CLOSED)
      parameters:
        - in: path
          name: queueId
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                status:
                  type: string
                  enum: [OPEN, PAUSED, FULL, CLOSED]
              required: [status]
      responses:
        "204":
          description: Updated

  /v1/merchant/venues/{venueId}/settings:
    patch:
      tags: [Merchant]
      summary: Update venue queue settings
      parameters:
        - in: path
          name: venueId
          required: true
          schema: { type: string }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/VenueSettingsPatch" }
      responses:
        "200":
          description: Updated settings
          content:
            application/json:
              schema: { $ref: "#/components/schemas/VenueSettings" }

  /v1/merchant/insights:
    get:
      tags: [Insights, Merchant]
      summary: Fetch insights metrics
      parameters:
        - in: query
          name: venueId
          required: true
          schema: { type: string }
        - in: query
          name: range
          required: true
          schema: { type: string, description: "today|7d|30d|custom" }
      responses:
        "200":
          description: Insights
          content:
            application/json:
              schema: { $ref: "#/components/schemas/InsightsResponse" }

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    Problem:
      type: object
      properties:
        type: { type: string }
        title: { type: string }
        status: { type: integer }
        detail: { type: string }
        instance: { type: string }
      required: [type, title, status, detail]

    AuthStartRequest:
      type: object
      properties:
        phone_e164: { type: string, example: "+14155552671" }
      required: [phone_e164]

    AuthStartResponse:
      type: object
      properties:
        otp_sent: { type: boolean }
        retry_after_s: { type: integer }
      required: [otp_sent]

    AuthVerifyRequest:
      type: object
      properties:
        phone_e164: { type: string }
        otp_code: { type: string }
      required: [phone_e164, otp_code]

    AuthVerifyResponse:
      type: object
      properties:
        access_token: { type: string }
        user: { $ref: "#/components/schemas/User" }
      required: [access_token, user]

    MerchantLoginRequest:
      type: object
      properties:
        email: { type: string, format: email }
        password: { type: string }
      required: [email, password]

    MerchantLoginResponse:
      type: object
      properties:
        access_token: { type: string }
        staff_user: { $ref: "#/components/schemas/StaffUser" }
      required: [access_token, staff_user]

    User:
      type: object
      properties:
        user_id: { type: string }
        phone_e164: { type: string, nullable: true }
        created_at: { type: string, format: date-time }
      required: [user_id, created_at]

    StaffUser:
      type: object
      properties:
        staff_user_id: { type: string }
        email: { type: string }
        role: { type: string, enum: [STAFF, MANAGER, ADMIN] }
      required: [staff_user_id, email, role]

    DeviceRegisterRequest:
      type: object
      properties:
        platform: { type: string, enum: [ANDROID] }
        fcm_token: { type: string }
        app_instance_id: { type: string }
      required: [platform, fcm_token, app_instance_id]

    VenueSearchResponse:
      type: object
      properties:
        venues:
          type: array
          items: { $ref: "#/components/schemas/VenueCard" }
      required: [venues]

    VenueCard:
      type: object
      properties:
        venue_id: { type: string }
        name: { type: string }
        lat: { type: number, format: double }
        lng: { type: number, format: double }
        distance_m: { type: integer }
        open_now: { type: boolean }
        remote_join_supported: { type: boolean }
        wait_low_minutes: { type: integer, nullable: true }
        wait_high_minutes: { type: integer, nullable: true }
        last_updated_at: { type: string, format: date-time, nullable: true }
      required: [venue_id, name, lat, lng, open_now, remote_join_supported]

    Venue:
      type: object
      properties:
        venue_id: { type: string }
        name: { type: string }
        address: { type: string }
        lat: { type: number, format: double }
        lng: { type: number, format: double }
        timezone: { type: string }
        categories:
          type: array
          items: { type: string }
        hours:
          type: array
          items:
            type: object
            properties:
              day: { type: string, enum: [MON,TUE,WED,THU,FRI,SAT,SUN] }
              open: { type: string, example: "09:00" }
              close: { type: string, example: "17:00" }
      required: [venue_id, name, address, lat, lng, timezone]

    ServicesResponse:
      type: object
      properties:
        services:
          type: array
          items: { $ref: "#/components/schemas/Service" }
      required: [services]

    Service:
      type: object
      properties:
        service_id: { type: string }
        venue_id: { type: string }
        name: { type: string }
        queue_status: { type: string, enum: [OPEN, PAUSED, FULL, CLOSED] }
        remote_join_supported: { type: boolean }
        arrival_mode: { type: string, enum: [QR, BUTTON_GEO] }
        hold_time_minutes: { type: integer }
        wait_low_minutes: { type: integer, nullable: true }
        wait_high_minutes: { type: integer, nullable: true }
        last_updated_at: { type: string, format: date-time, nullable: true }
      required: [service_id, venue_id, name, queue_status, remote_join_supported, arrival_mode, hold_time_minutes]

    QueueSnapshot:
      type: object
      properties:
        queue_id: { type: string }
        service_id: { type: string }
        status: { type: string, enum: [OPEN, PAUSED, FULL, CLOSED] }
        wait_low_minutes: { type: integer, nullable: true }
        wait_high_minutes: { type: integer, nullable: true }
        last_updated_at: { type: string, format: date-time }
        tickets:
          type: array
          items: { $ref: "#/components/schemas/Ticket" }
      required: [queue_id, service_id, status, last_updated_at, tickets]

    CreateTicketRequest:
      type: object
      properties:
        name: { type: string }
        phone_e164: { type: string, nullable: true }
        party_size: { type: integer, minimum: 1, maximum: 20 }
        consent_sms: { type: boolean, default: false }
      required: [name, party_size]

    MerchantCreateTicketRequest:
      type: object
      properties:
        name: { type: string, nullable: true }
        phone_e164: { type: string, nullable: true }
        party_size: { type: integer, minimum: 1, maximum: 50 }
        source: { type: string, enum: [WALK_IN, STAFF_ADDED], default: WALK_IN }
      required: [party_size]

    Ticket:
      type: object
      properties:
        ticket_id: { type: string }
        venue_id: { type: string }
        service_id: { type: string }
        queue_id: { type: string }
        name: { type: string, nullable: true }
        party_size: { type: integer }
        state:
          type: string
          enum: [CREATED, CONFIRMED, ARRIVED, WAITING, CALLED, IN_SERVICE, COMPLETED, NO_SHOW, CANCELED]
        position: { type: integer, nullable: true }
        eta_low_minutes: { type: integer, nullable: true }
        eta_high_minutes: { type: integer, nullable: true }
        hold_expires_at: { type: string, format: date-time, nullable: true }
        created_at: { type: string, format: date-time }
        updated_at: { type: string, format: date-time }
      required: [ticket_id, venue_id, service_id, queue_id, party_size, state, created_at, updated_at]

    ArriveRequest:
      type: object
      properties:
        method: { type: string, enum: [QR, BUTTON_GEO] }
        qr_token: { type: string, nullable: true }
        lat: { type: number, format: double, nullable: true }
        lng: { type: number, format: double, nullable: true }
      required: [method]

    SnoozeRequest:
      type: object
      properties:
        minutes: { type: integer, minimum: 1, maximum: 30, default: 5 }
      required: [minutes]

    TicketListResponse:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/Ticket" }
        next_cursor: { type: string, nullable: true }
      required: [data]

    UpdateListResponse:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/UpdateItem" }
        next_cursor: { type: string, nullable: true }
      required: [data]

    UpdateItem:
      type: object
      properties:
        update_id: { type: string }
        ticket_id: { type: string }
        type: { type: string, enum: [ETA_CHANGED, CALLED, CHECKIN_REMINDER, COMPLETED, CANCELED, NO_SHOW_WARNING] }
        message: { type: string }
        created_at: { type: string, format: date-time }
        read: { type: boolean, default: false }
      required: [update_id, ticket_id, type, message, created_at, read]

    VenueSettingsPatch:
      type: object
      properties:
        hold_time_minutes: { type: integer, minimum: 1, maximum: 60 }
        remote_join_enabled: { type: boolean }
        arrival_mode: { type: string, enum: [QR, BUTTON_GEO] }
        max_party_size: { type: integer, minimum: 1, maximum: 100 }
      additionalProperties: false

    VenueSettings:
      type: object
      properties:
        venue_id: { type: string }
        hold_time_minutes: { type: integer }
        remote_join_enabled: { type: boolean }
        arrival_mode: { type: string, enum: [QR, BUTTON_GEO] }
        max_party_size: { type: integer }
      required: [venue_id, hold_time_minutes, remote_join_enabled, arrival_mode, max_party_size]

    InsightsResponse:
      type: object
      properties:
        venue_id: { type: string }
        range: { type: string }
        tickets_created: { type: integer }
        avg_actual_wait_minutes: { type: number, format: double }
        no_show_rate: { type: number, format: double }
        abandonment_rate: { type: number, format: double }
        throughput_per_hour:
          type: array
          items:
            type: object
            properties:
              hour: { type: string, example: "13:00" }
              count: { type: integer }
      required: [venue_id, range, tickets_created]

x-websocket:
  url: wss://api.waittime.example.com/v1/ws
  auth:
    type: bearer
    description: Client sends JWT in the initial connect query param or first AUTH message.
  subscribe:
    - channel: "ticket:{ticketId}"
      description: Realtime updates for a single ticket.
    - channel: "queue:{serviceId}"
      description: Realtime updates for queue state of a service.
  messageEnvelope:
    type: object
    required: [type, ts, payload]
    properties:
      type: { type: string }
      ts: { type: string, format: date-time }
      payload: { type: object }
  messages:
    - type: AUTH
      direction: client_to_server
      payloadSchema:
        type: object
        required: [token]
        properties:
          token: { type: string }
    - type: SUBSCRIBE
      direction: client_to_server
      payloadSchema:
        type: object
        required: [channel]
        properties:
          channel: { type: string, example: "ticket:abc123" }
    - type: QUEUE_SNAPSHOT
      direction: server_to_client
      payloadSchema:
        $ref: "#/components/schemas/QueueSnapshot"
    - type: QUEUE_DELTA
      direction: server_to_client
      payloadSchema:
        type: object
        required: [service_id, changes]
        properties:
          service_id: { type: string }
          changes: { type: array, items: { type: object } }
    - type: TICKET_UPDATED
      direction: server_to_client
      payloadSchema:
        $ref: "#/components/schemas/Ticket"
    - type: TICKET_CALLED
      direction: server_to_client
      payloadSchema:
        type: object
        required: [ticket_id, hold_expires_at]
        properties:
          ticket_id: { type: string }
          hold_expires_at: { type: string, format: date-time }
    - type: ERROR
      direction: server_to_client
      payloadSchema:
        $ref: "#/components/schemas/Problem"
    - type: PING
      direction: server_to_client
      payloadSchema:
        type: object
        properties:
          nonce: { type: string }
3) Android module/package structure + sample UiState + navigation graphs
You asked for a concrete, buildable Android structure. Below is an Android-first approach that supports:

Two apps (consumer + merchant) sharing the same core modules, OR
a single app with product flavors (consumer, merchant) if you prefer.
3.1 Recommended Gradle module layout (multi-module)
text

:app-consumer
:app-merchant

:core:designsystem
:core:common
:core:network
:core:auth
:core:database
:core:realtime
:core:notifications
:core:location
:core:analytics

:feature:consumer:discover
:feature:consumer:venue
:feature:consumer:join
:feature:consumer:ticket
:feature:consumer:updates
:feature:consumer:profile

:feature:merchant:queue
:feature:merchant:addwalkin
:feature:merchant:callseat
:feature:merchant:insights
:feature:merchant:settings
3.2 Package conventions (inside modules)
Example :feature:consumer:discover:

text

discover/
  ui/
    DiscoverRoute.kt
    DiscoverScreen.kt
    DiscoverMap.kt
    DiscoverList.kt
    FiltersBottomSheet.kt
  state/
    DiscoverUiState.kt
    DiscoverAction.kt
    DiscoverEvent.kt
  vm/
    DiscoverViewModel.kt
  data/
    DiscoverRepository.kt
Pattern

UiState = immutable state for Compose rendering
Action = user intents
Event = one-off effects (snackbar, navigation)
VM exposes:
val uiState: StateFlow<UiState>
val events: Flow<Event>
fun onAction(action: Action)
3.3 Sample UiState (Consumer Discover)
Kotlin

sealed interface DiscoverUiState {
  data object Loading : DiscoverUiState

  data class Content(
    val query: String,
    val mode: Mode,
    val filters: Filters,
    val venues: List<VenueCardUi>,
    val lastUpdatedLabel: String?,
    val locationState: LocationState,
    val networkBanner: NetworkBanner?
  ) : DiscoverUiState

  data class Empty(
    val filters: Filters,
    val message: String,
    val locationState: LocationState
  ) : DiscoverUiState

  data class Error(
    val message: String,
    val canRetry: Boolean,
    val cachedVenues: List<VenueCardUi> = emptyList()
  ) : DiscoverUiState
}

enum class Mode { MAP, LIST }

data class Filters(
  val category: String? = null,
  val openNow: Boolean = true,
  val remoteJoinOnly: Boolean = false,
  val maxWaitMinutes: Int? = null
)

sealed interface LocationState {
  data object Granted : LocationState
  data object Denied : LocationState
  data object Unavailable : LocationState
}

sealed interface NetworkBanner {
  data object Offline : NetworkBanner
  data object Reconnecting : NetworkBanner
}
3.4 Sample UiState (Consumer Ticket Detail)
Kotlin

sealed interface TicketUiState {
  data object Loading : TicketUiState

  data class Content(
    val ticketId: String,
    val venueName: String,
    val serviceName: String,
    val state: TicketStateUi,
    val etaRangeLabel: String?,
    val positionLabel: String?,
    val lastUpdatedLabel: String,
    val connection: ConnectionUi,
    val arrivalInstruction: ArrivalInstructionUi,
    val actions: TicketActionsUi,
    val timeline: List<TicketTimelineItemUi>
  ) : TicketUiState

  data class Error(
    val message: String,
    val canRetry: Boolean
  ) : TicketUiState
}

sealed interface ConnectionUi {
  data object Connected : ConnectionUi
  data object Reconnecting : ConnectionUi
  data object Offline : ConnectionUi
}

sealed interface ArrivalInstructionUi {
  data class QrCheckIn(val helpText: String) : ArrivalInstructionUi
  data class GeoButton(val minDistanceMeters: Int) : ArrivalInstructionUi
}

data class TicketActionsUi(
  val canSnooze: Boolean,
  val canCancel: Boolean,
  val canCheckIn: Boolean
)
3.5 Merchant Queue UiState
Kotlin

sealed interface MerchantQueueUiState {
  data object Loading : MerchantQueueUiState

  data class Content(
    val serviceId: String,
    val serviceName: String,
    val queueStatus: QueueStatusUi,
    val connection: ConnectionUi,
    val sections: List<QueueSectionUi>,
    val actionsEnabled: Boolean,
    val banner: String? = null
  ) : MerchantQueueUiState

  data class Empty(
    val queueStatus: QueueStatusUi,
    val message: String
  ) : MerchantQueueUiState

  data class Error(
    val message: String,
    val canRetry: Boolean
  ) : MerchantQueueUiState
}

enum class QueueStatusUi { OPEN, PAUSED, FULL, CLOSED }

data class QueueSectionUi(
  val title: String,
  val tickets: List<QueueTicketRowUi>
)

data class QueueTicketRowUi(
  val ticketId: String,
  val displayName: String,
  val partySize: Int,
  val state: String,
  val waitedMinutes: Int,
  val holdRemainingSeconds: Int?,
  val buttons: RowButtons
)

data class RowButtons(
  val canArrive: Boolean,
  val canCall: Boolean,
  val canStart: Boolean,
  val canComplete: Boolean,
  val canNoShow: Boolean
)
3.6 Navigation graphs (Compose) — Consumer
Top-level
RootNavGraph decides: bootstrap → permissions/auth → main
MainNavGraph hosts bottom tabs with nested graphs
Routes

discover_graph
discover
venue/{venueId}
service_select/{venueId}
join/{serviceId}
tickets_graph
my_tickets
ticket/{ticketId}
checkin_qr/{ticketId}
updates_graph
updates
profile_graph
profile
notification_settings
account
Sketch

Kotlin

NavHost(navController, startDestination = "bootstrap") {
  composable("bootstrap") { /* decide next */ }

  navigation(startDestination = "discover", route = "discover_graph") {
    composable("discover") { DiscoverRoute(...) }
    composable("venue/{venueId}") { VenueRoute(...) }
    composable("join/{serviceId}") { JoinRoute(...) }
  }

  navigation(startDestination = "my_tickets", route = "tickets_graph") {
    composable("my_tickets") { MyTicketsRoute(...) }
    composable("ticket/{ticketId}") { TicketRoute(...) }
    composable("checkin_qr/{ticketId}") { CheckInQrRoute(...) }
  }

  navigation(startDestination = "updates", route = "updates_graph") {
    composable("updates") { UpdatesRoute(...) }
  }

  navigation(startDestination = "profile", route = "profile_graph") {
    composable("profile") { ProfileRoute(...) }
    composable("notification_settings") { NotificationSettingsRoute(...) }
  }
}
3.7 Navigation graphs (Compose) — Merchant
Routes

merchant_root
merchant_login
merchant_venue_select
merchant_main (tabs)
tabs:
m_queue/{serviceId}
m_add_walkin/{serviceId}
m_call_seat/{serviceId}
m_insights
m_settings
Sketch

Kotlin

NavHost(navController, startDestination = "merchant_login") {
  composable("merchant_login") { MerchantLoginRoute(...) }
  composable("merchant_venue_select") { VenueSelectRoute(...) }
  composable("merchant_main") { MerchantTabsRoute(...) }

  composable("m_queue/{serviceId}") { MerchantQueueRoute(...) }
  composable("m_add_walkin/{serviceId}") { AddWalkInRoute(...) }
  composable("m_call_seat/{serviceId}") { CallSeatRoute(...) }
  composable("m_insights") { InsightsRoute(...) }
  composable("m_settings") { SettingsRoute(...) }
}
What I would implement first (as the senior Android dev prioritization)
Merchant Queue + Ticket actions + WS reliability (because it creates the truth).
Consumer Discover + Venue + Join + Ticket Detail with robust offline/reconnect states.
Arrival confirmation (QR scanner) to reduce no-shows.
Insights + Settings once the loop is stable.




1) Jetpack Compose component inventory (Consumer + Merchant) — with variants
This is a design-system-minded inventory: each component is reusable, testable, accessible, and maps directly to the PRD screens and the OpenAPI/WS contract schemas you have.

Conventions
Compose + Material 3
All components accept:
modifier: Modifier = Modifier
stable UI models (@Immutable data classes)
callbacks for user actions
Accessibility:
contentDescription for icons
semantic roles (Role.Button, Role.Switch)
status text always present (not color-only)
Theming:
sizes via Dimens object
colors via Material tokens; status colors via StatusPalette
A) Cross-app Foundation Components
A1) NetworkBanner
Purpose: global connectivity/realtime status (offline/reconnecting) Used in: Discover, Ticket detail, Merchant queue

UI model

Kotlin

@Immutable
sealed interface NetworkBannerUi {
  data object Offline : NetworkBannerUi
  data object Reconnecting : NetworkBannerUi
  data class Connected(val lastUpdatedLabel: String?) : NetworkBannerUi
}
Variants

Offline (high prominence, red-toned)
Reconnecting (yellow-toned)
Connected(lastUpdated) (usually hidden; optionally shown as subtle “Updated 5s ago”)
States

Visible vs collapsed
Dismissible? (recommended: not dismissible for Offline/Reconnecting)
Accessibility

LiveRegionMode.Polite announcements on state transitions
Text: “Offline. Some actions disabled.”
Testing notes

Snapshot tests for each variant
Semantics assertion for live region + text
A2) StatusChip
Purpose: consistent status labeling for queue/ticket/venue Used in: Venue cards, service cards, ticket detail, merchant queue rows

UI model

Kotlin

enum class TicketStateUi { CREATED, CONFIRMED, ARRIVED, WAITING, CALLED, IN_SERVICE, COMPLETED, NO_SHOW, CANCELED }
enum class QueueStatusUi { OPEN, PAUSED, FULL, CLOSED }
Variants

Ticket state chips (9 variants)
Queue status chips (4 variants)
Tone: Normal | Warning | Success | Critical derived from state mapping
Size: Small (list rows) / Medium (detail header)
Accessibility

Always includes text label
contentDescription = "Status: Called"
Testing

Unit test mapping (state → tone/color)
Compose test: text visible, clickable only if intended
A3) WaitRangeBadge
Purpose: show ETA range in a consistent compact way Used in: Discover map pins/list, venue/service cards, ticket detail

UI model

Kotlin

@Immutable
data class WaitRangeUi(
  val lowMinutes: Int?,
  val highMinutes: Int?,
  val confidence: ConfidenceUi,
  val updatedLabel: String?
)

enum class ConfidenceUi { HIGH, MEDIUM, LOW, STALE }
Variants

KnownRange: “10–20m”
SingleValue: “15m” (if low==high)
Unknown: “—”
Stale: “20–35m · stale”
Accessibility

Readable string: “Estimated wait 10 to 20 minutes. Updated 2 minutes ago.”
Testing

Formatting tests for all combinations (nulls, equal range)
Semantics label test
A4) AppTopSearchBar
Purpose: discover search input (optional in MVP but designed) Variants

Collapsed / Expanded
With clear button
With leading location chip (“Near me”)
Accessibility

IME action: Search
Announce error “No results”
A5) FilterChipRow + FilterBottomSheet
Purpose: consistent filtering UX Variants

Multi-select chip row
Toggle row (open now, remote join only)
Slider row (max wait)
Testing

Compose UI tests for selection state retention
verify callbacks fire with expected filter model
A6) EmptyStatePanel
Purpose: consistent empty state visuals + CTA Variants

“No venues”
“No active tickets”
“No updates”
Props

title, message, icon, primary CTA, secondary CTA optional
Accessibility

Ensure CTA buttons have roles + labels
A7) ErrorStatePanel
Purpose: consistent error treatment Variants

Blocking error (no cached data)
Non-blocking error (show cached + inline retry)
Props

title, message, retry label/callback, optional “Contact support”
B) Consumer App Components
B1) VenueCard
Used in: Discover list Maps to schema: VenueCard (OpenAPI)

UI model

Kotlin

@Immutable
data class VenueCardUi(
  val venueId: String,
  val name: String,
  val distanceLabel: String,
  val openNow: Boolean,
  val remoteJoinSupported: Boolean,
  val waitRange: WaitRangeUi
)
Wireframe elements

Name + distance
Open badge
Remote join badge
WaitRangeBadge
“View” action (row clickable)
Variants

Loading skeleton
Normal
Stale wait
Closed (openNow=false): dims wait, show “Closed”
Accessibility

Single merged semantics label: “Venue X, open, remote join available, estimated wait 10 to 20 minutes”
Testing

Compose test: clicking row calls onClick(venueId)
Snapshot test of open/closed + remote join badge toggle
B2) ServiceCard
Used in: Venue detail services list Maps to schema: Service

UI model

Kotlin

@Immutable
data class ServiceCardUi(
  val serviceId: String,
  val name: String,
  val queueStatus: QueueStatusUi,
  val remoteJoinSupported: Boolean,
  val arrivalMode: ArrivalModeUi,
  val holdTimeMinutes: Int,
  val waitRange: WaitRangeUi
)

enum class ArrivalModeUi { QR, BUTTON_GEO }
Variants

Queue OPEN with Join button
Queue PAUSED/FULL/CLOSED disables join, shows reason text
Remote join unsupported: Join button hidden, show “Walk-in only”
Accessibility

Join button has contentDescription = "Join waitlist for Walk-in Dining"
B3) PolicyList
Used in: Venue detail Props

hold time, arrival requirements, remote join rules
Variants

compact vs expanded
Testing

Verify policy strings correct given venue settings
B4) TicketSummaryHeader
Used in: Ticket detail Maps to schema: Ticket

Wireframe elements

Venue + Service names
StatusChip(ticketState)
WaitRangeBadge (or big ETA)
“Updated X ago”
Position label (optional)
Variants

Normal waiting
Called (Critical tone)
Completed/canceled (neutral tone)
B5) TicketTimeline
Used in: Ticket detail Data source: WS + REST update events; (not explicitly in OpenAPI above as a timeline endpoint; use /me/updates items + derived events)

Variants

Minimal events (joined, called)
Rich events (ETA changes)
Accessibility

Timeline items are readable list; no purely visual connectors needed
B6) PrimaryActionBar
Used in: Ticket detail bottom area Actions

Directions
Snooze
Cancel
Check-in
Variants

Called state: single big “Check in now” CTA
Offline: disable actions requiring server; show tooltip/banner
B7) QrScannerOverlay
Used in: Check-in QR Elements

Viewfinder mask
Torch toggle
Manual entry button
“Align QR code” helper text
Accessibility

Manual entry always available
Torch toggle labeled
Testing

UI test for torch toggle callback
error overlay appears on invalid QR
B8) UpdatesListItem
Used in: Updates tab Maps to schema: UpdateItem

Variants

Unread
Read
Different icons by type enum
C) Merchant App Components
C1) QueueHeader
Used in: Merchant Queue Elements

Service selector
Queue status dropdown/buttons
Connection indicator (NetworkBannerUi)
Optional: “bias slider” or “quoted wait” editor
Variants

OPEN, PAUSED, FULL, CLOSED
Offline disables status changes
Testing

Ensure status change dispatches correct endpoint request
C2) QueueSection
Used in: Merchant Queue Elements

Section title (Remote / Arrived / Waiting / Called)
TicketRow list
Variants

Collapsed/expanded sections (optional)
Empty section hidden by default
C3) TicketRow (Merchant)
Used in: Merchant Queue list + Call/Seat Maps to: Ticket schema + internal derived fields (waited time, hold remaining)

UI model

Kotlin

@Immutable
data class MerchantTicketRowUi(
  val ticketId: String,
  val displayName: String,
  val partySizeLabel: String,
  val state: TicketStateUi,
  val waitedLabel: String,
  val holdRemainingLabel: String?,
  val actionAvailability: RowButtonsUi
)

@Immutable
data class RowButtonsUi(
  val arrive: Boolean,
  val call: Boolean,
  val start: Boolean,
  val complete: Boolean,
  val noShow: Boolean
)
Variants

WAITING: Call + No-show maybe disabled
CALLED: Start + No-show, hold timer visible
IN_SERVICE: Complete enabled
Offline: all disabled
Accessibility

Row label: “Ticket John, party of 4, waiting 12 minutes”
Buttons labeled with ticket name context
C4) NextRecommendedCard
Used in: Call/Seat tab Elements

Recommended next ticket row + one-tap Call
Variants

None available: empty state
Offline: disabled
C5) AddWalkInForm
Used in: Add Walk-in tab Elements

Party size presets (2/4/6)
Name optional
Phone optional with SMS consent toggle
Testing

Validation + submit success triggers event
C6) HoldTimerBadge
Used in: Called tickets Variants

5 minutes normal

<2 minutes critical
expired state
Accessibility

Text always present, not only color
C7) InsightsMetricCard + InsightsChart
Used in: Insights tab Variants

Loading skeleton
Not enough data state
Accessibility

Chart summary text
C8) SettingRow components
Used in: Settings tab

SettingSwitchRow
SettingStepperRow
SettingDropdownRow
Testing

Save/rollback behavior
2) Contract test plan (MockWebServer + fake WebSocket scripts)
This plan is designed to exactly match the OpenAPI + x-websocket contract you now have. It ensures your Android apps don’t drift from server schema and message types.

2.1 Test Harness Overview
REST contract tests (Android)
Use OkHttp MockWebServer to simulate the API.
Load OpenAPI YAML in tests (optional) for validation; at minimum:
strongly typed models via Kotlin serialization/Moshi
schema-level assertions for enums and required fields.
WebSocket contract tests (Android)
Use a fake WebSocket server that emits scripted message envelopes:
{ type, ts, payload }
You can implement fake WS server using:
OkHttp WebSocket with a local server, or
a lightweight JVM WebSocket server library (e.g., org.java-websocket)
Scripts are JSON files in test resources:
ws_scripts/ticket_updated.jsonl
ws_scripts/queue_snapshot_then_delta.jsonl
Required: Shared “Contract Fixtures”
Create a shared module :core:contract-fixtures used by both apps’ tests:

JSON fixture payloads that conform to OpenAPI schemas:
venue_card.json
venue.json
services_response.json
ticket.json
queue_snapshot.json
update_item.json
problem.json
WS fixture envelopes:
ws_ticket_updated_envelope.json
ws_queue_snapshot_envelope.json
2.2 REST Contract Test Matrix (Consumer)
CT-C-001: Venue search parses VenueSearchResponse
Mock endpoint

GET /v1/venues:search?lat=...&lng=...
Fixture

fixtures/rest/venue_search_response.json:
includes 2 venues
one with wait range populated
one with null wait range
Assertions

decoding succeeds
remote_join_supported boolean present
wait_low_minutes and wait_high_minutes allow null (matches schema)
last_updated_at nullable
Edge cases

CT-C-001b: server returns empty list → UI becomes Empty
CT-C-002: Venue detail + services list
Mock

GET /v1/venues/{venueId}
GET /v1/venues/{venueId}/services
Assertions

Service.queue_status enum only in {OPEN, PAUSED, FULL, CLOSED}
arrival_mode enum only in {QR, BUTTON_GEO}
hold_time_minutes required
CT-C-003: Create ticket success (201)
Mock

POST /v1/services/{serviceId}/tickets Return 201 with Ticket payload.
Assertions

required fields present: ticket_id, venue_id, service_id, queue_id, party_size, state, created_at, updated_at
state is one of specified enum values
idempotency header behavior (optional):
send Idempotency-Key and ensure request contains it
CT-C-004: Create ticket rejected (423) returns Problem
Mock

return 423 + Problem body
Assertions

app maps to “Queue closed/full/paused” UI error state
Problem.status == 423
CT-C-005: Arrive request (QR)
Mock

POST /v1/tickets/{ticketId}/arrive Request body must contain:
method=QR
qr_token non-null
Return updated Ticket.

Assertions

request JSON matches schema (no lat/lng required)
response Ticket parsed
CT-C-006: Arrive request (BUTTON_GEO)
Mock

method BUTTON_GEO + lat/lng present Return 422 Problem if too far.
Assertions

on 422 app shows “Move closer” error
Problem parsed correctly
CT-C-007: My tickets pagination
Mock

GET /v1/me/tickets?status=active Return TicketListResponse with next_cursor.
Assertions

Paging 3 correctly loads next page with cursor
Null next_cursor ends paging
CT-C-008: Updates list
Mock

GET /v1/me/updates Return UpdateListResponse
Assertions

UpdateItem.type enum parsed
unread indicator matches read=false
2.3 REST Contract Test Matrix (Merchant)
CT-M-001: Merchant login
Mock

POST /v1/merchant/auth/login Return MerchantLoginResponse
Assertions

token stored
role parsed enum {STAFF, MANAGER, ADMIN}
CT-M-002: Queue snapshot fetch
Mock

GET /v1/merchant/services/{serviceId}/queue Return QueueSnapshot
Assertions

includes tickets: [] even if empty (required)
status enum correct
CT-M-003: Ticket actions endpoints
For each:

/call, /start, /complete, /noshow
Mock

return updated Ticket with expected state change
Assertions

local UI state transitions match returned Ticket.state
audit logging call (if you add it later) not in scope
CT-M-004: Queue status change
Mock

POST /v1/merchant/queues/{queueId}/status returns 204
Assertions

app triggers refresh via WS or re-fetch snapshot
CT-M-005: Settings patch
Mock

PATCH /v1/merchant/venues/{venueId}/settings Return VenueSettings
Assertions

request obeys schema (no additionalProperties)
UI rolls back on failure
2.4 WebSocket Contract Tests (exact message envelopes)
WS basics: Envelope validation
All WS messages must match:

JSON

{ "type": "STRING", "ts": "ISO-8601", "payload": { ... } }
Create a shared test utility:

assertValidEnvelope(envelopeJson)
asserts keys exist and types correct
WS-001: AUTH + SUBSCRIBE handshake
Script ws_scripts/auth_and_subscribe.jsonl:

server sends PING
client sends AUTH {token}
client sends SUBSCRIBE {channel:"ticket:abc"}
server sends TICKET_UPDATED with Ticket payload
Assertions

client sends AUTH before SUBSCRIBE (your WS client should enforce)
channel format: ticket:{ticketId} or queue:{serviceId} only
ticket parsed and emitted into repository flow
WS-002: Ticket updates drive UI state
Script ws_scripts/ticket_updates_called.jsonl:

TICKET_UPDATED state WAITING
TICKET_CALLED with hold_expires_at
TICKET_UPDATED state CALLED with hold_expires_at set
Assertions

TicketDetailUiState transitions to “called” emphasis on TICKET_CALLED
hold timer label uses hold_expires_at from payload
Analytics event fired: waittime_ticket_called_view
WS-003: Queue snapshot then delta
Script ws_scripts/queue_snapshot_then_delta.jsonl:

QUEUE_SNAPSHOT with tickets list
QUEUE_DELTA with changes array (opaque objects in spec)
Assertions

Merchant queue shows correct initial list
on QUEUE_DELTA, repository triggers a re-fetch snapshot OR applies delta:
If you implement delta application later, tests update accordingly
UI shows “Updated just now”
Note: since QUEUE_DELTA.changes is intentionally loose in the OpenAPI extension, your contract test should only verify envelope and that it triggers “refresh path”.

WS-004: Server ERROR message handled
Script ws_scripts/ws_error.jsonl:

ERROR with Problem payload
Assertions

UI shows non-blocking banner “Realtime disconnected”
WS client reconnects with backoff (test fake clock)
WS-005: Reconnect behavior
Test uses fake server that:

accepts connection
closes it after 2 messages
then accepts again
Assertions

client transitions ConnectionUi: Connected → Reconnecting → Connected
no duplicate subscriptions (idempotent resubscribe)
no crash on unexpected close
2.5 Test resources (fixtures) — exact schema alignment
Example fixture: fixtures/rest/ticket.json
Must include:

ticket_id, venue_id, service_id, queue_id, party_size, state, created_at, updated_at Optional:
eta_low_minutes, eta_high_minutes, position, hold_expires_at
Example WS envelope: fixtures/ws/ticket_updated_envelope.json
JSON

{
  "type": "TICKET_UPDATED",
  "ts": "2026-04-27T12:00:00.000Z",
  "payload": {
    "ticket_id": "t_123",
    "venue_id": "v_1",
    "service_id": "s_9",
    "queue_id": "q_7",
    "name": "Alex",
    "party_size": 2,
    "state": "WAITING",
    "position": 4,
    "eta_low_minutes": 10,
    "eta_high_minutes": 20,
    "hold_expires_at": null,
    "created_at": "2026-04-27T11:45:00.000Z",
    "updated_at": "2026-04-27T12:00:00.000Z"
  }
}
3) Minimal “contract test” implementation skeleton (Android)
3.1 REST: Retrofit + MockWebServer
In :core:network:test:
create ApiTestRule that starts MockWebServer and provides Retrofit instance
Enqueue fixtures by path:
mockServer.enqueueJson("fixtures/rest/venue_search_response.json", code=200)
3.2 WebSocket fake server + script runner
Implement ScriptedWsServer:
reads .jsonl scripts: one JSON per line = one server message
supports waits: e.g. { "__sleep_ms": 200 } lines
supports close: { "__close": true }
Script format (JSONL example)

JSON

{"type":"PING","ts":"2026-04-27T12:00:00.000Z","payload":{"nonce":"1"}}
{"__sleep_ms":100}
{"type":"TICKET_UPDATED","ts":"2026-04-27T12:00:01.000Z","payload":{...Ticket...}}
{"__close":true}
3.3 Assertions
Use Turbine (app.cash.turbine) to test Flows:
ticketRepository.ticketFlow(ticketId).test { ... }
Compose UI tests for screen state changes:
verify called banner appears after TICKET_CALLED
Deliverable summary
You now have a component inventory with clear UI models + variants that match app screens.
You have a contract test matrix for both apps and a WS script mechanism aligned to the OpenAPI + WS envelope schemas.





A) Full JSON fixtures pack (REST + WS) — copy into src/test/resources/
Below is a complete, consistent fixture pack aligned to the OpenAPI + x-websocket contracts I drafted earlier.

Suggested folder layout
text

src/test/resources/
  fixtures/
    rest/
      venue_search_response.json
      venue_card_open.json
      venue_card_closed_stale.json
      venue.json
      services_response.json
      queue_snapshot_empty.json
      queue_snapshot_with_tickets.json
      ticket_waiting.json
      ticket_called.json
      ticket_completed.json
      ticket_list_active.json
      ticket_list_history.json
      updates_list.json
      problem_423_queue_closed.json
      problem_422_too_far.json
      problem_401_invalid_otp.json
      merchant_login_response.json
      merchant_venues.json
      venue_settings.json
      insights_response_today.json
    ws/
      ping_envelope.json
      ticket_updated_envelope.json
      ticket_called_envelope.json
      queue_snapshot_envelope.json
      queue_delta_envelope.json
      error_envelope.json
  ws_scripts/
    auth_and_subscribe.jsonl
    ticket_updates_called.jsonl
    queue_snapshot_then_delta.jsonl
    ws_error.jsonl
    reconnect_close_then_accept.jsonl
REST fixtures
fixtures/rest/venue_search_response.json
JSON

{
  "venues": [
    {
      "venue_id": "v_100",
      "name": "Downtown Urgent Care",
      "lat": 37.7891,
      "lng": -122.4011,
      "distance_m": 820,
      "open_now": true,
      "remote_join_supported": true,
      "wait_low_minutes": 25,
      "wait_high_minutes": 40,
      "last_updated_at": "2026-04-27T11:58:30.000Z"
    },
    {
      "venue_id": "v_200",
      "name": "Sunny Salon",
      "lat": 37.7862,
      "lng": -122.4040,
      "distance_m": 1450,
      "open_now": true,
      "remote_join_supported": false,
      "wait_low_minutes": null,
      "wait_high_minutes": null,
      "last_updated_at": null
    }
  ]
}
fixtures/rest/venue_card_open.json
JSON

{
  "venue_id": "v_100",
  "name": "Downtown Urgent Care",
  "lat": 37.7891,
  "lng": -122.4011,
  "distance_m": 820,
  "open_now": true,
  "remote_join_supported": true,
  "wait_low_minutes": 25,
  "wait_high_minutes": 40,
  "last_updated_at": "2026-04-27T11:58:30.000Z"
}
fixtures/rest/venue_card_closed_stale.json
JSON

{
  "venue_id": "v_300",
  "name": "Late Night Diner",
  "lat": 37.7901,
  "lng": -122.3999,
  "distance_m": 2100,
  "open_now": false,
  "remote_join_supported": true,
  "wait_low_minutes": 10,
  "wait_high_minutes": 25,
  "last_updated_at": "2026-04-27T10:30:00.000Z"
}
fixtures/rest/venue.json
JSON

{
  "venue_id": "v_100",
  "name": "Downtown Urgent Care",
  "address": "123 Market St, San Francisco, CA",
  "lat": 37.7891,
  "lng": -122.4011,
  "timezone": "America/Los_Angeles",
  "categories": ["urgent_care"],
  "hours": [
    { "day": "MON", "open": "08:00", "close": "20:00" },
    { "day": "TUE", "open": "08:00", "close": "20:00" },
    { "day": "WED", "open": "08:00", "close": "20:00" },
    { "day": "THU", "open": "08:00", "close": "20:00" },
    { "day": "FRI", "open": "08:00", "close": "20:00" },
    { "day": "SAT", "open": "09:00", "close": "17:00" },
    { "day": "SUN", "open": "09:00", "close": "17:00" }
  ]
}
fixtures/rest/services_response.json
JSON

{
  "services": [
    {
      "service_id": "s_urgent_general",
      "venue_id": "v_100",
      "name": "General Visit",
      "queue_status": "OPEN",
      "remote_join_supported": true,
      "arrival_mode": "QR",
      "hold_time_minutes": 10,
      "wait_low_minutes": 25,
      "wait_high_minutes": 40,
      "last_updated_at": "2026-04-27T11:58:30.000Z"
    },
    {
      "service_id": "s_xray",
      "venue_id": "v_100",
      "name": "X-Ray",
      "queue_status": "PAUSED",
      "remote_join_supported": false,
      "arrival_mode": "BUTTON_GEO",
      "hold_time_minutes": 10,
      "wait_low_minutes": null,
      "wait_high_minutes": null,
      "last_updated_at": "2026-04-27T11:40:00.000Z"
    }
  ]
}
fixtures/rest/queue_snapshot_empty.json
JSON

{
  "queue_id": "q_900",
  "service_id": "s_urgent_general",
  "status": "OPEN",
  "wait_low_minutes": 0,
  "wait_high_minutes": 0,
  "last_updated_at": "2026-04-27T12:00:00.000Z",
  "tickets": []
}
fixtures/rest/queue_snapshot_with_tickets.json
JSON

{
  "queue_id": "q_900",
  "service_id": "s_urgent_general",
  "status": "OPEN",
  "wait_low_minutes": 25,
  "wait_high_minutes": 40,
  "last_updated_at": "2026-04-27T12:00:00.000Z",
  "tickets": [
    {
      "ticket_id": "t_001",
      "venue_id": "v_100",
      "service_id": "s_urgent_general",
      "queue_id": "q_900",
      "name": "Sam",
      "party_size": 1,
      "state": "WAITING",
      "position": 3,
      "eta_low_minutes": 15,
      "eta_high_minutes": 25,
      "hold_expires_at": null,
      "created_at": "2026-04-27T11:40:00.000Z",
      "updated_at": "2026-04-27T12:00:00.000Z"
    },
    {
      "ticket_id": "t_002",
      "venue_id": "v_100",
      "service_id": "s_urgent_general",
      "queue_id": "q_900",
      "name": "Alex",
      "party_size": 2,
      "state": "CALLED",
      "position": 1,
      "eta_low_minutes": 0,
      "eta_high_minutes": 5,
      "hold_expires_at": "2026-04-27T12:10:00.000Z",
      "created_at": "2026-04-27T11:30:00.000Z",
      "updated_at": "2026-04-27T12:00:00.000Z"
    }
  ]
}
fixtures/rest/ticket_waiting.json
JSON

{
  "ticket_id": "t_123",
  "venue_id": "v_100",
  "service_id": "s_urgent_general",
  "queue_id": "q_900",
  "name": "Jordan",
  "party_size": 2,
  "state": "WAITING",
  "position": 4,
  "eta_low_minutes": 10,
  "eta_high_minutes": 20,
  "hold_expires_at": null,
  "created_at": "2026-04-27T11:45:00.000Z",
  "updated_at": "2026-04-27T12:00:00.000Z"
}
fixtures/rest/ticket_called.json
JSON

{
  "ticket_id": "t_123",
  "venue_id": "v_100",
  "service_id": "s_urgent_general",
  "queue_id": "q_900",
  "name": "Jordan",
  "party_size": 2,
  "state": "CALLED",
  "position": 1,
  "eta_low_minutes": 0,
  "eta_high_minutes": 5,
  "hold_expires_at": "2026-04-27T12:10:00.000Z",
  "created_at": "2026-04-27T11:45:00.000Z",
  "updated_at": "2026-04-27T12:01:15.000Z"
}
fixtures/rest/ticket_completed.json
JSON

{
  "ticket_id": "t_123",
  "venue_id": "v_100",
  "service_id": "s_urgent_general",
  "queue_id": "q_900",
  "name": "Jordan",
  "party_size": 2,
  "state": "COMPLETED",
  "position": null,
  "eta_low_minutes": null,
  "eta_high_minutes": null,
  "hold_expires_at": null,
  "created_at": "2026-04-27T11:45:00.000Z",
  "updated_at": "2026-04-27T12:30:00.000Z"
}
fixtures/rest/ticket_list_active.json
JSON

{
  "data": [
    {
      "ticket_id": "t_123",
      "venue_id": "v_100",
      "service_id": "s_urgent_general",
      "queue_id": "q_900",
      "name": "Jordan",
      "party_size": 2,
      "state": "WAITING",
      "position": 4,
      "eta_low_minutes": 10,
      "eta_high_minutes": 20,
      "hold_expires_at": null,
      "created_at": "2026-04-27T11:45:00.000Z",
      "updated_at": "2026-04-27T12:00:00.000Z"
    }
  ],
  "next_cursor": "cursor_page_2"
}
fixtures/rest/ticket_list_history.json
JSON

{
  "data": [
    {
      "ticket_id": "t_120",
      "venue_id": "v_100",
      "service_id": "s_urgent_general",
      "queue_id": "q_899",
      "name": "Jordan",
      "party_size": 2,
      "state": "COMPLETED",
      "position": null,
      "eta_low_minutes": null,
      "eta_high_minutes": null,
      "hold_expires_at": null,
      "created_at": "2026-04-20T11:45:00.000Z",
      "updated_at": "2026-04-20T12:30:00.000Z"
    }
  ],
  "next_cursor": null
}
fixtures/rest/updates_list.json
JSON

{
  "data": [
    {
      "update_id": "u_001",
      "ticket_id": "t_123",
      "type": "ETA_CHANGED",
      "message": "Estimated wait updated to 10–20 minutes.",
      "created_at": "2026-04-27T11:55:00.000Z",
      "read": false
    },
    {
      "update_id": "u_002",
      "ticket_id": "t_123",
      "type": "CALLED",
      "message": "You're up—please check in within 10 minutes.",
      "created_at": "2026-04-27T12:01:15.000Z",
      "read": false
    }
  ],
  "next_cursor": null
}
fixtures/rest/problem_423_queue_closed.json
JSON

{
  "type": "https://api.waittime.example.com/problems/queue-unavailable",
  "title": "Queue unavailable",
  "status": 423,
  "detail": "This queue is currently closed or full. Please try again later.",
  "instance": "/v1/services/s_urgent_general/tickets"
}
fixtures/rest/problem_422_too_far.json
JSON

{
  "type": "https://api.waittime.example.com/problems/checkin-too-far",
  "title": "Check-in not allowed",
  "status": 422,
  "detail": "You must be closer to the venue to check in.",
  "instance": "/v1/tickets/t_123/arrive"
}
fixtures/rest/problem_401_invalid_otp.json
JSON

{
  "type": "https://api.waittime.example.com/problems/invalid-otp",
  "title": "Invalid verification code",
  "status": 401,
  "detail": "The code you entered is invalid or expired.",
  "instance": "/v1/auth/verify"
}
fixtures/rest/merchant_login_response.json
JSON

{
  "access_token": "merchant_jwt_token_example",
  "staff_user": {
    "staff_user_id": "m_001",
    "email": "staff@example.com",
    "role": "MANAGER"
  }
}
fixtures/rest/merchant_venues.json
JSON

{
  "venues": [
    {
      "venue_id": "v_100",
      "name": "Downtown Urgent Care",
      "address": "123 Market St, San Francisco, CA",
      "lat": 37.7891,
      "lng": -122.4011,
      "timezone": "America/Los_Angeles",
      "categories": ["urgent_care"],
      "hours": [
        { "day": "MON", "open": "08:00", "close": "20:00" }
      ]
    }
  ]
}
fixtures/rest/venue_settings.json
JSON

{
  "venue_id": "v_100",
  "hold_time_minutes": 10,
  "remote_join_enabled": true,
  "arrival_mode": "QR",
  "max_party_size": 10
}
fixtures/rest/insights_response_today.json
JSON

{
  "venue_id": "v_100",
  "range": "today",
  "tickets_created": 42,
  "avg_actual_wait_minutes": 28.4,
  "no_show_rate": 0.07,
  "abandonment_rate": 0.11,
  "throughput_per_hour": [
    { "hour": "09:00", "count": 3 },
    { "hour": "10:00", "count": 6 },
    { "hour": "11:00", "count": 8 },
    { "hour": "12:00", "count": 10 }
  ]
}
WS fixtures (single envelope JSON)
fixtures/ws/ping_envelope.json
JSON

{
  "type": "PING",
  "ts": "2026-04-27T12:00:00.000Z",
  "payload": { "nonce": "1" }
}
fixtures/ws/ticket_updated_envelope.json
JSON

{
  "type": "TICKET_UPDATED",
  "ts": "2026-04-27T12:00:01.000Z",
  "payload": {
    "ticket_id": "t_123",
    "venue_id": "v_100",
    "service_id": "s_urgent_general",
    "queue_id": "q_900",
    "name": "Jordan",
    "party_size": 2,
    "state": "WAITING",
    "position": 4,
    "eta_low_minutes": 10,
    "eta_high_minutes": 20,
    "hold_expires_at": null,
    "created_at": "2026-04-27T11:45:00.000Z",
    "updated_at": "2026-04-27T12:00:01.000Z"
  }
}
fixtures/ws/ticket_called_envelope.json
JSON

{
  "type": "TICKET_CALLED",
  "ts": "2026-04-27T12:01:15.000Z",
  "payload": {
    "ticket_id": "t_123",
    "hold_expires_at": "2026-04-27T12:10:00.000Z"
  }
}
fixtures/ws/queue_snapshot_envelope.json
JSON

{
  "type": "QUEUE_SNAPSHOT",
  "ts": "2026-04-27T12:00:00.000Z",
  "payload": {
    "queue_id": "q_900",
    "service_id": "s_urgent_general",
    "status": "OPEN",
    "wait_low_minutes": 25,
    "wait_high_minutes": 40,
    "last_updated_at": "2026-04-27T12:00:00.000Z",
    "tickets": [
      {
        "ticket_id": "t_001",
        "venue_id": "v_100",
        "service_id": "s_urgent_general",
        "queue_id": "q_900",
        "name": "Sam",
        "party_size": 1,
        "state": "WAITING",
        "position": 3,
        "eta_low_minutes": 15,
        "eta_high_minutes": 25,
        "hold_expires_at": null,
        "created_at": "2026-04-27T11:40:00.000Z",
        "updated_at": "2026-04-27T12:00:00.000Z"
      }
    ]
  }
}
fixtures/ws/queue_delta_envelope.json
JSON

{
  "type": "QUEUE_DELTA",
  "ts": "2026-04-27T12:00:10.000Z",
  "payload": {
    "service_id": "s_urgent_general",
    "changes": [
      { "op": "ticket_updated", "ticket_id": "t_001", "field": "eta_high_minutes", "value": 30 }
    ]
  }
}
fixtures/ws/error_envelope.json
JSON

{
  "type": "ERROR",
  "ts": "2026-04-27T12:00:20.000Z",
  "payload": {
    "type": "https://api.waittime.example.com/problems/ws-error",
    "title": "WebSocket error",
    "status": 500,
    "detail": "Internal server error while processing subscription.",
    "instance": "/v1/ws"
  }
}
WS scripts (JSONL)
ws_scripts/auth_and_subscribe.jsonl
jsonl

{"type":"PING","ts":"2026-04-27T12:00:00.000Z","payload":{"nonce":"1"}}
{"__expect_client_send__":"AUTH"}
{"__expect_client_send__":"SUBSCRIBE","channel_prefix":"ticket:"}
{"type":"TICKET_UPDATED","ts":"2026-04-27T12:00:01.000Z","payload":{"ticket_id":"t_123","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Jordan","party_size":2,"state":"WAITING","position":4,"eta_low_minutes":10,"eta_high_minutes":20,"hold_expires_at":null,"created_at":"2026-04-27T11:45:00.000Z","updated_at":"2026-04-27T12:00:01.000Z"}}
ws_scripts/ticket_updates_called.jsonl
jsonl

{"type":"TICKET_UPDATED","ts":"2026-04-27T12:00:01.000Z","payload":{"ticket_id":"t_123","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Jordan","party_size":2,"state":"WAITING","position":4,"eta_low_minutes":10,"eta_high_minutes":20,"hold_expires_at":null,"created_at":"2026-04-27T11:45:00.000Z","updated_at":"2026-04-27T12:00:01.000Z"}}
{"__sleep_ms":500}
{"type":"TICKET_CALLED","ts":"2026-04-27T12:01:15.000Z","payload":{"ticket_id":"t_123","hold_expires_at":"2026-04-27T12:10:00.000Z"}}
{"__sleep_ms":200}
{"type":"TICKET_UPDATED","ts":"2026-04-27T12:01:16.000Z","payload":{"ticket_id":"t_123","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Jordan","party_size":2,"state":"CALLED","position":1,"eta_low_minutes":0,"eta_high_minutes":5,"hold_expires_at":"2026-04-27T12:10:00.000Z","created_at":"2026-04-27T11:45:00.000Z","updated_at":"2026-04-27T12:01:16.000Z"}}
ws_scripts/queue_snapshot_then_delta.jsonl
jsonl

{"type":"QUEUE_SNAPSHOT","ts":"2026-04-27T12:00:00.000Z","payload":{"queue_id":"q_900","service_id":"s_urgent_general","status":"OPEN","wait_low_minutes":25,"wait_high_minutes":40,"last_updated_at":"2026-04-27T12:00:00.000Z","tickets":[{"ticket_id":"t_001","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Sam","party_size":1,"state":"WAITING","position":3,"eta_low_minutes":15,"eta_high_minutes":25,"hold_expires_at":null,"created_at":"2026-04-27T11:40:00.000Z","updated_at":"2026-04-27T12:00:00.000Z"}]}}
{"__sleep_ms":250}
{"type":"QUEUE_DELTA","ts":"2026-04-27T12:00:10.000Z","payload":{"service_id":"s_urgent_general","changes":[{"op":"ticket_updated","ticket_id":"t_001","field":"eta_high_minutes","value":30}]}}
ws_scripts/ws_error.jsonl
jsonl

{"type":"ERROR","ts":"2026-04-27T12:00:20.000Z","payload":{"type":"https://api.waittime.example.com/problems/ws-error","title":"WebSocket error","status":500,"detail":"Internal server error while processing subscription.","instance":"/v1/ws"}}
ws_scripts/reconnect_close_then_accept.jsonl
jsonl

{"type":"PING","ts":"2026-04-27T12:00:00.000Z","payload":{"nonce":"1"}}
{"type":"TICKET_UPDATED","ts":"2026-04-27T12:00:01.000Z","payload":{"ticket_id":"t_123","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Jordan","party_size":2,"state":"WAITING","position":4,"eta_low_minutes":10,"eta_high_minutes":20,"hold_expires_at":null,"created_at":"2026-04-27T11:45:00.000Z","updated_at":"2026-04-27T12:00:01.000Z"}}
{"__close":true}
{"__sleep_ms":800}
{"type":"PING","ts":"2026-04-27T12:00:02.000Z","payload":{"nonce":"2"}}
{"type":"TICKET_UPDATED","ts":"2026-04-27T12:00:03.000Z","payload":{"ticket_id":"t_123","venue_id":"v_100","service_id":"s_urgent_general","queue_id":"q_900","name":"Jordan","party_size":2,"state":"WAITING","position":3,"eta_low_minutes":8,"eta_high_minutes":18,"hold_expires_at":null,"created_at":"2026-04-27T11:45:00.000Z","updated_at":"2026-04-27T12:00:03.000Z"}}
Notes for your script runner:

Lines containing __sleep_ms, __close, __expect_client_send__ are test directives (not WS envelopes).
All actual server messages still match the {type, ts, payload} envelope.
B) Compose preview catalog (@Preview) — one file that showcases all variants
Create a debug-only previews file, e.g. core/designsystem/src/debug/java/com/waittime/designsystem/previews/WaitTimeComponentPreviews.kt

This catalog assumes your components exist with the canonical signatures implied by the inventory:

NetworkBanner(banner: NetworkBannerUi)
StatusChip(text: String, tone: Tone, size: ChipSize)
WaitRangeBadge(model: WaitRangeUi)
VenueCard(model: VenueCardUi, onClick: (String)->Unit)
ServiceCard(model: ServiceCardUi, onJoin: (String)->Unit)
TicketRow(model: MerchantTicketRowUi, onAction: (ticketId, action)->Unit)
EmptyStatePanel(...), ErrorStatePanel(...), etc.
If your signatures differ, adjust the preview call-sites (the preview data models remain useful).

Kotlin

@file:Suppress("UnusedImport", "UnusedParameter", "FunctionName")

package com.waittime.designsystem.previews

import android.content.res.Configuration
import androidx.compose.foundation.layout.*
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp

// -------------------------------------------------------------------
// Preview theme wrapper (replace with your app theme)
// -------------------------------------------------------------------
@Composable
private fun WaitTimePreviewTheme(content: @Composable () -> Unit) {
  MaterialTheme {
    Surface { content() }
  }
}

// -------------------------------------------------------------------
// Preview models (should match your actual ui models; move to core types)
// -------------------------------------------------------------------
private sealed interface NetworkBannerUi {
  data object Offline : NetworkBannerUi
  data object Reconnecting : NetworkBannerUi
  data class Connected(val lastUpdatedLabel: String?) : NetworkBannerUi
}

private enum class ConfidenceUi { HIGH, MEDIUM, LOW, STALE }

private data class WaitRangeUi(
  val lowMinutes: Int?,
  val highMinutes: Int?,
  val confidence: ConfidenceUi,
  val updatedLabel: String?
)

private enum class QueueStatusUi { OPEN, PAUSED, FULL, CLOSED }
private enum class ArrivalModeUi { QR, BUTTON_GEO }
private enum class TicketStateUi { WAITING, CALLED, IN_SERVICE, COMPLETED, NO_SHOW, CANCELED }

private data class VenueCardUi(
  val venueId: String,
  val name: String,
  val distanceLabel: String,
  val openNow: Boolean,
  val remoteJoinSupported: Boolean,
  val waitRange: WaitRangeUi
)

private data class ServiceCardUi(
  val serviceId: String,
  val name: String,
  val queueStatus: QueueStatusUi,
  val remoteJoinSupported: Boolean,
  val arrivalMode: ArrivalModeUi,
  val holdTimeMinutes: Int,
  val waitRange: WaitRangeUi
)

private data class MerchantTicketRowUi(
  val ticketId: String,
  val displayName: String,
  val partySizeLabel: String,
  val state: TicketStateUi,
  val waitedLabel: String,
  val holdRemainingLabel: String?,
  val buttons: RowButtonsUi
)

private data class RowButtonsUi(
  val arrive: Boolean,
  val call: Boolean,
  val start: Boolean,
  val complete: Boolean,
  val noShow: Boolean
)

// -------------------------------------------------------------------
// Placeholder component signatures (replace imports with real components)
// -------------------------------------------------------------------
@Composable private fun NetworkBanner(model: NetworkBannerUi, modifier: Modifier = Modifier) {}
@Composable private fun WaitRangeBadge(model: WaitRangeUi, modifier: Modifier = Modifier) {}
@Composable private fun VenueCard(model: VenueCardUi, onClick: (String) -> Unit, modifier: Modifier = Modifier) {}
@Composable private fun ServiceCard(model: ServiceCardUi, onJoin: (String) -> Unit, modifier: Modifier = Modifier) {}
@Composable private fun MerchantTicketRow(model: MerchantTicketRowUi, onAction: (String, String) -> Unit, modifier: Modifier = Modifier) {}
@Composable private fun EmptyStatePanel(title: String, message: String, cta: String, onCta: () -> Unit, modifier: Modifier = Modifier) {}
@Composable private fun ErrorStatePanel(title: String, message: String, retry: String, onRetry: () -> Unit, modifier: Modifier = Modifier) {}

// -------------------------------------------------------------------
// A. NetworkBanner previews
// -------------------------------------------------------------------
@Preview(name = "NetworkBanner - Offline", showBackground = true)
@Composable fun Preview_NetworkBanner_Offline() = WaitTimePreviewTheme {
  NetworkBanner(NetworkBannerUi.Offline, Modifier.fillMaxWidth())
}

@Preview(name = "NetworkBanner - Reconnecting", showBackground = true)
@Composable fun Preview_NetworkBanner_Reconnecting() = WaitTimePreviewTheme {
  NetworkBanner(NetworkBannerUi.Reconnecting, Modifier.fillMaxWidth())
}

@Preview(name = "NetworkBanner - Connected", showBackground = true)
@Composable fun Preview_NetworkBanner_Connected() = WaitTimePreviewTheme {
  NetworkBanner(NetworkBannerUi.Connected("Updated 5s ago"), Modifier.fillMaxWidth())
}

// -------------------------------------------------------------------
// B. WaitRangeBadge previews
// -------------------------------------------------------------------
@Preview(name = "WaitRange - Known", showBackground = true)
@Composable fun Preview_WaitRange_Known() = WaitTimePreviewTheme {
  WaitRangeBadge(WaitRangeUi(10, 20, ConfidenceUi.HIGH, "Updated 2m ago"))
}

@Preview(name = "WaitRange - Single Value", showBackground = true)
@Composable fun Preview_WaitRange_Single() = WaitTimePreviewTheme {
  WaitRangeBadge(WaitRangeUi(15, 15, ConfidenceUi.MEDIUM, "Updated 30s ago"))
}

@Preview(name = "WaitRange - Unknown", showBackground = true)
@Composable fun Preview_WaitRange_Unknown() = WaitTimePreviewTheme {
  WaitRangeBadge(WaitRangeUi(null, null, ConfidenceUi.LOW, null))
}

@Preview(name = "WaitRange - Stale", showBackground = true)
@Composable fun Preview_WaitRange_Stale() = WaitTimePreviewTheme {
  WaitRangeBadge(WaitRangeUi(20, 35, ConfidenceUi.STALE, "Updated 90m ago"))
}

// -------------------------------------------------------------------
// C. VenueCard previews
// -------------------------------------------------------------------
@Preview(name = "VenueCard - Open + Remote Join", showBackground = true)
@Composable fun Preview_VenueCard_OpenRemote() = WaitTimePreviewTheme {
  VenueCard(
    model = VenueCardUi(
      venueId = "v_100",
      name = "Downtown Urgent Care",
      distanceLabel = "0.5 mi",
      openNow = true,
      remoteJoinSupported = true,
      waitRange = WaitRangeUi(25, 40, ConfidenceUi.HIGH, "Updated 2m ago")
    ),
    onClick = {}
  )
}

@Preview(name = "VenueCard - Open + No Remote Join", showBackground = true)
@Composable fun Preview_VenueCard_OpenNoRemote() = WaitTimePreviewTheme {
  VenueCard(
    model = VenueCardUi(
      venueId = "v_200",
      name = "Sunny Salon",
      distanceLabel = "0.9 mi",
      openNow = true,
      remoteJoinSupported = false,
      waitRange = WaitRangeUi(null, null, ConfidenceUi.LOW, null)
    ),
    onClick = {}
  )
}

@Preview(name = "VenueCard - Closed + Stale", showBackground = true)
@Composable fun Preview_VenueCard_ClosedStale() = WaitTimePreviewTheme {
  VenueCard(
    model = VenueCardUi(
      venueId = "v_300",
      name = "Late Night Diner",
      distanceLabel = "1.3 mi",
      openNow = false,
      remoteJoinSupported = true,
      waitRange = WaitRangeUi(10, 25, ConfidenceUi.STALE, "Updated 90m ago")
    ),
    onClick = {}
  )
}

// -------------------------------------------------------------------
// D. ServiceCard previews
// -------------------------------------------------------------------
@Preview(name = "ServiceCard - OPEN (QR)", showBackground = true)
@Composable fun Preview_ServiceCard_OpenQR() = WaitTimePreviewTheme {
  ServiceCard(
    model = ServiceCardUi(
      serviceId = "s_urgent_general",
      name = "General Visit",
      queueStatus = QueueStatusUi.OPEN,
      remoteJoinSupported = true,
      arrivalMode = ArrivalModeUi.QR,
      holdTimeMinutes = 10,
      waitRange = WaitRangeUi(25, 40, ConfidenceUi.HIGH, "Updated 2m ago")
    ),
    onJoin = {}
  )
}

@Preview(name = "ServiceCard - PAUSED", showBackground = true)
@Composable fun Preview_ServiceCard_Paused() = WaitTimePreviewTheme {
  ServiceCard(
    model = ServiceCardUi(
      serviceId = "s_xray",
      name = "X-Ray",
      queueStatus = QueueStatusUi.PAUSED,
      remoteJoinSupported = false,
      arrivalMode = ArrivalModeUi.BUTTON_GEO,
      holdTimeMinutes = 10,
      waitRange = WaitRangeUi(null, null, ConfidenceUi.STALE, "Updated 20m ago")
    ),
    onJoin = {}
  )
}

// -------------------------------------------------------------------
// E. Merchant TicketRow previews
// -------------------------------------------------------------------
@Preview(name = "MerchantTicketRow - Waiting", showBackground = true)
@Composable fun Preview_MerchantTicketRow_Waiting() = WaitTimePreviewTheme {
  MerchantTicketRow(
    model = MerchantTicketRowUi(
      ticketId = "t_001",
      displayName = "Sam",
      partySizeLabel = "Party of 1",
      state = TicketStateUi.WAITING,
      waitedLabel = "Waited 12m",
      holdRemainingLabel = null,
      buttons = RowButtonsUi(arrive = true, call = true, start = false, complete = false, noShow = false)
    ),
    onAction = { _, _ -> }
  )
}

@Preview(name = "MerchantTicketRow - Called (Hold Timer)", showBackground = true)
@Composable fun Preview_MerchantTicketRow_Called() = WaitTimePreviewTheme {
  MerchantTicketRow(
    model = MerchantTicketRowUi(
      ticketId = "t_002",
      displayName = "Alex",
      partySizeLabel = "Party of 2",
      state = TicketStateUi.CALLED,
      waitedLabel = "Waited 28m",
      holdRemainingLabel = "Hold: 02:15",
      buttons = RowButtonsUi(arrive = false, call = false, start = true, complete = false, noShow = true)
    ),
    onAction = { _, _ -> }
  )
}

@Preview(name = "MerchantTicketRow - Offline Disabled", showBackground = true)
@Composable fun Preview_MerchantTicketRow_OfflineDisabled() = WaitTimePreviewTheme {
  Column(Modifier.fillMaxWidth().padding(16.dp)) {
    NetworkBanner(NetworkBannerUi.Offline, Modifier.fillMaxWidth())
    Spacer(Modifier.height(12.dp))
    MerchantTicketRow(
      model = MerchantTicketRowUi(
        ticketId = "t_003",
        displayName = "Jordan",
        partySizeLabel = "Party of 4",
        state = TicketStateUi.WAITING,
        waitedLabel = "Waited 5m",
        holdRemainingLabel = null,
        buttons = RowButtonsUi(arrive = false, call = false, start = false, complete = false, noShow = false)
      ),
      onAction = { _, _ -> }
    )
  }
}

// -------------------------------------------------------------------
// F. Empty/Error panels previews
// -------------------------------------------------------------------
@Preview(name = "EmptyState - No Venues", showBackground = true)
@Composable fun Preview_EmptyState_NoVenues() = WaitTimePreviewTheme {
  EmptyStatePanel(
    title = "No venues found",
    message = "Try expanding your search radius or changing filters.",
    cta = "Expand radius",
    onCta = {}
  )
}

@Preview(name = "ErrorState - Retry", showBackground = true)
@Composable fun Preview_ErrorState_Retry() = WaitTimePreviewTheme {
  ErrorStatePanel(
    title = "Couldn’t load",
    message = "Check your connection and try again.",
    retry = "Retry",
    onRetry = {}
  )
}

// -------------------------------------------------------------------
// G. Accessibility stress previews
// -------------------------------------------------------------------
@Preview(
  name = "VenueCard - Large Font",
  showBackground = true,
  fontScale = 1.3f
)
@Composable fun Preview_VenueCard_LargeFont() = WaitTimePreviewTheme {
  VenueCard(
    model = VenueCardUi(
      venueId = "v_100",
      name = "Downtown Urgent Care",
      distanceLabel = "0.5 mi",
      openNow = true,
      remoteJoinSupported = true,
      waitRange = WaitRangeUi(25, 40, ConfidenceUi.HIGH, "Updated 2m ago")
    ),
    onClick = {}
  )
}

@Preview(
  name = "VenueCard - Dark Mode",
  showBackground = true,
  uiMode = Configuration.UI_MODE_NIGHT_YES
)
@Composable fun Preview_VenueCard_DarkMode() = WaitTimePreviewTheme {
  VenueCard(
    model = VenueCardUi(
      venueId = "v_100",
      name = "Downtown Urgent Care",
      distanceLabel = "0.5 mi",
      openNow = true,
      remoteJoinSupported = true,
      waitRange = WaitRangeUi(25, 40, ConfidenceUi.HIGH, "Updated 2m ago")
    ),
    onClick = {}
  )
}
How to use the preview catalog effectively
Put this file in debug sources so it doesn’t ship.
Replace the placeholder component functions with imports from your real design system module.
Add more previews as you add new components (e.g., QueueHeader, InsightsMetricCard, UpdatesListItem).
