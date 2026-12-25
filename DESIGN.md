---
version: alpha
name: tumika
description: The macOS tray icon and the popover it opens.
colors:
  primary: "#1c1c1e"
  surface: "#ffffff"
  ink: "#1c1c1e"
  ink-dim: "#6e6e73"
  rule: "rgba(0, 0, 0, 0.08)"
  ok-bg: "#e4f6e7"
  ok-ink: "#1d7a32"
  attention-bg: "#fdeede"
  attention-ink: "#a4540d"
  stopped-bg: "#f2f2f4"
  stopped-ink: "#5a5a60"
  dark:
    surface: "#1b1d21"
    ink: "#f5f5f7"
    ink-dim: "#9b9ba1"
    rule: "rgba(255, 255, 255, 0.1)"
    ok-bg: "#1d3a26"
    ok-ink: "#7fe097"
    attention-bg: "#3b2a18"
    attention-ink: "#f4b874"
    stopped-bg: "#2a2c31"
    stopped-ink: "#c3c3c9"
typography:
  title:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif'
    fontSize: 16px
    fontWeight: 600
  body:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif'
    fontSize: 13px
    fontWeight: 400
  label:
    fontFamily: '-apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif'
    fontSize: 12px
    fontWeight: 600
  meta:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: 12px
    fontWeight: 400
  footnote:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: 11px
    fontWeight: 400
spacing:
  xs: 4px
  sm: 8px
  md: 10px
  lg: 16px
rounded:
  sm: 6px
  lg: 12px
  full: 999px
components:
  popover:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  detail:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-dim}"
    typography: "{typography.body}"
  pill-ok:
    backgroundColor: "{colors.ok-bg}"
    textColor: "{colors.ok-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
  pill-attention:
    backgroundColor: "{colors.attention-bg}"
    textColor: "{colors.attention-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
  pill-stopped:
    backgroundColor: "{colors.stopped-bg}"
    textColor: "{colors.stopped-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
  quit:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
  quit-hover:
    backgroundColor: "{colors.stopped-bg}"
---

# Design

## Overview

Quiet, native, plain. The app looks like part of macOS, says how the daemon is, and otherwise stays out of
the way. That rules out a brand colour, a custom font and decoration.

The tray icon is the app's permanent surface: it has no Dock icon and no menu bar of its own. Clicking
the icon opens a small popover that says how the daemon is and what to do about it. The styles are in
`source/desktop/src/index.css`, the wording in `source/desktop/src/daemon.ts`.

This document covers the tray app and any window it opens, not the page at `get.tumika.org`.

## Colors

Colour is only for status. Everything else is ink on the surface.

The popover follows the system's light or dark appearance. Each token above has its dark value in the
`dark` group, and `primary` is the same value as `ink`.

- **Ink** is for text that names something or asks for an action; **ink-dim** is for everything that
  explains it.
- **Rule** is the line above the footer.
- **Ok**, **attention** and **stopped** are background and text pairs for the state pill. A daemon that is
  still being checked uses the stopped pair, which is also the hover background of the Quit button.

## Typography

The interface uses the system font. Monospace is for what the machine reports: versions, uptime, the
time of the last poll and the address.

## Layout

The popover is 320 by 200 pixels and does not resize. Its padding is `lg` and the gap between its lines is
`sm`. The footer stays at the bottom whatever the lines above it show.

## Shapes

`lg` is the popover, whose corners are the window's own; `sm` is a button; `full` is the pill.

## Voice & Content Strategy

- A state is named in one or two words: Running, Degraded, Stopped, Needs setup, Token rejected.
- Only a daemon that answers and reports itself healthy is called Running.
- When only the operator can fix a state, the popover gives the exact command to run.
- An unfinished step ends in an ellipsis: "Checking…".

## Components

- **State pill**: a dot and the state's name, in the pair for its tone. The dot takes the text's colour.
- **Tray icon**: black with transparency, coloured by macOS. There are three shapes: all clear, needs you
  and stopped.
- **Quit**: no background of its own until it is hovered.

## Do's and Don'ts

- Do use the system font, and follow the system's light and dark appearance.
- Do put the state in words beside every status colour.
- Do offer one next action at a time.
- Don't use colour for anything but status.
- Don't add a brand colour or a custom font.
