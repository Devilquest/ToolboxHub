<div align="center">

<img src="images/logo.webp" alt="ToolboxHub Logo" width="100" />

# ToolboxHub

**Client-side collection of browser-based calculators, file inspection, and web development utilities.**

[![Version](https://img.shields.io/badge/version-1.0.6-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
[![Live Site](https://img.shields.io/badge/Live%20Site-Visit-10b981.svg)](https://devilquest.github.io/ToolboxHub/)

**[Open ToolboxHub](https://devilquest.github.io/ToolboxHub/)**

</div>

---

## Table of Contents

### General Information
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Included Tools](#included-tools)
- [How it Works](#how-it-works)
- [Motivation](#motivation)

### Technical Deep Dive
- [Getting Started](#getting-started)
- [Architecture & Technologies](#architecture-and-technologies)
- [Usage & Examples](#usage-and-examples)
- [Detailed Tool Logic](#detailed-tool-logic)
- [Shared Technical Core](#shared-technical-core)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

**ToolboxHub** is a single-page web application that consolidates specialized calculators, file inspection tools, and web development utilities into one shared workspace.

Previously, each utility ran on a separate domain and codebase, requiring repeated maintenance for shared interface or logic updates. Centralizing the utilities into one application eliminates code duplication, shares a single design system, and allows switching between tools from a unified sidebar.

Security reporting guidelines are documented in [SECURITY.md](SECURITY.md).

---

## Key Features

- **Unified Toolset**: Consolidates calculators, file inspection, and web development utilities into a single browser interface.
- **Client-Side Execution**: Processes all data locally in the browser without uploading files, text, or inputs to a server.
  - **No Analytics or Tracking**: Does not load third-party analytics, trackers, or cookies.
  - **Offline Operation**: Functions without an active internet connection once loaded.
  - **Granular Storage Controls**: Allows enabling, disabling, or clearing per-tool `localStorage` data from the Global Settings modal.
- **Shared Design System**: Uses a centralized dark-mode stylesheet architecture with CSS custom properties across all tools.
- **Zero Runtime Frameworks**: Built with native HTML5, CSS3, and Vanilla JavaScript (ES Modules), using `jsdiff` as the sole external library for diff rendering in Style Stripper.
- **Responsive Layout**: Adapts across desktop and mobile viewports with a collapsible sidebar navigation shell.
- **Persistent Local State**: Saves dashboard order, formatting preferences, and supported tool states in `localStorage`.

---

## Included Tools

- **Rule of Three Calculator**: Solves direct proportions ($A : B = C : X$).
- **Aspect Ratio Calculator**: Computes and scales proportional width and height dimensions for media and layouts.
- **Tax Calculator**: Computes flat-rate and progressive bracket taxes in both forward (Gross to Net) and reverse (Net to Gross) directions.
- **File Metadata Viewer**: Extracts embedded metadata, binary headers, and hex dumps from images (EXIF, PNG text chunks), audio (ID3), video, and document files.
- **Web Color Viewer**: Displays, sorts, and compares standard CSS named colors with contrast checks and preset palettes.
- **CSS Compare**: Compares two stylesheets to separate shared rules from file-specific declarations.
- **HTML Extractor**: Splits inline `<style>` and `<script>` blocks from an HTML document into linked external files.
- **HTML Merger**: Bundles a base HTML document with external CSS and JavaScript files into a single standalone HTML file.
- **Style Stripper**: Removes CSS classes, inline styles, `<style>` blocks, and styling-related DOM calls from HTML and JavaScript code.

---

## How it Works

### Customizable Dashboard
1. **Select a tool**: Click any tool card on the dashboard or sidebar to open that utility.
2. **Reorder tool cards**: Drag and drop cards on the dashboard to set a custom display order. The updated order persists across sessions and updates the sidebar.

### Rule of Three Calculator

$$
\frac{A}{B} = \frac{C}{X} \implies X = \frac{B \cdot C}{A}
$$

1. **Enter known values**: Fill fields **A** (first known quantity), **B** (related quantity), and **C** (target quantity).
2. **Read the result**: The derived formula and result (**$X$**) update once all three fields contain valid numbers. Values below $0.01$ switch to scientific notation.

> [!NOTE]
> A standalone desktop version is available in the [Rule of Three Calculator](https://github.com/Devilquest/Rule-of-Three-Calculator) repository.

### Aspect Ratio Calculator
1. **Select or define a ratio**: Choose a preset ratio (such as `16:9` or `1:1`) or enter custom values in the **Width : Height** fields.
2. **Enter a dimension**: Type a value into either **Width** or **Height** to compute the opposite dimension.
3. **Infer a ratio**: Enter both dimensions and click **Calculate Aspect Ratio** to reduce them to the simplest ratio (for example, `1920:1080` to `16:9`).
4. **Scale dimensions**: Click **×2** or **/ 2** to double or halve the last edited dimension while recalculating its counterpart.

### Tax Calculator
1. **Select a tax mode**: Choose **Basic Mode** for flat-rate taxes (such as VAT or capital gains) or **Advanced Mode** for progressive income brackets.
2. **Choose calculation direction**: Use the default **Gross → Net** direction, or toggle **Calculate from Net Amount** to solve **Net → Gross**.
3. **Configure brackets**: In Advanced Mode, use **Add Bracket** or **Remove** to define income tiers. Editing a bracket upper limit adjusts the lower limit of the next bracket.
4. **Review results**: Inspect the effective tax rate and the per-bracket breakdown.

### File Metadata Viewer
1. **Load a file**: Drag and drop a file into the upload area or select one from the file picker.
2. **Switch inspection tabs**:
   - **Formatted View**: Displays categorized metadata such as EXIF fields, ID3 tags, PDF properties, detected MIME type, and embedded AI generation prompts (ComfyUI, Automatic1111, Midjourney).
   - **Raw JSON**: Displays the extracted metadata structure as JSON.
   - **Hex View**: Displays the first 512 bytes of the file header alongside ASCII output.
3. **Export metadata**: Download the extracted metadata as **JSON** or **CSV**.

### Web Color Viewer
1. **Build a palette**: Add or remove color cards and select standard CSS named colors using the searchable dropdown on each card.
2. **Load presets or import**: Apply a built-in color preset or paste a list of CSS color names to populate the grid.
3. **Sort and reorder cards**: Drag and drop cards manually, or sort the grid by **Name**, **Hue**, or **Brightness**.
4. **Inspect color details**: Click the **Info (i)** button on a card to view **HEX** and **RGB** values and white/black text contrast indicators.
5. **Toggle grid background**: Switch the preview background between light and dark themes to check color legibility.

### CSS Compare
1. **Load stylesheets**: Drop two `.css` files into the dual panels or paste CSS code into each input.
2. **Configure comparison**: Keep **Intersection Mode** enabled (default) to extract shared declarations even when selectors differ in other properties.
3. **Review results**: Inspect the **Common Rules** block, the two **Unique Rules** blocks, and the summary counts for total, common, and unique rules.
4. **Export output**: Download individual sections as `.css` files or export the full result as a **ZIP archive**.

### HTML Extractor
1. **Load source HTML**: Drop an `.html` file or paste HTML markup into the input area.
2. **Extract inline blocks**: Click **Extract Blocks** to separate `<style>` and `<script>` blocks into external files, dedent their contents, and insert the corresponding `<link>` and `<script src>` tags in the HTML output.
3. **Configure output structure**: Set custom filenames or enable **Organize in folders** to place assets under `styles/` and `scripts/`.
4. **Preview and download**: Check the rendered output in the live preview panel and download the resulting files as a **ZIP archive**.

### HTML Merger
1. **Load base HTML and assets**: Provide a base `.html` document and drop one or more `.css` and `.js` files into their upload zones.
2. **Merge files**: Click **Merge Files** to inject CSS into `<style>` tags in the document head and JavaScript into `<script>` tags at the end of the body.
3. **Preview and export**: Check the merged file summary and live preview, then copy the markup or download the standalone `.html` file.

### Style Stripper
1. **Load source code**: Paste code or upload an `.html`, `.js`, or `.jsx` file.
2. **Configure stripping options**:
   - **Attribute stripping**: Remove `class`, `className`, and `style` attributes from markup.
   - **Internal styles**: Remove `<style>` blocks.
   - **Comment mode**: Enable **Comment instead of deleting** to preserve stripped code as comments.
   - **JavaScript cleanup**: Remove styling-related DOM calls (such as `.classList.add()` or `.style.display`) and orphan selector variables.
3. **Review diff and preview**: Inspect the line-by-line diff, removal summary, and structural preview.
4. **Export stripped code**: Copy the output or download the stripped file.

---

## Motivation

Maintaining multiple standalone utilities across separate domains and repositories created redundant work whenever shared styles, components, or validation logic needed updates. ToolboxHub addresses this fragmentation with two core design constraints:

1. **Single Maintenance Target**: Consolidating daily-use and niche utilities under one static application removes per-tool hosting and keeps all tools updated together.
2. **Rule of Two Deduplication**: Any function or interface pattern needed by two or more tools is extracted into the shared core (`js/core.js`, `js/utils/`, `js/components/`), preventing drift across tools.

---

## Technical Deep Dive

## Getting Started

### Prerequisites
- **Local HTTP Server**: Required because the application loads ES Modules and cannot run over the `file://` protocol.
- **Python 3**: Recommended for serving the workspace locally via `http.server`.
- **Node.js**: Alternative runtime for serving the workspace via `npx serve`.

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/ToolboxHub.git
   ```
2. **Navigate to the directory**:
   ```bash
   cd ToolboxHub
   ```
3. **Launch a local server**:

   Using Python (recommended):
   ```bash
   python -m http.server 8000
   ```

   Using Node.js:
   ```bash
   npx serve .
   ```

4. **Open the application**: Visit `http://localhost:8000` (or the URL printed by `serve`).

> [!WARNING]
> The VS Code **Live Server** extension is not recommended for this project because its injected reload script can interfere with dynamic module routing.

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Application Logic** | Vanilla JavaScript (ESM) | Hash routing, tool controllers, and shared utilities without a framework. |
| **Styling** | Vanilla CSS3 | Design tokens (`variables.css`), layout shells, and per-tool stylesheets. |
| **Markup** | HTML5 | Shell document (`index.html`) and dynamically loaded tool templates. |
| **Persistence** | `localStorage` | Global formatting settings, dashboard order, and opt-in tool state. |
| **Diff Engine** | [jsdiff](https://github.com/kpdecker/jsdiff) | Line-by-line code diffing in Style Stripper (`js/diff.min.js`). |

### Project Structure

```text
.
├── .well-known/
│   └── security.txt        RFC 9116 security contact metadata
├── css/
│   ├── components/         Reusable UI component stylesheets (buttons, modals, inputs, tabs)
│   ├── tools/              Tool-specific stylesheets loaded on route change
│   ├── animations.css      Global transition and keyframe definitions
│   ├── base.css            CSS reset and base typography
│   ├── layout.css          Sidebar shell and workspace grid layout
│   ├── utilities.css       Spacing and display utility classes
│   └── variables.css       Design tokens for colors, spacing, and shadows
├── html/
│   ├── tools/              HTML view templates for each utility
│   └── home.html           Dashboard gallery view template
├── images/
│   ├── tools/              Tool icons (.webp and .ico)
│   ├── favicon.ico         Default site favicon
│   └── logo.webp           Application brand logo
├── js/
│   ├── components/         Reusable UI components (app-icon, file-list, toast)
│   ├── tools/              Per-tool controller classes and dashboard controller
│   ├── utils/              Shared utilities (file, formatting, tabs, UI, validators)
│   ├── config.js           Central application version, tool registry, and presets
│   ├── core.js             Hash router, lifecycle orchestration, and global exports
│   └── diff.min.js         Bundled jsdiff library for Style Stripper
├── index.html              Single-page application shell and global modals
├── robots.txt              Search engine crawler directives
└── sitemap.xml             Site route map
```

### Core Architecture
- **Hash Router**: `Router` in `js/core.js` listens to `hashchange` events, fetches the target template from `html/`, swaps tool-specific CSS, and dynamically imports the matching ES module.
- **Tool Lifecycle**: Each tool exports a controller class instantiated by the router and torn down via its `destroy()` method on route changes to detach event listeners and observers.
- **Configuration Registry**: `APP_CONFIG` in `js/config.js` centralizes the application version, default tool order, route metadata, footer phrases, storage keys, and tool presets.

### Component & Utility Model
- **Custom Elements and Classes**: Uses the `<app-icon>` Web Component for SVG icons alongside reusable JavaScript classes (`FileList`, `showToast`).
- **Shared-First Extraction**: Common mechanics (drag-and-drop, sortable grids, custom steppers, formatting, ZIP creation) live in `js/utils/` and are re-exported through `js/core.js`.

### Data Persistence & State
- **Global Settings**: `GlobalSettings` manages currency symbols, decimal separators, background animation, and per-tool storage permissions in `localStorage`.
- **Opt-In Tool Storage**: Tools with persistent state check `GlobalSettings.canSaveData` before writing to `localStorage`, and all stored entries can be cleared individually or together from the Advanced Settings section.

### CSS System
- **On-Demand Tool Styles**: Core, layout, and component stylesheets load once in `index.html`, while tool stylesheets under `css/tools/` are injected and removed by the router.
- **Design Tokens**: `css/variables.css` defines centralized custom properties for color palette, spacing, and transition timings.

---

## Usage & Examples <a id="usage-and-examples"></a>

Tools are registered in `APP_CONFIG.tools.list` inside `js/config.js`:

```javascript
{
    id: 'custom-tool',
    name: 'Custom Utility',
    wide: false,
    phrase: ' for custom processing',
    storageKey: 'customToolState'
}
```

Each registered tool resolves its template from `html/tools/<id>.html`, its optional stylesheet from `css/tools/<id>.css`, and its controller module from `js/tools/<id>.js`.

---

## Detailed Tool Logic

### Customizable Dashboard
- **Lifecycle**: Managed by the `Home` controller (`js/tools/home.js`).
- **Reordering and Sync**: Uses `setupSortableGrid` on `.tools-gallery`, saves the resulting ID sequence through `GlobalSettings.saveToolData`, and calls `router.syncSidebarOrder()` to update sidebar links without reloading.
- **Cleanup**: Detaches observers and listeners in `destroy()`.

### Rule of Three Calculator
- **Reactive Loop**: `RuleCalculator` binds `input` and `paste` events across inputs $A$, $B$, and $C$, and subscribes to `GlobalSettings` changes to reformat displayed values when number formatting changes.
- **Input Normalization**: Uses `GlobalSettings.sanitizeInput` and `parseInput` to accept both dot and comma decimal separators according to active settings.
- **Adaptive Precision**: Formats standard results up to 5 decimal places with trailing zero trimming, switching to `toExponential(2)` for values below $0.01$.

### Aspect Ratio Calculator
- **GCD Reduction**: Applies the Euclidean algorithm to simplify arbitrary width and height pairs into their lowest integer ratio.
- **Bidirectional Binding**: Synchronizes ratio fields with target width and height inputs, tracking the last active dimension so **×2** and **/ 2** scale the active field and recalculate the other.
- **Preset Detection**: Matches custom ratio values against standard presets (`16:9`, `4:3`, `21:9`) within a tolerance threshold.
- **State Persistence**: Stores numeric inputs and preset selection in `localStorage` when permitted by `GlobalSettings.canSaveData`.

### Tax Calculator
- **Mode Orchestration**: Supports flat-rate (`Basic`) and progressive tier (`Advanced`) calculations.
- **Forward and Reverse Solving**: Computes Gross to Net directly across brackets and uses iterative inversion for Net to Gross calculations in progressive mode.
- **Bracket Propagation**: Editing a bracket upper bound updates the adjacent bracket lower bound.
- **Formatting**: Formats currency and numeric outputs through `GlobalSettings`.

### File Metadata Viewer
- **Signature Detection**: Reads binary file headers (magic numbers) to identify common image, audio, video, archive, and document formats independently of file extensions.
- **Format Parsers**: Decodes EXIF (JPEG), `tEXt` chunks (PNG), and ID3 tags (MP3), and extracts embedded ComfyUI and Automatic1111 generation prompts from raw image buffers.
- **Hex Dump**: Renders the first 512 bytes as side-by-side hexadecimal and ASCII output.

### Web Color Viewer
- **Color Conversion**: Computes HEX, RGB, Hue, Saturation, and Luminance values using a canvas context.
- **Sorting and Contrast**: Sorts palettes by name, hue, or luminance, and evaluates white and black text contrast against each color swatch.
- **Searchable Selector**: Filters standard CSS named colors in a custom dropdown component.

### CSS Compare
- **Structured Mapping**: Parses both stylesheets into indexed maps of `@media`/`@keyframes` contexts and selectors for order-independent comparison.
- **Declaration Intersection**: Isolates identical declarations across matching selectors while separating file-exclusive rules.

### HTML Extractor
- **DOM Parsing**: Uses `DOMParser` to extract inline `<style>` and `<script>` blocks without relying on fragile string regexes.
- **Reference Injection**: Replaces extracted blocks with `<link>` and `<script src>` tags while preserving head and body placement, supporting flat or `styles/` and `scripts/` folder packaging.

### HTML Merger
- **Asset Inlining**: Reads external CSS and JavaScript files in input order and injects them as `<style>` and `<script>` blocks into the base HTML document to produce a standalone output file.

### Style Stripper
- **Pattern Pipeline**: Strips `class`, `className`, and `style` attributes via targeted regular expressions while preserving non-visual attributes.
- **Script Cleanup**: Optionally removes styling-focused DOM calls (`classList`, `setAttribute('style', ...)`) and orphan selector variables, or wraps removed code in comments in non-destructive mode.
- **Line Diff**: Uses `jsdiff` to compare original and stripped output line by line.

---

## Shared Technical Core

Shared infrastructure is exposed through `js/core.js` and `js/utils/`:

- **Adaptive Formatting & Sanitization (`format-utils.js`)**: Normalizes decimal separators and formats numbers, currencies, and scientific notation. Used by Rule of Three Calculator, Aspect Ratio Calculator, Tax Calculator, and File Metadata Viewer.
- **Drop Zone Orchestration (`ui-utils.js`, `file-list.js`)**: Handles file inputs, drag-over states, and binary reading. Used by File Metadata Viewer, HTML Extractor, HTML Merger, Style Stripper, and CSS Compare.
- **Multi-View Tab Interface (`tabs.js`)**: Switches between Preview, Raw Code, JSON, Hex, and Comparison views without re-rendering the tool shell. Used by CSS Compare, HTML Extractor, HTML Merger, Style Stripper, and File Metadata Viewer.
- **Sortable Grid & Persistence (`ui-utils.js`)**: Manages drag-and-drop DOM reordering and `localStorage` serialization. Used by Customizable Dashboard and Web Color Viewer.
- **ZIP Generation (`file-utils.js`)**: Builds uncompressed ZIP archives with CRC-32 checksums and UTF-8 filename flags (Bit 11) without external libraries. Used by HTML Extractor and CSS Compare.
- **Global Feedback System (`toast.js`, `ui-utils.js`)**: Coordinates status toasts and inline input validation across all tools.

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Acknowledgments
- **[jsdiff](https://github.com/kpdecker/jsdiff)**, line-by-line diffing library used by Style Stripper.

---

## Changelog

### [1.0.6]
- **Added**:
  - **Aspect Ratio state persistence**: Local state storage via `GlobalSettings` with per-tool Data Saving permission controls.
- **Changed**:
  - **Modal scroll handling**: Body scroll locking and flex-based internal scrolling for the Global Settings modal on mobile viewports.

### [1.0.5]
- **Added**:
  - **Aspect Ratio scaling controls**: Contextual **×2** and **/ 2** buttons for scaling the active dimension.

### [1.0.4]
- **Added**:
  - **Crawler and security metadata**: Added `robots.txt`, `sitemap.xml`, and `.well-known/security.txt`.
- **Security**:
  - **Content Security Policy**: Hardened CSP directives in `index.html`.

### [1.0.3]
- **Added**:
  - **Centralized version display**: Version constant in `APP_CONFIG` displayed inside the Global Settings modal.

### [1.0.2]
- **Fixed**:
  - **HTML Extractor preview**: Replaced temporary Blob URLs with direct code inlining to resolve preview instability.

### [1.0.1]
- **Fixed**:
  - **ZIP archive generation**: Corrected header offsets and added UTF-8 filename support in HTML Extractor and CSS Compare.

### [1.0.0]
- **Added**: Initial release.
  - **Core utility suite**: Rule of Three Calculator, Aspect Ratio Calculator, Tax Calculator, File Metadata Viewer, Web Color Viewer, CSS Compare, HTML Extractor, HTML Merger, and Style Stripper.
  - **Global settings**: Currency, number formatting, and background animation controls.
  - **Local state persistence**: Per-tool preferences and state stored in `localStorage`.
  - **Client-side architecture**: Zero-server execution built with modular Vanilla JavaScript (ESM) and CSS3.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
