# Customization Guide 🎨

Want to make PromptCollection your own? Here is how to modify the branding, colors, and features.

## 🖼️ Changing the Logo

The app uses a simple image file for the logo.

1.  **Prepare your logo:** Create a square PNG or JPG image (recommended size: 512x512).
2.  **Rename it:** Name your file `logo.png`.
3.  **Replace:** Go to the `public/` folder and overwrite the existing `logo.png`.
4.  **Favicon:** Replace `favicon.ico` in the same folder to change the browser tab icon.

> **No code changes needed!** The app automatically loads `/logo.png`.

## 🎨 Changing Colors

We use Tailwind CSS, so changing the color scheme is easy.

### Method 1: Global Backgrounds
Open `src/index.css` (or `App.jsx`). You will see the main wrapper:

```jsx
<div className="min-h-screen bg-gray-50 dark:bg-slate-900 ...">
```

* Change dark:bg-slate-900 to dark:bg-black for an OLED black theme.
* Change `bg-gray-50` to `bg-white` for a stark white theme.

### Method 2: Accent Colors (Buttons/Links)
The app uses **Blue** (`blue-600`) as the primary accent.
To change this to **Purple**:
1.  Open VS Code.
2.  Press `Ctrl + Shift + F` (Global Search).
3.  Search for `blue-600`.
4.  Replace all occurrences with `purple-600`.

## 🏷️ Customizing Categories

In V2, categories are **dynamic**. You do not need to edit a list of categories in the code.

* **To Add a Category:** simply add a prompt in `data.js` with a new category name (e.g., `"Pixel Art"`).
* **Result:** A "Pixel Art" button will automatically appear in the top navigation bar.
* **To Remove a Category:** Delete all prompts that use that category name. The button will disappear automatically.

## 🔒 Hiding the Admin Page

By default, the Admin Generator is available at `/admin`. Since there is no login system, anyone who knows the URL can see it (though they cannot save data to your file).

If you want to disable it entirely for the public version:

1.  Open `src/App.jsx`.
2.  Find the Route for admin:
    ```jsx
    {/* SECRET ADMIN PAGE */}
    <Route path="/admin" element={<AdminHelper />} />
    ```
3.  Comment it out or delete it.