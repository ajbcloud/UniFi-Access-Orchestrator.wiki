# User Settings (Keypad PINs and Groups)

This tab has two jobs: giving people a keypad PIN on the deadbolts, and naming your UniFi groups.

![User Settings](images/user-settings.png)

## Keypad users

![Keypad users](images/user-settings-keypad-users.png)

**One PIN per person.** When you save a PIN, the app:

1. Writes it to every paired deadbolt the person is allowed to open.
2. Sets the same PIN as the person's UniFi Access PIN, so their UniFi PIN and their deadbolt PIN always match.

PINs are 4 to 8 digits. The note above the table lists which doors control which lock, for example `Suite 100 Deadbolt → Suite 100`.

### Set a PIN

1. Pick the person in **pick a user**. The list only shows people who don't have a keypad PIN yet.
2. Type the PIN.
3. Click **Save PIN**.

The person then shows in the table with their group, a masked PIN, and the locks the PIN was written to. A green **UniFi** tag means the PIN also matches their UniFi Access PIN.

A PIN that someone else already uses is refused right away, because both UniFi and the locks reject duplicates.

### Who gets a code on which lock

A person gets a code on a deadbolt only when their **UniFi Access door access** includes at least one of that lock's trigger doors. The trigger doors are the doors whose cards have a **retract deadbolt** action for that lock on the [Automations](Automations-Door-Flows) tab. If a lock has several trigger doors, access to any one of them is enough.

In practice that means a person needs an access policy in UniFi Access that covers the trigger door. A UniFi PIN alone isn't enough.

One limit to know: the deadbolt doesn't follow UniFi **schedules**. A deadbolt PIN works 24/7 even if the person's UniFi access is limited to business hours.

### Changing and removing PINs

Once an [admin PIN](Settings#security) is set:

| Action | Needs |
|--------|-------|
| Set a person's first PIN | Nothing extra |
| Change an existing PIN | The admin PIN, or that person's current PIN |
| Remove a person with **Remove** | The admin PIN |

Clicking **Remove** first asks you to confirm. The code comes off every lock, and the person's UniFi PIN is left alone.

![Remove confirmation](images/user-settings-remove-confirm.png)

Then the admin PIN prompt appears:

![Admin PIN prompt](images/user-settings-admin-pin-prompt.png)

### Automatic removal

You don't have to clean up codes by hand. A few seconds after any access change in UniFi (usually 15 to 20 seconds), the app reconciles:

- Access to the trigger door taken away: the code comes off that lock.
- Person disabled in UniFi: the code comes off every lock.
- Person deleted from UniFi: the code comes off every lock and their PIN record is pruned.

The app only removes a code when UniFi clearly says the person no longer has access. If the controller can't be reached or returns incomplete data, nothing is removed, so a network hiccup can never wipe your codes.

Every PIN add, change and removal is written to a tamper-evident audit log. View it under [Settings > Security](Settings#security).

## User groups

![User groups](images/user-settings-user-groups.png)

Each UniFi group appears on the left. On the right you can give it a short logical name used in rules and logs, for example `Brightline Dental → suite_100`. Leave a box empty to use the UniFi name as is. Click **Save Group Mappings** when you're done.

> In newer UniFi versions, groups appear in the portal as **Roles**. A person's role is what the app reads as their group.

If a person is in more than one group, the app uses only one of them. Keep each person in one tenant group to avoid surprises.
