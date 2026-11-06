# Settings

![Settings](images/settings.png)

Most sections save with the **Save** button at the top right of the tab. **Event Source** and **Security** have their own buttons.

## Appearance

![Appearance](images/settings-appearance.png)

Eight colorways (UniFi, Forest, Indigo, Copper, Amber, Teal, Rose, Crimson), each in light or dark mode. The change applies right away and is saved in that browser only, so each person can pick their own.

## Server

![Server](images/settings-server.png)

- **app port**: the dashboard and API port. Default `3000`.
- **host**: the address the app listens on. `0.0.0.0` listens on every network card, which you need to reach the dashboard from another computer. `127.0.0.1` keeps it to the local machine.

Changing either needs an app restart.

## Auto-sync

![Auto-sync](images/settings-auto-sync.png)

How often the app quietly checks for changes on the controller (new people, group changes, access changes) and in its own config file. The range is 5 to 600 seconds and the default is 15. This is what makes keypad codes come off a lock within seconds of an access change in UniFi.

## Logging

![Logging](images/settings-logging.png)

`error`, `warn`, `info` or `debug`. Leave it on `info` day to day. Switch to `debug` only while chasing a problem, since it writes a lot more.

## Security

![Security](images/settings-security.png)

- The status line shows whether an admin PIN is set and whether PINs are encrypted on disk.
- **admin PIN** (6 to 10 digits): enter it twice and click **Set Admin PIN**. It's required before anyone changes or removes a keypad PIN from the dashboard. A person can still change their own PIN by entering their current one.
- **View Audit Log** opens the tamper-evident history of every keypad PIN add, change and removal.

The admin PIN protects the dashboard, not the files on disk. Anyone who can open the config folder can get around it. On a shared computer, use separate Windows logins and disk encryption as well.

## UniFi controller

![UniFi controller](images/settings-unifi-controller.png)

- **controller host / ip** and **port** (default `12445`).
- **api token**: shown masked. Type a new token here only when you need to replace it, for example after a controller rebuild or upgrade invalidated the old one.

## Event source

![Event source](images/settings-event-source.png)

- **WebSocket (real-time notifications)**: the default and the right choice for almost everyone. **Reconnect interval** is how long to wait before reconnecting after a drop.
- **Alarm Manager (internal event capture)**: the app creates an Alarm Manager rule on the controller and receives its events.
- **API Webhook (external POST to /webhook)**: you create the Alarm Manager rule yourself and point it at `http://<orchestrator-ip>:3000/webhook` using **POST**.

Click **Save event source** to apply.

## Backup and restore

![Backup and restore](images/settings-backup-restore.png)

The app backs up its config on every save and on a schedule (by default every 30 days, keeping the last 12). From here you can **Create Backup** now, **Download** a backup, or **Restore** one. Restoring replaces the running config with the backup.
