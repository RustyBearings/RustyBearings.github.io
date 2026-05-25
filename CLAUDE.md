# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-file static portfolio website for Chaz Travers, hosted on GitHub Pages. The entire site is `index.html` — no build tools, no frameworks, no dependencies, no JavaScript.

## Structure

Everything lives in `index.html`: all CSS is in a `<style>` block in `<head>`, and all content is inline HTML. Sections in order: nav, hero, projects, skills, about, contact, footer.

## Design System

CSS custom properties defined in `:root`:

| Variable | Value | Use |
|---|---|---|
| `--bg` | `#0d0d0d` | Page background |
| `--surface` | `#161616` | Card backgrounds |
| `--border` | `#222` | Card/nav borders |
| `--accent` | `#00e5ff` | Primary accent (cyan) |
| `--accent2` | `#7c3aed` | Secondary accent (purple) |
| `--muted` | `#666` | Subdued text |
| `--tag-bg` / `--tag-color` | `#1a1a2e` / `#a78bfa` | Skill/tech tags |

## Key Patterns

**Project cards** (`.project-card`): surface background, border, hover lifts `translateY(-2px)` and reveals a cyan→purple gradient top border via `::before`. Each card has `.project-header` (name + status badge), `.project-desc`, `.project-bullets` (arrow-prefixed list), and `.tags`.

**Status badges**: `.status-active` (cyan tint) or `.status-wip` (amber tint).

**Buttons**: `.btn.btn-primary` (solid cyan, black text) or `.btn.btn-outline` (transparent, border).

**Responsive breakpoint**: `max-width: 600px` — hides nav links, collapses about grid to single column.

## Deployment

Push to `master` branch — GitHub Pages serves it automatically from the repo root. No build step needed.

## Content To Update

The contact section GitHub and LinkedIn links (`github.com/yourusername`, `linkedin.com/in/yourprofile`) still have placeholder URLs that need real values. Email is set to `chaztravers@gmail.com`.
