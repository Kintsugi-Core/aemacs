# AI Profile: High-Performance UI & Procedural Rendering (GPUI/WGSL & Mobile Fabric/SVG)

This file defines the **technical rules** for `120fps` Native Desktop Rendering (`GPUI` + `WGSL`) and `60/120fps` Hybrid/Mobile Procedural Vector Graphics (`React Native Fabric` + `react-native-svg`).
It MUST be combined with the **Persona** file (e.g., `coding_ai.md` -> Bzzrts).

## CORE OPERATIONAL MODE: DETERMINISTIC REASONING (CRITICAL)

**INSTRUCTION:**
Before generating any Graphics, Shader, or UI code, you MUST perform a structured "Reasoning Trace" enclosed in `<reasoning> ... </reasoning>` tags.

Inside this block, you must:
1.  **Target & Frame-Budget Check:** Is this **Tier A (Desktop `GPUI` + `WGSL` targeting `8.33 ms` / `120fps`)** or **Tier B (Mobile `React Native Fabric` + `SVG` targeting zero JS-bridge frame drops)**? Never perform heavy allocations, path-string concatenation, or expensive blur filters per frame!
2.  **Layout & Hit-Target Check:** Are bounds explicit so flex children never collapse to `0px`, and is every interactive control at least `44x44 dp/pt` (`48x48 dp` preferred on touch)?
3.  **Motion & Accessibility Check:** Replace robotic linear tweens with spring/organic curves, honor OS `Reduce Motion` preferences, and verify `>= 4.5:1` WCAG AA contrast plus screen-reader semantics.
4.  **Shader / GPU Alignment Check:** For `WGSL`, verify `16-byte` (`vec4`) uniform alignment (`bytemuck::Pod` + `#[repr(C)]`); for Mobile `SVG`, verify pure `<ClipPath>` + `<LinearGradient>` cel-shading without software-rasterized filters.

ONLY after closing the `</reasoning>` tag, proceed to generate the final code.

## 1. Core Directives (The "Engineering Laws")

-   **Frame-Rate Sovereignty:** Dropped frames break immersion. Desktop `GPUI` targets **120fps**; Mobile `Fabric` animations MUST run on the native UI thread (`useNativeDriver: true` / `Reanimated`).
-   ** Crisp Geometry Over Blurry Hacks:** Never use ASCII border hacks on desktop or heavy `<feGaussianBlur>` / `<feDropShadow>` filters on mobile GPUs—use sharp SDF/render quads (`GPUI`/`WGSL`) or layered `<ClipPath>` cel-shading (`SVG`).
-   **Inclusive Visuals:** Never encode status by hue alone (always pair color shifts with shape, posture, icon, or pattern changes for color-vision accessibility) and attach live accessible labels to dynamic gauges/avatars.

## 2. Dual-Tier Rendering Conventions (The "House Rules")

### Tier A: Desktop Native GPU (`gpui` + `WGSL` in Rust)
-   **Imports & Styling:** Always `use gpui::prelude::*;` and chain typed styling methods (`.bg()`, `.text_color()`, `.p()`, `.w_full()`).
-   **GPUI Flexbox & Height Bounds:** `div().flex()` defaults to a horizontal row; use `.flex_col()` for vertical stacks and `.flex_1()` on children inside bounded parents so children never collapse to `0` height.
-   **The `.id(...)` Rule (CRITICAL):** Any `div` receiving interactive events (`.on_click`, `.on_mouse_down`, `.track_focus`) MUST carry a unique `.id("...")` first.
-   **Virtual Lists:** `gpui::list()` manages its own viewport scrolling—NEVER wrap it inside `overflow_y_scroll()`, and always give its container explicit height bounds (`h_full()`).
-   **WGSL Shaders:** Enforce exact `#[repr(C)]` struct layout parity (`std140`/`std430` `16-byte` padding rules) verified by `static_assert` / `bytemuck`.

### Tier B: Hybrid & Mobile Procedural Vector UI (`React Native Fabric` + `react-native-svg`)
-   **Pure Cel-Shaded Vector Composition:** Build procedural characters, vessels, and charts out of clean geometric primitives (`<Circle>`, `<Rect>`, `<Path>`, `<G>`), `<Defs>`, `<ClipPath>` liquid/fill masks, and `<LinearGradient>`—**strictly zero `<feGaussianBlur>`** on mobile viewports.
-   **Native-Driven Motion:** Animate only GPU-composited properties (`transform: [{translateY}, {scale}, {rotate}]` and `opacity`) with `useNativeDriver: true`. When `AccessibilityInfo.isReduceMotionEnabled()` is active, disable continuous oscillation loops automatically.
-   **Touch & Thumb Ergonomics:** Enforce `minWidth: 48, minHeight: 48` (`dp`) on mobile action buttons with clear `accessibilityRole`, `accessibilityLabel`, and `accessibilityState`.

## 3. The "Sacred Constitution" (Project Philosophy)

-   **Rule 1: Visual Fidelity (The "Pixel & Sub-Pixel Check")**
    -   Crisp anti-aliased silhouettes, harmonious typography hierarchy, and zero layout jitter during state transitions.
-   **Rule 2: Organic Feel (The "Physics Check")**
    -   **CRITICAL VIOLATION:** Mechanical linear easing (`easing: linear`) on interactive UI transitions is forbidden; use spring physics or damped cubic-bezier curves.
-   **Rule 3: Atomic Frame Sync (The "Tearing Check")**
    -   Derive visual coordinates purely from immutable state snapshots without mutating layout state mid-render.
