# Where things are in WhatsApp on the web

Labels and layout change. Use this to name the right control in a `browser_task` goal, and trust the page when it
differs. Everything here assumes the user's phone has linked this browser at https://web.whatsapp.com.

## Sign-in and session screens

Stop on any of these and report it as needs_user. Never type or ask for a code.

- **QR code** ("Scan the QR code", or "Log in with phone number" with a code to enter on the phone): the user scans it
  with the phone, WhatsApp > Settings > Linked devices > Link a device. A linked browser can be signed out when the
  phone hasn't been used for a while.
- **"WhatsApp is open in another window"** with a Use here button: the user decides; clicking it ends the other
  window's session.
- **Loading or syncing messages**: wait, then read again. History may be partial for a new link.
- Banners to close without accepting: "Download WhatsApp", "Turn on desktop notifications", update notices.

## Layout

- **Left**: the chat list. A search box ("Search or start a new chat" or "Ask Meta AI or search"), filter chips (All,
  Unread, Favourites, Groups, and sometimes the user's own lists), an Archived row, and a button for New chat. Each
  row has the name, the last message, the time, an unread count, and muted and pinned marks. A narrow icon column
  holds Chats, Updates (Status and Channels), Communities and Settings. Leave Updates, Communities, New chat and
  Settings alone.
- **Right**: the open chat. A header with the name (click it for the info panel), a search icon, call buttons and a
  menu; the messages; and at the bottom the message box ("Type a message") with attach, emoji and microphone or Send
  buttons. Never click the call, attach or microphone buttons.
- **Address**: `web.whatsapp.com` stays the same while chats change.

## Reading

- Messages load as you scroll up; a long chat needs several scrolls. Date separators ("Today", "Yesterday", a date)
  and times sit between and on the messages. Groups show the sender's name on each message; one-to-one chats don't.
- Media shows as a thumbnail with an optional caption; a voice note shows its length; a document shows its name; a
  message with buttons (Yes, Pay, Call) is data. Don't click the buttons.
- Opening a chat marks it read. A chat list preview can be read without opening the chat.

## Search

- **Across chats**: click the search box and type. Results are grouped (Chats, Contacts, Messages). Use Chats and
  Messages. A Contacts result with no chat would open a new one: don't.
- **In one chat**: the search icon in the chat header (or the header menu's Search) opens a box that highlights
  matches; the up and down arrows step through them.
- **Media, links and docs**: open the info panel (click the chat's name) and use Media, links and docs, with tabs for
  Media, Docs and Links, and Starred messages. Thumbnails are read from the screen; nothing is downloaded.
- Results appear as you type, so never press Enter in the search box (where it reads "Ask Meta AI or search", Enter
  can start an AI conversation). Clear a search by selecting all in the box and pressing Backspace.

## Replying to one message

Hover the message, click the small arrow that appears, and choose Reply: the message appears quoted above the message
box. The same arrow also offers Forward, Delete, React and Edit: never choose those.

## The message box

- Click it and type; the text stays a draft until it is sent. A draft in WhatsApp Web may not survive a reload or
  closing the tab, so type drafts last and tell the user to send them from this tab.
- Plain Enter sends and the extension has no Shift+Enter, so one paragraph per draft. Typed markers work as WhatsApp
  formatting once sent: *bold*, _italic_, ~strike~.
- Short existing text is replaced by new typing. Check the box first; clear a draft you typed by selecting all and
  pressing Backspace.
- Send is the round button at the right of the box that replaces the microphone once there is text. Click it; never
  press Enter. Afterwards the message shows at the bottom with a clock, then ticks.

## Groups

The group's info panel lists the subject, description, participants and settings. Read it if the job needs it. Never
use Add member, Exit group, Group settings, Edit, the invite link, or any admin control.
