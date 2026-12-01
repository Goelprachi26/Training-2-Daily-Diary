# Day 05: The CSS Box Model, Sizing Units, Overflow & Border Styling

### 🎯 Objective & Assigned Task
Master spatial control in CSS by building a multi-card product showcase demonstrating precise padding, margins, borders, box shadows, and `box-sizing: border-box`.

### 📝 Detailed Concepts & Topics Covered
* **Anatomy of the CSS Box Model:** Studied how every HTML element renders as a box consisting of four layers from inside out: `content`, `padding`, `border`, and `margin`.
* **Box-Sizing Behavior:** Compared `content-box` (default, where padding and borders expand total width) with `box-sizing: border-box` (where padding and borders are included inside the declared width/height).
* **Margin Collapsing & Auto Centering:** Learned how vertical margins between adjacent block elements collapse and how `margin: 0 auto` horizontally centers fixed-width containers.
* **Borders, Outlines & Shadows:** Customized `border-width`, `border-style`, `border-color`, `border-radius` (rounded corners and circular avatars), and layered `box-shadow` effects for card elevation.
* **CSS Units & Overflow Handling:** Practiced relative units (`%`, `vw`, `vh`, `rem`, `em`) alongside `max-width`, `min-height`, and `overflow` (`hidden`, `scroll`, `auto`).

### 🛠️ Practical Implementation
Built a 3-card pricing and feature comparison layout using `box-sizing: border-box`, consistent internal padding, subtle border radii, layered drop shadows, and a highlighted center card scaled with custom borders.

### 💡 Reflection & Key Takeaway
Adding `* { box-sizing: border-box; }` at the top of every stylesheet eliminates layout math headaches and prevents elements from unexpectedly overflowing their containers.
