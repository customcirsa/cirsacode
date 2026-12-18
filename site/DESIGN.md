---
name: CIRSA Code
description: Visual Studio Code, rebuilt in Rust
colors: {
  accent: "#c69332",
  page: "light-dark(#f6f3ea, #101820)", fg: "light-dark(#101820, #f4f0e4)", muted: "light-dark(#58585a, #a39f94)",
  subtle: "light-dark(#6e6c68, #8a867c)", hover: "light-dark(#e8e4d6, #ffffff1a)", primary: "#064e42",
  on-primary: "#ffffff", line: "light-dark(#1018201a, #ffffff1c)", link: "light-dark(#064e42, #fbc558)" }
typography:
  display: { fontFamily: "Inter Variable, -apple-system, sans-serif", fontSize: "22px", fontWeight: 500 }
components:
  button-primary: { backgroundColor: "{colors.primary}", textColor: "{colors.on-primary}", rounded: "12px", height: "40px" }
  button-secondary: { backgroundColor: "{colors.page}", textColor: "{colors.fg}", rounded: "12px", height: "40px" }
  button-secondary-hover: { backgroundColor: "{colors.hover}" }
---

# Design System: CIRSA Code

## Overview

The layout of poo's landing page (github.com/morajabi/poo, commit `1893c39`, MIT, credited in `NOTICE.txt`), the owner's choice. One left-indented column in `src/routes/index.tsx`: the CIRSA lockup, the tagline as the one `h1` with a one-sentence summary, a download button per platform, an availability line, then `Desktop` in `src/desktop.tsx`, then three paragraphs from the README, the footer links and the legal line.

`Desktop` is a Mac desktop: macOS 27's Golden Gate dynamic wallpaper (the first frame of Apple's aerial videos `GG_LM_H` and `GG_DM_H`, from the wallpaper manifest in `~/Library/Application Support/com.apple.wallpaper/aerials`, scaled to 2000 px as `src/images/wallpaper-light.webp` and `wallpaper-dark.webp`, the owner's choice), a menu bar with CIRSA Code's menus, the editor screenshot as the window, and a benchmark panel with two metrics from the README. The panel hides below the `sm` breakpoint.

The page follows the visitor's system theme (`color-scheme: light dark`): colors are `light-dark()` pairs, and the wallpaper, the screenshot and the CIRSA lockup swap with `prefers-color-scheme`. The window has no CSS transform: a half-pixel translate blurs the screenshot.

## Colors

- **CIRSA palette** (port/notes.md "CIRSA branding"): corporate dark `#101820`, paper `#f6f3ea`, corporate emerald `#064e42`, gold `#c69332` and `#f1bf32`, cool gray `#58585a`.
- **Gold** (`accent`): CIRSA Code's bars in the benchmark panel.
- **Primary** (`primary`, text `on-primary`) the download button of the visitor's platform, corporate emerald with white text in both themes. **Page** (`page`) the background, **Text** (`fg`) the heading and body, **Muted** (`muted`) the summary, whose two numbers are `fg`, **Subtle** (`subtle`) the availability line, **Rule** (`line`) the desktop border, **Link** (`link`) the footer, **Hover** (`hover`) the secondary button hover. `panel*` and `bar*` are the benchmark panel and the menu bar.

## Components

- **Download button** (`DownloadAction`): every platform is a 40px button with a 1px inset ring of `fg` at 15% that fills with `hover` on hover. The `detected` variant (from `data-platform`, which the head script built from `platformOf` in `src/platform.ts` writes before first paint) moves the visitor's platform first, fills it with `primary`, swaps its platform icon for `download` and prefixes "Download for".
- **Lockup**: `src/images/logo-positive.png` on a light scheme and `logo-negative.png` on a dark scheme, the horizontal CIRSA logosymbol from the 2024 identity manual. The favicon is `port/assets/icon.png`, the gold apple on a transparent background.
- **Icons**: Iconly Two-Tone paths drawn inline by `Icon` in `src/icon.tsx`, stroked in `currentColor` with the second tone at 40% opacity, so each part (the arrow, the leaf, the eyes) can animate on hover. The Rust mark in the headline is simple-icons' (CC0) in `--color-rust`, `RustMark` in the same file.
- **Focus**: 2px `fg` outline, 3px offset (`:focus-visible` in `src/styles.css`).

## Motion

Keyframes and their timing live in `@theme` in `src/styles.css`, eased with `ease-out-expo`. On load the wallpaper settles, the hero rises in a 60ms stagger and the window opens; the window keeps no transform at rest. The benchmark panel's bars start when the panel is 60% in view (`Benchmark` in `src/desktop.tsx`) and grow at one speed, so the smallest number finishes first and its value lights up; Replay runs them again. On hover the download arrow drops in a loop and each platform icon moves once (wiggle, hop, pop); a press scales the button and its icon down. The menu bar clock shows the visitor's time after hydration. Under `prefers-reduced-motion` the load is a plain fade, and the bars and icons stay still.

## Do's and Don'ts

- **Do** keep the line "Not affiliated with Microsoft. Visual Studio Code is a trademark of Microsoft." on the page.
- **Do** retake both screenshots together, with the same window, folder and file, so the two themes show the same editor.
- **Do** take every number in the summary, the panel and the paragraphs from `README.md`, and update them with it.
- **Do** use the CIRSA logosymbol and lockups from the identity manual. Don't redraw them, and don't show a Microsoft or VS Code logo.
- **Don't** put `accent` on a second thing.
