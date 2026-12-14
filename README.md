<p align="center"><img src="assets/logo.png" width="96" alt="Optiway logo"></p>

# Optiway Delivery Route Optimization (MCP server)

Route optimization for couriers and delivery teams, inside any AI assistant.
Give Optiway a start address and up to 20 stops, or a spreadsheet of orders, and it returns the fastest driving order with arrival times, delivery time windows, total distance and drive time, a map, and a link and QR code that open the route on the driver's phone.

- **Server URL:** `https://mcp.optiway.io/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none, free, no sign-up
- **Official MCP Registry:** `io.optiway/route-planner`
- **Guide:** https://optiway.io/ai-route-planner/

This repository holds the documentation and connection examples for the hosted server. The server itself runs at `mcp.optiway.io`; there is nothing to install.

![Optiway route in ChatGPT](assets/chatgpt-route.webp)

## Tools

| Tool | What it does |
|---|---|
| `plan_route` | Finds the fastest order for up to 20 stops by real road travel times. Takes a start, the stops (each with an optional delivery window, recipient, phone and note), the finish, the start time and minutes per stop. Returns the stops in order with arrival times, total distance and drive time, and a driver link valid for 24 hours. |
| `edit_route` | Changes a planned route and re-optimizes it: remove stops by number, add addresses, change the finish, the start time or the time at each stop. |
| `import_stops` | Reads delivery stops from an Excel (.xlsx, .xls) or CSV file, or a pasted table. Finds the address, recipient, phone, delivery window and notes columns, whatever they are called. |
| `estimate_delivery_price` | Estimates what one delivery costs (driver, fuel, vehicle, overhead) and the price to charge for a target margin. |

In ChatGPT and Claude the result is an interactive map with a stop list: tap a stop for details, mark it delivered or not delivered, open it full screen, or scan the QR code to get the route on a phone. Other MCP clients get the same data as text.

## Connect

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector → name `Optiway`, URL `https://mcp.optiway.io/mcp`, no authentication. [Step-by-step guide](https://optiway.io/help-article-how-to-use-optiway-in-claude).

**ChatGPT:** Settings → Apps → Advanced settings → Developer mode → add a custom MCP server with the URL. [Step-by-step guide](https://optiway.io/help-article-how-to-use-optiway-in-chatgpt).

**Claude Code:**

```bash
claude mcp add --transport http optiway https://mcp.optiway.io/mcp
```

**Cursor** (`~/.cursor/mcp.json`): see [`examples/cursor-mcp.json`](examples/cursor-mcp.json).

**VS Code** (`.vscode/mcp.json`): see [`examples/vscode-mcp.json`](examples/vscode-mcp.json).

**Any other MCP client:** Streamable HTTP, `https://mcp.optiway.io/mcp`, no authentication.

## Example prompts

- Plan a route from 350 5th Ave, New York, leaving at 8:00 and coming back there. Stops: 1 Times Sq, 200 Central Park West, 11 Wall St, 89 E 42nd St, 1000 5th Ave, 30 Rockefeller Plaza. Miles.
- Import the stops from this spreadsheet and plan tomorrow's route from our depot, leaving at 8:00, 4 minutes per stop.
- The pharmacy order has to arrive between 10 and 11, the restaurant after 2pm. Plan the route around that.
- Remove stop 3 and start at 9:00 instead.
- What does a stop cost me on an 80-mile route with 40 stops, and what should I charge for a 30% margin?

![Optiway in Claude: spreadsheet import](assets/claude-excel-import.webp)

## Results

Measured in December 2026 against driving the same stops in the order they were entered:

| Route | As entered | Optimized | Saved |
|---|---|---|---|
| 8 spreadsheet orders, New York | 33.8 mi | 18.9 mi | 44% |
| 6 typed stops, New York | 23.2 mi | 19.2 mi | 18% |
| 20 stops, Chicago | 90.4 mi | 39.0 mi | 57% |

## Limits

- Up to 20 stops per route, plus the start and the finish; one vehicle per route.
- A daily limit on new routes; edits don't count.
- Driver links work for 24 hours. Anyone with a link can see the addresses.

For whole delivery teams (splitting the day between drivers, live tracking, proof of delivery, unlimited stops per route) there is [Optiway Dispatch](https://optiway.io/dispatch) and the [Optiway API](https://optiway.io/developers).

## Privacy and support

Addresses are used only to plan the route and are kept for 24 hours. See the [privacy policy](https://optiway.io/privacy-policy#ai-assistants) and [terms](https://optiway.io/terms).

Support: support@optiway-app.com · Website: https://optiway.io
