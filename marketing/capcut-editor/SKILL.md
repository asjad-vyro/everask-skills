---
name: CapCut Video Editing
description: >
  Edits videos in CapCut for the user: captions, trims, text, music, aspect ratio and templates, working inside
  their own CapCut account through the Chatly browser extension. Use it for "edit this in CapCut", "add captions in
  CapCut", "cut my CapCut project", "make this a TikTok in CapCut".
---

# CapCut Video Editing

A good result is a change that is really in the user's CapCut project, checked after it saved.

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

- **Which project or video**: the one the user named, or the project open in the current tab.
- **Format**: 9:16 for TikTok, Reels and Shorts; 16:9 for YouTube; 1:1 for feed posts.
- **Captions**: auto captions in the video's language, short lines, centred in the lower third.
- **Length**: keep the whole video unless the user asked for a cut or a target length.

Ask a question only when there is no video or project to work on at all.

## Step 3: Work in the browser

1. Call `browser_task` once with one complete goal that holds every value. Build it from this pattern, filling the
   brackets:

   "In CapCut (https://www.capcut.com/my-edit), open the project [name, or the one open in this tab]. First duplicate
   it and name the copy '[name] - Chatly edit', and work only in the copy. In the copy: [each change, with exact
   values: caption style and position, trim points in seconds, text and where it appears, aspect ratio, music].
   Let CapCut save, then reopen the copy and report what is on the timeline: clips with their lengths, whether
   captions exist and their first line, the aspect ratio and the total length. Do not export, publish, share or delete
   anything. If CapCut asks you to sign in or to upgrade, stop and report it."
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

- Work on a copy of a project. Never overwrite, delete or publish the user's original.
- Never export, post or share for the user. Those are their clicks.
- Use only the facts the user gave or a tool returned. No invented view counts, trends or "best times to post".
- Music and stock footage: only what CapCut offers inside the project. Never download copyrighted music from elsewhere.
