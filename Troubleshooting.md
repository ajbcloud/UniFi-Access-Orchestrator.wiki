# Troubleshooting

Start with two quick checks. On the [Dashboard](Dashboard), is the controller **Connected** and the event source **connected**? On [Test Tools](Test-Tools#test-door-unlock), does a test unlock open the door? Those two answers narrow almost every problem down.

## Can't connect to the controller

- Use the console's **LAN IP**, not `unifi.ui.com`.
- Make sure the orchestrator machine can reach the console on TCP **12445**. They should be on the same network or have a firewall rule allowing it.
- Re-check the API token. If the Dashboard says **token rejected**, the controller refused it. Tokens are often invalidated when a console is upgraded or rebuilt. Create a new one in UniFi Access (**Settings > General > API Token**) and paste it under [Settings > UniFi controller](Settings#unifi-controller).

## No doors or no users show up

- Click **Rediscover** on [Devices](Devices-Z-Wave-Deadbolts#door-mappings) and **Force User Sync** on [Test Tools](Test-Tools#quick-actions).
- Check the token's permissions. It needs to read People and Groups, Locations and Access Policy.

## The wrong doors opened, or nothing else opened

- Open [Live Events](Live-Events) and find the person's entry. Did the next rows show their group in parentheses? If not, the app couldn't place them in a group. Check their group or role in UniFi and the mapping on [User Settings](User-Settings-Keypad-PINs-and-Groups#user-groups).
- Check that the badge-in trigger is scoped to that group on the door's card.
- Keep door names identical in UniFi and in the app.

## The doorbell trigger doesn't fire

- Is the tenant's viewer picked under **answered from viewer or phone** on the doorbell trigger? Without it, a group-scoped doorbell trigger can't tell who answered.
- If the viewer list is empty, answer one call from that viewer and click **Refresh** on the trigger.
- For a call forwarded to a phone, add that number with **Add number**.
- The log explains every dropped doorbell, for example `reason_code 108 did not match the expected 107`. If a controller upgrade changed the code, add the new one to the trigger's `reason_codes` in the config.

## A door stopped auto-unlocking after a UniFi upgrade

1. In the UniFi Access activity log, an unlock the app performs reads **"Access Orchestrator remotely unlocked <door>"**. If you don't see that, the app isn't firing.
2. Check for **token rejected** on the Dashboard and replace the token if needed.
3. Click a door under **Test door unlock**. If that fails too, the problem is the token or the connection, not the rule.
4. Watch the **Events** counter while someone badges in. If it doesn't move, the event stream is down.

## Keypad PIN didn't land on the deadbolt

- Does the person's UniFi Access door access include one of the lock's trigger doors? Without that, the app won't write a code. See [who gets a code](User-Settings-Keypad-PINs-and-Groups#who-gets-a-code-on-which-lock).
- Is the lock online on the [Devices](Devices-Z-Wave-Deadbolts) tab? A sleeping or out-of-range lock gets the code once it's reachable again.
- Is the PIN already used by someone else? Duplicates are refused.

## The Z-Wave stick disappeared

- Check the USB connection and click **Refresh Ports**.
- The app re-finds a renumbered COM port on its own. If the stick truly isn't there, the Devices tab says so.
- On Windows, turn off USB selective suspend for the stick's root hub.

## Getting help

Download the support bundle with **Download Diagnostics** on the Devices tab. It includes the redacted config, connection state and recent log lines.
