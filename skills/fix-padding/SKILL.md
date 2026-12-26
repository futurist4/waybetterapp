---
name: fix-padding
description: Fix padding, gaps, alignment, overflow, and DPI scaling defects across a desktop or native app GUI (Rust, C++, Windows, or web-shell frameworks) at the root cause via shared spacing tokens and layout rules.
metadata:
  argument-hint: "[screen, component, or layout to fix]"
---

# Fix App Padding, Spacing, and Alignment

Eliminate spacing, padding, alignment, clipping, and responsive layout defects across the app. Always fix the root cause in shared spacing tokens, reusable components, and parent layout rules rather than patching individual screens with ad-hoc margins.

## 0. Mandatory: visit the references first

Before editing any layout or spacing code (even for small fixes), open the matching sites in [Stack References](./references/stack-references.md).

1. Detect the language and framework from project files (`Cargo.toml`, `CMakeLists.txt`, `*.pro`, `*.csproj`, `*.vcxproj`, `package.json`).
2. Open the layout documentation for the active stack (**Rust** + AccessKit, **C++**, **Windows / Fluent**, or **Web shell** framework + UI kit), plus at least one reference from **Design systems and UI kits**, **Real product galleries**, **Type, color, icons**, and **Accessibility**.
3. Tell the user which pages you opened and what layout/spacing guidance you took from each before writing code. Never cite a page you did not open; if a site fails or needs login, say so and try another in the same category.

## 1. Inspect and trace root causes

1. Read the existing theme, spacing tokens, and shared container/row/card/dialog components.
2. Pick or align with ONE design system for the platform (Windows: Fluent 2; Apple: HIG; otherwise: Material 3 or the product's own system).
3. Capture or inspect the affected views and record every defect (`view`, `component`, `state`, `problem`, `root cause`) before changing code.

## 2. Centralize spacing tokens first

Define or normalize spacing and radius tokens in one central place and replace raw numeric spacing values inside components:

| Token | Default scale (or existing design system scale) |
|---|---|
| Spacing | 4, 8, 12, 16, 24, 32, 48 |
| Radius | 4, 8, 12 |

## 3. Enforce layout and spacing rules (zero defects)

Fix in strict order (`tokens -> shared components -> layouts`):

- **Clear ownership:** Containers own internal padding; parents own gaps between children. Remove stacked margins that double up spacing.
- **Component parity:** Enforce identical internal padding across equivalent cards, modals, forms, list rows, and navigation items.
- **Visual grouping:** Keep spacing inside a logical group smaller than spacing between separate groups.
- **Axis and optical alignment:** Align text, icons, and controls to shared grid axes. Align icons and labels optically rather than relying blindly on bounding boxes.
- **Uniform row geometry:** Controls sitting on the same row must share the same height.
- **Flexible sizing:** Remove fixed coordinates and fixed text widths that break when content or DPI changes.
- **Explicit overflow rules:** Every text element must wrap, truncate with a tooltip, or scroll. Never allow clipped or colliding text.
- **Zero layout shift:** Reserve space for spinners, inline errors, and scrollbars so content never jumps when state changes.

## 4. Verify across the stress matrix

Re-run and inspect the app across all affected views and compare against the initial state:

- Window sizes: smallest supported, typical size, very wide
- OS DPI scaling: `100%`, `125%`, `150%`, `200%`
- Themes: light, dark, and high contrast
- Content extremes: empty, loading, error, disabled, single item, thousands of items
- Text extremes: very long strings, long unbroken words, and translated text roughly 40% longer

Also confirm target sizes remain at least `24x24` (`44x44` for touch). Report every root cause fixed, what was verified and how, and anything that could not be checked.
