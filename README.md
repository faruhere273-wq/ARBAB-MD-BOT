# ARBAB MD WhatsApp Bot

Node.js WhatsApp bot starter with **pairing-code login** and a modular command structure.

## Included
- Pairing code login (no QR scan required)
- `.menu`, `.ping`, `.alive`
- Image-to-sticker: send an image with `.sticker`, or reply to an image with `.sticker`
- Group utilities: `.tagall`, `.kick`, `.promote`, `.demote`
- Welcome and goodbye messages
- Basic greeting auto-reply
- Anti-link warning toggle: `.antilink on/off`
- Auto-reply toggle: `.autoreply on/off`
- Command registry for adding more commands

## Requirements
- Node.js 20 or newer
- A WhatsApp account and internet connection

## Setup (Termux / Linux / Windows)
1. Install Node.js 20+.
2. Extract this ZIP and open a terminal in the `ARBAB-MD` folder.
3. Install packages:

   ```bash
   npm install
   ```
4. Copy `.env.example` to `.env`.
5. Edit `.env` and enter your WhatsApp number and owner number using country code digits only.
   Example format: `923001234567` (do not include `+`).
6. Start:

   ```bash
   npm start
   ```
7. The pairing code appears in the terminal. On your phone, open WhatsApp:
   **Settings > Linked devices > Link a device > Link with phone number**, then enter the code.

The `auth_info/` folder stores your login session. Keep it private and never share it. Do not upload `.env` or `auth_info/` publicly.

## Commands
| Command | Purpose |
|---|---|
| `.menu` | Show commands |
| `.ping` | Ping test |
| `.alive` | Bot status |
| `.sticker` | Convert an image to a sticker |
| `.tagall` | Mention group members (admins only) |
| `.kick @user` | Remove a member (admins only) |
| `.promote @user` | Promote a member (admins only) |
| `.demote @user` | Demote a member (admins only) |
| `.antilink on/off` | Enable/disable anti-link warning (owner only) |
| `.autoreply on/off` | Enable/disable greeting replies (owner only) |

## Add a command
Add a `register("command", async (context) => { ... }, "description")` entry in `src/commands/index.js`.

## Important notes
- This project uses the **unofficial Baileys library**, not the official WhatsApp Business Platform. Unofficial automation may stop working or lead to WhatsApp account restrictions. Use a secondary number and follow WhatsApp's terms and local laws.
- Keep the bot online on a device/server for it to respond.
- Group moderation commands require the bot account to be a group admin.
- Anti-link is a warning-only starter feature; it does not delete messages or kick members.
- Downloader integrations are not included. Only download or share content you have permission to use, and respect platform terms.
- Pairing credentials are sensitive. Never send your pairing code or `auth_info/` folder to anyone.
