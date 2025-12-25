# Installation & Setup 🛠️

Unlike the previous version, V2 requires a Node.js environment to run.

## Prerequisites

* **Node.js** (Version 16 or higher recommended).
* **Git** installed on your machine.

## Step-by-Step Guide

### 1. Clone the Repository
Open your terminal and run:
```bash
git clone [https://github.com/Sagarbudhwani/prompt-collection.git](https://github.com/Sagarbudhwani/prompt-collection.git)
cd prompt-collection
```

### 2. Install Dependencies
This project uses `npm` to manage libraries like React, Framer Motion, and Tailwind.
```bash
npm install
```

### 3. Start the Local Server
This will start a local development server with hot-reloading (changes appear instantly).
```bash
npm run dev
```

> **Note:** The terminal will show a local URL, usually `http://localhost:5173`. Open this in your browser.

## Building for Production

If you want to deploy this to a live server (like Netlify or Vercel), you need to build the optimized version:

```bash
npm run build
```

This creates a dist/ folder containing the final HTML/CSS/JS files ready for upload.