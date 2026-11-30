# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static, single-page website for "Universidad Sngular" (a fictional university), served via GitHub Pages (`diegorodriguez-droid.github.io`). There is no build system, package manager, linter or test suite: edit the files and open `index.html` in a browser to check changes. The UI language is Spanish (`lang="es"`), so keep copy in Spanish.

## Architecture

Everything lives in `index.html` (HTML + `<style>` + `<script>` in one file); `robots.txt` explicitly allows the `atlassian-bot` crawler.

- **CSS design tokens** are declared in `:root` at the top of the `<style>` block. Colors are used via variables, not hardcoded. Notably the header (`nav`) and the hero use **separate** tokens: `--color-header-bg` / `--color-header-hover` / `--color-header-text` / `--header-text-shadow` for the header, and `--hero-bg-color` (`#0D1382`) for the hero. Changing the header color means editing the header tokens only, so the hero is unaffected. Header text is white, so any new header background must keep WCAG AA contrast (≥ 4.5:1).
- **Data is embedded in JS**: the `AREAS` object (5 knowledge areas, each with color/icon/faculty) and the `GRADOS` array (each degree references an area by key) at the start of the `<script>` block. Adding or editing a degree means editing `GRADOS` only; the UI is generated from it.
- **Rendering**: `renderGrid(area)` builds the card grid and is driven by the filter bar (`#filters` click handler); `openPanel(id)` / `closePanel()` control the side detail panel (`--panel-w`, overlay, Escape key to close).
- **Third-party widget**: two inline scripts in `<head>` load the Atlassian Customer Service Management chat widget (`window.csmWidgetSettings`, site/cloudId/widgetId). Don't change those IDs unless asked.

## Workflow

Work is tracked in Jira project **MOBL** ("Mobile Dev", board "MOBL Cowboys"). Branches follow `MOBL-<n>-<slug>` and commits use conventional style with the ticket in parentheses, e.g. `feat(header): cambiar color del header ... (MOBL-63)`. Changes land through pull requests into `main`.
