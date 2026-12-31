# AI / MCP Connector

The **AI & MCP Connector** lets a supported AI assistant work directly with CM Blocks. Using **MCP** (Model Context Protocol) — the standard way AI tools connect to WordPress — the assistant can safely discover CM Blocks blocks, build **draft** pages and sections, apply patterns, and publish only when you explicitly ask.

!!! note "Completely optional"
    CM Blocks — every block, pattern, and setting — keeps working exactly as before if you don't connect an AI assistant. Only the AI connection is unavailable.

## Where to find it

Go to **WP Admin → CM Blocks → AI / MCP**.

You can also open it from the **Welcome** tab when the connector is ready.

## What your AI assistant can do

- **Discover your blocks** — check which CM Blocks blocks are available and how each should be configured.
- **Build pages as drafts** — describe the page you need; the assistant assembles it from blocks. New content always starts as a **private draft**.
- **Edit existing content** — read a page's block structure and update a section without touching the rest. Editing never changes a page's publish status.
- **Reuse your patterns** — browse registered patterns (CM Blocks, your theme, other plugins) and add one to a page.
- **Publish on purpose** — publishing is a separate, explicit step that only works for users who already have permission to publish that page.

## Set up the connection

### Step 1 — Install the WordPress MCP Adapter
The connection layer is provided by the free **WordPress MCP Adapter** companion plugin (separate from CM Blocks).

- Install and activate **WordPress MCP Adapter** from **Plugins → Add New** (search for "WordPress MCP Adapter"), or
- Use the **Get the WordPress MCP Adapter** button shown on the AI / MCP page.

This requires **WordPress 7.1 or newer**.

### Step 2 — Copy the server address
Return to **CM Blocks → AI / MCP**. The status should read:

> **You're ready to connect an AI assistant.**

The **CM Blocks MCP server address** is shown below it, e.g.:

```
https://your-site.com/wp-json/mcp/cm-blocks
```

Click **Copy server address** (available when the connector is ready). The address is always visible as selectable text.

![AI / MCP Connector ready state](../assets/mcp-connector-ready.png)

### Step 3 — Create a least-privilege user
For the AI tool, use a WordPress user with only the permissions it needs — an **Editor** is a good fit for most sites.

- **Never share an administrator password.**
- Use an **application password** or whichever sign-in method your AI tool supports.
- The connected user's normal WordPress permissions apply to every action. If that user can't edit a page, the assistant can't either.

### Step 4 — Add the server in your AI tool
In your AI tool's **MCP settings**, add the copied **server address** as a remote MCP server (Streamable HTTP) and authenticate as the WordPress user from Step 3.

### Step 5 — Test it
Ask the assistant to list the CM Blocks tools, then try building a small page. For example:

- "List the CM Blocks tools."
- "Create a draft landing page with a hero video cover, an FAQ accordion, and a masonry gallery."
- "Find a pricing pattern and add it to my Services page."
- "Turn these notes into a draft page using CM Blocks — don't publish it."

## Connection status

The status box on the **AI / MCP** page reports whether the connector is ready on this site — it is **not** a live per-tool connection indicator.

| Status shown | Meaning | What to do |
|---|---|---|
| **You're ready to connect an AI assistant.** | MCP Adapter detected, CM Blocks server enabled, abilities available. | Continue with Steps 3–5 above. |
| **One optional step away from AI-powered building.** | The WordPress MCP Adapter was not detected. | Install and activate the free WordPress MCP Adapter plugin, then reload the page. |
| **MCP Adapter detected, but the CM Blocks server is disabled.** | The site disabled the server with the `cm_blocks_mcp_enabled` filter. | Remove or adjust that filter. |
| **MCP Adapter detected, but CM Blocks abilities are unavailable.** | The WordPress Abilities API is not available (usually WordPress older than 7.1). | Update to WordPress 7.1 or newer. |

## Permissions and safety

- Only administrators should install the adapter or configure MCP access. Treat connection details like passwords.
- Use an **Editor** (or the minimum role needed) for the AI tool.
- The connected WordPress user's capabilities are enforced on every action.
- New content is always a **draft**; edits never change publish status; publishing requires your explicit instruction.
- There is **no delete action**.
- Setting the site homepage is **not** exposed to AI tools by default (admin-only unless opted in for trusted users).

## Troubleshooting

- **The server address isn't ready / status says "One optional step away"** — the WordPress MCP Adapter plugin isn't installed or active. Install and activate it, then reload.
- **Your AI tool can't connect** — confirm the server address is exactly the value shown on the AI / MCP page, and that you signed in as a user with permission to edit content.
- **The assistant can't edit a page** — the connected WordPress user doesn't have permission for that page. Use a user with the right role.
- **Abilities unavailable** — update WordPress to 7.1 or newer.
