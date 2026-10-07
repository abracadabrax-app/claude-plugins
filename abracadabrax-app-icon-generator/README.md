# Abracadabrax App Icon Generator

Tell Claude what your app does and get an app icon: one bold, simple symbol on a rounded square, readable at the small sizes of a home screen. Suggest a symbol or let Claude propose one, pick the style (flat, gradient, soft 3D or minimal line) and give your brand colors. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe what the app does, a symbol idea, the style and the colors.
2. Claude saves a draft with the square format and the image model, and shows its price in credits.
3. You adjust the symbol or the colors, then ask Claude to render it.
4. Abracadabrax renders the icon and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **One square image.** You get one high-resolution square icon without text; export the sizes each store needs from it in your design tool.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/app-icon-generator/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_app_icon` | Creates a draft from what the app does, the symbol idea, the icon style and the brand colors | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "An app icon for a habit tracker for runners, electric blue and white"
- "A minimal icon for a meditation app with a lotus, soft gradient"
- "A glossy 3D icon for a budgeting app, green and gold"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#app-icon-generator
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
