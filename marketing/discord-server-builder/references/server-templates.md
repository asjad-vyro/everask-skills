# Server structure templates

Starting points, not rules. Pick the closest one, then rename and cut to fit the user's community. A new server stays
within 6 categories and 20 channels.

Conventions:

- Channel names are lowercase words joined by hyphens (`bug-reports`). Category names are short and in capitals.
- Announcement, forum and stage channels exist only once Community is on. Until then use text channels (for
  announcements, one that `@everyone` can read but not post in), and say so.
- Staff channels sit in one private category that only the staff roles can see.
- Onboarding needs at least 7 default channels (channels new members see), and at least 5 of them where `@everyone`
  can send messages. Count them in the plan and say so; read the Onboarding screen for the current rule.

## Game or hobby community (about 300 to 1,000 members)

| Category | Channel | Type | Topic | Who can see | Who can post |
|---|---|---|---|---|---|
| INFO | welcome-and-rules | text | Read this first: rules and how to get roles | everyone | staff only |
| INFO | announcements | announcement | Releases, patch notes, events | everyone | Admin, Moderator |
| COMMUNITY | general | text | Chat about anything | everyone | everyone |
| COMMUNITY | off-topic | text | Anything that isn't the game | everyone | everyone |
| COMMUNITY | screenshots | text | Share clips and screenshots | everyone | everyone |
| COMMUNITY | looking-for-group | text | Find people to play with | everyone | everyone |
| GAME | game-chat | text | Talk about the game | everyone | everyone |
| GAME | bug-reports | forum | One post per bug: steps, version, platform | everyone | everyone |
| GAME | suggestions | forum | One post per idea | everyone | everyone |
| VOICE | General | voice | Hang out | everyone | everyone |
| VOICE | Game night | voice | Scheduled sessions | everyone | everyone |
| STAFF | mod-chat | text | Staff discussion | staff | staff |
| STAFF | mod-log | text | AutoMod alerts and mod notes | staff | staff and AutoMod |

13 channels, 5 categories.

## Creator or brand community

| Category | Channel | Type | Who can post |
|---|---|---|---|
| START HERE | welcome-and-rules | text | staff only |
| START HERE | announcements | announcement | staff only |
| CHAT | general | text | everyone |
| CHAT | introductions | text | everyone |
| CONTENT | new-drops | text | staff only |
| CONTENT | fan-art-and-shares | text | everyone |
| CONTENT | feedback | forum | everyone |
| EVENTS | events | text | staff only |
| EVENTS | live-hangout | stage | staff speak, everyone listens |
| STAFF | mod-chat, mod-log | text | staff |

## Product or support community

| Category | Channel | Type | Who can post |
|---|---|---|---|
| START HERE | welcome-and-rules | text | staff only |
| START HERE | announcements | announcement | staff only |
| COMMUNITY | general | text | everyone |
| COMMUNITY | show-and-tell | text | everyone |
| SUPPORT | help | forum | everyone |
| SUPPORT | feature-requests | forum | everyone |
| SUPPORT | known-issues | text | staff only |
| STAFF | team-chat, mod-log | text | staff |

## Small club, class or friend group (under 100 members)

Two categories: INFO (`rules`, `announcements`) and CHAT (`general`, `off-topic`, one or two topic channels, one voice
channel), plus a private STAFF category with `mod-log` if there are moderators. Skip forums and stages.

## Role hierarchy to pair with any template

Top first. A role can only manage roles below its own, and a bot's role must sit above any role it hands out.

| Role | Who | Notes |
|---|---|---|
| Admin | 1 or 2 trusted people | the owner already has every permission without a role |
| Moderator | the mod team | see `roles-permissions-automod.md` |
| Bot roles | one per bot | only the permissions that bot's job needs |
| Interest roles (for example Artist, Speedrunner) | self-chosen in Onboarding | no permissions, colour only |
| Member | everyone who accepted the rules | the baseline |
