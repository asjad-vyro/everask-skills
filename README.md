# EverAsk App Skills

The 12 app skills for the EverAsk Skills Library. Each one works only through the Chatly browser extension, which drives the app in the user's own browser tab. Without the extension, the skill tells the user to install it and stops.

Each folder has a `SKILL.md`, a `skill.config.json` (type and example prompts) and a 600×800 `cover.webp`. Some also have a `references/` folder with a map of the app's web interface.

## Import

One import gives every skill the same type, so import each type folder with its own link and pick the matching type:

| Type | Link | Skills |
|---|---|---|
| Marketing | https://github.com/asjad-vyro/everask-skills/tree/app-skills/marketing | 6 |
| Data | https://github.com/asjad-vyro/everask-skills/tree/app-skills/data | 1 |
| Document | https://github.com/asjad-vyro/everask-skills/tree/app-skills/document | 1 |
| Slides | https://github.com/asjad-vyro/everask-skills/tree/app-skills/slides | 1 |
| Email | https://github.com/asjad-vyro/everask-skills/tree/app-skills/email | 3 |

## Skills

| Skill | App | Folder |
|---|---|---|
| CapCut Video Editing | CapCut web editor | [marketing/capcut-editor](marketing/capcut-editor) |
| Photoshop Editing | Photoshop on the web | [marketing/photoshop-editor](marketing/photoshop-editor) |
| Illustrator Design | Illustrator on the web | [marketing/illustrator-designer](marketing/illustrator-designer) |
| Lightroom Photo Editing | Lightroom on the web | [marketing/lightroom-editor](marketing/lightroom-editor) |
| Canva Design | canva.com | [marketing/canva-designer](marketing/canva-designer) |
| Discord Server Builder | discord.com | [marketing/discord-server-builder](marketing/discord-server-builder) |
| Excel Spreadsheet Assistant | Excel on the web | [data/excel-assistant](data/excel-assistant) |
| Word Document Editor | Word on the web | [document/word-editor](document/word-editor) |
| PowerPoint Deck Builder | PowerPoint on the web | [slides/powerpoint-builder](slides/powerpoint-builder) |
| Outlook Inbox Assistant | Outlook on the web | [email/outlook-assistant](email/outlook-assistant) |
| WhatsApp Assistant | WhatsApp Web | [email/whatsapp-assistant](email/whatsapp-assistant) |
| Telegram Assistant | Telegram Web | [email/telegram-assistant](email/telegram-assistant) |

## Testing

Each skill has two end-to-end cases, on the Free and Pro plans, that check the reply without the extension: it gives the install link, claims no work and stops. All 24 pass. Runs inside the apps themselves are tested through the extension separately.
