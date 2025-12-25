# Developer Guide 👨‍💻

This guide explains how the V2 app is structured so you can modify it easily.

## 🏗️ Architecture Overview

PromptCollection V2 is a **Single Page Application (SPA)** built with React.
It does **not** use a backend database. All data is stored in `src/data.js`.

### Key Components

#### 1. `src/data.js` (The Database)
Instead of SQL or MongoDB, we use a simple JavaScript array.
* **Pros:** Extremely fast, zero hosting costs, easy to edit.
* **Cons:** Requires a code update to add new prompts.

#### 2. `src/components/PromptCard.jsx`
The individual card you see in the grid.
* Handles the hover effects.
* Manages the "Copy" functionality.
* Uses `framer-motion` for the fade-in animation.

#### 3. `src/components/ShareGenerator.jsx`
This is the engine behind the "Share Image" feature.
* It renders a hidden HTML card (`div`).
* It uses `html2canvas` to take a screenshot of that hidden `div`.
* It converts the screenshot into a PNG file for the user to download or share.

#### 4. `src/components/AdminHelper.jsx` (`/admin`)
A hidden route that provides a UI for generating JSON.
* **Why?** Writing JSON manually is error-prone (missing commas, quotes).
* **How?** You type in the form, and it outputs the exact code needed for `data.js`.

## 🎨 Theming & Styling

We use **Tailwind CSS** for all styling.

* **Dark Mode:** Controlled by the `dark` class on the `<html>` tag.
* **Colors:** We use standard Tailwind colors (`slate-900` for dark backgrounds, `blue-600` for accents).
* **Fonts:** The app uses the system font stack by default for maximum performance.

## 🔄 Routing

We use `react-router-dom` for navigation:
* `/` -> Home (Grid View)
* `/prompt/:id` -> Detailed View
* `/admin` -> Admin Generator Tool