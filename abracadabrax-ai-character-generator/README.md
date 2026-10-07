# Abracadabrax AI Character Generator

Describe who your character is and how they look, and get an original character design: a head-and-shoulders portrait, a full-body figure or a character sheet with the same character from the front, the side and the back. Pick the setting (high fantasy, sci-fi, cozy game) and the art style, from painterly illustration to anime or chibi. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the character, the setting and the art style.
2. Claude saves a draft with the view (portrait, full body or character sheet), the format and the image model, and shows its price in credits.
3. You adjust the look or the view, then ask Claude to render it.
4. Abracadabrax renders the character and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Characters from text.** Turning a photo of yourself into a character needs an upload, which happens in the Abracadabrax workspace, not in this plugin.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/ai-character-generator/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_character` | Creates a draft from the character, the setting, the view (portrait, full body or character sheet) and the art style | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "An elven ranger with a silver bow and a green hooded cloak, full body, painterly fantasy art"
- "A character sheet for a cyberpunk hacker with neon tattoos, front, side and back"
- "A friendly robot mascot for my indie game, chibi style portrait"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#ai-character-generator
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
