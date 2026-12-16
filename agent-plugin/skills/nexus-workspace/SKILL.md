---
name: nexus-workspace
description: Work in a Nexus workspace through the Nexus connector. Use when the person asks about data, tables, files, the ontology, objects, model endpoints, or Apps in Nexus, or asks to query, build, change, deploy, or try something there.
---

# Work in a Nexus workspace

Nexus is a data and AI application platform. The Nexus connector of this plugin acts in one Nexus installation as the person who approved the connection. Nexus applies that person's permissions to every call.

The Nexus server keeps the guides for its own tools. Read a guide from the server before you use a tool group for the first time. This page says only where to start.

## Start

1. Call `whoami`. It returns the account and the level of the connection, which is `read`, `write`, or `full`.
2. Call `list_workspaces`. When more than one workspace fits the request, ask the person which one to use.
3. Call `get_guide` with the topic `start` once in a conversation. It lists the tool groups and the rules of the server.

## Read the guide for the task

| Request | Topic for `get_guide` |
|---|---|
| Find, describe, query, or change tables and files | `data` |
| Read an ontology, find objects, or design an ontology | `ontology` |
| Choose a model runtime, create a model endpoint, or send it a request | `endpoints` |
| Build, change, preview, or deploy an App in Studio | `studio` |
| Call a tool that an installed App offers, or declare tools in an App you build | `apps` |

For any other action in Nexus, find the operation with `search_operations` and read its arguments with `describe_operation` before you run it.

## Work within the connection

- When the request needs a tool that the connection does not have, name the level that the tool needs. `create_endpoint` and `call_endpoint` need the `write` level. The Studio tools and the App tools need the `full` level. The person chooses the level on the Nexus approval page when they connect, so ask them to connect again with that level.
- When the request changes or deletes something, confirm the target with the person first, unless they named it in the request.
- When an answer comes back cut or refused for its size, ask for fewer rows or fewer fields.
- When Nexus returns an error, read its `detail` before you retry. Give the person the `request_id` when you cannot fix the problem.
- Use the titles from the ontology when you talk to the person. Use the identifiers in tool arguments.
