# GetSite

Create a website from a description, preview it, change it in plain words and publish it, from the assistant you already use.

Tell your assistant about your bakery, practice, project or event, and [GetSite](https://getsite.ai) writes, designs and illustrates a website of several pages. Most take 6 to 10 minutes, and you get a preview link that you can open and share. After that, ask for changes in plain words: new opening hours, another color, one more section. Changes go to a draft, so nothing public changes until you publish.

GetSite is a hosted MCP server. There is nothing to install or run, only an address to add:

```text
https://mcp.getsite.ai/app
```

It is in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.getsite%2Fgetsite/versions/latest) as `ai.getsite/getsite`.

## What you need

A GetSite account, which you can create while connecting. The first time you connect, your browser opens GetSite to sign in and asks whether the app may use your account. There is no API key to copy.

Publishing needs a paid plan. Building and changing websites uses GetSite credits.

## Add it

### Claude (web, desktop, phone)

Open https://claude.ai/directory/getsite and add it. By hand: Settings, Connectors, Add custom connector, paste the address.

### Claude Code

```bash
claude mcp add --transport http getsite https://mcp.getsite.ai/app
claude mcp login getsite
```

### Cursor

In `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{ "mcpServers": { "getsite": { "url": "https://mcp.getsite.ai/app" } } }
```

### VS Code

```bash
code --add-mcp '{"name":"getsite","type":"http","url":"https://mcp.getsite.ai/app"}'
```

### Codex

In `~/.codex/config.toml`, then run `codex mcp login getsite`:

```toml
[mcp_servers.getsite]
url = "https://mcp.getsite.ai/app"
```

### Grok Build

```bash
grok mcp add --transport http getsite https://mcp.getsite.ai/app
```

### Cline

In the terminal, this one command is the whole setup:

```bash
cline mcp add getsite https://mcp.getsite.ai/app --transport http --yes
```

Only if you use the editor extension and not the terminal: open Cline's MCP settings from the extension and add this instead of running the command:

```json
{ "mcpServers": { "getsite": { "type": "streamableHttp", "url": "https://mcp.getsite.ai/app" } } }
```

The first time you use it, authorize the server in the browser.

### Kiro

In `~/.kiro/settings/mcp.json`, or `.kiro/settings/mcp.json` in a project:

```json
{ "mcpServers": { "getsite": { "url": "https://mcp.getsite.ai/app" } } }
```

### Another app

Any app that supports remote MCP servers over Streamable HTTP with OAuth sign-in: give it the address above.

## What to ask

- Make a website for Padaria Sol, my sourdough bakery in Porto. We are open Tuesday to Sunday, 8 to 14.
- Change the opening hours on my bakery website to 9 to 15 and make the header dark green.
- Which websites do I have on GetSite, and are they published?

## Tools

| Tool | What it does | Changes something? |
|---|---|---|
| `create_website` | Makes a new website of several pages from a description | Yes, uses credits |
| `get_website` | Shows whether a website is being built, ready or published, with its links | No |
| `list_websites` | Lists the websites in the account | No |
| `edit_website` | Changes a page as asked in plain words, in the draft | Yes, uses credits |
| `get_edit` | Shows whether a change is done | No |
| `publish_website` | Puts the draft on its public address | Yes, needs a paid plan |
| `get_account` | Shows the plan and the credits left | No |

## Good to know

Details you do not give, such as an address or prices, can be filled in with made-up examples, so check them before you publish. Pictures on the websites can be made by AI.

## Sign-in and network

- **Sign-in:** OAuth 2.1 with PKCE, with the scopes `sites:read` and `sites:write`. The files here hold no keys and ask for none.
- **Addresses used:** `https://mcp.getsite.ai` (the MCP server) and `https://api.getsite.ai` (sign-in).
- **On your computer:** the files here run no code, scripts or hooks.

## Links

- [Documentation](https://docs.getsite.ai/features/chatgpt-and-claude)
- [Support](https://getsite.ai/support)
- [Privacy](https://getsite.ai/privacy)
- [Terms](https://getsite.ai/terms)

## What is in this repository

Only this page and the small files that apps and directories read to find the server. GetSite itself is a hosted service, and its code is not here.

| File | Read by |
|---|---|
| `server.json` | The official MCP Registry |
| `plugin.json`, `mcp.json` | Apps that support the [Agent Plugins](https://agent-plugins.org) format |
| `.cursor-plugin/plugin.json` | Cursor |
| `.grok-plugin/plugin.json`, `.mcp.json` | Grok Build |
| `lhm.plugin.json` | LobeHub |
| `assets/logo.png`, `assets/logo-400.png` | Directories that show a logo |

## License

The files in this repository are under the [MIT license](LICENSE). The GetSite service has its own [terms](https://getsite.ai/terms).
