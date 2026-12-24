# Spreadsheet mismatch finder: demo

Put in two lists and see only the rows that do not agree: a different value, a missing row, or an ID listed more than once.

- Paste cells from a spreadsheet, or open two CSV files. Row 1 must be the headings.
- The page is one file, `index.html`. Your lists stay in your browser, and nothing is sent anywhere. There is no AI in it.
- The sample shop lists are made up.
- Known gaps: it cannot tell which list is right, the ID and headings must be written the same way in both lists, and it does not open Excel files directly.
- It reads 12.50 as 12.5, so version 1.10 also matches 1.1. A missing currency sign is ignored.

It's a learning demo, not a product. Check the result before you rely on it.

Fonts: Inter and Plus Jakarta Sans, under the SIL Open Font License (`fonts-license.txt`).
