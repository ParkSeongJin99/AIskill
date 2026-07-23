---
name: calendar-memo
description: Turn short schedule, study, appointment, reminder, focus-block, or time-management notes into Google Calendar events, then show the relevant week in the Codex in-app browser. Use when the user writes memo-like Korean or English text such as "내일 오후 7시 AI 공부 2시간", "금요일 10-12 회의", "다음주 월수금 영어", or asks to add, record, block, schedule, show, or put something on Google Calendar.
---

# Calendar Memo

## Workflow

1. Parse the user's memo into one or more calendar events.
2. Resolve relative dates from the current conversation date and the user's timezone. Default to `Asia/Seoul` unless the user states another timezone or calendar context clearly indicates one.
3. Ask one concise follow-up only when a required value cannot be inferred safely.
4. Create the event with the Google Calendar connector. Use `calendar_id="primary"` unless the user names another calendar.
5. Open the week containing the created event in the Codex in-app browser.
6. Report the created event title, date, start/end time, timezone, browser status, and any assumptions.

## Event Parsing Rules

- Preserve the user's intent in the title. Examples: `AI 공부`, `수학 문제풀이`, `병원`, `팀 회의`.
- For study notes, prefer a solo focus block:
  - `attendees=[]`
  - `event_type="focusTime"` when it is clearly a study/focus session
  - `self_attendance="omit"`
  - `add_google_meet=false`
- For ordinary personal appointments, use:
  - `attendees=[]`
  - `event_type="default"`
  - `add_google_meet=false`
- For meetings with invitee emails, include those emails in `attendees` and ask before adding a Google Meet link unless the user requests it.
- If only a start time is given:
  - Use the stated duration when present.
  - For study/focus sessions, default to 1 hour.
  - For appointments or meetings, default to 1 hour.
  - Mention the assumed duration after creating the event.
- If only a date is given and no time can be inferred, ask for the time before creating the event.
- If the memo describes recurrence, convert it to RFC5545 recurrence lines, for example `RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR`.
- If the user gives multiple items in one memo, create separate events and summarize all of them.

## Calendar Tool Use

Use the Google Calendar create event tool with full RFC3339 datetimes:

- `title`: concise event title
- `start_time`: full datetime with offset, for example `2026-07-25T19:00:00+09:00`
- `end_time`: full datetime with offset
- `timezone_str`: IANA name, usually `Asia/Seoul`
- `calendar_id`: usually `primary`
- `description`: include the original memo and any parsing assumptions when useful
- `reminders`: omit to use calendar defaults unless the user specifies reminder timing
- `transparency`: use `opaque` for busy/focus time unless the user says it should not block time

Do not create, update, or delete calendar events unless the user explicitly intends calendar scheduling. If the connector asks for confirmation or permissions, let that flow happen naturally.

## In-App Browser Week View

After successfully creating at least one event, show Google Calendar in the Codex in-app browser unless the user explicitly says not to.

- Use the Browser skill if it is available, and read/follow its setup instructions before controlling the browser.
- Make the in-app browser visible.
- Navigate to the week view for the event date:
  - `https://calendar.google.com/calendar/u/0/r/week/YYYY/M/D`
  - Use the event's local date in `timezone_str`; do not use UTC if it would shift the date.
- For multiple created events, open the week containing the earliest created event unless the user asked to focus on a different one.
- Keep the calendar tab open as a deliverable tab at the end of the turn.
- If Google redirects to a login, Workspace product, or marketing page, keep the tab open and tell the user to sign in in the in-app browser. Do not recreate the event through the browser UI.
- Continue to use the Google Calendar connector for the actual create/update/delete action; use the browser only to show the calendar view.

## Examples

User: `내일 오후 7시 AI 공부 2시간 캘린더에 넣어줘`

Create a focus-time event titled `AI 공부` tomorrow from 19:00 to 21:00 in `Asia/Seoul`, then open the Google Calendar week view for tomorrow in the in-app browser.

User: `다음주 월수금 아침 8시 영어 단어 30분`

Create a recurring study event titled `영어 단어` at 08:00 for 30 minutes on Monday, Wednesday, and Friday next week, asking for an end condition only if the user appears to want an ongoing series.

User: `토요일 병원`

Ask for the time, because a date-only appointment is too ambiguous for a timed calendar event.
