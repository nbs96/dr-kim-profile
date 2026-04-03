# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Application

Since this is a static frontend-only application with no build process, there are three ways to run it:

1. **Direct file opening**: Double-click `index.html` or drag it into a browser
2. **Python HTTP server**: `python -m http.server 8000` then visit `http://localhost:8000`
3. **VS Code Live Server**: Right-click `index.html` → "Open with Live Server" (requires Live Server extension)

No build, test, or lint commands exist for this project.

## Architecture Overview

### Three-Layer Architecture

**Layer 1: Data (storage.js)**
- `BucketStorage` object manages all LocalStorage interactions
- Methods: `load()`, `save()`, `addItem()`, `updateItem()`, `deleteItem()`, `toggleComplete()`, `getStats()`, `getFilteredList()`
- Single source of truth for bucket list data
- Returns/accepts plain JavaScript objects (no classes)

**Layer 2: UI Logic (app.js)**
- `BucketListApp` class handles all DOM manipulation and event handling
- `cacheElements()`: Store DOM references for performance
- `bindEvents()`: Register event listeners on initialization
- `render()`: Single function that updates entire UI (stats + list)
- Uses `BucketStorage` methods to persist changes

**Layer 3: HTML Structure (index.html)**
- Pure HTML with Tailwind CSS utility classes
- Tailwind loaded via CDN from `<script src="https://cdn.tailwindcss.com"></script>`
- Modal, form, and list elements defined statically
- Inline event handlers call `app` instance methods directly

### Data Flow
```
User Input → app.js event handler → BucketStorage method → LocalStorage write
LocalStorage read → app.js render() → Update DOM with HTML
```

### State Management
- **Persistent state**: Bucket list array in LocalStorage (key: `'bucketList'`)
- **UI state**: `currentFilter` and `editingId` stored in `BucketListApp` instance
- **No external state manager**: Simple and direct

## Key Code Patterns

**Data Structure (bucket item)**
```javascript
{
  id: "1730880000000",           // Unix timestamp as ID
  title: "Goal text",
  completed: false,
  createdAt: "2025-11-06",       // ISO date string
  completedAt: null              // ISO date string or null
}
```

**XSS Prevention**
- Always use `escapeHtml()` method in app.js when inserting user text into HTML
- Method creates a div with textContent to safely convert to HTML

**Event Handling**
- Global `app` instance is available for inline onclick handlers in HTML: `onclick="app.handleX()"`
- Avoid adding onclick handlers to dynamically created elements; use parent element delegation instead

**Adding New Features**
- UI changes: Update `createBucketItemHTML()` in app.js
- New buttons/filters: Add HTML to index.html, then implement handler method in app.js
- New data properties: Update data structure, add to `addItem()` in storage.js, add to render logic
- Styling: Use Tailwind utility classes; add custom CSS to styles.css only if Tailwind doesn't have it

## File Purposes

| File | Purpose |
|------|---------|
| `index.html` | UI structure; Tailwind classes; modal and form templates |
| `js/storage.js` | All LocalStorage CRUD operations and filtering logic |
| `js/app.js` | DOM caching, event binding, rendering, user interaction handling |
| `css/styles.css` | Custom animations, media queries, dark mode, hover effects |
| `README.md` | User-facing documentation; feature list; installation instructions |

## Important Details

- **No dependencies**: Pure vanilla JavaScript; Tailwind is loaded via CDN (no npm install needed)
- **LocalStorage limits**: ~5-10MB per domain; no concerns for typical bucket lists
- **Browser compatibility**: Works in all modern browsers with LocalStorage support
- **Mobile responsive**: CSS media queries handle 320px+ screens
- **Dark mode**: Automatically detects OS preference via `prefers-color-scheme` media query
- **HTML escaping**: Critical for preventing XSS when displaying user-entered bucket list titles

## Common Tasks

**Add a new property to bucket items**
1. Update data structure in `BucketStorage.addItem()` (e.g., add `dueDate: null`)
2. Update `createBucketItemHTML()` to display the new property
3. Add UI to modify it (e.g., edit modal input, or new modal section)

**Change colors**
- Modify Tailwind classes in `index.html` (e.g., `bg-blue-600` → `bg-purple-600`)
- Modify color variables in `css/styles.css` if needed

**Add a new filter**
1. Add filter button HTML to `index.html`
2. Implement filter logic in `BucketStorage.getFilteredList()`
3. Add handler in `BucketListApp.handleFilter()`

**Debug data**
- Open browser DevTools Console
- Type `BucketStorage.load()` to see all items in LocalStorage
- Type `app` to inspect the current app instance
