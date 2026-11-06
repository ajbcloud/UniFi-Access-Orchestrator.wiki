# Devices (Z-Wave Deadbolts)

The Devices tab is the hardware side: the Z-Wave USB stick, pairing deadbolts, and the list of doors the controller reported.

![Devices](images/devices.png)

## Deadbolts (Z-Wave)

![Z-Wave section](images/devices-zwave.png)

### Connect the Z-Wave stick

1. Plug the Z-Wave USB stick (for example a Zooz ZST39) into the orchestrator machine.
2. Click **Refresh Ports** if it doesn't show up.
3. Pick its port in **serial port**. Likely Z-Wave sticks are marked.
4. Tick **enable** and click **Save**.

The app remembers the stick's USB identity. If Windows later renumbers the port (COM3 becomes COM5 after a reboot or a different USB hub), the app finds the same stick again on its own and logs the change. If a stick keeps dropping on Windows, turn off USB selective suspend for its root hub in Device Manager.

### Pair a deadbolt

After the port is saved, the **Deadbolt** area offers **Add a deadbolt**.

1. Pick the manufacturer and model, and give the lock a name.
2. Click **Pair this deadbolt**. When the panel says it's waiting, put the lock in pairing mode. On a Schlage keypad: enter the 6-digit programming code, press the Schlage button, then press **0**. Other models show their own steps in the panel.
3. Keep the lock within a few feet of the stick while pairing.
4. When asked, type the **5-digit PIN** from the label on the lock body (it's also on the box). This sets up secure (S2) pairing.
5. After **Paired!**, the panel shows the bolt state, battery and link, with **Test Lock** and **Test Unlock** buttons.

To remove a lock, click **Unpair** and put the lock in exclusion mode the same way you started pairing.

If pairing says the lock joined **without S2 security**, the label PIN was probably mistyped or the signal was weak. Unpair, move the stick closer, and pair again.

> The app stores the Z-Wave security keys in its config file after the first pairing. Back up the config and never delete `devices.zwave.security_keys`, or every lock will need to be excluded and paired again.

### Other tools here

- **Health Check** pings a lock and reports round-trip time, signal and route quality.
- **Re-interview** refreshes what the stick knows about a lock.
- **Download Diagnostics** saves a support bundle with the redacted config, connection state and recent log lines.

## Door mappings

![Door mappings](images/devices-door-mappings.png)

Every door the controller reported, with its UniFi id and status. Click **Rediscover** after adding or renaming a door in UniFi. Door flows match by id first and fall back to the door name, so keep names identical between UniFi and the app.
