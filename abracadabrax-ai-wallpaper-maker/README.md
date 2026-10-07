# Abracadabrax AI Wallpaper Maker

Describe a theme and a style and get a wallpaper made for your screen: vertical for a phone with the top kept calm for the clock, widescreen for a desktop with a quieter side for your icons, or sized for a tablet or a square screen. Add a color palette if you want it to match your setup. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the theme, the device, the style and the colors.
2. Claude saves a draft with the screen format and the image model, and shows its price in credits.
3. You adjust the theme or the colors, then ask Claude to render it.
4. Abracadabrax renders the wallpaper and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **One image per render.** Ask again for a matching phone and desktop pair; each one is a separate render.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/ai-wallpaper-maker/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_wallpaper` | Creates a draft from the theme, the device (phone, desktop, tablet or square), the style and the colors | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A misty mountain lake at sunrise for my phone, soft pastel colors"
- "A dark minimal desktop wallpaper with abstract liquid gradients in deep blue and purple"
- "A cozy rainy city street at night, anime style, for my tablet"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#ai-wallpaper-maker
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
