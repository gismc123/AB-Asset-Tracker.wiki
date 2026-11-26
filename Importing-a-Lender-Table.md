# Importing a Lender Table

If your lender's interest doesn't match the calculation to the cent (they
count days differently, round differently, or just won't say how), import
their amortization table and those months use the lender's numbers
exactly.

On the **Schedule** screen, open **Lender's amortization table**.

![The lender's amortization table card](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/bank-import.png)

## Steps

1. **Choose a CSV file** or paste the table. PDF isn't supported: open the
   lender's table in a spreadsheet and save it as CSV.
2. **Check the columns**: date, payment number, payment amount, principal,
   interest and balance. They're guessed from the column names. **Interest
   is required, plus principal or the payment amount.** Set the date and
   number format if they weren't guessed right.
3. **Preview** shows each month's interest and principal now and from the
   lender, and whether the balance after the last month matches the
   lender's. Nothing is saved yet.
4. **Use these months.** Each one gets a *bank table* badge on the
   Schedule.

## Example CSV

```csv
Payment No,Due Date,Payment,Principal,Interest,Balance
1,04/01/2025,2022.62,289.29,1733.33,319710.71
2,05/01/2025,2022.62,290.85,1731.77,319419.86
3,06/01/2025,2022.62,292.43,1730.19,319127.43
```

This made-up table matches the calculation exactly, so the preview would
show no change. A real lender's table is worth importing when its numbers
differ from the tracker's by a cent here and there.

- The delimiter, quotes, and number and date formats are guessed;
  semicolon-separated files with `1.234,56` amounts work too.
- **The file is read in your browser.** Only the parsed months are sent to
  the backend, which checks every number.

## Rules

- **Months are matched by payment number** when the file has one,
  otherwise **by the month of the date** (lenders' dates can be a day or two
  off the due date).
- **An imported month uses the lender's interest and principal exactly.**
  Penny offsets, extras and fees still apply on top, and the P&I override
  still sets every other month.
- **After the table ends**, months are calculated again from the balance it
  leaves.
- **Reconciled, skipped and before-tracking months keep what they have**,
  and the preview says so. Undo a reconciliation to let the imported
  numbers apply.
- **The table's balance column is a check, not a value.** The tracker's
  balance carries on from the imported principal. With no extras and a
  table that starts where the loan did, the two agree to the cent. After
  extras recorded here, they differ, because the lender's table doesn't
  know about them: re-import the lender's updated table, or remove the
  imported months from that point on.
- **Importing a month again replaces it.** **Show months** lists them with
  a **✕** each, and **Remove all** goes back to the calculation.
