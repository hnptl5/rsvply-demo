# Recon map: Eventbrite organizer side (web)

Scope: event creation, registration/RSVP, attendee management, team members. Slimmed to a small-scale RSVP manager.
For: customer demo (owner + several organizers managing free events and guest RSVPs). Working name **RSVPly**.
Date: 2026-12-11

## Sources

| # | source | URL | notes |
| --- | --- | --- | --- |
| 1 | pricing page | https://www.eventbrite.com/organizer/pricing/ | read: custom registration forms, waitlists, mobile check-in, reporting, fees 3.7% + $1.79/ticket + 2.9% processing; free events cost nothing |
| 2 | features page | https://www.eventbrite.com/organizer/features/ | 404, not read |
| 3 | help center (team permissions) | https://www.eventbrite.com/help/en-us/articles/319355/ | needed sign-in, not read |
| 4 | general product knowledge | — | rest of the inventory; confidence medium |

No account login, no scraping, no app code or private APIs used. `screens/` is empty: reference only, never shipped.

## Core loop

Owner invites organizers → organizers create events → guests RSVP through a shared link → owner and organizers see guests by event and by organizer.

## Screens

| ID | screen | route / how to reach | purpose | key components | states seen |
| --- | --- | --- | --- | --- | --- |
| S01 | Login / role picker (demo) | `#/` | pick Owner or an organizer | role cards | — |
| S02 | Owner dashboard | `#/dashboard` | KPIs, upcoming events, per-organizer summary | stat cards, table | empty, filled |
| S03 | Organizers list | `#/organizers` | invite, status, counts | table, badges, button | empty, filled |
| S04 | Invite organizer modal | from S03 | name + email, simulated invite | modal, inputs, toast | validation error |
| S05 | Organizer detail | `#/organizers/:id` | one organizer's events and totals | stat cards, table | empty |
| S06 | Events list | `#/events` | search, filter by status / organizer | table or cards, filter chips | empty, filled |
| S07 | Create / edit event | `#/events/new`, `#/events/:id/edit` | event fields, capacity, waitlist, deadline, questions | form, question builder | validation |
| S08 | Event detail / guest list | `#/events/:id` | guests, check-in, edit/cancel, CSV, copy link, QR | table, badges, toggle | empty, filled, full |
| S09 | Public RSVP page | `#/e/:slug` | event info + registration form | form, response picker | open, full→waitlist, closed, not found |
| S10 | RSVP confirmation | `#/e/:slug/done/:token` | result, .ics, change RSVP | card, buttons | confirmed, waitlisted |
| S12 | Photo wall | `#wall-:id` | guest photos full screen, slideshow | photo grid, lightbox | empty, filled |
| S11 | Settings | `#/settings` | org name, logo, reset demo | form | — |

## Flows

```
F01 Owner invites an organizer
    S02 -> S03 -> S04 -> toast
    happy path clicks: 3
    edge: duplicate email, invalid email
F02 Organizer creates and publishes an event
    S06 -> S07 -> publish -> S08 copy link
    happy path clicks: 4 + form
    edge: end before start, capacity 0, deadline after start
F03 Guest RSVPs
    S09 -> submit -> S10
    happy path clicks: 1 + form
    edge: event full -> waitlist; past deadline -> closed; same email -> updates; draft/cancelled -> not found
F04 Organizer manages guests
    S08 -> filter / check-in / edit / export CSV
F05 Owner reviews by organizer
    S02 -> S05 -> S08
F06 Guest changes RSVP
    S10 "change my RSVP" -> S09 prefilled -> S10
    edge: declining frees a seat -> first waitlisted guest promoted
```

## Components

| component | variants | states | used on |
| --- | --- | --- | --- |
| App shell | owner nav, organizer nav | — | S02–S08, S11 |
| Button | primary, secondary, ghost, danger | default, hover, focus, disabled | all |
| Stat card | number, number + delta | — | S02, S05 |
| Data table | sortable, searchable | empty, filled | S02, S03, S05, S06, S08 |
| Badge | event status, RSVP status, organizer status | — | S03, S06, S08 |
| Modal | form, confirm | open, closed | S04, S08 |
| Inputs | text, email, datetime, number, select, toggle, textarea | default, error, disabled | S04, S07, S09 |
| Question builder | text, select, checkbox | add, reorder, delete | S07 |
| Toast | success, error | — | all |
| Empty state | with action | — | S02, S03, S05, S06, S08 |
| Copy link + QR | — | copied | S08, S10 |

## Inferred data model

```
Organization  id, name, logo_url
              evidence: S11; confidence: high
User          id, org_id, name, email, role (owner|organizer), status (invited|active|deactivated), invited_at
              evidence: team permissions (help center, not read); confidence: medium
Event         id, organizer_id, title, slug, starts_at, ends_at, venue, online_url, description, cover_url,
              capacity, waitlist_enabled, rsvp_deadline, photo_mode (optional|required|off), status (draft|published|cancelled), created_at
              evidence: pricing page (event page builder, waitlists); confidence: high
Question      id, event_id, label, type (text|select|checkbox), options[], required, sort_order
              evidence: "custom registration forms" (pricing); confidence: high
RSVP          id, event_id, name, email, phone, response (going|maybe|declined), guests_count,
              status (confirmed|waitlisted|cancelled), checked_in, answers {question_id: value}, photo, edit_token, created_at
              evidence: waitlists, check-in (pricing); response/+1s are our requirement; confidence: high
```

Relationships: Organization 1-n User, User(organizer) 1-n Event, Event 1-n Question, Event 1-n RSVP.
Seat count = sum of (1 + guests_count) for confirmed RSVPs with response going.
Access: an organizer sees events where organizer_id = self. The owner sees all.

## Feature matrix

See `features.csv`. Must: 19, should: 7, could: 3, skip: 6.

## Out of scope (cannot or should not be cloned)

- Paid ticketing, fees, promo codes, reserved seating, timed entry: not needed for free small events
- Eventbrite's discovery marketplace, audience network, ads: their network, not product features
- Organizer mobile app: web check-in covers it
- Eventbrite brand, copy and visuals

## Size

Screens 11, flows 6, entities 5. Hard parts: question builder, capacity/waitlist promotion, role-scoped views. Size: **S** for the clickable demo, **M** for the real app (auth, emails, database, hosting).

## Change: guest photos (added after the first demo)

Guests can upload a photo from the RSVP link (optional, required or off per event). Photos show in the guest list, on a full-screen photo wall with a slideshow (S12), and in a "Latest guest photos" strip for the owner and organizers. In the demo, photos are resized in the browser and stored with the RSVP. In the real app they go to object storage (for example S3 or Neon object storage), with consent text and a way for guests to delete their photo.
