# Abracadabrax Pixel Art & Game Sprite Generator

Describe what to draw and get pixel art with crisp square pixels: a single character sprite, a sprite sheet of the same character in idle, walk, jump and attack frames, a grid of items and icons, a tileset of terrain tiles or a complete game scene. Choose 8-bit with a very limited palette or 16-bit with a richer one, and the palette itself. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the subject, the kind of asset and the 8-bit or 16-bit style.
2. Claude saves a draft with the palette, the format and the image model, and shows its price in credits.
3. You adjust the subject or the palette, then ask Claude to render it.
4. Abracadabrax renders the pixel art and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Game-ready, with some cleanup.** The image comes on a solid background, not a transparent one, and the model imitates a pixel grid without guaranteeing an exact one; slice and clean the sprites in your pixel editor.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/pixel-art-generator/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_pixel_art` | Creates a draft from the subject, the kind of asset (character, sprite sheet, items, tiles or scene), 8-bit or 16-bit and the palette | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A 16-bit knight with a red cape and a sword, single sprite"
- "An 8-bit sprite sheet of a frog wizard: idle, walk, jump and attack"
- "A grid of potions, keys and treasure chests in Game Boy greens"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#pixel-art-generator
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
