# Day 07: CSS Flexbox — One-Dimensional Layouts & Alignment

### 🎯 Objective & Assigned Task
Build a modern, flexible webpage header, hero section, and responsive card row entirely using CSS Flexbox container and item alignment properties.

### 📝 Detailed Concepts & Topics Covered
* **Flexbox Architecture:** Understood the Main Axis and Cross Axis model activated by `display: flex`.
* **Flex Container Properties:**
  * `flex-direction`: `row`, `row-reverse`, `column`, `column-reverse`.
  * `justify-content`: Distributing space along the main axis (`flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly`).
  * `align-items`: Aligning items along the cross axis (`stretch`, `center`, `flex-start`, `flex-end`, `baseline`).
  * `flex-wrap` & `gap`: Allowing multi-line wrapping (`wrap`) and clean spacing between flex children without margin hacks.
* **Flex Item Properties:** Controlled dynamic sizing and ordering using `flex-grow`, `flex-shrink`, `flex-basis` (shorthand `flex: 1`), `align-self`, and `order`.

### 🛠️ Practical Implementation
Created a complete Flexbox layout including a space-between navigation bar (logo on left, links in center, CTA button on right), a vertically and horizontally centered hero banner, and a wrapping 4-card feature row with equal-height cards.

### 💡 Reflection & Key Takeaway
Flexbox completely eliminated fragile float-based layouts and made centering elements and building equal-height card rows fast and intuitive.
