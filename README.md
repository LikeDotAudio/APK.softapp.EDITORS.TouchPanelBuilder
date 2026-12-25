# EDITORS.TouchPanelBuilder — Touch Panel & Control Surface Designer

**Documents:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

Design a touch panel on the real glass of a real panel, wire any control to anything a device on the bench can be told to do, dress it in any look from the widget library or a vintage console, and hand it to the OS as a frame it runs.

| | |
|---|---|
| **Opens** | the OS shell (Design → Surfaces & Controls), or `index.html` standalone; `run.html` runs a panel |
| **Reads** | the instrument library through WEB.OsApi (`/api/instrument/api`, `/api/devices`), the bench through DATABASE.server.BIM (`/api/bim/instances`), the widget library (`/FrontEnd/api/tree.json`), devices' presented panels on the bus |
| **Writes** | a `touch_panel` block to the CAD (`cad.like.audio/host@1`), standalone the `.json` beside its `.ifc` twin (Save Model: the panel an IfcUnitaryControlElement CONTROLPANEL in its room, the layout by hash, `js/touchPanelIfc.js`), a Gui_Frames `.frame.json`, a device's saved panel retained on the bus |
| **Build** | none — plain ES modules; `npm test` (node's own runner) |
| **Ships** | baked into WEB.Frontend-Assets (`up-stack.sh WEB.Frontend-Assets`), served at `:8080/Softapps/EDITORS/EDITORS.TouchPanelBuilder/` |

## In one screen

- **Left — Control Devices.** Online and recently online boxes pinned at the top (orange = status unknown), offline ones kept greyed so bindings survive, then the whole instrument library by family. Drag a device onto the glass to bring its whole palette; ▣ opens a box's own panel in the OS.
- **Centre — the glass.** True resolution (1280 × 800 …) scaled to fit; page tabs across the top; ⚙ Engine glass draws the page with the real widget engine.
- **Right — Controllable Variables.** Per device its ins and outs, then Set / Do / Rig / Get / Nab and their sub-categories; every level is a grab bag (⊞).
- **Bottom — the schedule.** Every control's address, bindings, place and size; pops out; each row opens a Look and a Behaviour editor.

**Edit on a device's window opens exactly that panel.** The ✏️ Edit of a device window (or of one card's window, on that card's page) opens the panel the window shows: the device's own frames, one page per frame named after its card, each field one control carrying the frame field whole, drawn on the engine glass by the same widget engine the window uses. A control bound to an array — a row of crosspoint buttons, a crosspoint matrix — is one control with one wire per element (its channel), counted on the control (●N), on the variable (×N) and listed under it. Nothing unproven is invented: an unread value is a hazy "—". Save keeps the panel retained on the bus *as frames*, and the device's window shows those frames in place of its template's (OS Apps/Frames/bus-panels).

Wire by dragging a variable onto a control (or onto bare glass to make one), a control's ● port onto a variable, or ＋. Push and hold a control to copy it with all its wiring. When several commands can each give a control its information (two or more Get / Nab), each one is drawn as its own labelled source feeding the control from the left.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 3/3 since 2026-11-12 00:40 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
