# Abracadabrax Book Cover Maker

Give Claude the title, the subtitle or series, the author name and the genre, describe the image or the look you want, and get a front cover in 2:3 portrait format for an ebook, a Kindle book or a print edition. The text is set in the design with cover typography, spelled exactly, and the cover is composed to stay readable as a small thumbnail in an online bookstore. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You give the title, the subtitle, the author name, the genre and the look.
2. Claude saves a draft with the cover format and the image model, and shows its price in credits.
3. You adjust the image or the text, then ask Claude to render it.
4. Abracadabrax renders the cover and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Front cover only.** You get the flat front cover, without spine, back cover, barcode or 3D mockup; check your printer's size and bleed before you print.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/book-cover-maker/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_book_cover` | Creates a draft from the title, the subtitle, the author name, the genre and the cover image or style | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A thriller cover for "The Last Lighthouse" by Mara Quinn, a lone lighthouse in a storm"
- "A bold typographic cover for my business book "Small Bets""
- "A cozy fantasy romance cover with a bakery in a snowy village"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#book-cover-maker
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
