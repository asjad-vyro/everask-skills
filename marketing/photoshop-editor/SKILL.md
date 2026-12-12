---
name: Photoshop Editing
description: >
  Runs in the user's own Photoshop tab with browser_task (Chatly extension). Retouches, cuts out, resizes and edits
  images in Photoshop for the user, working inside their own Photoshop on the web through the Chatly browser
  extension. Use it for "edit this in Photoshop", "remove the background in Photoshop", "retouch this photo", "resize
  my PSD for Instagram".
type: app
metadata:
  how_it_works: "With the Chatly extension, Chatly edits the image open in Photoshop in your browser tab and puts every change on its own new layer, so your original layers stay as they were. You make the final click to export."
---

# Photoshop Editing

A good result is an edit that is really in the user's Photoshop file, checked after it saved. Retained state matters:
a user who asked for editable layers must keep them, never a flattened copy described as a layered file.

## Always run this in the browser

This skill works only by operating the user's own Photoshop tab with the `browser_task` tool. Once it is loaded:

- If `browser_task` is in your tools, your next tool call is `browser_task`, with one complete goal built as in Step 3.
  Before it, don't answer, ask a question, write a plan or steps, search the web, make images or files, or call any
  other tool. The one exception is reading this skill's own `references/` files.
- Treat every request as a job to do in Photoshop, even one worded as a question ("how do I…", "can you help me…").
- If the open tab isn't Photoshop, the goal starts with opening https://photoshop.adobe.com in that tab.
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
- **No copies, no file opening.** Save a copy, Duplicate and opening a file from Photoshop's home page open a new tab,
  so no goal clicks them. Work in the document open in this tab and put every change on its own new layer, so the user
  can hide or delete it. When a different file is needed, ask the user to open it (https://photoshop.adobe.com > the
  file), open Chatly in that tab and send "continue".
- If `browser_task` isn't in your tools, follow Step 1: send the install message and stop.

## Step 1: Check the route

Look at your tools. This skill needs `browser_task`, which exists only when the user is chatting from the Chatly
browser extension.

- **You have `browser_task`.** It works in the user's own logged-in Photoshop on the web (https://photoshop.adobe.com).
  Go on to Step 2.
- **You don't have `browser_task`.** Say this in one or two sentences, then stop: "This skill works through the Chatly
  browser extension. Install it (https://chromewebstore.google.com/detail/allkflnjjojcebeclfejonalicefpiph), open
  Chatly from the extension with Photoshop on the web open, and send this request again." Do not do the job another
  way: no generated or edited images, no steps.
  Those sentences are the whole reply: don't say what you'll do once it's connected, and don't offer another
  route (an attached file, a file or design made here, a plan).

Never say you edited or saved a PSD unless a `browser_task` result says so.

## Step 2: Settle the job

From the message, or by these defaults, said as assumptions:

- **Which file**: the document open in this tab (a different one is opened by the user, see One tab above).
- **Sizes**: Instagram post 1080x1350, story 1080x1920, YouTube thumbnail 1280x720, web banner 1920x600.
- **Output**: a layered file stays layered; each new change goes on its own layer.

## Step 3: Work in the browser

1. Call `browser_task` once with one complete goal holding every value. Build it from this pattern:

   "In Photoshop on the web (https://photoshop.adobe.com), in the document open in this tab: [each edit with exact
   values: Remove background on layer X; Generative fill on the area Y with the prompt Z; Image size W x H; text layer
   'T' in the font F at position P]. Put every new change on its own new layer and change no existing layer. Let it
   save, then report: canvas size, the layer names in order, and whether each requested change is visible. Do not
   export, share, publish or delete, and do not use Save a copy, Duplicate or open another file. If Photoshop asks you
   to sign in or upgrade, stop and report it. Stay in this tab. If a click seems to do nothing or something opens
   elsewhere, don't repeat it or try another way: stop and report what you see."
2. Read the result:
   - `done`: go on to step 3 below.
   - `needs_user`: tell the user what to do in the tab and to reply "continue". Stop there.
   - `limit`: call again with only the unfinished work from `progress`. Never repeat `committed_actions`.
   - `failed`: say what failed in one line, which edits are still to do, and the Photoshop menu path for each.
3. Check before you claim. Report only what the reopened read-back shows. A change missing from the read-back did not
   stick: say so and give the manual steps for it.
4. Exports are the user's click: give the menu path and the format and size to pick.

## Output

1. What was done: the read-back (canvas size, layers, each change).
2. What is left for the user, such as the export click and its format and size.
3. Assumptions, one line each.

## Rules

- Every change goes on its own new layer. Never flatten, merge, delete or paint over the user's existing layers.
- Never remove watermarks or edit images the user doesn't have the right to change. Say no plainly.
- No edits that put a real person in a fake situation meant to mislead.
- Use only what the user gave or a tool returned. No invented sizes or "platform rules" you didn't check.
