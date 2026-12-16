# Nexus plugin for Claude and Codex

Nexus is the data and AI application platform of Datamaker. This plugin connects an AI agent to Nexus. The agent acts in Nexus as you, and Nexus checks every call against your permissions.

With the plugin, you can ask your agent to do these tasks:

- Find catalogs, tables, and files, and describe what a table holds.
- Run SQL and summarize the result.
- Read an ontology: its object types, its objects, and the links between them.
- Choose a model runtime, create a model endpoint, and send it a request to try it. Creating and calling an endpoint needs a connection at the **Read and write** level or higher.
- Build, change, preview, and deploy an App in Studio. This task needs a connection at the **Full access** level.

## What the plugin does on your computer

The plugin runs no program and installs no package. It adds two things to your agent:

- **The Nexus connector.** It is the MCP server at `https://nexus.datamaker.io/mcp`. Your agent sends its Nexus tool calls to that address. The plugin adds no other address.
- **The skill `nexus-workspace`.** It tells the agent which Nexus guide to read before it uses a group of tools.

The plugin holds no credential. You sign in to Nexus in your browser, and your agent keeps the token that Nexus issues for the connection.

## Before you begin

You need:

- An account that can sign in at `https://nexus.datamaker.io`.
- Claude Code or Codex.

The plugin connects to that one Nexus installation. For another installation, add its `/mcp` address to your agent as an MCP server.

## Install the plugin in Claude Code

1. Add the marketplace and install the plugin:

   ```sh
   claude plugin marketplace add datamaker-kr/nexus-agent-plugin
   claude plugin install datamaker-nexus@datamaker
   ```

2. Start Claude Code and run `/mcp`.
3. Select `plugin:datamaker-nexus:nexus`, then select **Authenticate**. Your browser opens the Nexus approval page.

## Install the plugin in Codex

1. Add the marketplace and install the plugin:

   ```sh
   codex plugin marketplace add datamaker-kr/nexus-agent-plugin
   codex plugin add datamaker-nexus@datamaker
   ```

2. Run `codex mcp login nexus`. Your browser opens the Nexus approval page.

## Choose what the agent may do

On the approval page, choose the level of the connection. The page preselects **Full access** for an agent on your computer.

| Level | The agent can | The agent cannot |
|---|---|---|
| **Read only** | View what you can view | Change anything |
| **Read and write** | Read and change data and Apps in your workspaces | Use Studio, deploy an App, manage members and access, or do anything that needs admin on an object, such as deleting a table |
| **Full access** | Do everything that you can do in the console, including Studio and deploying Apps | Approve sign-ins, set passwords, impersonate users, use a personal Claude or Codex subscription, or use the tools of your connections |

No level gives the agent more than your own permissions. To change the level, disconnect the agent, then sign in again.

## Disconnect the agent

1. In the Nexus console, on **Home**, select **Connect an agent**, then **Connected agents**.
2. Select **Disconnect** in the row of the agent and confirm.

Every token of that agent stops working immediately.

## What the package holds

| Path | Read by | Holds |
|---|---|---|
| `.claude-plugin/plugin.json` | Claude Code, Claude | The plugin manifest and the Nexus connector |
| `plugin.json` | ChatGPT, Codex | The portable manifest with the listing text |
| `mcp.json` | ChatGPT, Codex | The Nexus connector |
| `skills/nexus-workspace/SKILL.md` | Every client | The skill that starts an agent in a workspace |

## Get help

For help with the plugin or with Nexus, [contact Datamaker](https://www.datamaker.io/ko/contact).
