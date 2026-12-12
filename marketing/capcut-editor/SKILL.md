---
name: CapCut Video Editing
description: >
  Runs in the user's own CapCut tab with browser_task (Chatly extension). Edits videos in CapCut for the user:
  captions, trims, text, music, aspect ratio and templates, working inside their own CapCut account through the Chatly
  browser extension. Use it for "edit this in CapCut", "add captions in CapCut", "cut my CapCut project", "make this a
  TikTok in CapCut".
type: app
metadata:
  how_it_works: "With the Chatly extension, Chatly edits the CapCut project open in your browser tab, once you say whether to edit it directly or a copy you made. You make the final click to export or post."
---

# CapCut Video Editing

A good result is a change that is really in the user's CapCut project, checked after it saved.

## Always run this in the browser

This skill works only by operating the user's own CapCut tab with the `browser_task` tool. Once it is loaded:

- If `browser_task` is in your tools, your next tool call is `browser_task`, with one complete goal built as in Step 3.
  Before it, don't answer, ask a question, write a plan or steps, search the web, make images or files, or call any
  other tool. The one exception is reading this skill's own `references/` files.
- Treat every request as a job to do in CapCut, even one worded as a question ("how do I…", "can you help me…").
- If the open tab isn't CapCut, the goal starts with opening https://www.capcut.com/my-edit in that tab.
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
- **No copies, no project opening.** Opening a project from My edits and duplicating it can open a new tab, so no goal
  clicks them. Work in the project open in this tab; when it isn't open, ask the user to open it
  (https://www.capcut.com/my-edit > the project), open Chatly in that tab and send "continue". CapCut keeps no version
  history, so before the first edit ask once whether to edit this project directly or whether they will duplicate it
  first and open the copy.
- If `browser_task` isn't in your tools, follow Step 1: send the install message and stop.

## Step 1: Check the route

Look at your tools. This skill needs `browser_task`, which exists only when the user is chatting from the Chatly
browser extension.

- **You have `browser_task`.** It works in the user's own logged-in CapCut in their browser. Go on to Step 2.
- **You don't have `browser_task`.** Say this in one or two sentences, then stop: "This skill works through the Chatly
  browser extension. Install it (https://chromewebstore.google.com/detail/allkflnjjojcebeclfejonalicefpiph), open
  Chatly from the extension with CapCut open in a tab, and send this request again." Do not do the job another way: no
  edited files, no steps, no plan.
  Those sentences are the whole reply: don't say what you'll do once it's connected, and don't offer another
  route (an attached file, a file or design made here, a plan).

Never say you edited, saved or exported anything in CapCut unless a `browser_task` result says so.

## Step 2: Settle the job

Take from the message, or use these defaults and say you assumed them:

- **Which project or video**: the project open in this tab (a different one is opened by the user, see One tab above).
- **Format**: 9:16 for TikTok, Reels and Shorts; 16:9 for YouTube; 1:1 for feed posts.
- **Captions**: auto captions in the video's language, short lines, centred in the lower third.
- **Length**: keep the whole video unless the user asked for a cut or a target length.

Never ask a question before the first `browser_task` call. If there is no video or project to work on at all, have
`browser_task` read the tab and report what it finds, then ask.

## Step 3: Work in the browser

1. Call `browser_task` once with one complete goal that holds every value. Build it from this pattern, filling the
   brackets:

   "In CapCut on the web, in the project open in this tab: [each change, with exact
   values: caption style and position, trim points in seconds, text and where it appears, aspect ratio, music].
   Let CapCut save, then report what is on the timeline: clips with their lengths, whether
   captions exist and their first line, the aspect ratio and the total length. Do not export, publish, share or delete
   anything, and do not duplicate the project or open another one. If CapCut asks you to sign in or to upgrade, stop
   and report it. Stay in this tab. If a click seems to do nothing or something opens elsewhere, don't repeat it or
   try another way: stop and report what you see."
2. Read the result:
   - `done`: go on to step 3 below.
   - `needs_user`: tell the user exactly what to do in the tab (sign in, close a pop-up, pick a plan) and to reply
     "continue" when done. Stop there.
   - `limit`: call `browser_task` again with only the unfinished work from `progress`. Never repeat anything in
     `committed_actions`.
   - `failed`: say what failed in one line, which changes are still to do, and the CapCut menu path for each.
3. Check before you claim it. Report only what the result read back after reopening. If a change you asked for
   isn't in the read-back, say it didn't stick and give the manual steps for that one change.
4. If the user asked for an export, tell them where the Export button is and the settings to pick (resolution,
   frame rate). The user clicks Export themselves.

## Output

1. What was done: the read-back (project name, clips, captions, ratio, length).
2. What is left for the user, such as the export click and its settings.
3. Assumptions, one line each.

## Rules

- Edit only the project open in the tab, after the user said to edit it directly or opened their own duplicate. Never
  delete or publish a project.
- Never export, post or share for the user. Those are their clicks.
- Use only the facts the user gave or a tool returned. No invented view counts, trends or "best times to post".
- Music and stock footage: only what CapCut offers inside the project. Never download copyrighted music from elsewhere.
