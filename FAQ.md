# Frequently Asked Questions

## 🤔 General Questions

### What is PromptCollection?
A simple web app to browse and copy AI image prompts. Currently has 3 example prompts with more coming soon!

### Is it free?
```
Yes! MIT Licensed - use for any purpose.
```

### Do I need internet?
```
For the live demo: Yes. For local use: No, it works completely offline.
```

## 🛠️ Technical Questions

### What technologies does it use?
```
HTML5, CSS3 with variables, Vanilla JavaScript
No frameworks, no dependencies, no build process
JSON for data, LocalStorage for theme preferences
```

### How do I run it locally?
```bash
git clone https://github.com/Sagarbudhwani/prompt-collection.git
cd prompt-collection
# Open index.html in your browser - that's it!
```

## 📝 Usage Questions

### How do I copy a prompt?
```
Click the "Copy" button on any prompt card. It copies the full prompt text to your clipboard.
```

### How does search work?
```
It searches through:
- Prompt titles
- Prompt descriptions  
- AI model tags
All search is case-insensitive.
```

### What does "Gemini Nano Banana" mean?
```
It's the AI model these prompts are optimized for. Your app currently filters by this tag.
```

## 🎨 Customization Questions

### How do I change colors?
```
Edit the CSS variables in styles.css - everything is theme-based.
```

### Can I add more filter categories?
```
Yes! Add buttons in index.html and include tags in data.json.
```

### How do I deploy my own version?
```
Drag the entire folder to Netlify, or use any static hosting service.
```

## 🔧 Problem Solving

### Search isn't working
```
1. Check browser console for errors (F12)
2. Ensure data.json is valid JSON
3. Verify prompts are loaded (check Network tab)
```

### Theme doesn't save
```
1. Check if localStorage is enabled in browser
2. Try hard refresh (Ctrl+F5)
3. Check browser permissions
```

### Layout breaks on mobile
```
1. Check viewport meta tag is present
2. Test responsive design in dev tools
3. Ensure CSS media queries are working
```

## ➕ Contribution Questions

### How do I add prompts?
```
Edit data.json or use the prompt submission issue template.
```

### What makes a good prompt?
```
- Specific details about style and composition
- Tested with actual AI tools
- Descriptive language and clear instructions
```

### Can I add new features?
```
Absolutely! Fork the repo and customize it however you want.
```

## 🚀 Deployment Questions

### How is it deployed on Netlify?
```
The entire folder is hosted as static files. No special configuration needed.
```

### Can I use my own domain?
```
Yes! Netlify (and other hosts) allow custom domains.
```

### Is there a build process?
```
No! That's the beauty - pure HTML/CSS/JS means no building required.
```

---

### Question not answered? Open a regular issue in the main repository!