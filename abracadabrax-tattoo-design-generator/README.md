# Abracadabrax Tattoo Design Generator

Describe your tattoo idea and get an original design drawing to take to your tattoo artist: one clean, stencil-ready design or a flash sheet of small matching designs. Choose the style (fine line, blackwork, American traditional, neo-traditional, watercolor, geometric, Japanese), the ink (black-and-gray, black only or color) and the body placement, which shapes the proportions. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the idea, the style, the ink and where it goes on the body.
2. Claude saves a draft with the layout (one design or a flash sheet) and the image model, and shows its price in credits.
3. You adjust the idea or the style, then ask Claude to render it.
4. Abracadabrax renders the design and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **A design, not a preview on skin.** The image is a design drawing on a white background for you and your artist; it does not show the tattoo on a photo of your body.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/tattoo-design-generator/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_tattoo_design` | Creates a draft from the idea, the tattoo style, the ink, the body placement and the layout (stencil or flash sheet) | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A wolf howling at a crescent moon framed by pine trees, fine line, for the forearm"
- "A flash sheet of small botanical tattoos, black-only ink"
- "A neo-traditional koi fish with peonies in color for the shoulder"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#tattoo-design-generator
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
