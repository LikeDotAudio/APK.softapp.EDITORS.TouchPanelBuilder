# Contracts — EDITORS.TouchPanelBuilder

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Panel model and block

`{id, name, room, width, height, screenPreset, theme, savedLooks, pages, widgets: [{id, type, label, x, y, w, h, page, address, channel, style?, behavior?, lookId?, field?, bindings}]}`; block type `touch_panel` ([`js/touchPanelHost.js:11`](../../js/touchPanelHost.js#L11)).

## Frame export

`panelToFrame(panel)` makes a Gui_Frames `OcaBin` document; `frameToPanel` reads it back ([`js/frameExport.js:383`](../../js/frameExport.js#L383), [`js/frameExport.js:528`](../../js/frameExport.js#L528)).

## Bus: running a panel

| Topic | Payload | Retained | Kept by |
|---|---|---|---|
| `…/Gui/TouchPanels/<key>/<control>/config` | `{"komand_handler": {…}}` for KOMAND | no | [`js/runPanel.js:9`](../../js/runPanel.js#L9) |
| `…/Gui/TouchPanels/<key>/<control>` | `{"value": X}`; a press sends true then false | no | [`js/runPanel.js:23`](../../js/runPanel.js#L23) |
| `<control topic>/State` | last commanded lamp state | yes | [`js/runPanel.js:105`](../../js/runPanel.js#L105) |
| `APK.audio/Gui/TouchPanels/<identity>/Saved` | the saved panel of one box | yes | [`js/savedPanel.js:5`](../../js/savedPanel.js#L5) |
| the box's `/Reply` | `{command, raw | done | error, correlation_id}` | n/a | [`js/everything.js:10`](../../js/everything.js#L10) |


## HTTP

| Request | Use | Kept by |
|---|---|---|
| `GET /api/instrument/api` | models and variables (WEB.OsApi) | [`js/library.js:9`](../../js/library.js#L9) |
| `GET /api/bim/instances`, else `/api/devices` | bench and liveness | [`js/library.js:54`](../../js/library.js#L54) |
| `GET /api/instrument/families` | what each family is | [`js/tracePanel.js:6`](../../js/tracePanel.js#L6) |


## Link

`?model=&family=&serial=&resource=&placement=&page=` ([`js/devicePanel.js:586`](../../js/devicePanel.js#L586)). Window messages to the OS shell use `apkos:` types ([`js/touchPanel/tableFrame.js:185`](../../js/touchPanel/tableFrame.js#L185)).

## IFC twin

The panel is an `IfcUnitaryControlElement` CONTROLPANEL; the layout is a hash and a document reference ([`js/touchPanelIfc.js:3`](../../js/touchPanelIfc.js#L3)).

## Config

`config/discovered.json`: `kinds` and `broker_urls` ([`config/discovered.json:10`](../../config/discovered.json#L10)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `touch_panel`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/touchPanelApp.js:88`](../../js/touchPanelApp.js#L88)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| SCPI (Standard Commands for Programmable Instruments) | the commands bound to controls |
| MQTT | control topics |

## HTTP requests of the running panel

Where a second path is given, the app tries it after the first.

| Request | Use | Kept by |
|---|---|---|
| `GET /api/instrument/panel?model=` then `/api/os/instrument/panel` | the panels a device presents (`panels[]`) | `js/runner.js:59`, `js/touchPanel/openSave.js:145` |
| `GET /api/instrument/status?protocol=&resource=&model=&serial=` | the state of one box | `js/runner.js:74` |
| `GET /api/instrument/api?model=&family=` then `/api/os/instrument/api` | the variables of a model | `js/runner.js:657` |
| `GET /api/bim/parts/{id}` | a BIM part and its panel template | `js/devicePanel.js:629` |
| `GET /api/os/captures/reads?device=&since=&limit=8000` | the recorded readings | `js/runner.js:679` |
| `GET /FrontEnd/api/tree.json` then `/api/os/tree/FrontEnd` | the widget looks | `js/lookLibrary.js:15` |

## Run page (`run.html`)

| Item | Contract | Kept by |
|---|---|---|
| Query | `model`, `family`, `serial`, `resource`, `protocol`, `placement`, `page`, `bim`, `embed=1`, `preview=1`, `frame`, `tabs=0` | `js/devicePanel.js:586`, `js/runner.js:742` |
| A box with a serial, opened on its own | goes to `/APK%3AOS/index.html?solo=Device_Consoles&device=<serial>` | `js/devicePanel.js:615` |
| Host message in | `{type:'apk:run-frame', frame}` | `js/runner.js:769` |
| Messages out | `{type:'apk:run-ready' \| 'apk:run-page', frame, page}` | `js/runner.js:753`, `:846` |

## Other window messages and files

| Item | Contract | Kept by |
|---|---|---|
| `/FrontEnd/apkos-frame-host.html` | sends `apkos:frame-host-ready`; receives `{type:'apkos:render-frame', layoutJson, filePath}` | `js/touchPanel/tableFrame.js:184` |
| To the OS shell | `{apkos:'device', action:'open-console', prefix, label}` | `js/touchPanel/variables.js:289` |
| Downloads and open | block `.json`, `.ifc` twin, `<name>.frame.json`; open takes all three | `js/touchPanel/tableFrame.js:168`, `:227` |
| Readings file name | `<model>_<serial or resource>_<what>_<time>` | `js/everythingView.js:37` |
| Browser storage | `localStorage` `apk.everything.logTime` (`0` = linear time) | `js/everythingView.js:148` |
| `config/discovered.json` | also `panel_wait_ms` and `saved_wait_ms` | `js/touchPanel/openSave.js:73` |
