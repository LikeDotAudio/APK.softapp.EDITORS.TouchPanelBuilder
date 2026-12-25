# Touch Panel Builder — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to design a touch panel: pages of faders, knobs, buttons and meters, each wired to an instrument variable. The page `run.html` runs a panel.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- The device library needs WEB.OsApi (`/api/instrument/api`). Open the app through the portal.
- **WARNING:** A touch on `run.html` sends a real command to the instrument. Check what the instrument drives before you touch a control.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Touch Panel & Control Surface Builder**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Touch Panel Builder](../%F0%9F%93%B8Shots/panel.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The device column says that the instrument library did not answer, which is correct here.*

| Area | Contents |
|---|---|
| Top bar | Discovered, Link, Engine Preview, Export Frame, Open, Save & Return, close |
| Second bar | Surface tag, hardware glass, device theme, looks and Add Widget |
| Left and right columns | Devices and their variables |
| Centre | Page tabs and the glass |
| Bottom | Schedule of controls, addresses and bound variables |

## Operate the app

### Design

1. Select the hardware glass.
2. Drag a control to the glass.
3. Pick a device in a column.
4. Drag a variable to the control.
5. To disconnect, double-click the wire.

### Organize

1. Select **+** to add a page.
2. Double-click a tab to rename it.
3. Push and hold a control to copy it with all its bindings.
4. Select **Looks** to apply a look.

### Run

1. Open `run.html` with the link of the box.
2. Make sure that the instrument is safe to operate.
3. Touch a control.
4. Watch the readback to confirm the change.

### Save and export

1. Select **Save & Return**.
2. Select **Export Frame** to make a frame that the OS can run.
3. Select **Link** to copy the address of the panel.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The device column shows a 404 message | The page is not served through the portal | Open it through the portal, or start WEB.OsApi. |
| A box shows orange or grey | It was not heard within the trust time | Check the box. Its saved bindings stay. |
| `run.html` says a control cannot send | No broker | Check the portal and the broker. |
| A value shows `—` | The instrument has not answered | Wait for the answer, or make the read again. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |

## Limits

- Vintage looks are color approximations, not copies of artwork.
- The `.ifc` file holds the panel device and a layout hash, not the layout.
- A value on the running panel is proven only by the answer of the unit.
