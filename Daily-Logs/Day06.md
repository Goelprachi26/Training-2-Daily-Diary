# Day 06: CSS Display Properties, Positioning & Z-Index Layering

### 🎯 Objective & Assigned Task
Construct a webpage featuring a sticky navigation header, floating badge overlays, modal-style dialog cards, and multi-layered visual elements using CSS positioning and `z-index`.

### 📝 Detailed Concepts & Topics Covered
* **Display Modes:** Contrasted `display: block`, `display: inline`, `display: inline-block` (allowing width/height on inline-flowing items), and `display: none` vs. `visibility: hidden`.
* **CSS Positioning Schemes:**
  * `position: static`: Default normal document flow.
  * `position: relative`: Offset relative to normal position without leaving flow; serves as the anchor parent for absolute children.
  * `position: absolute`: Removed from normal flow and positioned relative to the nearest positioned ancestor.
  * `position: fixed`: Pinned relative to the browser viewport (used for floating back-to-top or chat buttons).
  * `position: sticky`: Toggles between relative and fixed behavior based on scroll threshold.
* **Stacking Context & `z-index`:** Controlled front-to-back overlapping order of positioned elements using `z-index` values.

### 🛠️ Practical Implementation
Built an e-commerce product showcase page featuring a `position: sticky` top navigation bar, product cards with `position: absolute` "Sale / New" corner ribbon badges anchored inside `position: relative` card wrappers, and a `position: fixed` floating support button.

### 💡 Reflection & Key Takeaway
Understanding the relationship between a `position: relative` parent and a `position: absolute` child unlocked the ability to place badges, icons, and overlays cleanly anywhere on a card.
