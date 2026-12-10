# Where things are in Discord on the web

Labels and layout change. Use this to name the right menu in a `browser_task` goal, and trust the page when it
differs. Everything here assumes the user is signed in at https://discord.com/app and has the permissions for the job
(Manage Server, Manage Roles, Manage Channels).

## Addresses

- `discord.com/app` and `discord.com/channels/@me`: home and direct messages. Never open direct messages.
- `discord.com/channels/SERVER/CHANNEL`: a channel inside a server. The tab being on one of these tells you which
  server is open.
- `discord.com/login`: the sign-in page. Stop; signing in is the user's.

## Server menu

Click the server's name at the top of its channel list. The menu has Server Settings, Create Channel, Create Category,
Invite People (never click it), Notification Settings and more. Which items show depends on the account's permissions.

## Roles

Server Settings > Roles > Create Role. Tabs: Display (name, colour), Permissions (the switches), Manage Members.
Drag a role up or down in the list to set its rank. "Default Permissions" is `@everyone`.

## Categories and channels

- Server menu > Create Category (name, optional Private Category switch), or the `+` beside a category for a channel
  inside it.
- Create Channel asks for a channel type (Text and Voice; Forum, Announcement and Stage only when Community is on), a
  name, and a Private Channel switch that then asks which roles can see it.
- Hover a channel and click the gear for Edit Channel: Overview (name, topic, slowmode), Permissions (roles and
  members, each permission allow, neutral or deny), Integrations (webhooks), and Delete Channel (the user's click).
- Reorder by dragging a channel or category in the list.

## AutoMod and safety

Server Settings > Safety Setup (verification level, explicit media filter and quick rules) and AutoMod (rules). Create
Rule offers the types: Block Spam Content, Block Mention Spam, Commonly Flagged Words, and a custom keyword filter. Each
rule has Actions (block message, send alert to a channel, timeout) and exemptions for roles and channels. The rule is
live when saved.

## Community and Onboarding

Server Settings > Enable Community starts a short setup that asks for the rules channel, the community updates channel
and some safety settings. Once Community is on, Onboarding appears in Server Settings with the default channels and the
questions.

## Message box

The box at the bottom of a channel. Text typed there stays an unsent draft until Enter is pressed, and the tool has no
Shift+Enter, so a draft is typed as one paragraph with no line breaks and the box is read back. A multi-line announcement
stays in the chat for the user to paste. In an announcement channel a sent message has a Publish button; leave it alone.
