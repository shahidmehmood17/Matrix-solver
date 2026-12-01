# 🧮 Matrix Solver

> **Row-reduce any matrix with every step shown, in exact fractions.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Site-FBBF24?style=for-the-badge&logo=github)](https://shahidmehmood17.github.io/Matrix-solver/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()

**Matrix Solver** is an interactive, educational web application designed to solve linear algebra problems step-by-step using exact fractional arithmetic—eliminating floating-point rounding errors. Whether you are checking homework, learning row operations, or analyzing systems of linear equations, this tool provides clear intermediate steps and visual guides.

---

## ✨ Key Features

### 🔢 Flexible Matrix Input & Controls
* **Dynamic Grid Sizing:** Easily adjust the number of **Rows** and **Columns** with `+` / `-` controls.
* **Exact Fraction & Sign Support:** Enter integers, decimals, or fractions directly. Includes dedicated on-screen helper buttons (`±`, `/`, `.`, `Next`) for quick entry on both desktop and mobile devices.
* **Smart Defaults:** Blank cells automatically evaluate as `0` for faster input.
* **One-Click Presets & Demos:** Instantly load a `3×3 preset`, `4×4 preset`, `No-solution demo`, or `Infinite-solutions demo` to test how the solver handles different system behaviors.

### 🛠️ Supported Solving Methods
Choose from six core linear algebra operations, each computed with full step-by-step row operation breakdowns:
1. **Echelon Form (REF):** Uses row swaps, scaling, and row replacement to create zeros below each pivot.
2. **Reduced Echelon Form (RREF):** Continues elimination until every pivot is `1` and is the only non-zero entry in its column.
3. **Rank of Matrix:** Counts pivot positions after row reduction to determine the number of linearly independent rows/columns.
4. **Inverse of Matrix:** Row-reduces $[A \mid I]$ to find $A^{-1}$ for non-singular square matrices.
5. **Gauss Elimination:** Reduces the matrix to upper triangular form and uses back-substitution to solve systems.
6. **Gauss–Jordan Elimination:** Eliminates entries both above and below pivots so solutions can be read directly.

### 🔍 Additional Matrix Tools & Educational Guides
* **Check Consistency:** Automatically compares $\text{rank}(A)$ with $\text{rank}([A \mid b])$ to classify systems into **Unique Solution**, **Infinitely Many Solutions**, or **No Solution**.
* **Partition Matrix:** Partition the active matrix into visual blocks for block-matrix analysis.
* **Interactive Method Guide:** Built-in reference cards explaining how each algorithm works with a quick *"Use this method"* selector.
* **Theme Toggle:** Switch seamlessly between dark blueprint mode and light mode via the top-right theme toggle.

---

## 🚀 Live Demo

Try the application live in your browser:  
👉 **[https://shahidmehmood17.github.io/Matrix-solver/](https://shahidmehmood17.github.io/Matrix-solver/)**

---

## 💻 Running Locally

Because Matrix Solver is built with pure client-side web technologies, no build tools or package installations are required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shahidmehmood17/Matrix-solver.git
   ```
2. **Navigate to the project directory:**
   ```bash
   cd Matrix-solver
   ```
3. **Open in your browser:**
   Double-click `index.html` or serve it with any local static server (e.g., VS Code Live Server or `npx serve`).

---

## 📖 How to Use

1. **Set Dimensions:** Use the **Rows** and **Cols** buttons to match your matrix size (or select one of the preset demo buttons).
2. **Enter Values:** Click into the matrix grid and enter numbers or fractions (e.g., `-3/4`). Leave cells blank to treat them as `0`.
3. **Select a Method:** Click your desired operation under **Choose a method** (e.g., *Reduced Echelon*, *Inverse of Matrix*, *Gauss-Jordan*).
4. **Solve:** Click **Solve with steps** to view every elementary row operation and the final result, or use **Check Consistency** / **Partition Matrix** under **Matrix tools**.

---

## 👤 Author

**Shahid Mehmood**  
* Email: [shahidmehmood2386@gmail.com](mailto:shahidmehmood2386@gmail.com)
* GitHub: [@shahidmehmood17](https://github.com/shahidmehmood17)

---

## 📄 License

© 2026 Shahid Mehmood. All rights reserved.
