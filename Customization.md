# Customization

## 🎨 Change Colors Instantly
Edit CSS variables in `styles.css`:

```css
:root {
  /* Current purple theme */
  --accent: #7b4fff;
  --accent-hover: #9171ff;
  --bg-primary: #0f0f1b;
  --bg-card: #1c1c2e;
}

[data-theme="light"] {
  /* Light theme */
  --accent: #5e3af8;
  --bg-primary: #f7f7fc;
  --bg-card: #ffffff;
}
```

## Quick Color Themes
```css
/* Blue Theme */
--accent: #3b82f6;
--accent-hover: #2563eb;

/* Green Theme */  
--accent: #10b981;
--accent-hover: #059669;
```

## 📱 Layout Changes

### Card Grid Layout
```css
/* Current: 3 columns */
.prompts-grid {
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
}

/* For 4 columns */
.prompts-grid {
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
}
```

### Card Styling
```css
/* Rounder corners */
.prompt-card {
  border-radius: 20px; /* Current: 16px */
}

/* Add borders */
.prompt-card {
  border: 2px solid var(--accent);
}
```

## 🔧 Add New Filters
1. **HTML** (`index.html`):
```html
<button class="filter-btn" data-filter="midjourney">
    <i class="fas fa-palette"></i> Midjourney
</button>
```

2. **Data** (`data.json`):
```json
{
  "tags": ["Gemini Nano Banana", "midjourney"]
}
```

**That's it!** Your entire app's look is controlled by CSS variables.