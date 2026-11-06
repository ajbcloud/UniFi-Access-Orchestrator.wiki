# Automations (Door Flows)

All automation is built on this tab. Each door gets one card, and each card reads like a sentence: **when** someone enters (or a doorbell is answered) at this door, **do** these actions.

![Automations tab](images/automations.png)

## The header

- **Auto-sync** shows whether the app is checking for config and controller changes in the background, and when it last did.
- **Refresh** reloads the cards from the running config.
- **Reload** tells the service to re-read its config. You'll rarely need it, because saving a card applies the change right away.

## Add a door

Scroll to the bottom, pick a door in **pick a door to configure**, and click **Add Door Flow**. The list only shows doors that don't have a card yet.

![Add a door flow](images/automations-add-door-flow.png)

The card header shows the door name and a short summary like `[ 10 doors ]` or `[ 1 deadbolt ]`. Each card has its own **Save** and **Remove**. Changes on a card aren't live until you click that card's **Save**.

## Badge-in triggers

A badge-in trigger runs when UniFi grants entry at the door by any credential: NFC card, PIN, face, mobile or TouchPass.

![A badge-in trigger](images/automations-entry-trigger.png)

**WHEN** picks who it applies to:

| Choice | Runs for |
|--------|----------|
| everyone | Every granted entry, even if the person isn't in any group |
| any group | Anyone who matches some UniFi group |
| a group name, like `suite_100` | Only members of that group |

The group list appears only after the app has found groups on the controller. Groups use the short names from [User Settings](User-Settings-Keypad-PINs-and-Groups#user-groups).

A door can have several badge-in triggers, one per group, so each tenant gets their own path. When there's more than one, the card reminds you to scope each one to a group. A trigger set to **everyone** always runs in addition to the group ones.

## Doorbell triggers

Click **+ add doorbell trigger** to handle visitors buzzed in at an intercom. It runs when the call is answered and the door is unlocked for the visitor.

![A doorbell trigger](images/automations-doorbell-trigger.png)

**answered from viewer or phone** is the important part. A UniFi Intercom Viewer answer doesn't say which person answered, only which viewer. Pick the tenant's viewer from the dropdown and click **Add** so the app knows a call answered there belongs to this group. Without a viewer, a group-scoped doorbell trigger can't tell who answered and won't fire.

- The viewer list comes from the controller. If it's empty, answer one test call from that viewer and click **Refresh**.
- Viewers are saved by their UniFi id, so renaming one in UniFi doesn't break the trigger.
- One viewer can be picked on several tenants' triggers, for a front desk that answers for more than one tenant. The card marks it with "(also ...)".
- **Add number** handles a call forwarded to a phone. Type the number in any format, for example `(305) 555-0142`, and it's stored in international format. The number shows as a chip with a phone icon.
- A member of the group who unlocks the door remotely from the UniFi app also runs the trigger. There's nothing to set up for that.

The footer shows the reason code the trigger listens for (107 is a normal answered call). You'll only change that if a controller upgrade starts sending a different code. See [Troubleshooting](Troubleshooting).

## Actions

Click **+ add action** inside a trigger to add one.

### Unlock other doors

Pick a door with **+ door**. Each target door gets its own timing:

- **debounce**: seconds to ignore repeat triggers for this door. The default is 8.
- **delay**: seconds to wait before unlocking. Handy for a door down the hall, so it isn't unlocked and re-locked before the person reaches it.

This sends a momentary UniFi unlock. The door re-locks on its own UniFi timer. The app never sends a lock command to a UniFi door.

### Retract deadbolt

Available once a Z-Wave deadbolt is paired on the [Devices](Devices-Z-Wave-Deadbolts) tab.

![Retract deadbolt action](images/automations-retract-deadbolt.png)

- Pick the lock on the right.
- **after unlock**: **stay unlocked** leaves the bolt open until something locks it. **relock after** re-locks it after the number of seconds you set.
- **advanced** options:
  - **require result**: only act on a granted entry (`ACCESS`).
  - **mirror unlocks**: also open the deadbolt when UniFi itself unlocks the door, such as an unlock schedule or a manual unlock in the UniFi app.
  - **relock cooldown**: a short pause after a relock before the bolt can be pulled again.

Two different doors can drive the same deadbolt in different ways. For example, the front door can leave it open while a side door re-locks it after 30 seconds.

When a deadbolt is attached to a door, the card adds a note: **keypad PINs on this deadbolt follow UniFi access to this door**. That means a person only gets a keypad code on this lock if their UniFi access includes this door. See [User Settings](User-Settings-Keypad-PINs-and-Groups).

## Tips

- Keep door names the same in UniFi and in the app. Matching falls back to the door name when ids differ.
- Use the [Visual Designer](Visual-Designer) to double-check what you built.
- Use [Test Tools](Test-Tools) to fire a test before trying a real badge.
