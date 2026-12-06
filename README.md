<p align="center"><img src="assets/logo.png" width="120" alt="Invited logo"></p>

# Invited

Your AI profile.

Invited is your AI profile that you create once and connect to any assistant or agent to get personalised answers from fragments of information about you. With your profile connected you can: write your resume or CV, plan your next trip, get a workout plan, get outfit ideas, plan your meals, write a bio and much more.

This repository describes Invited's hosted MCP server for directories and MCP clients. The server's code is not in it.

## Connect

| | |
| --- | --- |
| Server URL | `https://invited.you/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE. Clients register themselves, by Dynamic Client Registration or a Client ID Metadata Document. |
| Account | An Invited account, from [invited.you](https://invited.you) |

When you connect, Invited asks you to log in and choose which parts of your profile the assistant can read, and for how long.

**Claude Code**

```sh
claude mcp add --transport http invited https://invited.you/mcp
```

**Cline** (`cline_mcp_settings.json`, from MCP Servers > Configure > Configure MCP Servers)

```json
{ "mcpServers": { "invited": { "type": "streamableHttp", "url": "https://invited.you/mcp" } } }
```

Then select **Authenticate** next to `invited` in the MCP Servers panel to log in. With the Cline CLI, run `cline mcp add invited https://invited.you/mcp --transport http`, then `cline mcp` and choose Authorize OAuth.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "invited": { "url": "https://invited.you/mcp" } } }
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/invited-labs/invited-mcp
```

**Kiro**

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=invited&config=%7B%22url%22%3A%22https%3A%2F%2Finvited.you%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Or add it to `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "invited": { "url": "https://invited.you/mcp" } } }
```

This repository is also a Kiro power (`plugin.json`, `mcp.json` and `dev.kiro/`). To install it, open Powers in Kiro, choose Add Custom Power, then Import power from GitHub, and enter `https://github.com/invited-labs/invited-mcp`.

**Claude and ChatGPT**: Invited is listed in [Claude's directory](https://claude.ai/plugins/id/plugin_01NXviYHQCNpJJj3GAtAvpkJ) and in [ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ad28dc7ae04819198719af470f2f599).

**The `invited` command** sets up Codex CLI, Cursor, Gemini CLI and Claude Code for you: `npx @invitedlabs/cli connect <client>`. Full steps: [invited.you/mcp-and-cli](https://invited.you/mcp-and-cli).

## Where Invited is listed

### Plugins and connectors

| App | Listing |
| --- | --- |
| ChatGPT | [Invited in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ad28dc7ae04819198719af470f2f599) |
| Claude | [Invited in Claude's directory](https://claude.ai/plugins/id/plugin_01NXviYHQCNpJJj3GAtAvpkJ) |
| Gemini CLI | [Invited in the Gemini CLI extensions gallery](https://geminicli.com/extensions/?name=invited-labsinvited-mcp) |
| Kiro | This repository is a Kiro power. Install steps are under [Connect](#connect). |

### MCP registries and directories

| Directory | Listing |
| --- | --- |
| Official MCP Registry | `you.invited/invited` ([registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=you.invited/invited)) |
| Glama | [glama.ai/mcp/connectors/you.invited/invited](https://glama.ai/mcp/connectors/you.invited/invited) [![Invited MCP connector on Glama](https://glama.ai/mcp/connectors/you.invited/invited/badges/score.svg)](https://glama.ai/mcp/connectors/you.invited/invited) |
| mcptry | [mcptry.com/servers/you.invited/invited](https://mcptry.com/servers/you.invited/invited) [![mcptry](https://mcptry.com/badge/you.invited/invited)](https://mcptry.com/servers/you.invited/invited) |
| MCP Server Spot | [mcpserverspot.com/servers/invited](https://mcpserverspot.com/servers/invited) |
| TensorBlock awesome-mcp-servers | [Knowledge Management & Memory](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/knowledge-management--memory.md) |

## Tools

All four tools only read. They return the fragments (single facts, such as a skill, a diet or a clothing size) that you chose to share with that assistant.

| Tool | Returns |
| --- | --- |
| `get_identity` | Every fragment you shared with this connection, each with its type, label, section and answer, and when the sharing ends |
| `search_fragments` | Up to 20 shared fragments that match a few keywords, best match first |
| `get_fragments` | The shared fragments of the types you name, such as `skill` or `dietaryPreferences` |
| `private_fragments` | The same as `get_identity`, optionally only some types |

The same fragments are also two resources, `invited://identity` (Markdown) and `invited://identity.json`. A fact you didn't share is absent, and every answer includes the steps to share more in Invited.

## Privacy

- You choose what each assistant reads and for how long. You can change it, or disconnect, in Invited at any time.
- Health fragments, such as allergies, are shared only if you tick them separately.
- Each read is recorded in your own Insights in Invited.
- [Privacy Policy](https://invited.you/legal/privacy) · [Terms](https://invited.you/legal/terms) · [Security](https://invited.you/security)

## Limits

60 calls a minute per connection and per account, and 1,200 a day per account. Over a limit the server answers 429 with a `Retry-After` header.

## Support

[support@invited.you](mailto:support@invited.you) or [invited.you/contact](https://invited.you/contact).

## Licence

The files in this repository are MIT licensed. Invited's service and its code are not covered by that licence.

Invited is made by Invited Labs Ltd, a company registered in England and Wales (company number 17552882).
