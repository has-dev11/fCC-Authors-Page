# freeCodeCamp Authors Page

A responsive front-end web application built as part of the **freeCodeCamp JavaScript Algorithms and Data Structures** curriculum, fetching author profiles asynchronously and rendering them as interactive cards with pagination controls.

## Overview

This project demonstrates asynchronous JavaScript and dynamic DOM manipulation in practice. It retrieves a list of freeCodeCamp news authors from a JSON API endpoint using the Fetch API, renders author cards incrementally, and provides a **"Load More Authors"** button that disables cleanly once all profiles have been displayed.

## Key Features

* **Asynchronous Data Fetching:** Uses `fetch()` and `.then()` / `async` workflows to retrieve external JSON author data and handle network errors gracefully.
* **Dynamic DOM Rendering:** Generates structured author cards containing avatars, names, biographies, and links to each author's articles.
* **Incremental Pagination:** Displays authors in batches and loads additional entries on demand without reloading the page.
* **Responsive Card Layout:** Adapts cleanly across desktop, tablet, and mobile viewports using modern CSS.

## Tech Stack

* **HTML5** — Semantic page structure.
* **CSS3** — Responsive grid/flexbox layout and dark-themed card styling.
* **JavaScript (ES6+)** — Fetch API, array slicing, event listeners, and DOM manipulation.
* **Git & GitHub** — Version control and repository hosting.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/has-dev11/fCC-Authors-Page.git](https://github.com/has-dev11/fCC-Authors-Page.git)
   cd fCC-Authors-Page
