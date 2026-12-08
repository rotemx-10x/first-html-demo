# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A two-page static HTML demo: `index.html` and `second.html`, linked to each other with relative `<a href>` paths. There is no CSS, no JavaScript, no package manager and no build, lint or test tooling.

## Running

Open `index.html` directly in a browser (`open index.html` on macOS). No server is required; relative links resolve from the file system.

## Notes

- Both pages must stay in the same folder, since each links to the other by bare filename.
- `.idea/` (WebStorm) and `.playwright-mcp/` (Playwright screenshots and logs) are local tool output, not part of the site. Do not commit them.
