# Abracadabrax Comic Strip Maker

Tell Claude what happens and who is in it, and get an original comic strip in one image: 3 panels in a row, 4 in a two-by-two grid or 6 in three rows. Write the dialogue for the speech bubbles with Claude, describe the characters so they stay recognizable from panel to panel, and pick the style: cartoon, black-and-white manga, classic newspaper strip or graphic novel. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the story panel by panel, the dialogue and the characters.
2. Claude saves a draft with the number of panels, the style and the image model, and shows its price in credits.
3. You adjust the dialogue or the panels, then ask Claude to render it.
4. Abracadabrax renders the strip and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Short dialogue reads best.** Keep each bubble to a short line; the model draws the text, so check it on the finished strip and render again if a line needs fixing. Characters can vary slightly between panels.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/comic-strip-maker/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_comic_strip` | Creates a draft from the story and dialogue, the characters, the number of panels (3, 4 or 6) and the style | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A 4-panel strip about a cat who wakes its owner at 5 am for breakfast"
- "A 3-panel newspaper-style joke about a developer and a bug that only happens on Fridays"
- "A 6-panel manga page where two rival chefs face off in a ramen contest"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#comic-strip-maker
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
