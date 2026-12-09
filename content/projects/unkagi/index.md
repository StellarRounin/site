---
title: "Unkagi"
date: 2026-12-08T16:40:00-06:00
description: "A lightweight browser search redirector adapted to Kagi's !bang shortcuts."
tags:
  - TypeScript
  - Vite
  - PWA
  - Open source
github: "https://github.com/StellarRounin/unkagi"
demo: "https://stellarrounin.github.io/unkagi/"
status: "Active"
---

# Unkagi

[Source code](https://github.com/StellarRounin/unkagi) · [Live demo](https://stellarrounin.github.io/unkagi/)

## Overview

Unkagi is my fork of [Unduck](https://github.com/T3-Content/unduck), adapted to use Kagi's bang catalog. A bang is a shortcut that sends a search directly to a specific website, so typing something like `!gh hugo` can take you straight to a GitHub search.

The project is a browser-side redirector, not a search index or a new search engine. It can be configured as a custom search engine using this URL:
https://stellarrounin.github.io/unkagi?q=%s

## Why I built it

I use search shortcuts a lot, and I wanted to use Kagi's catalog without changing the way I search from the address bar. Unduck already provided a good starting point, so I adapted it rather than rebuilding everything from scratch.

## Architecture

The application reads the `q` parameter, finds the requested bang or alias in the catalog and builds the destination URL. If a shortcut isn't recognized, it uses the configured default bang (Brave by default). A bang without a search term opens the corresponding website directly.

It uses TypeScript and Vite, with PWA configuration and a static deployment on GitHub Pages. Search routing happens in the browser; there is no custom search backend. The destination search engine still receives the query.

## What I learned

Working on a fork taught me to understand an existing codebase before changing its behavior. Small features like alias matching, URL encoding and fallback handling have a noticeable effect on how a tool feels in daily use.

I also learned to keep a clear distinction between what the original project provides and the changes I make on top of it.
