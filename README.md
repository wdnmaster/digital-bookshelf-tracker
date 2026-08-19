# 📚 Digital Bookshelf Tracker

An interactive, state-driven JavaScript application that manages a reading list using an **Array of Objects** as a single source of truth.

---
LIVE DEMO:      https://agent-6a85f3fdacde7ba3766--serene-baklava-d28de7.netlify.app/
 GIT HUB REPOSITORY:      https://github.com/wdnmaster/digital-bookshelf-tracker


## 📌 Features
* **State Management:** Centralized `myBookshelfState` array containing complex book objects (`id`, `title`, `author`, `isRead`).
* **Non-Destructive Filtering:** Filter by **All Books**, **Read**, or **Unread** without mutating the underlying data array.
* **Interactive Status Toggle:** Toggle read/unread statuses dynamically on individual book cards with automatic re-rendering.
* **Responsive Library Theme:** Styled with a warm bookshelf motif and smooth UI badge states.

---

## 🚀 Quick Start
1. Clone or download this repository.
2. Open `book-tracker.html` in any web browser.
3. Click filter tabs to slice the dataset or use the toggle buttons to update reading progress in real time.

---

## 🧪 Verification Matrix

| Test Case | Interaction Steps | Expected Outcome | Result |
| :--- | :--- | :--- | :---: |
| **Initial Load** | Open `book-tracker.html` | Displays all 4 books; "All Books" filter tab is active. | **PASS** |
| **Filter Unread** | Click "Unread" tab | Displays 2 books (*1984* & *Dune*). | **PASS** |
| **Source Data Audit** | Click "All Books" tab | All 4 original books reappear safely without data loss. | **PASS** |
