# Technical Details

## 🏗️ Architecture
- **Static Site**: No backend, no databases
- **Pure Frontend**: Everything runs in browser
- **JSON Data**: Simple and editable
- **Netlify Hosted**: Drag-and-drop deployment

## 🔍 Core Functions

### Data Loading (`script.js`)
```javascript
async function loadPromptsData() {
  try {
    const response = await fetch('data.json');
    promptsData = await response.json();
  } catch (error) {
    // Falls back to your 3 hardcoded prompts
  }
}
```

### Search System
Searches across:
- Prompt titles
- Prompt content  
- AI model tags

### Theme Engine
- Toggles between dark/light modes
- Saves preference in localStorage
- Uses CSS variables for all colors

## 🎨 Styling System

### CSS Variables Control Everything
```css
:root {
  --bg-primary: #0f0f1b;      /* Main background */
  --bg-card: #1c1c2e;         /* Card background */
  --text-primary: #f5f5f7;    /* Main text color */
  --accent: #7b4fff;          /* Brand color */
}
```

### Responsive Breakpoints
- **Desktop**: Full grid layout
- **Tablet**: Adjusted hero section
- **Mobile**: Single column, hidden visuals

## 📊 Data Structure

### Current Schema (`data.json`)
```json
[
  {
    "id": 1,                                // Unique number
    "title": "Surreal paper portrait",      // Display name
    "prompt": "A moody, cinematic portrait...", // Full prompt
    "tags": ["Gemini Nano Banana"],         // AI model tags
    "image": "Surreal_paper_portrait.png"   // Image file
  }
]
```

## 🚀 Deployment

### Netlify Setup
- Connected to your GitHub repo
- Auto-deploys on changes
- Global CDN with HTTPS

### File-by-File Breakdown
- `index.html` - Main structure (128 lines)
- `styles.css` - Complete styling (500+ lines) 
- `script.js` - All functionality (250+ lines)
- `data.json` - Your 3 prompts + structure

## ✅ Browser Support
- Chrome 60+, Firefox 55+, Safari 12+, Edge 79+
- No polyfills needed
- Modern but well-supported features