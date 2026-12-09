---
title: "Personal Website"
date: 2026-12-08T16:30:00-06:00
description: "A minimalist Hugo blog and portfolio with a simple, content-first architecture."
tags:
  - Hugo
  - HTML
  - CSS
  - Static sites
  - Git
  - Open source
github: "https://github.com/StellarRounin/site"
demo: "https://page.stellarrounin.com/"
status: "Active"
---

# Personal Website

[Source code](https://github.com/StellarRounin/site) · [Live site](https://page.stellarrounin.com/)

## Overview

This website is my corner of the internet, a place to write about things I'm learning, document projects and share ideas. It's built with Hugo and the Bear Blog theme, with custom layouts for the parts that need them.

## Why I built it

I wanted a website that was easy to maintain and didn't need a database or a JavaScript framework just to display an article. Owning the source and keeping my writing in Markdown means I can change how the site looks without rewriting the content.

## Architecture

Hugo turns Markdown content, templates and assets into static pages. The site uses a lightweight theme and custom project templates, and the source is versioned in Git. Projects are individual Markdown files with metadata for their descriptions and technologies, so the index can be generated automatically. The repository also includes Nix/devenv configuration for the development environment.

## What I learned

Keeping the content model simple makes a site easier to extend. I also learned how Hugo separates content from presentation and how to override theme behavior without replacing the entire theme.

Building a portfolio is a good reminder that the goal isn't always to use more technology. Sometimes the best solution is the one that lets me publish and move on.
