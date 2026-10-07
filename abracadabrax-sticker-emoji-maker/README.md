# Abracadabrax Sticker & Emoji Maker

Tell Claude what the sticker shows and get a die-cut sticker with a white border, or an emoji-style icon that stays readable at a tiny size. Ask for one design or a set of 4, 6 or 9 on one theme, with an optional short text printed exactly, in the style you like: kawaii, bold cartoon, glossy 3D, retro or hand-drawn. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the sticker or the theme of the set, any short text and the style.
2. Claude saves a draft with the kind (sticker or emoji), the number of designs, the background color and the image model, and shows its price in credits.
3. You adjust the design or the set, then ask Claude to render it.
4. Abracadabrax renders the stickers and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Plain background.** Stickers come on a solid background color of your choice (white by default), not on a transparent background; cut them out or remove the background in your editor.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/sticker-emoji-maker/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_sticker` | Creates a draft from the subject, sticker or emoji, the number of designs (1, 4, 6 or 9), the text and the style | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A sleepy cat holding a coffee mug, cute kawaii sticker that says "Monday""
- "A set of 9 emoji for my team chat on the theme "remote work moods""
- "A set of 6 retro travel stickers with mountains, vans and campfires"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#sticker-emoji-maker
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
