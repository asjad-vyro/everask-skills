# Word on the web: where things are, and how to do each job within the extension's limits

Labels and layout change; use this to word a `browser_task` goal, and trust the page when it differs.

The browser tool can click, double-click, hover, type, scroll, read page text, zoom into the screen, and press only
these keys: Enter, Escape, Tab, Backspace, Delete, Home, End, the arrow keys and select all. It cannot drag, right-click,
use Ctrl, Cmd or Shift shortcuts, upload or download files, or open a second tab.

## Addresses and sign-in

- `https://word.cloud.microsoft` is Word's home: Recent files, file search, Blank document. A file opens in the same
  tab, and changes save to OneDrive or SharePoint on their own. (`office.com` leads to the same place.)
- A sign-in page, a verification code or a sign-in approval on the user's phone is the user's. Stop and report it.

## The ribbon

- **Home**: Font, Paragraph (bullets, numbering, alignment, line spacing), Styles gallery, Find and Replace.
- **Insert**: Table, Pictures (stock images from Word's own library), Link, Comment, Header and Footer, Page Number,
  Page Break.
- **Layout**: Margins, Orientation, Size.
- **References**: Table of Contents, Footnote.
- **Review**: Editor (spelling and grammar), New Comment, Track Changes, Accept, Reject, Next and Previous change,
  Show Markup.
- **Editing mode** (top right of the window): Editing, Reviewing (tracks changes) or Viewing.
- **File**: Save As > Save a copy, Info, Version history.

## What the missing keys and mouse actions change

The tool has no drag, no Shift, no triple-click. So there is no way to select an arbitrary stretch of text. What works:

| Job | Way that works |
|---|---|
| Format or restyle a paragraph | Click inside it (the caret is enough), then pick a style from Home > Styles, or a Paragraph button |
| Restyle the whole document | The select-all key, then the font, size or spacing control on Home |
| Add a paragraph | Click in the paragraph before it, press End, press Enter, type the text |
| Add many paragraphs | One `type` per paragraph, then Enter, one call per about 1,200 characters |
| Bold or italic a new phrase | Toggle Bold on the Home tab, type the phrase, toggle it off |
| Change existing text | Home > Replace (Find and Replace pane): type the old text, type the new, Replace. In Reviewing mode it is tracked |
| Delete a phrase | Replace it with nothing, in Reviewing mode; ask first on a document that isn't a copy |
| Format an existing phrase | Replace it with the retyped, formatted phrase; or for one word, double-click it and use a Home button |
| Undo | The Undo button on Home; File > Version history for older copies |
| A line break inside a paragraph | Not available (no Shift+Enter): start a new paragraph instead |

## Recipes

**Tracked changes.** Switch the editing mode at the top right to Reviewing, or Review > Track Changes > For Everyone, then
edit. Read them back with Review > Next change, or the Reviewing pane. Accept and Reject are on the Review tab; they
are ask-first.

**Headings and a table of contents.** Click in a heading paragraph and pick Heading 1, 2 or 3 in Home > Styles. Click
where the contents should go, References > Table of Contents, pick an automatic style. After headings change: click the
contents, then Update Table.

**A table.** Insert > Table, and click the cell of the size grid for the rows and columns (or Insert Table and type
them). Click the first cell, type, press Tab to the next cell, and so on. Tab in the last cell adds a row, so stop one
short. Keep a table to about 30 cells per call.

**Page numbers, headers, margins.** Insert > Page Number or Header and Footer; Layout > Margins.

**Comments.** Click in the paragraph, Review > New Comment, type the comment, post it. Never @mention anyone: it emails
them.

**Restyle a document.** Apply the built-in heading styles paragraph by paragraph, set the body font and spacing with
select all, and pick a theme or style set if the Design or View menu offers one. The web app may not let you create or
change a style's definition; if so, say so.

## Read it back

- `read` returns the document text when the editor is reachable. If it returns only the page chrome, take zoomed views
  page by page.
- Check each edited paragraph's style in the Styles gallery (the highlighted style), and the tracked-change count in
  the Reviewing pane.

## Needs the user, because the extension can't

Selecting an arbitrary stretch of text; dragging pictures or table borders; inserting a picture or file from the
computer; line breaks with Shift+Enter; keyboard-only commands; importing, exporting or printing (PDF); sharing and
sending.
