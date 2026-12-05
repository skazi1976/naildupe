<p align="center"><a href="https://naildupe.com"><img src="logo-wide.png" alt="NailDupe" width="520"></a></p>

# NailDupe: nail product search for AI assistants (remote MCP server)

Find nail products on AliExpress from Claude, ChatGPT, Cursor, VS Code, Cline or any MCP client: gel polish by colour, cat eye and magnetic gel, builder gel, chrome powders, rhinestones, stickers, charms, press-on nail sets, lamps and starter kits. Prices come in the shopper's currency, and each listing carries labels for what it needs or cannot prove. It also reads NailDupe's guides: copying a nail design from a photo, the gel starter kit, cat eye and chrome nails, press-on sizing, builder gel vs poly gel, HEMA-free and TPO-free labels.

- **Endpoint:** `https://naildupe.com/mcp` (Streamable HTTP)
- **No install, no account, no API key:** a hosted, read-only server
- **Official MCP Registry:** `com.naildupe/search`
- **Website:** https://naildupe.com (upload a manicure photo and get a shopping list) · **Guides:** https://naildupe.com/guides/

## Why it exists

Searching "nails" or "gel polish" on a marketplace returns hardware nails, wipes, magnets, lamps and licensed-character fakes mixed with the thing you wanted. NailDupe understands nail words, colours and finishes (milky white, burgundy, nude pink jelly, glazed, velvet, French, in several languages), keeps polish searches to polish and builder searches to builder gel, and labels each listing:

- gel polish **needs a UV/LED lamp**; cat eye gel **needs a magnet**
- press-on sets **may not include glue**
- lamp and drill prices shown are **the cheapest option** on the listing
- "HEMA-free" and "TPO-free" are **the seller's claims**

## Connect

```json
{
  "mcpServers": {
    "naildupe": {
      "type": "http",
      "url": "https://naildupe.com/mcp"
    }
  }
}
```

| Client | How |
|---|---|
| Claude (web / desktop) | Settings → Connectors → Add custom connector → URL `https://naildupe.com/mcp` |
| Claude Code | `claude mcp add --transport http naildupe https://naildupe.com/mcp` |
| Cursor | Add the JSON above to `~/.cursor/mcp.json` |
| VS Code | Command Palette → *MCP: Add Server* → HTTP → `https://naildupe.com/mcp` |
| Cline / Kilo / Windsurf | Add a remote server with type `streamableHttp` and the URL above |
| Clients without HTTP support | `npx -y mcp-remote https://naildupe.com/mcp` |

See [llms-install.md](llms-install.md) for step-by-step instructions an AI agent can follow.

## Tools

All three tools are read-only.

### `search_nail_products`

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | e.g. "burgundy cat eye gel polish", "short almond press on nails french", "pearl chrome powder", "builder gel milky pink" |
| `country` | string | ISO 3166-1 alpha-2 delivery country (`US`, `GB`, `CA`, `AU`, `DE`, `FR`, `BR`…). Default `US` |
| `max_results` | integer | 1-20, default 8 |
| `max_usd` | number | Budget ceiling in US dollars |

Returns listings with price in the delivery country's currency, orders, feedback, image, link and labels.

### `search_guides`
Searches the site's guides and category pages (copying a design from a photo, gel starter kit, cat eye nails, chrome and glazed nails, press-on sizing and glue, builder gel vs gel polish vs poly gel, HEMA-free and TPO-free gel).

### `get_guide`
Returns one page as Markdown, by a URL from `search_guides`.

## Prompts

- `recreate_nail_look`: turn a described manicure into a shopping list, each item backed by a real listing
- `gel_starter_kit`: what to buy to start doing gel nails at home, within a budget

## Notes

- Prices come from AliExpress at the time of the search and change often.
- Listing links are affiliate links: NailDupe may earn a commission at no extra cost to the buyer. Results are not paid placements.
- NailDupe gives no medical advice. If gel causes a skin reaction, stop using it and see a doctor.
- Privacy: https://naildupe.com/privacy/ · Contact: shop@alifindme.com

NailDupe is a [OneFindMe](https://onefindme.com/) project.

## License

MIT
