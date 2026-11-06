# UniFi Access Orchestrator Wiki

UniFi Access Orchestrator adds the automation UniFi Access doesn't have on its own. When someone badges in at one door, it can unlock more doors based on who they are. When a visitor is buzzed in at the intercom, it can unlock the path to the tenant who answered. It can also drive a Z-Wave keypad deadbolt and keep each person's keypad PIN in step with UniFi Access.

The whole app runs on one machine on the same network as your UniFi controller. You manage it from a local web dashboard, in the desktop app window or in a browser at `http://<orchestrator-ip>:3000`.

![Dashboard](images/dashboard.png)

> Every screenshot in this wiki uses made-up sample data (a building called Harbor Point with three tenants). Your doors, groups and people will be different.

## How it works in 30 seconds

1. A person badges in, uses a PIN, face, or mobile credential, or a visitor is buzzed in through the intercom.
2. UniFi Access grants entry at that door the way it normally does.
3. The orchestrator hears the event over a live connection to the controller.
4. It works out who the person is and which UniFi group they belong to.
5. It runs the **door flow** for that door: unlock other doors, retract a deadbolt, or both.

The orchestrator never replaces UniFi's own access rules. It only acts after UniFi has already let someone in.

## Pages

| Page | What it covers |
|------|----------------|
| [Installation and First Run](Installation-and-First-Run) | Installing, the admin API key prompt, and the 8-step setup wizard |
| [Dashboard](Dashboard) | The overview tab: counters, system health, deadbolt status, recent activity |
| [Live Events](Live-Events) | The real-time event feed and its filters |
| [Automations (Door Flows)](Automations-Door-Flows) | Building badge-in and doorbell triggers, unlocking doors, retracting deadbolts |
| [User Settings (Keypad PINs and Groups)](User-Settings-Keypad-PINs-and-Groups) | Setting one PIN per person and mapping UniFi groups to short names |
| [Devices (Z-Wave Deadbolts)](Devices-Z-Wave-Deadbolts) | Picking the Z-Wave stick, pairing a lock, and the door list |
| [Visual Designer](Visual-Designer) | The read-only map of every door flow |
| [Settings](Settings) | Appearance, server, sync, logging, admin PIN, controller, event source, backups |
| [Test Tools](Test-Tools) | Rule tests, test unlocks, event simulation, connectivity checks |
| [Alerts and the Config File](Alerts-and-the-Config-File) | Email, Slack, Teams, and webhook alerts, plus where files live |
| [Troubleshooting](Troubleshooting) | The usual problems and how to clear them |

## Words used in this wiki

- **Door flow**: the automation attached to one door. Each door has its own card on the Automations tab.
- **Trigger**: what starts a flow. Either a **badge-in** (any UniFi credential) or a **doorbell** (an intercom call that someone answered).
- **Action**: what the flow does. Either **unlock other doors** or **retract deadbolt**.
- **Group**: a UniFi user group (shown as a Role in newer UniFi versions), optionally renamed to a short logical name like `suite_100`.
- **Debounce**: how long the orchestrator ignores repeat triggers for the same action, so one person holding a badge on a reader doesn't fire ten unlocks.
- **Trigger door**: the door whose event starts a flow. For a deadbolt, the trigger doors also decide who gets a keypad PIN on it.
