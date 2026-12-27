# Skeleton API

[![Edge Extension](https://img.shields.io/badge/Browser-Microsoft%20Edge-blue.svg)](https://microsoftedge.microsoft.com/addons)
[![CS Student](https://img.shields.io/badge/Developer-CS%20Student-indigo.svg)](#-author)

**[Download from the Microsoft Edge Add-ons Store](https://microsoftedge.microsoft.com/addons/detail/jjjfflokojljcagdnfgmeibojganklgb)**

A high-performance developer utility built for the Microsoft Edge Sidebar. Skeleton API instantly transforms raw JSON responses from the active browser tab into clean TypeScript interfaces and ready-to-use Fetch client code.

*Note: This repository serves as a portfolio showcase of the extension's source code. To use the tool, please install the official published version from the link above.*

## The Problem It Solves

During full-stack development, writing TypeScript interfaces for complex, deeply nested JSON APIs is a repetitive and time-consuming process. Existing web-based converters require developers to constantly switch tabs, copy-paste raw data, and manage temporary files. 

Skeleton API solves this by sitting natively in your browser's sidebar. It reads the JSON directly from your active tab and generates the required boilerplate code, allowing you to copy it straight into your project without disrupting your workflow.

## Core Features

* **Deep Type Inference:** Recursively crawls through nested JSON arrays and objects to build a complete, perfectly typed TypeScript tree.
* **API Client Generation:** Automatically generates a boilerplate asynchronous fetch function mapped to the inferred root types.
* **Persistent State:** Utilizes a manual generation trigger. Your generated code remains safely in the sidebar even as you switch tabs.
* **Native IDE Aesthetic:** Features a permanent dark theme, custom minimal scrollbars, and full TypeScript syntax highlighting powered by Prism.js.
* **100% Local Processing:** Operates entirely within the browser. No data is collected, stored, or transmitted to external servers.

## Usage Guide

1. Install Skeleton API from the Edge Add-ons Store.
2. Navigate to any URL displaying a raw JSON response (e.g., a standard API endpoint).
3. Open the Skeleton API Sidebar.
4. Click the "Generate Skeleton" button.
5. The TypeScript interfaces and fetch code will render with full syntax highlighting.
6. Click "Copy to Clipboard" and paste the output directly into your codebase.

## Technical Architecture

* **Platform:** Manifest V3, Microsoft Edge Extension API (SidePanel, Scripting, ActiveTab)
* **Logic:** Native JavaScript (ES6+)
* **Styling:** Custom CSS with CSS Variables (Dark Theme)
* **Syntax Highlighting:** Prism.js

## Author

**Jalisa Malik**
Computer Science Student at Charusat University
Full-Stack, AI/ML, and Generative AI Developer
<!--TRACKER_START-->
### Project snapshot

**Total commits:** 15

**Contributors:** Jalisa Malik (15)

**Languages:** JavaScript 87.5% · CSS 10.5% · HTML 2.0%

### Latest commits

| Commit | Message | Author | Date |
|---|---|---|---|
| [`2a986a0`](https://github.com/jalisa2106/Skeleton-API/commit/2a986a0cf9645655cd4987aaefa97d7115090825) | ci: add README tracker | Jalisa Malik | 2026-12-27 |
| [`74873f6`](https://github.com/jalisa2106/Skeleton-API/commit/74873f6c50dd331a66d28bc8dc889483e04bf207) | Update README.md | jalisa2106 | 2026-06-09 |
| [`03884d8`](https://github.com/jalisa2106/Skeleton-API/commit/03884d809d873ab32d02ff5bd7eac87062c297b6) | Update README.md | jalisa2106 | 2026-06-03 |
| [`1d4ef4a`](https://github.com/jalisa2106/Skeleton-API/commit/1d4ef4a11002ac6b860ce1597d1711316cc1709b) | updated readme.md | Jalisa Malik | 2026-03-25 |
| [`9c3a8c7`](https://github.com/jalisa2106/Skeleton-API/commit/9c3a8c74b80fb0b21b1958aa4b567327fe4bdda5) | updated the logo | Jalisa Malik | 2026-03-20 |
| [`8f74652`](https://github.com/jalisa2106/Skeleton-API/commit/8f74652f02bfbe7ec823f56946b354d10d035234) | made some changes in md files | Jalisa Malik | 2026-03-20 |
| [`1b45fed`](https://github.com/jalisa2106/Skeleton-API/commit/1b45fedd0bfdf2403a9bfff2f106cb456ce53198) | added PRIVACY>md | Jalisa Malik | 2026-03-20 |
| [`8bcae72`](https://github.com/jalisa2106/Skeleton-API/commit/8bcae7249557d9b10c4d9f4f3bcba9c4eb9e257d) | changed icon | Jalisa Malik | 2026-03-20 |
| [`8c05921`](https://github.com/jalisa2106/Skeleton-API/commit/8c059216fd2af24858b9f226bc4fd43fb36027aa) | added logo | Jalisa Malik | 2026-03-20 |
| [`30af6e3`](https://github.com/jalisa2106/Skeleton-API/commit/30af6e3db9cd52334c799da09989bd7a83aa0cce) | updated the thee | Jalisa Malik | 2026-03-20 |

<sub>Tracker last ran: 27 Dec 2026, 04:29 PM IST</sub>
<!--TRACKER_END-->
