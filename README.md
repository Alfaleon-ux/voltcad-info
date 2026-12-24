<div align="center">

<img src="icon.png" width="96" alt="VoltCAD Logo">

# VoltCAD

**Electrical CAD in the browser: IEC 60617 drawings, live circuit simulation and print-ready sheets, on a Rust core.**

[**Open VoltCAD**](https://www.voltcad.sproject.id) · [**Open VoltLEARN**](https://www.voltlearn.sproject.id) · [The Volt Fams](https://www.volta.sproject.id) · [Changelog](CHANGELOG.md)

[![Version](https://img.shields.io/badge/version-2.9.0-E8E8E8?style=flat-square)](CHANGELOG.md)

[![Rust](https://img.shields.io/badge/Rust-2024%20Edition-000000?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![WebAssembly](https://img.shields.io/badge/WebAssembly-wasm32-654FF0?style=flat-square&logo=webassembly)](https://webassembly.org/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare)](https://workers.cloudflare.com/)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-EA4AAA?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/Alfaleon-ux)
[![Saweria](https://img.shields.io/badge/Donate%20(ID)-Saweria%20QRIS-FAAD14?style=flat-square)](https://saweria.co/Voltcad)

<br>

<img src="shots/simulation.webp" alt="VoltCAD 2.1.1 running a direct-on-line motor starter" width="900">

</div>

---

> This repository holds the documentation, changelog and screenshots. The source code is not public. Bug reports and symbol requests are welcome in [Issues](https://github.com/Alfaleon-ux/voltcad-info/issues).

## The apps

| App | What it is |
|-----|------------|
| [**VoltCAD**](https://www.voltcad.sproject.id) | The web CAD: Next.js, React and Konva on the Rust core compiled to WebAssembly. Google sign-in and cloud workspaces, or a local preview without an account. |
| [**VoltLEARN**](https://www.voltlearn.sproject.id) | Lessons, component studies, fault cases, quiz and glossary. No account needed. |
| [**The Volt Fams**](https://www.volta.sproject.id) | The page that introduces both, with the prices of VoltCAD Pro. |
| **Desktop app** | [`egui`](https://github.com/emilk/egui) app that holds the CAD and the lessons. No packaged release yet. |

VoltCAD and VoltLEARN share one version number and speak English, Indonesian, Japanese, Chinese, Spanish and German. (Lesson, case and quiz texts are in English and Indonesian.)

## New in 2.5

- **Notifications.** A bell shows the latest update, who is online in your workspace, the last automatic save and your recent sign-ins with their times.
- **Automatic saving for Pro.** A project you saved once is saved again every 20 seconds while it changes.

## New in 2.4

- **Pro codes.** Enter a code in the Pro window, or open a `?redeem=` link, and the days of Pro in the code are added to your account.

## New in 2.3

- **Help & feedback in both apps.** Report a problem, suggest an update, star the project with a live count from GitHub, or write to support@sproject.id for business.

## New in 2.2

- **A layout for each device.** Computers and tablets draw, edit and view; phones view. A tablet gets a tool rail, a bar of actions beside the drawing and a menu under a held finger; a phone gets the sheet, its details and a bar at the bottom.
- **VoltLEARN on phones and tablets.** The sections sit in a bar with icons, and the lists open over the page.
- **Drawing sheets are made on the server** (2.1.3), so the unmarked drawing of a Free account never reaches the browser.
- **Watermark on Free drawings.** Voltå and a line of text run faintly across the whole sheet. Since 2.1.1 a Free sheet is saved as one picture with the watermark in it, so there is no layer to delete.
- **Exports in your language.** Title block, legend, component names and BOM follow the language setting.
- **Right-click menu** that follows the command, the selection or the empty sheet, and **standard CAD hotkeys** for macOS and Windows (press `?` in the editor for the list).
- **New Pro window**, and one size for every button, tab and field.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Drawing, single-line diagrams, simulation | Full | Full |
| Cloud projects | 5 (20 MB) | 100 (200 MB) |
| Local `.voltcad` files | Unlimited | Unlimited |
| Drawing sheets | PDF, a picture with the VoltCAD watermark | PDF and SVG, clean vector with company name and logo |
| BOM | CSV | CSV and Excel |
| Collaborators | 1 viewer | 10 editors |

## Highlights

### 1. Electrical CAD & Multi-Sheet Drafting
- **IEC 60617 Symbols & Datasheet-Backed Parts:** Configure push-buttons (NO/NC, spring return/push-push, cap color), pilot lamps (IEC 60757 letter codes), thermal overload relays (LRD range, `Ir` setting, trip class, manual/auto reset), 3-wire proximity/photo sensors (PNP/NPN, NO/NC), timers, breakers, fuses, contactors, and 3-phase motors.
- **Smart Drafting & Group Editing:** Orthogonal wiring, auto-wire (desktop), box/crossing selection, group move/rotate/mirror, copy/cut/paste with automatic designator renumbering, and obstacle-aware label placement.
- **Multi-Sheet & Cross-References:** Nets with matching names connect across sheets; electrical rules checks (ERC/DRC) detect shorts, floating pins, duplicate designators, dangling wires, and orphan contacts.
- **Electronics & Instrumentation (simulated):** Logic gates, flip-flops, 555, thyristor and triac, an oscilloscope and digital meters that show live on the sheet, and ISA-5.1 style transmitters, controllers, valves and tanks joined by their loop number.
- **Versioned Library Packs (`.voltlib`, desktop):** Install, update, downgrade, disable, or export custom symbol and isometric component packs with schema validation before installation.
- **Single-Line Diagrams (SLD, web):** Sheets of their own with single-line symbols, in the same project as the circuit sheets; the BOM counts a device drawn on both once.
- **Drawing Sheets A4 to A0 (web):** PDF and SVG with an ISO 5457 frame and grid, a title block with ISO 7200 fields, an automatic legend and drawing notes. (Laid out after these standards; not a certification.)
- **Undo/Redo, right-click menu and hotkeys (web):** One history for every change to the drawing; AutoCAD and KiCad style keys, with ⌘ on macOS and Ctrl on Windows.
- **Exports in six languages:** Multi-page PDF (one page per sheet with coil↔contact cross-references), SVG (Pro), and a formula-injection-safe BOM as CSV or Excel.

### 2. Real-Time MNA Simulation & Oscilloscope
- **Modified Nodal Analysis (MNA) Solver:** Simulates AC/DC power and control circuits with realistic contactor pickup/dropout delays, thermal overload curves, fuse blowing, timer relays, and 3-phase motor stall/phase-loss behavior.
- **Interactive Live Controls:** Click breakers, emergency stops, push-buttons, fuses, and overload resets directly on the schematic while it runs. The desktop app also sets the speed from `0.5×` to `5×`.
- **Phase Colour Schemes & Live Scope (scope: desktop):** Switch between IEC, US/Indonesian, and Okabe-Ito color-blind-safe phase schemes (with striped PE earth conductors), inspect live hover readouts, and plot waveforms in the built-in oscilloscope.

### 3. Interactive Learning Hub
- **18 Structured Lessons & Examples:** Includes DOL 3-phase motor starter, Star-Delta starter, Forward/Reverse with interlock, On-delay timer, and RC low-pass filter.
- **Assembled & Exploded Isometric Component Studies:** Interactive 3D-projected isometric breakdowns for 6 industrial Schneider Electric components (`LC1D09` contactor, `iC60N C16` MCB, `LRD10` overload relay, `GV2ME10` motor breaker, `XB5AA31` push-button, `XB5AS8445` emergency stop) with synchronized pin/part highlighting and PDF/SVG export.
- **Fault-Finding Cases (`LFE-084`–`LFE-091`):** Practice diagnosing hidden faults inside the real simulator using meters and oscilloscope traces.
- **Glossary & Question Banks (EN / ID):** 160 ANSI/IEEE C37.2 device numbers, 190 electrical terms, 114 industry terms, and more than 2,400 randomized quiz questions over 30 lessons.

### 4. Web & Multi-Tenant Cloud
- **Cloudflare Workers + D1 Web Edition:** Google OAuth2/OIDC (PKCE) authentication, shared team workspaces, email invitations, role-based membership, optimistic revision locking, and CSP-hardened static WASM serving.

### 5. Privacy & Security
- **No in-app tracking.** A drawing is sent to the server when it is saved to the cloud or exported; for an export it is not stored.
- **Defensive File Handling:** Strict validation and size caps (20 MB) protect against malformed or hostile `.voltcad` and `.voltlib` files; atomic writes prevent truncated saves.
- **Local Troubleshooting (desktop):** Built-in rule-based diagnostics run completely locally; no circuit data is sent to any AI service.

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="shots/editor.webp" alt="Editor" width="100%">
      <br><sub><b>Editor</b>: sheets, IEC symbols, properties and checks</sub>
    </td>
    <td align="center" width="50%">
      <img src="shots/export.webp" alt="Drawing sheet" width="100%">
      <br><sub><b>Drawing sheet</b>: ISO 5457 frame, title block, legend and the Free watermark</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="shots/voltlearn.webp" alt="VoltLEARN" width="100%">
      <br><sub><b>VoltLEARN</b>: 30 lessons with live circuits</sub>
    </td>
    <td align="center" width="50%">
      <img src="shots/glossary.webp" alt="Glossary" width="100%">
      <br><sub><b>Glossary</b>: 464 ANSI, electrical and industry terms</sub>
    </td>
  </tr>
</table>

---

## Support VoltCAD

VoltCAD is free to use, with an optional Pro plan. If VoltCAD helps your engineering work, classroom teaching, or learning, you can support ongoing development, new IEC symbol libraries, and interactive lessons:

- **International:** [Sponsor on GitHub Sponsors](https://github.com/sponsors/Alfaleon-ux)
- **Indonesia (QRIS, GoPay, OVO, DANA):** [Dukung lewat Saweria](https://saweria.co/Voltcad)

You can also help by starring the repository, sharing VoltCAD, or reporting bugs and symbol requests via the in-app Feedback Hub.
