# Day 10: Introduction to Bootstrap 5, CDN Setup & The 12-Column Grid System

### 🎯 Objective & Assigned Task
Integrate Bootstrap 5 into a web project and construct a responsive multi-device layout utilizing Bootstrap containers, rows, columns, and responsive breakpoints.

### 📝 Detailed Concepts & Topics Covered
* **Bootstrap 5 Architecture & Setup:** Understood the advantages of utility- and component-first frameworks, noted Bootstrap 5’s removal of jQuery in favor of vanilla JS, and linked Bootstrap CSS and JS Bundle via CDN.
* **Bootstrap Containers:** Compared `.container` (responsive fixed-width breakpoints), `.container-fluid` (100% full-bleed width), and breakpoint-specific containers (`.container-lg`).
* **The 12-Column Responsive Grid:** Mastered `.row` and `.col-*` mechanics across all six Bootstrap breakpoints (`xs`, `sm`, `md`, `lg`, `xl`, `xxl`).
* **Gutters, Offsets & Column Ordering:** Controlled horizontal and vertical spacing using `.g-*`, `.gx-*`, and `.gy-*` utilities, centered uneven columns with `.offset-md-*`, and changed visual order across screen sizes using `.order-*`.
* **Typography & Contextual Colors:** Applied `.display-*` headings, `.lead` paragraphs, and semantic theme colors (`primary`, `secondary`, `success`, `danger`, `warning`, `info`, `dark`, `light`).

### 🛠️ Practical Implementation
Built a responsive 12-card catalog layout that automatically adapts from 4 columns on desktop (`col-lg-3`), to 2 columns on tablets (`col-md-6`), to 1 stacked column on mobile screens (`col-12`) with uniform gutters.

### 💡 Reflection & Key Takeaway
Bootstrap’s 12-column grid cut down layout coding time dramatically, turning complex multi-breakpoint media queries into clean, readable HTML classes.
