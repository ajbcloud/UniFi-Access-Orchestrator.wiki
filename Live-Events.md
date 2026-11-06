# Live Events

Live Events is the running log of everything the orchestrator sees and does. New rows stream in as they happen, so it's the best place to watch while someone tests a badge or an intercom call.

![Live Events](images/live-events.png)

## Columns

| Column | Meaning |
|--------|---------|
| Time | When the event happened |
| Type | `UNLOCK` (a UniFi entry), `CASCADE` (the app unlocked another door), `RETRACT` and `LOCK` (deadbolt actions), plus others for skipped or failed work |
| Actor · Action | Who caused it and what the app did. A group name in parentheses, like `(suite_200)`, shows which group the person matched |
| Location | The door the event happened at |
| Result | `OK`, or the reason it was skipped or failed |

## Controls

- **Autoscroll** keeps the newest row in view. Turn it off to read back through older rows without the list jumping.
- **Clear** empties the on-screen list. It doesn't delete anything from the log files.
- **All / Actioned / Skipped / Failed** filter by outcome. **Failed** is where you'll find unlocks the controller refused, deadbolt problems, and **missed triggers**.
- The door dropdown filters to one door.

## Missed triggers

If the controller was unreachable or the app wasn't running, nobody's badge-in reached the automation. When the connection comes back, the app reads the controller's door log for the gap and lists each entry it missed under **Failed**, with who, which door, when, and why it was missed. It doesn't unlock anything after the fact. Reading the door log needs the API token's System Log permission.

## Intercom answers

A visitor call answered on a UniFi Intercom Viewer shows up as an entry by the viewer itself, for example `Marlow & Finch Reception Viewer → ... badged in at Main Entrance`. The next rows show the app routing that answer to the matching doorbell trigger and unlocking the tenant's doors.
