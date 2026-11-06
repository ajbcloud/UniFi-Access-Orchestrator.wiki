# Test Tools

Use this tab to prove a rule works before someone tries it at the door.

![Test Tools](images/test-tools.png)

## Test configured rules

![Test configured rules](images/test-tools-test-configured-rules.png)

Every rule from your door flows is listed as a sentence, split into **Access rules** (badge-in) and **Visitor rules** (doorbell). For each one:

1. Pick a real person from the dropdown.
2. **Preflight** checks the path without sending anything: the controller is reachable, events are flowing, the door exists and is online, the person resolves to the right group, a matching rule exists, and the self-trigger guard is set.
3. **Simulate** pushes a realistic event through the same path a real badge tap takes. By default it's a dry run and no door actually opens.
4. Tick **Execute real unlock against controller** if you want the door to physically unlock during the test.
5. **Customize** lets you edit the simulated payload.

**Why a passing test can still fail at the door** explains the gaps a simulation can't cover, like a reader that's offline or a credential UniFi itself denies.

## Test door unlock

![Test door unlock](images/test-tools-test-door-unlock.png)

Click a door to send it a real remote unlock right away. This is the quickest way to tell whether a problem is the API token and controller connection, or the automation itself.

## Event simulation

![Event simulation](images/test-tools-event-simulation.png)

Build an event by hand: choose the **event type** (door unlock or doorbell answered), the **location**, and the **user** (or no user), then click **Simulate Event**. Watch the result on [Live Events](Live-Events).

## Quick actions

![Quick actions](images/test-tools-quick-actions.png)

- **Force User Sync** pulls people and groups from the controller now.
- **Reload Service** re-reads the config.
- **Refresh Health** updates the health numbers on the Dashboard.

## Connectivity test

![Connectivity test](images/test-tools-connectivity-test.png)

**Test Connection** checks the controller and token without leaving the page.

## Diagnostics: recent raw events

![Raw events](images/test-tools-diagnostics-recent-raw-events.png)

An advanced view of the raw JSON the controller sent. It's handy for confirming what a new controller version is sending after an upgrade. Collapsed by default.
