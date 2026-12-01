# Day 08: CSS Grid — Two-Dimensional Page & Gallery Layouts

### 🎯 Objective & Assigned Task
Design a complex magazine-style layout and an asymmetric photo portfolio gallery utilizing CSS Grid’s two-dimensional rows, columns, and template areas.

### 📝 Detailed Concepts & Topics Covered
* **CSS Grid Fundamentals:** Activated 2D grid contexts via `display: grid`, defining explicit tracks with `grid-template-columns` and `grid-template-rows`.
* **Fractional Units & Repeat Functions:** Used the `fr` unit for proportional space distribution, `repeat()`, `minmax()`, `auto-fit`, and `auto-fill` to create intrinsically responsive grids.
* **Grid Placement & Spanning:** Positioned items across multiple columns or rows using `grid-column: span 2`, `grid-row: span 2`, and explicit line numbers (`grid-column: 1 / 3`).
* **Named Grid Template Areas:** Mapped out full-page skeletons (`header`, `sidebar`, `main`, `footer`) visually using `grid-template-areas`.
* **Flexbox vs. Grid Decision Making:** Learned when to pair Flexbox (for internal card/navbar alignment) inside CSS Grid (for overall page/gallery skeletons).

### 🛠️ Practical Implementation
Built a portfolio showcase page featuring a `grid-template-areas` page skeleton and a 6-item asymmetric photo gallery where featured items span 2 columns and 2 rows cleanly.

### 💡 Reflection & Key Takeaway
CSS Grid made building complex, magazine-style 2D layouts straightforward with minimal markup and zero nested wrapper bloat.
