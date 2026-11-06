# Alerts and the Config File

## Where files live

| File | Windows desktop app | Headless Linux or Pi |
|------|---------------------|----------------------|
| Config | `%APPDATA%\unifi-access-orchestrator\config.json` | `/opt/unifi-access-orchestrator/config/config.json` |
| Logs | `%APPDATA%\unifi-access-orchestrator\logs\` | `sudo journalctl -u unifi-access-orchestrator -f` |
| Config backups | `%APPDATA%\unifi-access-orchestrator\backups\` | `config/backups/` next to the config |
| Z-Wave cache | `%APPDATA%\unifi-access-orchestrator\zwave-cache\` | `config/zwave-cache/` |

On Windows, right-click the tray icon and choose **Open Config Folder** or **Open Log Folder**.

Most settings are editable in the dashboard. A few, like alerts, live only in `config.json`. After editing the file by hand, apply it with **Reload Service** on the [Test Tools](Test-Tools#quick-actions) tab or by restarting the app.

Secrets in the config (the API token, SMTP password, webhook secrets, admin API key) are never shown in the dashboard and never written to the logs.

## Alerts

The app can send an alert when something needs a person: a deadbolt failed to retract and someone may be locked out, a lock jammed or went offline, the battery is low, or the controller connection dropped. This matters most when the orchestrator runs on an unattended PC.

Alerts are configured in the `alerts` block of `config.json`. Any mix of channels can be on at once, and one broken channel never silences the others.

```json
"alerts": {
  "enabled": true,
  "webhook_url": "https://collector.example.com/hook",
  "chat": { "type": "teams", "webhook_url": "https://example.webhook.office.com/..." },
  "email": {
    "smtp_host": "smtp.example.com",
    "smtp_port": 587,
    "smtp_secure": false,
    "smtp_user": "alerts@example.com",
    "smtp_password": "app-password",
    "from": "alerts@example.com",
    "to": ["facilities@example.com"]
  },
  "on": [],
  "min_interval_seconds": 60,
  "offline_grace_seconds": 60
}
```

- `enabled` turns all alerts on or off.
- `chat.type` is `slack` or `teams`.
- `on` limits which alert types are sent. Leave it empty to send all of them.
- `min_interval_seconds` stops a flapping lock from sending the same alert over and over.
- `offline_grace_seconds` is how long something must stay down before the offline alert goes out.

| Severity | Alert types |
|----------|-------------|
| Critical | `deadbolt_retract_failed`, `deadbolt_lock_failed`, `deadbolt_jammed`, `deadbolt_no_transport` |
| Warning | `cascade_failed`, `deadbolt_lock_offline`, `deadbolt_low_battery`, `controller_disconnected`, `missed_triggers` |
| Info | `deadbolt_lock_online`, `controller_reconnected` |

## SIP phone buttons

Some desk phones and intercoms (Yealink, for example) can only fire a plain GET request from a programmable key. The `auto_lock` block maps a button to a door and action, and the phone calls `http://<orchestrator-ip>:3000/auto-lock/<button-id>?token=<shared-token>`. Always set a long random `shared_token`.

```json
"auto_lock": {
  "shared_token": "a-long-random-string",
  "buttons": [ { "id": "front-unlock", "door": "Front Door", "action": "unlock" } ]
}
```

For every config key, see the [Configuration Reference in the README](https://github.com/ajbcloud/UniFi-Access-Orchestrator#configuration-reference).
