# Custom Loop Grid for Elementor Pro

**A high-performance, hierarchical loop widget for document archives.**

The **Custom Documents Loop Grid** is a custom Elementor Pro widget designed to solve the common challenge of displaying categorized document archives. It intelligently groups documents by their parent taxonomy while maintaining full synchronization with Elementor Pro's query and pagination engines.

---

## 🚀 Key Features

### 📁 Smart Taxonomy Grouping
Intelligently groups documents under their top-level parent terms (e.g., *Manuals*, *Specs*). Documents without a category are safely caught in an "Other Documents" fallback.

### 🎨 Pro UI Sidebar
The widget sidebar is aligned with the native Elementor Pro Loop Grid design. Manage columns, items per page, and layout switchers (Masonry, Equal Height) through a familiar interface.

### 🔍 Search & Filter Synchronization
Fully compatible with standard WordPress search (`?s=`), Search & Filter Pro (`?_sf_s=`), and custom URL parameters (`?_s=`). Results are grouped dynamically based on the filtered set.

### 🔢 Precision Pagination
Custom-engineered math logic that ensures pagination numbers (1, 2, 3...) appear correctly even when using custom limits on archive pages.

### 📱 Responsive Design
Fully responsive out of the box with separate column controls for Desktop, Tablet, and Mobile devices.

---

## 🛠️ Technical Specifications

- **Compatibility**: Elementor 3.24+, Elementor Pro 3.24+
- **Post Type**: Optimized for `document`
- **Taxonomy**: Optimized for `document-type`
- **Rendering**: Safe, context-aware rendering via `get_builder_content_for_display`.
- **Performance**: High-efficiency grouping loop with minimal database overhead.

---

## 📦 Installation

Currently, this is distributed as a single-file PHP Snippet.

1. Install the **WPCode** plugin (or any snippet manager).
2. Create a new **PHP Snippet**.
3. Paste the contents of `custom-loop-grid.php`.
4. Set the location to **Run Everywhere** or **Frontend Only**.
5. Save and Activate.

---

## 📖 How to Use

1. Open an Elementor Page or Archive Template.
2. Search for the **"custom Documents Loop Grid"** widget.
3. Drag it onto your page.
4. In the **Content -> Layout** tab, select your "Document Card" loop template.
5. In the **Style** tab, customize the typography and colors of your Group Titles and Descriptions.
6. Under **Pagination**, set your preferred load type (Page Reload recommended).

---

## ⚖️ License

Distributed under the MIT License. See `LICENSE` for more information.
