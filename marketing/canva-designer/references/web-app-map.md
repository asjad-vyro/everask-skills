# Where things are in Canva on the web

Labels and layout change. Use this to name the right menu in a `browser_task` goal, and trust the page when it differs.
Everything here assumes the user is signed in at https://www.canva.com.

## Addresses

- `canva.com`: home, with search, Create a design and recent designs.
- `canva.com/projects`: all designs and folders. Opening a design from here normally stays in the same tab. Use it to
  find a copy that Canva opened in a tab the extension can't follow.
- `canva.com/design/ID/edit`: the editor. The ID says which design is open.
- `canva.com/templates/`: template search. Clicking a result opens its own page, `canva.com/templates/ID-name/`, in
  the same tab. Its "Customize this template" button is a link that always opens a NEW tab: never click it.
- `canva.com/design/editor/shell?create&template=ID`: makes a new design from template ID in the same tab and opens
  the editor (checked on 11 Dec 2026). ID is the 11 characters after /templates/ in the template page's address.
- `canva.com/login` or a sign-in dialog: stop; signing in is the user's.

## The editor

- **Left panel tabs**: Design (templates, layouts, styles), Elements, Text, Brand, Uploads, Tools, Projects, Apps.
  Names and order vary. Never open Apps.
- **Top bar**: File, Resize (sometimes "Resize & Magic Switch"), Undo and Redo, the saved status, the design name,
  and Share. Never open Share. File has Make a copy, and settings such as the design size.
- **Selected element**: a floating toolbar above it (font, size, text colour, Position, effects, duplicate, "...").
- **Page header**: above each page, a title, move up and move down arrows, Duplicate page, Delete page, Add page.

## Text

Click a text box to select it and show the font, size and colour controls. Double-click it to edit its words: use the
select-all key, type the new text, then press Escape. Font: click the font box in the toolbar, type the font name and
click the match; Brand Kit fonts sit under their own heading. Size: type a number in the size box and press Enter.
Always select all before typing, so the new words replace the old ones instead of being added to them.

## Colours

With an element selected, click its colour swatch. The panel lists the document's colours, the Brand Kit palette and
default colours, and a "+" (new colour) with a field for a hex code: type it and press Enter. A page background is
the swatch in the toolbar after clicking an empty part of the page. Text colour is the "A" with a bar under it.

## Position without dragging

Select the element, click Position in the toolbar:

- **Arrange**: Forward, Backward, To front, To back.
- **Align to page**: Top, Middle, Bottom, Left, Center, Right.
- **Advanced**: Width, Height, X, Y and Rotate, typed as numbers. Compute positions from the page size to space
  elements evenly.
- **Layers**: lists every element on the page; use it to select one that is hidden under another.

Several elements can't be selected together here (no Shift-click, no drag), so align each one on its own, to the page
or by X and Y. Moving a whole group to a new layout is easier by applying a template or a layout from the Design tab.

## Images and elements

- Elements and Uploads tabs: search, then click a result to add it to the page. Free items have no crown. Only files
  already in Uploads can be used; a new file can't be uploaded from here.
- **Image into a template frame**: normally done by dragging, which isn't available. Select the old image and look for
  Replace in its toolbar or "..." menu. If there is none, add the new image, set its width, height, X and Y in the
  Position panel to cover the frame, send it behind or in front as needed, and say the old image is still there unless
  the plan told you to remove it.
- Crop re-positions by dragging inside the frame, so accept the default fill.

## Brand Kit

The Brand tab shows the kit's name and its Colors, Fonts, Logos, Photos, Graphics and Icons. Click a colour or font
with an element selected to apply it; click a logo to add it. Do not use the edit or "+" controls in this tab. A free
account may show only an upgrade prompt: report that and use hex codes and font names from the user instead.

## Pages

Use the page header: Duplicate page copies a page right after itself, Add page adds a blank one, the arrows move it.
The grid view at the bottom shows every page; don't drag there.

## Templates

Design tab > search applies a template to the current page ("Apply to page" or "Apply all N pages"): that replaces
the page's content. The Layouts section rearranges the page's own elements without replacing the words.

## Resize

Top bar > Resize: platform presets (Instagram Post, Instagram Story, ...) and Custom size (width, height, unit). It
offers Copy & resize (a new design, the original stays) or Resize this design (in place). A crown or an upgrade prompt
means it needs a paid plan: stop and report it, never click Upgrade or Try free. The copy appears in Projects and
Canva may open it in a new tab.

## Saving, downloading, sharing

Canva saves as you edit; the status near the top says so. Download is under Share at the top right and is the user's
click: Share > Download > file type, pages, size > Download. Sharing, links, publishing and printing are also under
Share and are never done here.
