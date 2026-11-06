# Visual Designer

The Visual Designer draws every door flow as a map. It's read-only on purpose: all edits happen on the door's card on the [Automations](Automations-Door-Flows) tab, so there's only ever one place a rule lives.

![Visual Designer](images/visual-designer.png)

## Reading the map

From left to right:

- **Trigger** and **Door** nodes: the doors whose events start a flow.
- **Group** nodes: the group the flow applies to.
- **Unlocks** and **Deadbolt** nodes: what happens.

Line colors match the legend on the right. These are the default UniFi colorway in light mode; other themes use their own shades.

| Color | Meaning |
|-------|---------|
| Yellow-green | Badge-in (NFC, PIN, face, mobile) |
| Red | Doorbell (buzz-in). The label shows any delay, like `buzz-in / 2s` |
| Green | Unlock other doors |
| Orange | Deadbolt retract |

## Details

Click any node or line to list the flows that touch it. Each detail links straight to the door's card so you can make the change there.

![Node details](images/visual-designer-node-detail.png)

## Controls

- **+** and **-** zoom in and out. The mouse wheel works too.
- **Fit** sizes the whole map to the window.
- **Arrange** lays the nodes out again automatically.
- Drag a node to move it. Positions are remembered in that browser.
