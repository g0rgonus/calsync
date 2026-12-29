# Changelog

All notable changes to calsync are recorded here, in the
[Keep a Changelog](https://keepachangelog.com) format. calsync uses
[SemVer](https://semver.org).

## [Unreleased]

## [1.4.1] - 2026-12-28

### Changed
- The bundled Radicale image is `tomsquest/docker-radicale` 3.9.4.0, up from
  3.9.0.0 (#22, #23, #24, #25).

## [1.4.0] - 2026-11-12

### Added
- The admin review endpoint lists a calendar feed's categories (with what
  placed each one), its rules (with what each matches), the default calendar,
  the calendars a destination may name, and held times.
- A `route_category` agent task for each new category of a live calendar feed,
  answered with a destination and an optional default place and applied only
  once a person approves it. `/review` approves all of a source's answers at
  once; one that cannot be applied stays waiting.
- Admin calls to set a category, the default calendar, the title rules (with a
  preview that changes nothing) and the confirmed times. Each is logged and
  pushed, and returns the value it replaced, so sending it back is the undo.

## [1.3.0] - 2026-11-12

### Added
- A default place for a calendar feed's category or title rule, chosen from the
  venue table, for events the feed gives no `LOCATION`. The feed's own place
  always wins, and a category's own place beats its rule's. Setting or changing
  one re-renders the events it reaches on the next sync, counted as refreshed.

## [1.2.0] - 2026-11-12

### Added
- Title rules for a calendar feed: *starts with* or *contains*, in order, the
  first match winning. A rule sends every category it matches to a calendar or
  to Skip, and a category placed by a rule is not new. A category's own
  destination still beats any rule.
- Each category row says what placed it, each rule lists the categories it
  matches, and every change to the rules is previewed before it is saved.
- **Keep all at {default}** on the source page and on `/review` answers the new
  categories shown without setting a destination, so they keep following the
  default and any rule added later.

## [1.1.1] - 2026-11-12

### Fixed
- A calendar feed's category table and new-category list count only events in
  the sync window. Past categories were listed as new and waiting for an answer.
- A calendar-feed event exactly twelve hours off its category's usual start
  (06:30 where the meetings are at 18:30) is held off the calendars and asked
  about, rather than written with an alarm before dawn. An agent can propose
  that the time is right as a `confirm_time` task.

## [1.1.0] - 2026-11-12

### Added
- A calendar-feed source: a public calendar's iCal export (a Google Calendar
  public address, or any `.ics` URL) for schedules that are not fixtures. Each
  event is routed to a calendar by its category, which a person sets once per
  category on the source page, or skips. A new category goes to the source's
  default calendar and sends one push.
- Repeating series in these feeds are expanded inside the sync window,
  including monthly rules such as "first Wednesday" and single-occurrence
  overrides.

### Fixed
- The CalDAV target keeps `/` out of an event's resource name, which a server
  reads as a path.

## [1.0.0] - 2026-11-01

First public release.

### Added
- Sources: 360Player and TeamReach ICS feeds, and pushed sources over the
  inbound API.
- Destinations: CalDAV (Radicale bundled), a directory of `.ics` files, and
  Apple Calendar through the Mac mirror.
- The console: onboard a team, answer what a parse could not, correct events,
  and see what was written.
- The read API, with its contract at `GET /v1`.
- Guards that hold a poll where too much vanished or every id changed.
- `init-deploy`, which writes a complete stack from the image.
