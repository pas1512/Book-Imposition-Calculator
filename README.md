# Book-Imposition-Calculator
A utility tool for bookbinders and printers that calculates the correct page order (imposition) for printing booklets (signatures).
![Screenshot](./demo_image.png)

## 💡 The Problem
When printing a book, pages are not printed in sequential order (1, 2, 3, 4). They are printed on large sheets that are folded into "signatures". For example, on a 4-sheet signature, page 1 might be next to page 16. Calculating this manually is error-prone.

## 🚀 Solution
This application automates the pagination logic:
1.  **Input:** Total pages and pages per signature (block).
2.  **Processing:** Algorithms calculate the correct "Reader Spread" to "Printer Spread" conversion.
3.  **Output:** Generates the exact sequence of pages for printing each block.

## 🛠 Tech Stack
* **Language:** C# (Windows Forms / WPF)
* **Logic:** Custom pagination algorithms.
