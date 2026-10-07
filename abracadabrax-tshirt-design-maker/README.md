# Abracadabrax T-Shirt Design Maker

Describe the graphic and an optional slogan and get an original print design for a t-shirt, a hoodie or your print-on-demand store. The slogan is printed exactly as you write it, and the design is centered on a solid background in the color of the garment, so you see it as it will look on the shirt. Choose a portrait format for a front print or a square one for a chest or pocket print. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the graphic, the slogan, the style and the shirt color.
2. Claude saves a draft with the format and the image model, and shows its price in credits.
3. You adjust the design or the slogan, then ask Claude to render it.
4. Abracadabrax renders the design and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Print file, not a mockup.** The design comes on a solid background in the garment color, not on a transparent background and not on a shirt photo; remove the background in your editor if your print service needs it.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/tshirt-design-maker/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_tshirt_design` | Creates a draft from the graphic, the slogan, the style, the garment color and the format | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A retro sunset with palm trees and a surfing bear, slogan "Ride the Wave", on a black shirt"
- "A minimal line-art mountain for a hiking club hoodie, heather gray"
- "A vintage distressed coffee cup with the words "But First, Coffee""

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#tshirt-design-maker
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
