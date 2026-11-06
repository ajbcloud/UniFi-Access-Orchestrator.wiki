# Installation and First Run

## What you need first

- UniFi Access running on a UniFi console (Dream Machine, Cloud Key Gen2+, or similar), firmware 2.2.6 or later.
- The console's **LAN IP address**. Not `unifi.ui.com`.
- An **API token** from UniFi Access. In the Access app open **Settings > General**, scroll to **API Token**, and click **Create New**. The permissions UniFi selects by default work: Edit on People and Groups, Visitor, Access Policy, Credentials and Locations, plus View on Device and System Log. Keep **System Log** on View, because the app reads the log to recognize intercom answers and to report missed triggers. Set **Webhooks** to Edit only if you plan to use the API Webhook event mode. Copy the token when it's shown, since it won't be shown again.
- A machine on the same network that can reach the console on TCP port **12445**.

## Install

Download the latest installer from the [Releases page](https://github.com/ajbcloud/UniFi-Access-Orchestrator/releases/latest).

| Platform | File |
|----------|------|
| Windows | `UniFi-Access-Orchestrator-Setup-x.x.x.exe` |
| Linux desktop | `.AppImage` or `.deb` |
| macOS | `.dmg` |
| Raspberry Pi or a headless Linux box | Clone the repo and run `sudo bash scripts/setup-pi.sh` |

On Windows, if SmartScreen warns you, click **More info** and then **Run anyway**. The app starts at login, lives in the system tray, and keeps running when you close the window. Right-click the tray icon to open the dashboard in a browser, open the config or log folder, or quit.

A headless install serves the same dashboard at `http://<device-ip>:3000`.

## The admin API key prompt

The first time you open the dashboard in a regular browser (not the desktop window), it asks for the admin API key. The app creates this key on first start and saves it in `config.json` under `server.admin_api_key`. It also prints it in the startup log. Paste it once and the browser remembers it.

![Admin API key prompt](images/admin-api-key-prompt.png)

The desktop app window fills the key in for you, so you'll only see this prompt in a browser.

## The setup wizard

The wizard opens on its own the first time. You can reopen it any time with the **Setup** button in the top-right corner. Every step has a **Close** button if you'd rather finish later.

### 1. Welcome

A short overview and a checklist of what to have ready.

![Wizard welcome](images/wiz-1-welcome.png)

### 2. Connect

- **Scan Network** looks for UniFi consoles on your subnet, or you can type the IP yourself.
- Paste the **API token**.
- Click **Test Connection**. When it works you'll see how many doors and users the app can see, for example "Connected. Found 6 doors and 13 users."
- **Advanced Settings** has the API port (default `12445`) and the SSL check. Leave both alone unless you changed them on the console.

![Wizard connect step after a successful test](images/wiz-2-connect-tested.png)

### 3. Secure

Set an **admin PIN** (6 to 10 digits). Once it's set, the dashboard asks for it before anyone can change or remove a keypad PIN. Setting a person's first PIN never needs it. See [User Settings](User-Settings-Keypad-PINs-and-Groups) for the details. You can skip this step and set the PIN later under [Settings > Security](Settings#security), but the dashboard shows a reminder banner until you do.

![Wizard secure step](images/wiz-3-secure.png)

### 4. Verify

Confirms the door and user counts. **Sync users now** pulls the user list again if someone is missing.

![Wizard verify step](images/wiz-4-verify.png)

### 5. Groups

Optional short names for your UniFi groups, like `suite_100` for "Brightline Dental". These names show up in rules and logs. Leave a box empty to keep the UniFi name. You can change these later on the [User Settings](User-Settings-Keypad-PINs-and-Groups#user-groups) tab.

![Wizard groups step](images/wiz-5-groups.png)

### 6. Rules

Points you to the Door Flows editor on the Automations tab, where every rule is built. You can finish the wizard without adding one.

![Wizard rules step](images/wiz-6-rules.png)

### 7. Events

How the app hears about access events:

- **WebSocket (default, recommended).** The app subscribes to the controller's live event stream. Nothing to set up on the controller.
- **Alarm Manager.** The app creates an alarm rule on the controller and receives events from it. Use this only if WebSocket isn't available.
- **API Webhook.** The controller posts events to `http://<orchestrator-ip>:3000/webhook`, set up by hand in Alarm Manager. If you use this, the webhook action must use **POST**, not GET.

![Wizard events step](images/wiz-7-events.png)

### 8. Finish

A summary of doors, users, rules and the event mode, with suggestions for what to do next.

![Wizard finish step](images/wiz-8-finish.png)

## Updates

The app checks GitHub for new releases about 45 seconds after it starts and every 6 hours after that. When a newer version is out, an **Upgrade** banner appears at the top of every tab. Click it to download and install. Automations pause for about a minute during the restart, and your config, backups and Z-Wave keys are kept.
