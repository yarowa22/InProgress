# Testing Document

## Overview

This document explains how the website was tested to make sure pages load correctly, links work, and content is displayed properly.

## Functional Tests

| Test Item | Method | Expected Result | Actual Result |
|---|---|---|---|
| Homepage loads | Open `index.html` in browser | Page displays correctly | Pass |
| Navigation — Home link | Click Home in nav | `index.html` opens | Pass |
| Navigation — Overview link | Click Overview in nav | `overview.html` opens | Pass |
| Navigation — Neuron link | Click Neuron in nav | `neuron.html` opens | Pass |
| Navigation — Language link | Click Language in nav | `language.html` opens | Pass |
| Navigation — Digits link | Click Digits in nav | `digits.html` opens | Pass |
| Active nav highlight | Load each page | Current page link is highlighted | Pass |
| CSS styling | Load every page | Same design appears on all pages | Pass |
| Responsive layout | Resize browser to under 768px | Layout stacks vertically and remains readable | Pass |
| Footer appears | Scroll to bottom of each page | Footer is visible at the bottom | Pass |
| Code blocks | View neuron, language, digits pages | Code is displayed in dark block with monospace font | Pass |
| Tables | View overview, language, digits pages | Tables display with borders and headings | Pass |
| Buttons | Click all `.btn` elements | Correct page or section opens | Pass |

## Content Checks

| Check | Result |
|---|---|
| Headings are in correct order (`h1` → `h2` → `h3`) | Pass |
| Spelling and grammar reviewed | Pass |
| Code examples appear in `<pre><code>` blocks | Pass |
| Tables have `<caption>` and `<thead>` | Pass |
| Semantic HTML elements used throughout | Pass |
| Character entities used correctly | Pass |
| All pages link to `styles.css` | Pass |
| No broken internal links | Pass |

## HTML / CSS Checks

| Check | Result |
|---|---|
| All pages use `<!DOCTYPE html>` | Pass |
| All pages have `lang="en"` on `<html>` | Pass |
| All pages have `<meta charset="UTF-8">` | Pass |
| All pages have `<meta name="viewport">` | Pass |
| CSS uses custom properties for colours and spacing | Pass |
| No inline styles used | Pass |
| Sticky header works on scroll | Pass |
| Hover effects work on buttons and nav links | Pass |

## Issues Found and Fixed

| Issue | Fix Applied |
|---|---|
| Original stylesheet used a gradient as a text color value | Replaced with a plain hex colour for text and gradient only for backgrounds |
| Original homepage had Lorem Ipsum placeholder text | Replaced with real project descriptions |
| Original site had no project documentation pages | Added `neuron.html`, `language.html`, `digits.html`, `overview.html` |
| `contact.html` footer was placed outside `<body>` | Fixed structure so footer is inside `<body>` |
| Navigation did not highlight the active page | Added `class="active"` to the correct link on each page |