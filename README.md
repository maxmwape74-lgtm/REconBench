# Recon Bench

A reconciliation tool that runs entirely in your browser.

Open it: https://maxmwape74-lgtm.github.io/REconBench/

## What it does

- Matches two lists: cashbook against bank statement, sales against the ZRA Smart Invoice export, supplier ledger against supplier statement, or any two schedules.
- Reads Excel (.xlsx, .xls) and CSV files, or cells pasted from Excel.
- Matches on amount and date (with a days window) or on reference, with a tolerance for small differences.
- Shows lines only in the first list, lines only in the second, amount differences and matched lines, each ready to copy into Excel.
- Builds a bank reconciliation statement and shows the unexplained difference.
- Finds which lines add up to a target total.

## Privacy

Files are read in the browser only. Nothing is uploaded or saved, and refreshing or closing the page clears everything. The only outside file the page loads is the SheetJS library from cdnjs, which reads Excel files on your own device.

## Notes

- Dates are read day first (01/10/2026 is 1 October 2026).
- Money in is positive and money out is negative. Where a list has separate in and out columns, pick both and the tool nets them.
