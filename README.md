# n8n MCP Bridge

Ask an AI agent for an [n8n](https://n8n.io) workflow. It builds it, runs it, reads what every node returned, finds the one that failed, and fixes it.

**The source is private.** This page shows what it does, and I am happy to run it for you live: [abdelhamidkhaldacc@gmail.com](mailto:abdelhamidkhaldacc@gmail.com).

**47 tools** · **5 resources** · **4 prompts** · works with any [MCP](https://modelcontextprotocol.io) client, such as Claude, Cursor or Cline

## What it looks like

These are real calls and results from a run against n8n 2.50. The workflow is a webhook followed by a Code node that doubles a number and refuses negative ones. One request sent `21` and another sent `-1`.

```text
trace_execution_path(execution 1)
  ✓ Webhook (4ms) → ✓ Double (83ms) → ✓ Label (0ms)

get_node_output(execution 1, "Double")
  [{ "doubled": 42 }]

get_execution_logs(execution 2, errors only)
  Double: n must be positive [line 2]

execute_node("Double", [{ "body": { "n": 7 } }])
  success, [{ "doubled": 14 }]
```

The last call tests one node on data the agent chose. With an API key it runs in a temporary workflow that is deleted afterwards, so the original is never changed.

## What an agent can do with it

| Step | What it covers |
|---|---|
| **Build** | Create a workflow, add and connect nodes, duplicate it, publish it |
| **Run** | Start a workflow, run up to one node, or test a single node on its own |
| **Debug** | Trace the path, read each node's input and output, compare two runs |
| **Review** | Validate a workflow, follow its data, suggest improvements |
| **Connect** | List, check and create credentials |

## Two ways in

```mermaid
flowchart LR
  A[AI agent] --> S[MCP server]
  S -- API key --> N[n8n]
  S -. paired connection .-> E[Chrome extension]
  E -. your open tab .-> N
```

With an API key it needs no browser. With the extension it works through the n8n tab you already have open.

<img src="images/popup.png" width="300" alt="The extension popup, connected to a local n8n: the chosen address, the pairing code field and the list of allowed addresses.">

## The part I care about

An agent with these tools can delete a workflow, so the limits are in code, not in a prompt:

- The extension works only with the n8n you chose. Open a second one and it receives nothing.
- The server and the extension each prove that they hold the same code before any call goes through. A web page cannot connect.
- What the agent sends is checked before it is used, so a crafted id cannot reach another part of n8n.
- Remove the address, and the calls stop.

## What has been tested

- All 47 tools with an API key, against a real local n8n 2.50.
- 35 tools through the extension, in a real Chromium browser, including each limit above.
- 79 automated tests.
- Not tested yet: n8n Cloud, other n8n versions, and Firefox.

---

© 2027 Abdelhamid Khald. All rights reserved. Not affiliated with n8n GmbH.
