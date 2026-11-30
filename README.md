# (better) ESP3D — Marlin WebUI 3.1.0.M2.2

<img src="images/better-esp3d.svg" alt="(better) ESP3D" width="80" height="80">

## A better ESP3D printer interface

**(better) ESP3D** is a community fork of [ESP3D-WEBUI](https://github.com/luc-github/ESP3D-WEBUI/tree/3.1), focused on making everyday Marlin printing easier. It builds on the work of Luc Lebosse and the upstream contributors.

### What changed

- **Print from the file list:** upload G-code to the ESP32 SD card and choose **Print**, with a confirmation naming the file.
- **Follow the current job:** acknowledged file progress, Pause, Resume and Cancel beside the job status.
- **Find controls quickly:** Print, Prepare, Temperatures and Console tabs, labeled buttons, file search, icons and a responsive layout.
- **See connection and temperature information:** a connection indicator, nozzle/bed readings and clear status or fault messages.
- **Respect active streams:** file mutations and manual preparation controls lock during streaming; automatic polling handles the firmware's UART ownership response.

The redesigned workspace targets **Marlin with an ESP32 directly connected to its own SD card**. It starts jobs with `[ESP700]/SD/<file>` and reads/controls them through `[ESP701]`. Pause, cancellation and fault behavior depend on the installed ESP3D firmware; this project changes the browser interface. The existing dashboards for other firmware targets remain available, but were not validated as part of this redesign.

### One file to install

The main UI remains a **single self-contained `index.html.gz`** with its HTML, CSS, JavaScript and icons inside. Upload it to ESP3D's internal Flash filesystem. It runs without a separate web server or SD-hosted frontend assets.

`preferences.json` stores editable settings separately so UI updates can preserve your choices. Optional camera and recovery pages are separate utilities, not dependencies of the main dashboard.

See [installation and printing](docs/BETTER_ESP3D.md) for firmware requirements, build commands, limited-flash installation and control behavior. If the dashboard goes blank on an iPhone, see [WebSocket troubleshooting for proxied Wi-Fi](docs/BETTER_ESP3D.md#troubleshooting-a-blank-iphone-dashboard-behind-a-proxy). See [the UI review](docs/WEBUI_REVIEW.md) for implementation details and validation boundaries.

## Build and preview

With Node.js 24 installed, run these commands from the repository root to start the Marlin dashboard with the mock printer:

```sh
npm ci
npm run dev-printer-marlin
```

Open the [local dashboard](http://localhost:8088/#/dashboard). To build the Marlin bundle, run `npm run printer-marlin`. The installable file is [dist/Printer3D/Marlin/index.html.gz](dist/Printer3D/Marlin/index.html.gz). Use `npm run buildall` to build every target.

[Project license](LICENSE) · [Contributors](.all-contributorsrc)
