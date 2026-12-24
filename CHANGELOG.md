# Changelog

## 2.9.0: 2026-12-24

### Added
- **Slice view for component studies in VoltLEARN.** A new button beside *Assembled* and *Exploded* cuts the part open; the slider moves the cut through it. Cut material is hatched. Works for all 12 studies and in the SVG export.
- **Six new component studies:** three-phase motor, 10 × 38 fuse, control transformer, M18 inductive sensor, plug-in relay and control valve. They are generic teaching models with typical values, not products of a brand.
- **12 new lessons** (30 in all) on the example circuits of VoltCAD: single-line diagram, logic gates, 555 timer, binary counter, op-amp, DC power supply, 4-20 mA loop, level control, HIPPS, motor, relay and control valve.
- **13 new fault cases** (21 in all). Each one is simulated in a test that checks that the symptom in the text appears.
- **65 new glossary terms** (464 in all) on electronics, motors, relays, instrumentation, valves and process safety, with sources.
- **498 new quiz questions** (2,426 in all). The 12 new lessons have about 40 questions each; the older ones keep more than 100.
- All of it in English and Indonesian; the buttons and notes in all six languages.

### Changed
- The lab of a single-line diagram no longer offers to simulate it: it is a drawing only.
- The HIPPS example has more room between its pressure switches, so their tags no longer overlap.

## 2.8.0: 2026-12-24

### Added
- **Soft launch promo on all three sites:** VoltCAD Pro free for 3 months for 10 testers. VoltCAD (bar and sign-in page) and VoltLEARN show a button with a golden edge that breathes; THE VOLT FAMS has its own section after the prices. All of them open the sign-up form and disappear by themselves when it closes, at the end of 10 January 2027 (Jakarta). Accounts that already have Pro don't see the button.
- **Voltå icons for the three sites:** VoltCAD (Voltå and "CAD"), VoltLEARN (Voltå and a book) and VOLT FAMS (Voltå in front of two grey ones). They replace the names on the buttons between the sites; the name shows under the pointer and is read by screen readers.
- A VOLT FAMS button in VoltCAD and VoltLEARN.

### Changed
- The language picker in the bars shows a short code (EN, ID, JP, CN, ES, DE) and has the size of the buttons beside it. The profile form keeps the full names.
- Soft launch places go to people picked from the sign-up form, not to the first 10.

## 2.7.1: 2026-12-24

### Added
- **30 electronics symbols that simulate.** Logic in the style of IEC 60617-12 (AND, OR, NAND, NOR, XOR, XNOR, NOT, buffer, Schmitt trigger, SR, D and JK flip-flops, 4-bit counter), Zener and Schottky diodes, PNP and P-MOS transistors, thyristor, triac, optocoupler, voltage regulator, 555 timer, potentiometer, function generator and clock.
- **Oscilloscope on the sheet.** Two channels are drawn live on its own screen. Its menu shows a larger picture with Vpp, RMS and frequency, and sets time and volts per division.
- **Digital voltmeter and ammeter** that show their number on the sheet, DC or AC by themselves.
- **27 instrumentation symbols in the style of ANSI/ISA-5.1:** 4-20 mA transmitters and indicators, controllers, high-high and low-low switches, trip amplifier, 2oo3 voting, control, shutdown and blowdown valves, tank and vessel.
- **Process simulation.** Parts with the same loop number (TK101, LT101, LIC101, LV101) act on one another. Supply, draw-off, set-point, manual operation, a stuck valve and a failed transmitter can be tried while the simulation runs, explained in six languages.
- **Eight example circuits:** half adder, 555 blinker, 4-bit counter, op-amp amplifier, 5 V power supply, 4-20 mA pressure loop, tank level control and a 2oo3 overpressure shutdown. They are for learning, not verified safety designs.

### Fixed
- Transformers follow the ratio in their value. Until now every control transformer worked as 230/24V and every three-phase one as 1:1, whatever was written on it. The motor starter example now says 230/24V, which is how it is connected.
- Wires joined only by the same net name, also on different sheets, are now connected in the simulation as they already were in the checks.

## 2.6.0: 2026-12-24

### Added
- **Simulation menu on overload relays, motors and sensors.** While the simulation runs, rest the pointer on the part, hold a finger on it (tablet), or choose it from the list in *Properties*. While drawing, a right click offers it too. Opening it by hovering can be switched off. Nothing tried there changes the drawing.
- **Overload relay:** motor overload with a chosen current, phase loss, blocked motor fan, hot panel, and a stuck 95-96 contact. The menu shows the bimetal heat and when the relay will trip.
- **Motor:** shaft load from 0 to 200 %, locked rotor, blocked fan, phase loss and an insulation leak, with the winding temperature and what it does to the life of the insulation.
- **Sensors:** the value around all 29 sensors (temperature, distance, level and so on) can be changed on the web.
- **Heat time 1×, 10× or 60×.** It speeds up heat only; circuits, contacts and timers keep their own time. The web starts at 10×.
- Each event explains its cause, effect and remedy in six languages, with the formula used. These are learning models, not maker's data.

### Changed
- A running motor that loses a phase keeps turning with about 1.7 times the current, until its protection trips. It still cannot start on two phases.

## 2.5.0: 2026-12-24

### Added
- **Notifications:** the latest update, collaborators who come online, sign-ins with their time (also on another device), and the last automatic save.
- **Automatic saving (Pro):** every 20 seconds, for projects saved at least once. It stops when someone else saved a newer version. Can be switched off in the workspace preferences.

### Changed
- VoltCAD and VoltLEARN answer only on their sproject.id addresses.

## 2.4.0: 2026-12-24

### Added
- **Pro codes.** A signed-in person enters a code in the Pro dialog (or opens a `?redeem=` link) and gets the days of Pro the code names, added after their current Pro. Each code works once per account, up to its number of people and until its last day.
- Direct links: `/?redeem=CODE` (code filled in) and `/?redeem` (Pro window).

## 2.3.1: 2026-12-24

### Fixed
- The star count was missing on the live sites, because GitHub refuses Cloudflare's shared addresses.

## 2.3.0: 2026-12-24

### Added
- **Help & feedback in VoltCAD and VoltLEARN:** report a problem, give feedback or suggest an update, without an account and in six languages. The window shows which details go along (version, device, language, browser).
- **Star button** that opens the public GitHub repository and shows GitHub's own number of stars.
- **Contact for business:** support@sproject.id.

## 2.2.0: 2026-12-24

### Added
- **Each device has its own layout.** The app looks at how a device is operated and how large its screen is, not at the width of the window.
- **VoltCAD on a phone is for viewing:** open a drawing, move and zoom, switch sheets, tap a part for its details, and read the BOM and checks. Drawing, simulation and export need a tablet or a computer.
- **VoltCAD on a tablet draws with a finger or a pen:** a tool rail, actions beside the drawing (finish, rotate, duplicate, delete), selecting several, and the menu under a held finger. Parts, wire corners and notes are put down on lifting the finger, and a line near a pin goes to that pin.
- **VoltLEARN on phones and tablets:** sections in a bar with icons, and lists that open over the page.

### Fixed
- Zooming with two fingers no longer puts down a part or a wire corner.
- In a view-only drawing, a finger that starts on a part now moves the view.

## 2.1.3: 2026-12-24

### Changed
- **Drawing sheets are made on the server.** The server looks up the plan and gives a Free account only the picture with the watermark; the code that draws clean sheets is no longer in the browser. The drawing is sent for the export and preview and is not stored. Exporting now needs a connection.
- A Free PDF holds up to 100 sheets.

## 2.1.2: 2026-12-24

### Changed
- **SVG export is part of Pro.** An SVG is the easiest file to edit, so Free drawings are saved as PDF only.

## 2.1.1: 2026-12-24

### Changed
- **Free drawings are saved as one picture per sheet** (PDF and SVG, up to 200 dpi) with the watermark in the same pixels, and the preview is a picture too. Text in them can no longer be selected. Pro keeps clean vector files.
- Japanese and Chinese text in Free PDFs no longer depends on the fonts of the PDF reader.
- README, screenshots and repository notes describe VoltCAD web, VoltLEARN and the plans as they are now.

### Fixed
- The export window fills the width of a phone.

## 2.1.0: 2026-12-24

Minor release for VoltCAD and VoltLEARN. Files from earlier versions open unchanged.

### Added
- **Watermark on Free drawings:** Voltå and a line of text run diagonally across the whole sheet in PDF and SVG, in the language of the app. Pro drawings carry none.
- **Exports in six languages:** title block, legend, component names, watermark and the BOM (panel, CSV and Excel) follow the language setting. The PDF now shows Japanese and Chinese.
- **Right-click menu** on the drawing: it follows the running command, the selection or the empty sheet, and shows the hotkeys. Paste lands at the pointer.
- **Standard CAD hotkeys** for macOS and Windows.
- **Upgrade section** on the intro site; its button opens the Pro window in VoltCAD, also after signing in.

### Changed
- **Pro window:** Free and Pro side by side, one price at a time, and bars for what the plan has used.
- Every button, tab and field has one size (34 px high, 44 px on touch screens) on VoltCAD and VoltLEARN.

## 2.0.0: 2026-12-23

Major release: the web app is now only the CAD, rebuilt with Next.js, React and Konva, and the learning features move to their own site, VoltCAD Learn. Projects from earlier versions open unchanged. The desktop app keeps both.

### Added
- **Undo/Redo (web)** for every change to the drawing.
- **Single-line diagrams (SLD):** a sheet kind with its own single-line symbols, next to the circuit sheets of the same project.
- **BOM panel (web)** that follows the drawing: click a tag to find the device. CSV is free, Excel is Pro.
- **Drawing sheets A4 to A0 (web):** PDF and SVG with an ISO 5457 frame, grid and centring marks, a title block with ISO 7200 fields, an automatic legend and notes.
- `voltcad-engine`: the Rust core for the browser. The simulation on the web uses the same solver as the desktop app.

### Changed
- The web page loads a 1.2 MB engine instead of a 6.8 MB app.
- Glossary, quiz, lessons, study components and fault finding: now in VoltCAD Learn, without an account.
- The phase colours saved in the workspace preferences are now used by the drawing.

### Not in the web CAD (still in the desktop app)
- Oscilloscope, simulation speed setting, installing `.voltlib` symbol packs, auto-wire.

## 1.10.0: 2026-12-23

Minor release: six interface languages, Voltå on the loading screen, smoother page changes, Ask AI removed, and security hardening. Files from earlier versions open unchanged.

### Added
- **Interface languages:** English (default), Bahasa Indonesia, 日本語, 简体中文, Español, Deutsch, in Settings > General > Appearance and in the web page's top bar and sign-in screen. The app, the page and server messages follow the same choice (`x-voltcad-lang`, then Accept-Language, then English). IEC designations, units and learning content (lessons, glossary, quiz) are not translated.
- **Voltå loading screen:** Voltå waits in the middle while the engine loads, then flies in an arc to his place at the top right. Clicking him makes him shake (with a short buzz on phones). Reduced motion turns the flight into a fade.
- **Layered transitions:** a new page rises into place over a fading shade, its cards fade in one after another (about 0.3 s, ease-out); windows rise and fade. Repaints happen only while something moves.
- **Security:** request body cap (32 KB), rate limits on sign-in, writes and public pages, a stricter Content-Security-Policy and headers on API replies, a hotlink guard for `/pkg/` and `/content/`, no test or dev files in `dist`, cargo-deny and tests in a GitHub workflow, Dependabot, `docs/SECURITY.md`.
- **Japanese and Chinese fonts (web):** small Noto Sans JP / SC subsets (207 KB / 262 KB, OFL, see `assets/fonts/OFL.txt`) with only the characters VoltCAD uses, loaded only when someone picks 日本語 or 简体中文.

### Changed
- Footer: the logo and "Bangga Buatan Indonesia" are replaced by the text **#KaryaAnakBangsaIndonesia**.
- README no longer says a DMG or EXE is available; the browser app and building from source are the ways to run VoltCAD.
- The wasm build strips all symbols: 8.9 MB → 6.8 MB (gzip 3.0 → 2.7 MB).
- Dot-matrix titles draw accented capitals (Ä, Ñ, É…) and use the normal font for Japanese and Chinese.

### Removed
- **Ask AI** troubleshooting and its setting (old settings files still load).

## 1.9.0: 2026-12-23

Minor release: VoltCAD Pro (freemium) for the web app, and "Bangga Buatan Indonesia" in the footer. Drawing, simulation, learning and local files stay free and are never blocked. Files from earlier versions open unchanged.

### Added
- **VoltCAD Pro plan (web):** Free and Pro limits per workspace owner (Free: 5 cloud projects, 20 MB, 1 viewer collaborator, view-only public links; Pro: 100 projects, 200 MB, 10 editor collaborators, public fork and edit). Data already over a limit stays readable and editable; only growth is refused, with code `pro_required` and an Indonesian message.
- **Payments with Midtrans Snap:** `/api/billing/trial` (14 days, once per person), `/api/billing/checkout`, `/api/billing/webhook` (SHA-512 signature, status re-fetched from Midtrans, amount checked, paid once), `/api/billing/orders`. Prices live only on the server; student prices need a `.ac.id`/`.sch.id` email. Sandbox unless `MIDTRANS_IS_PRODUCTION` is `"true"`; the key is the Worker secret `MIDTRANS_SERVER_KEY`. New D1 migration `0003_billing.sql`.
- **PDF:** Free PDFs carry a small "Dibuat dengan VoltCAD" line in the title block; Pro prints the company name and logo instead (Settings > Paket).
- **BOM as Excel (.xlsx)** for Pro, with price, supplier and subtotal formula columns; CSV stays for everyone.
- **In the app:** a Pro sheet (comparison, monthly/yearly/student prices, trial), a "Paket" settings tab (plan, end date, usage, payment history), a note before Free PDF export, a prompt on the 6th cloud project with "save as a local file" first, Voltå celebrating after an upgrade and worried with a renew button in the last 7 days.
- **Footer:** "Bangga Buatan Indonesia" with its logo (white on dark, black on light, unaltered) in the web sign-in page and the app's side panels.

## 1.7.1: 2026-12-16

Patch/iterative update (`1.7.1`): fixes side-menu/oscilloscope overlap, replaces multi-tenant workspaces with collaboration & public sharing, encrypts user profile re-registration, adds lazy chunked loading, and adapts the UI for mobile and tablet devices.

### Fixed
- **Side tool rail vs Oscilloscope overlap:** Placed the left tool rail before the bottom diagnostics panel, added vertical scroll/clipping protection, and refined cell sizing so the Settings gear icon and rail border never overlap the `OSCILLOSCOPE` bar on shorter windows.

### Changed
- **Collaboration Workspace & Public Sharing (replaces multi-tenant):** Removed multi-tenant workspace creation (`+ New`); users now have one personal workspace and can invite collaborators (`Owner` / `Editor` / `Viewer` roles), switch to workspaces shared with them, configure per-user workspace preferences as well as owner workspace visibility (`Private`, `Public View & Fork`, `Public Edit`), and generate or revoke public share links (`/s/<slug>`).
- **User Settings & Encrypted Profile Re-Registration:** Added mandatory profile re-onboarding and a dedicated User Profile & Security menu. Personal details (full name, email, role, organization) are encrypted at rest with AES-256-GCM (AAD bound to `user_id`) and HMAC-SHA-256 email blind indexing; UI displays the user's chosen `displayName` instead of email.
- **Lighter Lazy / On-Demand Loading:** Split glossary categories and per-lesson quizzes into chunked JSON files fetched on demand; added paginated `GET /api/projects` loading (`limit`/`offset`/`q`) with `LOAD MORE`; eliminated per-frame JSON serialization in `VoltApp::ui`; cached `phase::analyze`, `erc_issues`, and Home template previews; added `release-wasm` (`opt-level = "z"`) and streaming WASM download progress.
- **Responsive Mobile / Tablet / Desktop UI:** Added `DeviceClass` (`Phone < 720 px`, `Tablet < 1100 px`, `Desktop >= 1100 px`), compact mobile top bar, scrollable bottom tool bar, stacked Oscilloscope plot + controls on narrow screens, multi-touch pinch-to-zoom & pan, and mobile bottom-sheet modals in the web shell while preserving the technical-blueprint design system.

## 1.7.0: 2026-12-13

Minor release: a smaller program, and the glossary and quizzes come from the internet. Files from earlier versions open unchanged.

### Changed
- The **glossary and the quiz banks are downloaded** when you first open the glossary or a quiz, from GitHub over HTTPS. Nothing about you or your drawings is sent. A copy is kept on the Mac, so they work offline; it is refreshed after 7 days, and a download that fails the check never replaces a good copy. While it loads, Voltå shows LOADING; if it fails, TRY AGAIN.
- START QUIZ is always enabled; the lesson page says "TEN QUESTIONS" until the quiz is loaded.
- Settings > Privacy says what the download is.
- The data lives in `content/learning.json` (one file instead of 23 inside the program).
- Smaller release build (link-time optimisation, stripped symbols) and lighter debug builds.

## 1.6.0: 2026-12-13

Minor release: new features, and files from earlier versions open unchanged.

### Added
- **Datasheet settings** in the properties of a part, with the source named below them. They act on the symbol, the simulation and the BOM:
  - push-button: NO or NC, spring return or push-push, cap colour; pilot lamp: lens colour, shown as its IEC 60757 letter code;
  - overload relay: LRD range, setting Ir, trip class, manual or automatic reset;
  - proximity and photo sensors: PNP or NPN, NO or NC, size with its sensing distance, supply; switches and set-point sensors: contact and set-point;
  - timer relay: function and time.
  - breakers, fuses, coils, motors, transformers and supplies: their standard ratings as a list.
- **Glossary** in the Learning hub, in English and Indonesian with search: 160 ANSI / IEEE C37.2 device numbers, 151 electrical terms and 88 industry terms, each with its sources.
- **Question banks** for the quiz: more than 100 questions for each of the 18 lessons. A round draws ten at random and shuffles the answers; 8 of 10 passes.
- `--hub glossary`, `--hub quiz` and `--select <tag>`, for screenshots.

### Changed
- Picking a part on the sheet brings its properties into view.

### Fixed
- The properties of a part no longer sit in a small scroll area of their own.
- The output label of 3-wire sensors (PNP, TB...) no longer covers the BK terminal.

## 1.5.0: 2026-12-13

### Added
- **Home screen** at start (File > Home, ⇧⌘H): new project, open project, continue drawing, examples, recent projects, learning progress and the registered libraries. Schneider Electric is listed by name.
- **Fit to screen** button on the drawing toolbar (also ⌘0 or F). Part tags and notes now stay inside the view.
- `--play` starts the simulation at launch, for screenshots.

### Changed
- Lessons style across the app: numbered cards, dot-matrix numbers and headings. Panel splits, spacing and type sizes follow the golden ratio.
- The simulation readout under the pointer updates once per second.

### Fixed
- Oscilloscope controls wrap instead of running past the window edge, and the panel's close button shows its symbol.

## 1.4.0: 2026-12-12

Minor release: new features, and files from 1.3.0 still open unchanged.

### Added
- **Isometric component studies** in the Learning hub for six parts: LC1D09 contactor, iC60N C16 breaker, LRD10 overload relay, GV2ME10 motor breaker, XB5AA31 push-button and XB5AS8445 emergency stop.
  - The IEC symbol sits beside an isometric drawing. ASSEMBLED / EXPLODED and the EXPLODE slider take it apart (0.9 s; instant under Reduce motion).
  - Pointing at a part, a symbol terminal or a row in the PARTS list highlights the same part everywhere.
  - A datasheet card with sources, EXPORT SVG, and an assembled + exploded page in the lesson PDF.
- **Inspector thumbnail** with OPEN IN LEARNING HUB for parts that have a study.
- Library packs can carry isometric models (optional `iso` list, checked before install). Built-in pack is now 1.1.0.
- **Unsaved changes bar** in Settings with DISCARD and APPLY. Changed rows carry a red dot until applied; APPLY answers SAVED, or says when the file could not be written. Leaving Settings still applies the changes.
- **Search marks** in the hubs: matches are underlined in red, Enter goes to the first one, Esc clears the search before it closes the hub.
- Command line: `--study <id>`, `--explode 0..1`, `--size WxH` and `--dark`, for screenshots.

### Changed
- Lessons are laid out as cards: a dot-matrix lesson number, types and applications side by side, wiring as numbered steps with terminal chips, one card per fault with cause and check, and Voltå with the quiz and previous / next buttons.
- A fault case frames only the faulty part in red and puts the fault text in free space, joined by a dashed line.
- Command line: `--lesson <id>`, for screenshots.
- Learning hub: grey card captions, hover / pressed / focus states, a progress line, stepped sliders with labels, a sliding tab underline, empty states with Voltå, and VoiceOver labels on the new controls.
- Settings hub: a row of chips is one Tab stop and the arrow keys change the choice; sliders show their value in brackets and double-click resets them; the time step is a slider; disabled buttons say why.
- RESTORE DEFAULTS also keeps favourite parts.
- Below 1100 px the hub's rail moves to the top and the side panel becomes a PANEL drawer. The window can now be 960 px wide (was 1100).

### Fixed
- Labels no longer cover symbols, wires or each other, on the canvas, in the lessons and in exports: a blocked label moves to a free place beside its part.
- Earth symbols: the wire ends at the top terminal instead of running through the bars (IEC 60617). The timer example is redrawn, and the rule check warns about drawings that still do it.
- Pin names of three-pole parts no longer run into the next pole's wire.
- Zoom to fit keeps the drawing above the status line and follows the window until the view is moved.
- Lesson tables no longer break words in narrow columns; the bookmark and favourite marks are drawn instead of an empty box.
- With a hub open, arrow keys, Delete, Tab and tool keys no longer edit the hidden drawing.
- Rows of pill buttons wrap instead of pushing the hub's side panel out of place.
- A title block text over 60 bytes with accented letters could crash the app when settings were checked.
- Autosave and opening a file no longer save Settings changes that were not applied yet.
- While a new shortcut key is being recorded, the key no longer also runs its old action; Esc cancels.
- Crashes: ASK AI on a long netlist with Ω or µ in it, PLAY with a symbol from a missing library or on an empty drawing, undo / delete / cut in the middle of a drag, and dragging after opening a file with a one-point wire.
- Very large drawings no longer freeze the window: PLAY says when a drawing is too large to simulate.
- Edit menu commands no longer change the hidden drawing while a hub is open.
- The Ask AI key field stays while you type, and a request ends after 2 minutes at most.
- A damaged settings file is kept as `settings.json.bad` instead of being overwritten.
- Autosave waits until the simulation is stopped.

### Security and privacy
- **Unsaved changes are asked about** (Save / Don't Save / Cancel) before New, Open, examples, lessons, a dropped file or Quit replaces the drawing.
- Exported settings profiles no longer contain the recent files list, and importing one never switches Ask AI on.
- Feedback keeps a copy of the drawing (`drawing.svg`) instead of a picture of the window with your email address in it.
- Saving keeps a file's permissions and links. Exports are written as safely as projects.
- Ask AI doesn't follow redirects, so the key can't reach another host.
- Project files and library packs are checked more strictly; BOM values that look like formulas are made harmless.
- Full list: `docs/AUDIT_1.4.0.md`.

## 1.3.0: 2026-12-12

Minor release: new features, and files from 1.2.0 still open unchanged.

### Added
- **Unified hubs.** Learning, Settings, Feedback and Donate are full-window screens inside the main window. They share one layout: numbered cards, a rail of bracket-corner icons, a right panel with tabs, search, checkbox list, pill sliders and buttons. Esc or the back arrow returns to the drawing, which keeps its state and its running simulation. Shortcuts: ⌘, Settings, ⌘L Learning.
- **Interactive Learning Hub.**
  - Component study draws the real IEC symbols with labelled terminals, leader-line callouts, terminal hover and a "try it" coil animation.
  - "Learning from event" cases (LFE-084…091) show symptom, root cause and action next to a live mini-schematic with the fault marked.
  - TEST CIRCUIT opens a case in the simulator with a hidden fault: find it and name the part. Score and time are saved.
  - The quiz shows one question at a time with instant feedback.
  - Difficulty (L1–L3) and fault-rate sliders; bookmarks; a PDF lesson sheet.
  - Lessons and cases are data files (`lessons.json`, `cases.json`).
- **Settings Hub** with GENERAL · DRAFTING · SIMULATION · LIBRARIES · PRIVACY · SHORTCUTS tabs, bracket chips, search that jumps to a setting, RESTORE DEFAULTS (asks first), APPLY, and export/import of a settings profile (checked and clamped). Only settings that really work are shown.
- **Feedback Hub**: dot-matrix star rating, categories (Bug, Idea, Symbol request, Learning content, Other), a drawing preview, and a list of earlier feedback. Feedback is still saved locally and sent only through a mail draft after consent.
- **Donate Hub** with GitHub Sponsors, Ko-fi, Saweria and Trakteer (links in `DONATE_LINKS`; placeholders show "coming soon"). Text in English and Indonesian. Also Help › Support VoltCAD… and a heart in the toolbar.
- **Voltå on the hubs** with moods (thinking, happy, worried, celebrating, sleepy, blinking), electric-sound bubbles and tips on click. Respects Show mascot and Reduce motion.
- **Box select and group editing.**
  - Window and crossing select; Shift adds, ⌘ toggles; ⌘A.
  - Group move with rubber-band wires, group rotate/mirror, delete, and copy/cut/paste/duplicate including the wires between parts, with designators renumbered.
  - Arrow-key nudge, Tab to cycle parts, a keyboard focus ring, and "N items selected" in the inspector.
- **Versioned library packs** (`.voltlib`).
  - The built-in pack `voltcad.builtin`; installed packs live in `~/Library/Application Support/VoltCAD/libraries/<id>/<version>.voltlib`.
  - Install (dialog or drag-and-drop), update, downgrade (asks first), disable, remove and export.
  - Every entry is checked before install; a pack with refused entries is never installed half-way.
  - Pack symbols are namespaced `<pack>:<id>`; built-in symbols keep `lib:<id>`.
  - Symbols from a missing pack open as dashed placeholders with a "Missing library" rules-check warning.
  - The component library gets a pack filter and pack badges.
  - `user_symbols.json` moves once into pack `user.imported`.
- `docs/AUDIT_1.3.0.md`, `docs/VERSIONING.md`, `deny.toml`.

### Changed
- "Ask AI" is off by default.
- Rules-check alert kinds can be switched off in Settings.
- Simulation speed now has 0.5×, 1×, 2× and 5×.
- Light theme: secondary text is darker (5.2:1 contrast).

### Fixed
- Footer typo: "STANDART" is now "STANDARD".
- Large drawings: the netlist is rebuilt only when the drawing changes and uses a spatial grid. 5 000 parts now take 13 ms instead of 465 ms.
- Yanked dependencies updated (serde 1.0.230, owned_ttf_parser 0.25.3).
