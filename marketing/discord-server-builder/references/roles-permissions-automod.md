# Roles, permissions, AutoMod, verification and onboarding

Permission and setting names are as Discord shows them at the time of writing. If a label on the page differs, trust
the page.

## Roles

1. Order matters. A role can only manage, edit or give roles below its own highest role.
2. `@everyone` is the baseline for everyone. Keep it to reading, chatting, reacting and joining voice. Leave Mention
   @everyone, @here and All Roles, Manage Webhooks, Manage Messages and Create Invite off for it.
3. Dangerous permissions go only to the roles that need them, and the plan says why each one was given:

| Permission | Why it is dangerous | Give it to |
|---|---|---|
| Administrator | bypasses every channel override | at most 1 or 2 trusted people |
| Manage Server | changes server settings and adds bots | Admin only |
| Manage Roles | can hand out any role below its own | Admin only |
| Manage Channels | creates, edits and deletes channels | Admin only |
| Ban Members | removes people for good | Admin, senior Moderators |
| Kick Members | removes people | Moderator |
| Manage Webhooks | webhooks post as anything, and leak if the URL leaks | Admin only |
| Mention @everyone, @here and All Roles | pings the whole server | Admin, announcement writers |

Suggested sets (turn on only these, on top of `@everyone`):

- **Admin**: Administrator only if the person truly needs it; otherwise Manage Server, Manage Roles, Manage Channels,
  View Audit Log, plus the Moderator set.
- **Moderator**: Manage Messages, Manage Threads, Timeout Members, Kick Members, Move Members, Mute Members, Manage
  Nicknames, View Audit Log. No Manage Server, Manage Roles, Manage Channels or Manage Webhooks.
- **Trial moderator or helper**: Manage Messages and Timeout Members only.
- **Member**: no extra permissions; the role is a marker for people who accepted the rules, used to unlock channels.
- **Interest roles**: no permissions.

## Channel overrides

Each channel or category has role-by-role overrides with three states per permission: allow, neutral, deny.

- **Read-only channel** (rules, announcements): `@everyone` View Channel allowed, Send Messages denied. The staff
  role that posts gets Send Messages allowed.
- **Private channel** (staff, VIP): `@everyone` View Channel denied, then View Channel allowed for the roles that
  belong. Put private channels in one private category so they inherit it.
- **Gated channel** (members only): `@everyone` View Channel denied, Member allowed.
- **Forum**: `@everyone` can create posts; Moderators get Manage Threads and Manage Messages.

For each private or read-only channel the plan lists the role, what is allowed and what is denied.

## AutoMod

Server Settings > Safety Setup or AutoMod (see `web-app-map.md`). Each rule has a type, one or more actions, and
exemptions. Discord limits how many rules of each type a server can have; if creating one fails, read the message.

Rule types:

- **Block Spam Content**: catches suspected spam and unwanted promotion.
- **Block Mention Spam**: limits mentions in one message. 5 is a common starting limit.
- **Commonly Flagged Words**: the profanity, sexual content and slurs presets.
- **Block Custom Words**: the server's own keyword list. A `*` at the start or end of a keyword is a wildcard
  (`*nitro*`). An allow list can exempt words.

Actions a rule can take: block the message, send an alert to a channel, time out the member for a set length. Give each
rule an alert channel (a private `mod-log`) and exempt the staff roles. Timeouts act on people, so they need the user's
yes.

Example starter list for a scam-link rule (tune it from the alerts it raises, and don't ban all links): `*free nitro*`,
`*airdrop*`, `*claim your reward*`, `*wallet connect*`.

## Verification and media filter

Server Settings > Safety Setup. Say which level was chosen and why.

- Verification level: None, Low (verified email), Medium (account older than 5 minutes), High (member for 10
  minutes), Highest (verified phone). A small private server suits Low; a public one suits Medium or High.
- Explicit media content filter: don't scan, scan members without roles, or scan everyone. Community asks for scanning
  everyone's media and at least Low verification; the Enable Community screen shows the current requirements.

## Onboarding

Needs Community on. Server Settings > Onboarding.

- At least 7 default channels, at least 5 of them where `@everyone` can send. Read the Onboarding screen for the
  current rule.
- Questions: up to 3 by default, each with a short title and 2 to 5 answers. Each answer can give one or more roles
  and show or hide channels. Mark a question required only if the server needs it.
- Plan as: question, answers, the role each answer gives, the channels each answer unlocks.

## Bots

Name the job (welcome messages, tickets, levels, reaction roles, logging). Check each bot you name is still maintained
with `web_search` and link it. Grant it only the permissions its job needs, and put its role above the roles it manages.
Adding a bot means the user clicks Authorize on Discord's own page.

## Webhooks

Channel settings > Integrations > Webhooks > New Webhook, choose the channel, then Copy Webhook URL. The URL is a
secret: anyone with it can post in the channel. Sample post; replace `WEBHOOK_URL` with the user's own URL, and never write a real one into the chat:

```bash
curl -H "Content-Type: application/json" \
  -d '{"content": "Hello from my webhook"}' \
  "WEBHOOK_URL"
```

## Announcements

Write the full text, ready to paste.

- Markdown: `# Heading`, `## Subheading`, `**bold**`, `- list item`, `> quote`, `-# small print`,
  `[text](https://example.com)`.
- Each message stays under 2,000 characters; split longer posts at a heading.
- A launch time as a Discord timestamp, `<t:UNIX_SECONDS:F>`, shows each reader their own time zone. Work out the
  Unix seconds from the user's date, time and time zone, and write the plain-text time beside it so the user can check.
- `@everyone` or `@here` only if the user asked for it, and say it will ping everyone.
- Announcement channels have a Publish button that cross-posts to following servers. That is the user's click.
