# Excel on the web: where things are, and how to do each job within the extension's limits

Labels and layout change; use this to word a `browser_task` goal, and trust the page when it differs.

The browser tool can click, double-click, hover, type, scroll, read page text, zoom into the screen, and press only
these keys: Enter, Escape, Tab, Backspace, Delete, Home, End, the arrow keys and select all. It cannot drag, right-click,
use Ctrl, Cmd or Shift shortcuts, upload or download files, or open a second tab. Every recipe below uses menus, the
Name Box, the formula bar and typing.

## Addresses and sign-in

- `https://excel.cloud.microsoft` is Excel's home: Recent files, file search, Blank workbook. A file opens in the same
  tab. (`office.com` and `excel.office.com` lead to the same place.)
- A sign-in page, a verification code or a sign-in approval on the user's phone is the user's. Stop and report it.

## Reading values

The grid is drawn as an image, so the page text does not hold cell values. Read them like this:

- **Name Box** (left of the formula bar): shows the selected cell or range. Click it, type an address such as `A1` or
  `B2:F40`, press Enter to select it.
- **Formula bar**: the formula or value of the active cell.
- **Status bar** (bottom): Average, Count and Sum of the selected cells. This is the way to check a total.
- **Zoom** into a block of the screen to read small text. About 40 rows by 10 columns is a practical limit.

## What replaces the blocked actions

| Instead of | Use |
|---|---|
| Dragging to select a range, Shift+click | Type the range in the Name Box and press Enter |
| Drag the fill handle, Ctrl+D | A dynamic-array formula in the top-left cell (it spills), a Table column (a formula typed once fills the column), or select the range from the source cell with the Name Box, then Home > Editing > Fill > Down |
| Ctrl+Z | The Undo button on the Home tab; File > Info > Version history for older copies |
| Ctrl+C, Ctrl+V | Avoid. Compute with formulas instead of moving values. The ribbon Copy and Paste buttons may be blocked by the browser's clipboard permission: if so, say so |
| Right-click menus | Home > Insert, Delete and Format menus; Review > New Comment or New Note |
| Dragging a column border | Home > Format > AutoFit Column Width, or Column Width and type a number |
| Dragging or resizing a chart | Accept the default placement and say so |
| Alt+Enter for a line break in a cell | A formula with `CHAR(10)` joined in, and Wrap Text on |
| Shift+Tab, Ctrl+Enter, F2, F4 | Click the cell and the formula bar, or type the `$` signs |

Enter confirms a cell and moves down, Tab confirms and moves right, Escape cancels the edit.

## Recipes

**A formula.** Name Box, type the cell address, Enter. Click the formula bar, type the formula starting with `=`, press
Enter. Read the value. Let the typed text finish; Tab would accept an autocomplete suggestion.

**A dynamic array.** One formula in the top-left cell (`=SORT(FILTER(...))`, `=UNIQUE(...)`). It spills down and
right; the cells it needs must be empty or the result is `#SPILL!`.

**A Table.** Select the data with the Name Box, Insert > Table, tick "My table has headers", OK. Rename it in Table
Design > Table Name. Use structured references (`Table1[Amount]`).

**Cleaning, without touching the originals.** Helper columns beside the data: `TRIM`, `CLEAN`, `PROPER`, `UPPER`,
`LOWER`, `SUBSTITUTE`, `VALUE`, `DATEVALUE`, `TEXT`; `COUNTIF` to flag duplicates; `UNIQUE` for a distinct list. Turning
helper results into values in place needs Paste Values, which may be blocked; if so, leave the helper columns and say so.

**Formatting.** Select the range with the Name Box. Home > Number Format (General, Number, Currency, Accounting, Short
Date, Percentage, Text, More Number Formats), the Font and Alignment groups (Bold, Fill Color, Borders, Wrap Text), and
Format as Table for a style. Avoid Merge & Center (it discards data; ask first).

**Conditional formatting.** Select the range. Home > Conditional Formatting > Highlight Cells Rules, Top/Bottom Rules,
Data Bars, Color Scales or Icon Sets, or New Rule > "Use a formula to determine which cells to format" and type the
formula written for the top-left cell of the range (for example `=$E2<TODAY()`), then Format. Manage Rules lists what
exists, which is the place to read it back.

**Sort and filter.** Data > Sort (choose column and order in the dialog), Data > Filter (adds filter buttons; each opens
a checklist). Sorting reorders rows, so say so, and do it in a copy when the workbook is shared.

**A chart.** Select the headers and data with the Name Box, then Insert > Recommended Charts or a chart type. Trend over
time: Line. Compare categories: Column or Bar. Parts of a whole with up to 6 parts: Pie. Set the title by clicking it,
select all, typing. Axis titles: Chart Design > Add Chart Element.

**A pivot table.** Select the Table or range, Insert > PivotTable > From Table/Range, New Worksheet, OK. In the
PivotTable Fields pane, tick fields: text fields land in Rows and number fields in Values as Sum. To change an
aggregation, use the value field's menu > Value Field Settings. Placing a field in Columns or Filters is normally a drag;
use the field's menu in the areas box if there is one, and otherwise say it needs the user. Refresh from the PivotTable
tab.

**Data validation.** Data > Data Validation, Allow: List, type the items separated by commas, set the error message.

**Freeze panes, names.** View > Freeze Panes > Freeze Top Row. Formulas > Define Name: type the name and what it refers to.

**Find and replace.** Home > Find & Select > Find or Replace. Replace All changes existing values: ask first.

## Check without reading every cell

- Select a range with the Name Box and compare the status bar Sum or Count with what you expect.
- Count errors in one scratch cell: `=SUMPRODUCT(--ISERROR(range))` should be 0. Clear the scratch cell afterwards.
- Compare row counts: `=COUNTA(source column)` against `=ROWS(result)`.
- For a spilled array, select its first cell and look for the blue outline around the whole spill.

## Needs the user, because the extension can't

Dragging a fill handle or moving a chart; placing pivot fields by drag; importing or exporting files such as CSV;
pasting data from outside the browser; references between two workbooks (one tab only); macros, VBA and add-ins;
printing and saving as PDF; sharing.
