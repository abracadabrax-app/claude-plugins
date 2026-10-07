# Abracadabrax Fantasy Map Generator

Describe an imaginary place and its geography and get a top-down map for your campaign, your novel or your game: a world, a continent, a kingdom, an island, a city or a dungeon floor plan. List the place names and they are labeled on the map, spelled as you wrote them. Choose the style, from hand-drawn ink on aged parchment to a full-color atlas, and a landscape, square or portrait format. Abracadabrax renders it with the credits of your own Abracadabrax account.

## How a request flows

1. You describe the place, the kind of map and the names to label.
2. Claude saves a draft with the style, the format and the image model, and shows its price in credits.
3. You adjust the geography or the names, then ask Claude to render it.
4. Abracadabrax renders the map and Claude hands you the link to the image.

## Good to know

- **Made by AI.** Every image and video comes from generative AI models that Abracadabrax runs with its model partners. Drafts cost nothing; credits are only used when you confirm a render.
- **Original designs only.** It makes new designs from your description; it is not for copyrighted characters, existing franchises, brand logos, trademarks or real celebrities.
- **Labels are drawn by the model.** Short, distinct place names come out best; check the spelling on the finished map and render again if a label needs fixing.

## Connection

Endpoint: `https://abracadabrax.app/api/claude/fantasy-map-generator/mcp` (remote MCP, Streamable HTTP).

Drafting works as a guest. The first time you render something, Claude opens the Abracadabrax sign-in page (OAuth 2.1 with PKCE), where you can also create an account. On clients without MCP Apps, such as Claude Code, the same tools answer with text and links instead of the panel.

## Tool reference

| Tool | Purpose | Credits |
|---|---|---|
| `prepare_fantasy_map` | Creates a draft from the geography, the kind of map, the place names, the style and the format | none, guest allowed |
| `render_media_widget` | Shows a saved draft again in the panel | none |
| `update_media_project` | Applies the changes made in the panel | none |
| `generate_media` | Starts the render after you confirm | charged, sign-in needed |
| `get_media_job` | Reports progress and returns the file link | none, read-only |

## Try asking

- "A frozen northern kingdom with a mountain range, two rivers and a coastal capital called Frosthold"
- "A dungeon map for a D&D one-shot: a flooded crypt with three levels"
- "A full-color world map with two continents and an archipelago for my novel"

## Your data

Abracadabrax receives only what the tools carry: your request, the chosen settings and the ids of your drafts and renders. They are kept in your Abracadabrax account and passed to the model partner that renders the file. Nothing runs locally and the plugin reads nothing else from your conversation.

## Links

- Documentation: https://abracadabrax.app/mcp#fantasy-map-generator
- Privacy policy: https://abracadabrax.app/privacy
- Terms of service: https://abracadabrax.app/terms
- Help: https://abracadabrax.app/support
