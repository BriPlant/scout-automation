---
description: "Book or add a conference room to a meeting. Use when the user says 'add a room', 'book a room', 'find a conference room', 'reserve a meeting room', 'conference room in Building X', or wants to attach a physical room to an existing calendar event."
---

# Meeting Room Booking

Add or book a conference room for a calendar event.

## When to Use

- User says "add a room" or "book a room" for a meeting
- User says "find a conference room in Building X"
- User says "reserve a meeting room" for a specific event
- User wants to attach a physical room to an existing calendar event they may or may not have organized

## Three-Step Flow

### Step 1 — Identify the Meeting

Use `workiq_list_events` to find the target meeting. You need its `id`, `start`, and `end` times to check room availability and forward the invite.

If the user gave you a specific meeting name or time, filter events accordingly. Confirm the right event before proceeding.

**Check existing attendees first:** call `workiq_get_event` (with `select: "attendees"`) and check for an attendee with `type: "resource"` or an email address matching a room returned by `workiq_list_rooms`. If a room is already on the invite, tell the user and ask before adding another.

### Step 2 — Find an Available Room

**When the user names a building or room list:**

1. Call `workiq_list_room_lists` (optionally with a `filter` for the building name) to get the room list email address.
2. Call `workiq_find_available_room` with that room list email, the meeting start/end, and any capacity or feature constraints.

**When the user has no building preference:**

1. Call `workiq_list_room_lists` to show available buildings and ask the user to pick one.
2. Then proceed with `workiq_find_available_room`.

**When the user wants granular control:**

- Use `workiq_list_rooms` to see all rooms (with capacity and feature filters), then call `workiq_get_schedule` on candidates to check availability manually.

`workiq_find_available_room` returns rooms sorted by best fit: smallest room that meets the capacity requirement first, then by floor number, then alphabetically. Present the top suggestion and let the user confirm or pick another.

### Step 3 — Forward the Meeting to the Room

Once the user confirms a room, call `workiq_forward_event` with:

- `eventId`: the meeting's event ID
- `to`: the chosen room's email address (as a one-element array)
- `comment`: optional note (e.g., "Adding conference room for the product review")

Forwarding works whether or not the user is the organizer. The room's resource mailbox auto-accept policy will respond and the room is added to the meeting.

## Important Caveats

**Auto-accept is not guaranteed.** Not all room resource mailboxes have `AutomateProcessing = AutoAccept` configured. If the room is managed by a delegate or has restricted booking, the forward goes to "pending" until an admin or room delegate approves it. After forwarding, tell the user:

> "I've forwarded the meeting to [Room Name]. If the room has auto-accept configured, it will confirm shortly. If it doesn't, a room administrator may need to approve the booking."

**Slow first call.** `workiq_list_room_lists` can take several seconds on the first call in some tenants — this is normal Graph behavior. Do not retry immediately.

**Tenant without room lists.** If `workiq_list_room_lists` returns an empty array, room lists are not configured in this M365 tenant. Inform the user and suggest they contact their IT admin.

**Idempotency.** Always check the event's attendee list before forwarding. If a room is already an attendee, skip the forward and inform the user.

## Example Conversation

> "Add a room for the 10am Tuesday product review. Building 18, needs 6 seats."

1. Find "product review" event on Tuesday at 10am with `workiq_list_events`.
2. Check attendees with `workiq_get_event` — no room listed yet.
3. Find Building 18's room list with `workiq_list_room_lists` (filter: "building 18").
4. Call `workiq_find_available_room` with the room list email, 10am–11am, `minCapacity: 6`.
5. Present top result: "Building 18 / Room 18-101 (capacity 10, floor 1) is available. Should I add it?"
6. User confirms — call `workiq_forward_event` with the room's email.
7. Report back: "Done. The meeting has been forwarded to Building 18 Room 18-101. The room will confirm shortly if auto-accept is enabled."
