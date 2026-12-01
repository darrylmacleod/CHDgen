# CHDgen - PCI DSS Cardholder Data Flow Builder

CHDgen is a fully self-contained, browser-based tool for creating PCI DSS Cardholder Data (CHD) flow diagrams. Designed for security teams, QSAs, and compliance engineers who need to document, visualize, and communicate how payment card data moves through their environments.

No installation. No server. No dependencies. Open the HTML file in any modern browser and start diagramming.

---

## Why This Exists

PCI DSS requires organizations to maintain an accurate data-flow diagram showing all account data flows across systems and networks (Requirement 1.2.4), alongside an accurate network diagram (Requirement 1.2.3), and to document and confirm PCI DSS scope at least once every 12 months (Requirement 12.5.2). These diagrams are reviewed by QSAs during assessments and must clearly distinguish between in-scope and out-of-scope flows, encrypted versus unencrypted transmission, and where sensitive data is stored.

Most diagramming tools (Visio, Lucidchart, draw.io) are general-purpose — they don't know what a tokenization vault is, they won't warn you when you draw an unencrypted PAN connection, and they can't tell you which PCI DSS requirement applies to the component you just placed.

CHDgen is built specifically for CHD flow documentation, with PCI-aware components, colour-coded data flow types, scope boundaries, a live compliance check panel, and inline guidance referenced to PCI DSS v4.0.1.

---

## Features

### Interactive Canvas

Components are placed by clicking a type in the sidebar, then clicking the canvas, or by dragging a sidebar item straight onto the canvas. Hover any placed component to reveal four connection ports (N/S/E/W); drag from a port to another component to draw a connection, or use 🔗 Connect mode (`C`) for a click-click workflow without dragging. Connections route automatically using orthogonal (right-angle) paths — L-bends when ports are perpendicular, Z-bends when they are parallel — and re-route in real time as components are moved.

Pan the canvas by dragging the background, holding `Space` and dragging, or middle-dragging. Scroll (or pinch on a trackpad) to zoom between 15% and 400%, zooming toward the cursor position. The ± toolbar buttons zoom to the canvas center, `0` resets to 100%, and ⊡ Fit (`F`) zooms the view to contain all components and boundaries. The dot grid moves and scales with the view.

### Undo / Redo

Every structural action — placing a component or boundary, drawing a connection, moving or resizing items, deleting, pasting, changing a flow type, editing a label or a title-block field — is recorded in a 150-step history. `Ctrl+Z` undoes and `Ctrl+Shift+Z` (or `Ctrl+Y`) redoes. The ↶ ↷ toolbar buttons grey out when there is nothing to undo or redo. Typing in a field counts as one step per field, not one per keystroke, and rapid arrow-key nudges are merged into a single step.

### Autosave and Unsaved Changes

Your work is autosaved in the browser (localStorage) after every change and restored automatically the next time you open the file. An amber **● Unsaved** marker appears in the toolbar whenever the diagram has changes not yet saved to a JSON file. Starting a new diagram or opening a file asks for confirmation if there are unsaved changes, and both can be undone. If the browser blocks storage, closing the tab with unsaved changes prompts a warning instead.

### Multi-Select

Hold `Shift` and drag across empty canvas space to draw a selection rectangle; it selects every component it touches, every boundary fully inside it, and the connections between selected components. `Shift`-, `Ctrl`- or `Cmd`-click adds or removes individual items. `Ctrl+A` selects everything. Selected items move together and can be deleted at once with `Delete`.

When several items are selected, the Properties panel shows the selection count and offers:

- **Align** left, center, right, top, middle or bottom (2+ components)
- **Distribute** horizontally or vertically (3+ components)
- **Set flow type for all** selected connections, or **data at rest for all** selected components
- **Duplicate** and **Delete**

### Copy, Paste, and Duplicate

`Ctrl+C` copies the current selection (components, boundaries, and any connections between the copied components). `Ctrl+X` cuts. `Ctrl+V` pastes with a one-grid offset per paste so copies don't land on top of the originals; right-click → Paste here drops them at the cursor. `Ctrl+D` or right-click → Duplicate duplicates the selection in one step. Pasted items become the new selection for immediate repositioning.

### Grid Snap

Placement, drags and resizes snap to an 11-pixel grid (half of the 22-pixel canvas dot grid). Arrow keys nudge the selection by one snap step; `Shift`+arrow moves a full 22-pixel grid square. The ▦ Snap toolbar button (or `G`) toggles snapping on and off.

### Inline Label Editing

Double-click any component, connection or boundary (or select it and press `Enter` or `F2`) to open a text input over it. Press `Enter` to commit or `Escape` to cancel. Right-click → Edit label does the same.

### Scope Boundaries

The sidebar's **Boundaries** section places labelled, resizable scope rectangles on the canvas. Boundaries sit beneath connections and components and only grab the mouse on their header tab and border, so clicks inside them still reach the canvas.

| Boundary | Colour | PCI Context |
|---|---|---|
| Cardholder data environment (CDE) | Red | Everything that stores, processes or transmits account data, plus anything that can affect its security |
| Connected-to / security-impacting | Amber | In scope even without account data (AD, logging, patching, jump hosts) |
| DMZ | Cyan | Limits inbound traffic to necessary services (Req 1.4.2); a web server handling PAN here is still CDE |
| Untrusted network / Internet | Indigo | NSCs required between it and the CDE (Req 1.4.1); PAN crossing it needs strong cryptography (Req 4.2.1) |
| Third-party service provider | Violet | Manage TPSPs and their responsibilities (Req 12.8.1 to 12.8.5) |
| Out of scope (segmented) | Grey | Only out of scope if segmentation is effective; pen-test segmentation controls (Req 11.4.5) |

Drag a boundary by its header or border to move it; the components and smaller boundaries inside move with it (hold `Alt` to move the boundary alone). When selected, a handle in the bottom-right corner resizes it. A component belongs to the smallest boundary its center sits in, which the Properties panel shows and the compliance checks use.

### PCI-Aware Components (30 types)

Components are organised into six categories matching common PCI DSS scoping language. A component's type can be changed later from the Properties panel without redrawing its connections.

| Category | Components |
|---|---|
| Actors | Cardholder, Merchant |
| Devices | POS Terminal, ATM, Card Reader, Mobile Device, Web Browser, Kiosk |
| Systems | Payment App, Web Server, App Server, Payment Gateway, Load Balancer, API Server |
| Security | NSC (Firewall), WAF, IDS/IPS, HSM, Tokenization Vault, P2PE Device, Encryption Proxy |
| Storage | CHD Database, Log Server, Backup System |
| External | Card Network, Acquiring Bank, Issuing Bank, PSP / Processor, Cloud Provider, TPSP / 3rd Party |

### Account Data at Rest

Each component records what account data it stores, shown as a coloured badge on its top edge and included in exports:

| Setting | Badge | Notes |
|---|---|---|
| No account data stored | — | Default for most types |
| Tokens only | TOKENS (green) | Confirm the system cannot detokenize |
| PAN truncated or keyed-hashed | PAN · HASHED (cyan) | Req 3.5.1, 3.5.1.1 |
| PAN encrypted | PAN · ENCRYPTED (blue) | Default for CHD Database and Tokenization Vault; keys per Req 3.6 and 3.7 |
| PAN in cleartext | PAN · CLEARTEXT (red) | Flagged as a Req 3.5.1 violation |
| Sensitive authentication data | SAD (dark red) | Flagged as a Req 3.3.1 violation (issuers excepted) |

### Data Flow Types

Each connection carries a type that determines its colour and line style. Connections can be reversed, marked two-way (arrowheads at both ends), and pinned to specific sides of each component, or re-routed with **Auto-pick sides**.

| Type | Colour | Style | Notes |
|---|---|---|---|
| ⚠️ Unencrypted PAN | Red | Dashed | Error over open, public networks (Req 4.2.1); warning internally |
| 🔒 Encrypted PAN | Blue | Solid | TLS 1.2+ with strong ciphers and trusted certificates (Req 4.2.1, 4.2.1.1) |
| 🔐 Tokenized | Green | Solid | Not account data; endpoints that can't detokenize may be out of scope |
| 🔄 Authorization | Purple | Solid | Carries PAN; protect in transit |
| 💳 Capture | Teal | Solid | Post-authorization capture/clearing; protect in transit (Req 4.2.1) and log access (Req 10.2) |
| 💰 Settlement | Amber | Solid | Usually carries PAN; protect in transit and at rest |
| ⛔ SAD | Dark red | Dashed | SAD element selector; flagged as a critical Req 3.3.1 violation when it flows into storage |
| ⬜ Out of Scope | Grey | Dashed | For flows that cannot carry CHD |
| → Generic Flow | Dark grey | Solid | Unclassified; the checks remind you to classify it |

Encrypted PAN connections have a **protocol / cipher suite** selector with common TLS 1.3, TLS 1.2, IPsec and SSH options plus a custom field. Weak choices (SSL, TLS 1.0/1.1, RC4, 3DES, NULL, export or MD5 suites) are flagged under Req 4.2.1.

SAD connections have a **SAD element** selector (full track / chip data, card verification code, or PIN / PIN block). A SAD flow that targets a storage component (CHD Database, Backup System, Log Server) raises a **Critical** finding naming the storage component.

### Scope and Compliance Checks

The **Checks** tab re-runs a set of rules on every change and lists findings by severity, each with its PCI DSS v4.0.1 reference. Clicking a finding selects and centers the items involved. A status pill in the bottom-left of the canvas shows the current count of issues, warnings and notes.

| Severity | Rule | Req |
|---|---|---|
| Error | Cleartext PAN connection to or from an untrusted, public or third-party endpoint | 4.2.1 |
| Error | Untrusted network connected straight into the CDE with no firewall or WAF at either end | 1.3.1, 1.4.1 (1.4.4 if the CDE end stores account data) |
| Error | Component stores PAN in cleartext | 3.5.1 |
| Error | Component stores SAD (except an Issuing Bank) | 3.3.1 |
| Error | SAD flow into a CHD Database, Backup System or Log Server (critical) | 3.3.1 |
| Error | Account-data flow touches, or account data is stored in, an out-of-scope boundary | 12.5.2 |
| Warning | Cleartext PAN on an internal connection | 4.2.1 |
| Warning | Encrypted PAN connection using a weak protocol or cipher suite | 4.2.1 |
| Warning | Component handles account data but sits outside the CDE boundary | 12.5.2 |
| Warning | Out-of-scope boundary connected directly to the CDE without an NSC | 1.3, 11.4.5 |
| Warning | Encrypted PAN at rest but no HSM / key-management component shown | 3.6.1, 3.7 |
| Warning | Public-facing web application with no WAF | 6.4.2 |
| Note | Browser sends card data to a web server (payment page) | 6.4.3, 11.6.1 |
| Note | Card-reading devices present | 9.5.1 |
| Note | No CDE boundary drawn while account data is present | 1.2.4, 12.5.2 |
| Note | Segmentation in use | 11.4.5 |
| Note | No central log server alongside a CDE | 10.3.3 |
| Note | Connections still set to Generic, unconnected components, empty boundaries | 1.2.4 |

The checks are heuristics based only on what is drawn. They support, but don't replace, a QSA or ISA scoping review.

### Inline PCI Guidance

The Properties panel surfaces relevant requirements based on what is selected, plus any findings that apply to that item.

| Component or Flow | Guidance |
|---|---|
| CHD Database | Stored PAN unreadable (Req 3.5.1); retention limits and purging (Req 3.2.1) |
| POS Terminal, Card Reader, Kiosk | Tamper and substitution protection: inventory, inspections, training (Req 9.5.1, 9.5.1.1 to 9.5.1.3) |
| P2PE Device | PCI-listed P2PE solution greatly reduces scope (SAQ P2PE); devices still need inspections (Req 9.5.1) |
| NSC (Firewall) | Restrict CDE inbound/outbound traffic and document rules (Req 1.2, 1.3.1, 1.3.2, 1.4.1) |
| WAF | Automated protection for public-facing web apps (Req 6.4.2) |
| IDS/IPS | Intrusion detection/prevention at the CDE perimeter and critical points (Req 11.5.1) |
| HSM | Keys stored in a secure cryptographic device (Req 3.6.1.2); lifecycle per Req 3.6 and 3.7; commonly FIPS 140-3 Level 3 or PCI PTS HSM validated |
| Tokenization Vault | Vault stores PAN and is in the CDE; anything that can detokenize stays in scope |
| Log Server | Central log backup (Req 10.3.3); retain 12 months, 3 immediately available (Req 10.5.1) |
| Backup System | Backups with account data are in scope (Req 3.5.1, 9.4) |
| Web Server | Payment page scripts (Req 6.4.3) and tamper detection (Req 11.6.1) |
| Payment Gateway, PSP / Processor | TPSP list, written agreements and compliance monitoring (Req 12.8.1 to 12.8.5) |
| Encryption Proxy | Sees cleartext PAN, so it is in the CDE; manage its keys and certificates (Req 3.6, 3.7, 4.2.1.1) |
| Cloud Provider | Current AOC and responsibility matrix; inherited vs. shared controls (Req 12.8.5) |
| TPSP / 3rd Party | Written agreement (Req 12.8.2); compliance status monitored at least every 12 months (Req 12.8.4) |
| Unencrypted PAN connection | Strong cryptography required over open, public networks (Req 4.2.1); internally it keeps every hop in scope |
| Encrypted PAN connection | TLS 1.2+, strong cipher suites, trusted certificates (Req 4.2.1, 4.2.1.1) |
| Capture connection | Protect in transit (Req 4.2.1); log access (Req 10.2) |
| SAD connection | Send only to complete authorization; never store afterwards, even encrypted (Req 3.3.1) |
| Each boundary type | The scoping guidance in the Scope Boundaries table above |

### Title Block

With nothing selected, the Properties panel shows the diagram's **title, organization, prepared by, version, last-reviewed date and notes**. The title also appears in the toolbar (click it to edit), and all of these fields print in the title block of every export. Recording the review date supports Req 1.2.4's expectation that the diagram is kept current.

### Narrative and Version Control

The 📝 Narrative button (or `N`) opens a modal where you can write a free-text description of the cardholder data environment — scope, how account data enters and leaves, security controls, segmentation, third-party dependencies, assumptions, exclusions — alongside a version history table. Each version entry captures a version number, date, and change notes; ＋ Add version pre-fills today's date. Saving the newest entry also updates the title block's Version and Last reviewed fields. Narrative content and version history are saved in the JSON file, can be undone, and are printed after the diagram in PDF exports.

### Save and Load

Diagrams are saved to a `.json` file (named from the diagram title) and reloaded later, preserving all components, boundaries, connections, labels, notes, data-at-rest settings, title-block details, narrative, version history, cipher suites, SAD elements and the canvas view. The saved file is human-readable and suitable for version-controlling alongside other compliance documentation. Open a file with 📂 Open (`Ctrl+O`) or by dropping it onto the canvas. Files from earlier versions of CHDgen, which have no boundaries or title block, still open.

On load, the file is validated before it touches the canvas: unknown component types are skipped, missing or invalid coordinates and IDs are repaired, unknown flow types fall back to Generic, and connections pointing at missing components are removed. A summary lists anything that was fixed.

### Export

All three exports are built from the same image: a **title block** (title, organization, author, version, last reviewed, and a "PCI DSS v4.0.1 · Req 1.2.4" tag), the diagram, a **legend** listing only the flow types, boundaries and data-at-rest badges actually used, the diagram notes, and a footer with the generation date and component, flow and boundary counts. Ports, selection rings and other interactive elements are left out.

**SVG** — Scalable vector output; ideal for embedding in reports, wikis, or Confluence pages. Fonts and colours are set on the elements themselves, so the file renders the same outside CHDgen.

**PNG** — 2× resolution raster image suitable for presentations and Word documents.

**PDF** — Opens a print-ready browser window with the full export image, sized to landscape or portrait, followed (on a new page) by a version badge, the narrative text and the version history table when they exist. Use browser Print → Save as PDF. This needs pop-ups allowed and the HTML file opened directly (not inside an embedded preview).

---

## Usage

### Quickstart

1. Download `CHDgen.html`
2. Open it in Chrome, Firefox, Edge, or Safari
3. A sample e-commerce CHD flow loads automatically, with Internet, CDE, connected-to and third-party boundaries, as a reference. On later visits your last session is restored instead.
4. Click ⬜ New to clear the canvas and start your own diagram (undoable)

### Building a Diagram

Start by filling in the title block (click the title in the toolbar), then draw your scope boundaries. In the sidebar, under **Boundaries**, drag a Cardholder data environment onto the canvas and resize it from its corner. Add Connected-to, DMZ, Untrusted network, Third-party or Out of scope boundaries as needed to show your segmentation story.

Then place components. Drag a type from the sidebar onto the canvas, or click it to arm the cursor and click the canvas to place copies; press `Esc` when you're done. Drag placed components to reposition them — connections re-route automatically. For each storage component, set **Account data at rest** in the Properties panel.

To connect components, hover a placed component to reveal its four port circles, then drag from a port to the target component. With the new connection selected, set the Flow Type in the Properties panel and add a descriptive label (for example, "PAN (TLS 1.3)" or "Auth Request").

Double-click any item to edit its label inline. The Properties panel also accepts free-text notes for components, connections and boundaries — useful for IP ranges, hostnames, protocols, VLANs or assessment notes; notes show as tooltips on the canvas.

Finally, open the **Checks** tab and work through the findings before exporting.

### Keyboard Shortcuts

Press `?` in the app for the full list.

| Shortcut | Action |
|---|---|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+C` / `Ctrl+X` | Copy / cut selection |
| `Ctrl+V` | Paste |
| `Ctrl+D` | Duplicate selection |
| `Ctrl+A` | Select all |
| `Ctrl+S` / `Ctrl+O` | Save / open JSON |
| `Delete` / `Backspace` | Delete selected item(s) |
| `Arrow keys` | Nudge selection one snap step (`Shift` for a full grid square) |
| `Enter` / `F2` / double-click | Edit label |
| `Shift+click` | Add/remove item from selection |
| `Shift+drag` on canvas | Box-select |
| `Space+drag` / middle-drag | Pan |
| `C` | Toggle Connect mode |
| `F` / `0` / `+` / `-` | Fit view / reset zoom / zoom in / zoom out |
| `G` | Toggle snap to grid |
| `N` | Narrative and version history |
| `Alt+drag` a boundary | Move the boundary without its contents |
| `Escape` | Cancel active mode; deselect all |
| `?` | Shortcuts and tips |

---

## Technical Notes

The tool is implemented as a single HTML file (~1,800 lines) with no external dependencies.

**Rendering** — SVG-based canvas with a pan/zoom viewport transform applied to a single `<g>` element. Boundaries, edges, and nodes render in separate sub-layers so boundaries always sit beneath connections and components; larger boundaries render behind smaller ones. The same string templates render the live canvas and the exports, so they always match.

**Edge routing** — Orthogonal (rectilinear) paths computed from source and target port directions. L-bend when ports are perpendicular (horizontal source, vertical target or vice versa); Z-bend through the midpoint when both ports face the same axis. Edge label backgrounds and node labels are measured with a Canvas 2D `measureText()` call; long component names shrink slightly, then truncate with an ellipsis, with the full name in a tooltip.

**History** — Document state (nodes, edges, boundaries, title block, narrative and version history) is JSON-serialised into a 150-entry undo stack before each mutation. Drags snapshot state only once movement passes a 3-pixel threshold, avoiding spurious history entries from clicks.

**Input** — Pointer Events with pointer capture, so mouse, pen and touch share one code path. Double-click is detected by the app itself because the canvas re-renders on selection.

**Export** — Exports are generated as a fresh SVG document with the title block and legend, rather than a clone of the live canvas. PNG export renders that SVG to a 2× Canvas via an `<img>` element. PDF uses the same raster image in a print window, because some browsers' print renderers break `url(#id)` marker references in inline SVG. Blob URLs are revoked after use.

**Save/Load** — Full diagram state serialised as JSON (`app: "CHDgen", version: 2`). On load, a validation pass checks component types, IDs, coordinates and edge references and builds a clean copy before any state is changed. Autosave uses the same validation when restoring.

**Hosting** — When opened as a claude.ai artifact, file saves go through the viewer's download prompt; opened directly, normal browser downloads are used.

Tested in headless Chromium.

---

## PCI DSS Compliance Context

This tool supports documentation for PCI DSS v4.0.1 assessments. Diagrams produced should be reviewed against the following requirements:

- **Req 1.2.3** — Accurate network diagram(s) showing all connections between the CDE and other networks
- **Req 1.2.4** — Accurate data-flow diagram(s) showing all account data flows across systems and networks, updated as the environment changes
- **Req 1.3.1 / 1.3.2** — Inbound and outbound CDE traffic restricted to what is necessary
- **Req 1.4.1** — Network security controls between trusted and untrusted networks
- **Req 3.3.1** — Sensitive authentication data (SAD) not retained after authorization
- **Req 3.5.1** — PAN rendered unreadable anywhere it is stored
- **Req 3.6 / 3.7** — Cryptographic key protection and key management procedures
- **Req 4.2.1** — PAN protected with strong cryptography during transmission over open, public networks
- **Req 6.4.2** — Public-facing web applications protected by an automated technical solution such as a WAF
- **Req 6.4.3 / 11.6.1** — Payment page scripts managed, and payment pages monitored for unauthorized changes
- **Req 9.5.1** — Point-of-interaction (POI) devices protected from tampering and substitution
- **Req 10.3.3 / 10.5.1** — Audit logs backed up to a central log server and retained for 12 months
- **Req 11.4.5** — Penetration testing of segmentation controls at least once every 12 months and after changes (every six months for service providers, Req 11.4.6)
- **Req 12.5.2** — PCI DSS scope, including all data flows, documented and confirmed at least once every 12 months
- **Req 12.8** — Management of third-party service providers that handle account data or can affect its security

---

> **Disclaimer:** CHDgen assists with the documentation of cardholder data flows. It does not validate, audit, or certify PCI DSS compliance. Its built-in checks are heuristics based only on what is drawn. All diagrams should be reviewed by a Qualified Security Assessor (QSA) as part of a formal assessment.
