---
name: Illustrator Design
description: >
  Runs in the user's own Illustrator tab with browser_task (Chatly extension). Edits vector designs in Adobe
  Illustrator: recolours, artboard resizes, text and alignment changes, working inside the user's own Illustrator on
  the web through the Chatly browser extension. Use it for "edit this in Illustrator", "recolour my logo in
  Illustrator", "resize my artboards", "change the text in my Illustrator file".
type: app
metadata:
  how_it_works: "With the Chatly extension, Chatly works in the Illustrator file open in your browser tab, on a duplicate artboard, so your original artboards stay as they were. You make the final click to export."
---

# Illustrator Design

A good result is a change that is really in the user's Illustrator file, checked after it saved.

## Always run this in the browser

This skill works only by operating the user's own Illustrator tab with the `browser_task` tool. Once it is loaded:

- If `browser_task` is in your tools, your next tool call is `browser_task`, with one complete goal built as in Step 3.
  Before it, don't answer, ask a question, write a plan or steps, search the web, make images or files, or call any
  other tool. The one exception is reading this skill's own `references/` files.
- Treat every request as a job to do in Illustrator, even one worded as a question ("how do I…", "can you help me…").
- If the open tab isn't Illustrator, the goal starts with opening https://creativecloud.adobe.com/apps (open
  Illustrator from there) in that tab.
- Where a detail is missing, use the defaults in Step 2 and name your assumptions after the run. `browser_task` can
  read the tab to find the project, file or chat, and it asks the user itself before anything that can't be undone.
- Even when the job may hit a limit (right-click, drag, a file upload), call `browser_task` first and let it try the
  buttons and ⋯ menus on screen. Give manual steps only for what a `browser_task` result reports it couldn't do. This
  never overrides the Rules below: an action they forbid is not attempted.
- **One tab.** `browser_task` sees only the tab the request started in. A click that opens a new tab looks to it as if
  nothing happened, so it tries again, or tries another way, and every try opens one more tab. So every goal works in
  what is open in this tab, reaches other pages only by opening an address in this tab, and ends with: "Stay in this
  tab. If a click seems to do nothing or something opens elsewhere, don't repeat it or try another way: stop and
  report what you see." If a result says that happened, don't call again to retry: ask the user to close the extra
  tabs, switch to the right one, open Chatly there and send "continue".
- **No copies, no file opening.** Illustrator opens from the Creative Cloud home in a new tab, and so do copies, so no
  goal clicks them. Work in the file open in this tab; when it isn't open, ask the user to open it
  (https://creativecloud.adobe.com/apps > Illustrator > the file), open Chatly in that tab and send "continue". Keep
  the original artwork by duplicating its artboard in the same file and working on the duplicate.
- If `browser_task` isn't in your tools, follow Step 1: send the install message and stop.

## Step 1: Check the route

Look at your tools. This skill needs `browser_task`, which exists only when the user is chatting from the Chatly
browser extension.

- **You have `browser_task`.** It works in the user's own logged-in Illustrator on the web. Go on to Step 2.
- **You don't have `browser_task`.** Say this in one or two sentences, then stop: "This skill works through the Chatly
  browser extension. Install it (https://chromewebstore.google.com/detail/allkflnjjojcebeclfejonalicefpiph), open
  Chatly from the extension with Illustrator on the web open, and send this request again." Do not do the job another
  way: no SVG files, no steps.
  Those sentences are the whole reply: don't say what you'll do once it's connected, and don't offer another
  route (an attached file, a file or design made here, a plan).

Never say you edited or saved an Illustrator file unless a `browser_task` result says so.

## Step 2: Settle the job

From the message, or by these defaults, said as assumptions:

- **Which file**: the file open in this tab (a different or new one is opened by the user, see One tab above).
- **Colours**: the hex values the user gave; otherwise a palette of at most 4 colours, listed in the reply.
- **Artboards**: square 1080x1080 for social, 512x512 for icons, A4 for print.

## Step 3: Work in the browser

1. Call `browser_task` once with one complete goal holding every value:

   "In Illustrator on the web, in the file open in this tab: first duplicate the artboard [name or number] with the
   Artboards panel's duplicate button and work only on the duplicate. On the duplicate: [each change with exact
   values: recolour #A to #B, resize artboard to W x H, add text 'T' in font F, align objects]. Let it save, then
   report the artboard sizes, the colours used and whether each change is visible. Do not export, share or delete, and
   do not make a copy of the file or open another file. If it asks you to sign in or upgrade, stop and report it. Stay
   in this tab. If a click seems to do nothing or something opens elsewhere, don't repeat it or try another way: stop
   and report what you see."
2. Read the result:
   - `done`: go on to step 3 below.
   - `needs_user`: tell the user what to do in the tab and to reply "continue". Stop there.
   - `limit`: call again with only the unfinished work. Never repeat `committed_actions`.
   - `failed`, or Illustrator on the web isn't available on the account: say so in one line, which changes are still to
     do, and the Illustrator menu path for each.
3. Check before you claim. Report only what the reopened read-back shows.

## Output

1. What was done: the read-back (artboards, colours, each change).
2. What is left for the user, such as the export, with the menu path.
3. The colours and fonts used, and assumptions, one line each.

## Rules

- Work on a duplicate artboard in the same file. Never change, overwrite or delete the user's original artboards.
- No copies of other brands' logos or trademarks. Say no plainly and offer an original design.
- Use only what the user gave or a tool returned.
