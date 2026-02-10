---
name: manage-calendar-events
description: Retrieve, create, update, and delete events in the user's calendar based on user instructions.
---

# Manage Calendar Events Skill

## Purpose
This skill enables the agent to manage the user's calendar by reading existing events, creating new events, updating existing events, or removing events safely and accurately.

---

## Available Tools

- `get_meeting_time`: Get meeting time asked by user.
- `get_events`: Retrieve calendar events within a given timeframe.
- `create_event`: Create a new calendar event.
- `update_event`: Update an existing calendar event.
- `remove_event`: Delete an existing calendar event.
- `write_todos`: Break down a complex calendar request into steps.

---

## When to Use This Skill

Use this skill whenever the user asks to:
- **View** events (e.g., “What meetings do I have tomorrow?”)
- **Create** events (e.g., “Book a meeting with Pete next week”)
- **Update** events (e.g., “Move my 2pm meeting to 3pm”)
- **Delete** events (e.g., “Cancel my dentist appointment”)

---

## General Operating Rules

1. **Never execute a write action with missing required slots**
   - If required args are missing, do **NOT** call `create_event`, `update_event`, or `remove_event`.
   - Ask a clarification question for the missing args.

2. **Prefer minimal disruption**
   - When scheduling, avoid moving or deleting existing events unless the user explicitly requests it.

3. **Be explicit when ambiguity exists**
   - If multiple events match a request (“Move my meeting with Alex”), list candidates and ask which one.

---

## Required Slots (Minimum Fields)

### Create Event (Required)
- `title` (or purpose/summary)
- `start_time`
- `end_time` (or duration)

Conditional
- attendees (emails are required if any attendee is mentioned)

### Update Event (Required)
- event identifier (or uniquely identifiable event from `get_events`)
- the fields to change (time/title/location/etc.)

### Remove Event (Required)
- event identifier (or uniquely identifiable event from `get_events`)

---
