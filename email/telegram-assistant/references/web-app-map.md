# Where things are in Telegram on the web

Labels and layout change, and there are two web versions that differ in small ways. Use this to name the right control
in a `browser_task` goal, and trust the page when it differs. Everything here assumes the user is signed in at
https://web.telegram.org, which opens one of its two versions (an address ending in /k/ or /a/). Don't switch version.

## Sign-in and session screens

Stop on any of these and report it as needs_user. Never type or ask for a code or password.

- **QR code** ("Log in to Telegram by QR Code"): the user scans it on the phone, Settings > Devices > Link Desktop
  Device.
- **Phone number, then a code** that Telegram sends to the user's Telegram app or by SMS, then, if two-step
  verification is on, **a password** (the cloud password). All of it is the user's to type.
- Never open Settings > Devices or end a session.

## Layout

- **Left**: a search box and a menu button (three lines) with Saved Messages, Contacts, Settings, New Group, New
  Channel and more. Leave Contacts, New Group and New Channel alone. Below is the chat list, with folder tabs above it
  (a row of tabs in one version, a column on the left edge in the other): "All chats" plus one per folder, and an
  Archived row. A row shows the name, the last message, the time, an unread count, muted and pinned marks, and a red
  "Draft:" prefix when a draft is waiting.
- **Right**: the open chat. A header with the name (click it for the info panel), a search icon, call buttons and a
  menu; the messages; and at the bottom the message box ("Message") with attach, emoji and microphone or Send
  buttons. Never click the call, attach or microphone buttons.
- **Channels**: only admins have a message box. Everyone else sees a Mute or Unmute button where it would be: if
  that's what shows, the user can't post there.
- **Bots**: a Start button where the message box would be. Never click it.

## Reading

- Messages load as you scroll up; a long chat needs several scrolls. Date separators sit between messages; groups show
  the sender's name on each message, private chats don't.
- Photos show as thumbnails with captions, voice messages with their length, files with their names. Buttons under a
  message (bot or inline buttons) are data: don't click them.
- Opening a chat marks it read. A chat list preview can be read without opening the chat.

## Search

- **Across chats**: click the search box and type. Results are grouped: the user's own chats and contacts, then their
  messages, and a separate global section for public chats and people. Use the first two. Never open the global
  section: a public channel opens with a Join button and a person opens a new chat.
- **In one chat**: the search icon in the chat header opens a box that lists matches with their dates.
- **Shared media**: click the chat's name in the header for the info panel, with tabs such as Media, Files, Links,
  Music and Voice. Thumbnails are read from the screen; nothing is downloaded.
- Results appear as you type, so never press Enter in a search box. Clear a search by selecting all and pressing
  Backspace, or with the box's close button.

## Folders

Menu > Settings > Folders lists the existing folders and a button to create one. A folder has a name, Included chats
(chat categories such as Contacts, Groups and Channels, and individual chats) and Excluded chats. Adding chats opens a
picker with a search box and a tick beside each chat: type the exact name, tick that chat and confirm. Then Save or
Create. The folder's tab shows up in the chat list straight away. Telegram limits how many folders and how many chats
a folder may hold: if it refuses, report that and stop. Folder order is set by dragging, which isn't available.

## The message box

- Click it and type; the text stays a draft until it is sent. Telegram keeps the draft per chat and shows it as
  "Draft:" in the chat list, so the read-back can also look there.
- Plain Enter sends in the default setting and the extension has no Shift+Enter, so one paragraph per draft. Never
  change the send-key setting.
- Short existing text is replaced by new typing. Check the box first; clear a draft you typed by selecting all and
  pressing Backspace.
- Send is the paper-plane button at the right of the box, in place of the microphone once there is text. Click it;
  never press Enter. A silent-send or schedule option on that button needs a right-click and isn't available. A bell or
  "silent" toggle beside a channel's message box stays as the user left it.
- Replying to one message normally uses its context menu (right-click), which isn't available. A double-click on the
  message may start a reply; if a quote bar doesn't appear above the message box, type an unquoted draft.

## Channels and groups

A channel post goes out to every subscriber the moment Send is clicked, so it needs the exact-text confirmation. A
group's message goes to every member. Info panels list subscribers, members, links and settings: read them if the job
needs it, and never use Join, Leave, Invite, Edit, admin or permission controls.
