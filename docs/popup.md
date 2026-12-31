## Introduction
**CM Popup** lets you build popups in the WordPress block editor using regular blocks — headings, text, images, buttons, forms, anything blocks can do.

There are two ways to use the CM Popup block:

| Type | Where you add it | When it shows |
|---|---|---|
| **Local popup** | Insert the **CM Popup** block inside any page or post | Only on that page/post, wherever you placed it |
| **Global popup** | **WP Admin → Popups → Add New Popup** | Anywhere on your site, based on the **Popup Placement** rules |

## Adding a popup

### Option A — Local popup (in a page or post)
1. Open the page or post in the block editor.
2. Click the **+** block inserter and search for **CM Popup**.
3. Insert the block, then add your content inside it.

The popup appears only on that page or post. Use the **Preview popup** button in the block toolbar to see how it will look.

### Option B — Global popup (site-wide / conditional)
1. Go to **WP Admin → Popups → Add New Popup**.
2. The editor opens with a single **CM Popup** block already in place.
3. Add your content inside the popup.
4. Set where it appears in the **Popup Placement** panel (see below).

![CM Popup editor](assets/cm-popup-editor.png)

## Adding blocks inside a popup
You can add, edit, reorder, and remove blocks inside the popup just like anywhere else in the editor — the popup interior is fully editable.

![CM Popup block settings](assets/cm-popup-settings.png)

The block starts with a heading and a paragraph. Add any other blocks you need.

## Popup block settings

Select the **CM Popup** block and open the **Block** tab in the sidebar.

### Trigger — when the popup opens
**Open popup when**
- **Page loads** — open on page load. Set **Delay before opening (seconds)** (0–60).
- **After scrolling** — open once the visitor scrolls a set distance. Set **Scroll depth (%)** (1–100).
- **Mouse leaves the window (exit intent)** — open when the cursor moves toward leaving the browser window.

### Display frequency
**Show popup**
- **Every visit** — show on every page view.
- **Once per session** — show once per browser session (default).
- **Once, then again after some days** — set **Days before showing again** (1–365).

### Design
- **Entrance animation** — Fade, Zoom, Slide up, or None.
- **Popup width** — Small, Medium, Large, or Full width.
- **Enable overlay** — toggle the dimmed backdrop behind the popup.
  - **Overlay color** and **Overlay opacity** (0–1) are shown when the overlay is enabled. Use **Reset to black** to return to the default.
- **Background color** — color of the popup panel itself. **Clear color** removes it.

### Closing
- **Show close button** — show an × button in the top corner.
- **Close when clicking the overlay** — close when a visitor clicks outside the popup.
- **Close with the Escape key** — close with the keyboard.

### Accessibility
- **Popup label (screen readers)** — the label announced for the dialog (default: `Popup`).
- The popup traps keyboard focus while open, locks page scrolling, closes with Escape, and falls back to static content when JavaScript is unavailable.

## Popup Placement (global popups)

Global popups use the **Popup Placement** panel in the document sidebar (**Popup** tab).

![CM Popup placement](assets/cm-popup-placement.png)

### Show this popup
- **Everywhere** — show on the whole site (default).
- **On specific places** — show only when any of the rules below match.

When **On specific places** is selected:
- **Page contexts** — searchable tokens: Front page, Blog/home, Singular, Archive, Search, 404.
- **Post types** — choose the post types (e.g. Posts, Pages).
- **Page templates** — add template slugs, e.g. `page-landing`, `single-product`.
- **Search in** — choose which post type to search in for the post/page pickers below.
- **Only on these posts/pages** — search by title or ID; leave empty to rely on the rules above.
- **Never on these posts/pages** — exclusions; these always win.

### Visitors
- **Everyone**, **Logged-in users only**, or **Logged-out visitors only**.

### Priority
Lower numbers win when several popups match. **Only one popup is shown per page.**

### How the rules combine
- With **Everywhere**, the popup matches any page (audience rules still apply).
- With **On specific places**, a page matches if **any** of the page context, post type, page template, or an included post matches.
- **Exclusions** (*Never on these posts/pages*) always win over a match.
- The **Visitors** setting must match for the popup to show.
- If several popups match, the one with the **lowest Priority** is shown.

## Tips and use cases
- **Newsletter signup** — a small popup with an email form, shown once per session.
- **Announcement** — a site-wide notice for a limited time; set **On specific places → Page contexts → Front page**.
- **Call to action** — a promotional CTA triggered on exit intent or after scrolling.
- Use **Display frequency** to avoid showing the same popup on every page view.

> **Note:** **CM Popup** is a block in the CM Blocks plugin. It is different from the separate **Simple Popup Block Plugin** documented in the *Simple Popup Block Plugin* section, which is a standalone plugin.
