# Book-Imposition-Calculator
A utility tool for bookbinders and printers that calculates the correct page order (imposition) for printing booklets (signatures).

![Screenshot](./demo_image.png)

![Live Demo] (https://pas1512.github.io/Book-Imposition-Calculator)

The Problem
When printing a book, pages are not printed in sequential order (1, 2, 3, 4). They are printed on large sheets that are folded into "signatures". For example, on a 4-sheet signature, page 1 might be next to page 16. Calculating this manually is error-prone.

Solution
This application automates the pagination logic:
1.  Input total pages and pages per signature (block).
2.  Algorithms calculate the correct "Reader Spread" to "Printer Spread" conversion.
3.  Generates the exact sequence of pages for printing each block.
4.  Finally, you can copy each sequence in one click and paste into your print settings

Tech Stack
HTML, CSS, JavaScript
