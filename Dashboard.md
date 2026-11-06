# Dashboard

The Dashboard tab is the first thing you see. It answers one question quickly: is the orchestrator connected and doing its job?

![Dashboard](images/dashboard.png)

## Top bar

- **CTRL** shows the controller address and a status dot. Green means connected. The pill changes to **Events down** if the controller still answers but the live event stream has been down for 30 seconds or more. In that state no automation can fire, so treat it as urgent.
- The clock is the orchestrator machine's local time, which is the time used in every log line.
- **Setup** reopens the [setup wizard](Installation-and-First-Run#the-setup-wizard).

## Counters

| Card | Meaning |
|------|---------|
| Doors | Doors discovered on the controller and how many are configured |
| Users | People the app could match to a UniFi group |
| Events | Events processed since the app started |
| Unlocks | Unlock commands the app sent, and how many failed |

## System

![System card](images/dashboard-system.png)

- **event source**: WebSocket, Alarm Manager or API Webhook, and whether it's connected.
- **memory** and **uptime** of the orchestrator process.
- **controller**: the console's IP and port, and the connection state. If the controller rejects the API token, this shows **token rejected**.
- **version**: the running app version.

## Deadbolt

This card appears only when a Z-Wave deadbolt is set up. It shows the bolt state (locked or unlocked), battery, Z-Wave link, security level, which doors trigger it, the last action, and running totals for retracts, relocks and cascades.

![Deadbolt card](images/dashboard-deadbolt.png)

## Recent activity

The last few things the app did, newest first. Each row has the time, who caused it, what the app did, and the result. For the full history with filters, open [Live Events](Live-Events).

![Recent activity](images/dashboard-recent-activity.png)

How to read a row:

- `Maya Chen → Maya Chen badged in at Main Entrance.` is the original UniFi event.
- `Maya Chen (suite_100) → cascade ok: Main Entrance -> Suite 100` means the app matched Maya to the `suite_100` group and unlocked Suite 100 because of her badge-in at Main Entrance.
- `Deadbolt Controller → lock ok: edge relock after 30s` means the app re-locked a deadbolt on its timer.
