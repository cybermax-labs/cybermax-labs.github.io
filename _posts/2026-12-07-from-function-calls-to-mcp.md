---
layout: post
title: "From Function Calls to MCP: What Changed, and What's Next!"
description: >-
  A short history of how we got AI to actually do things, not just say them,
  and why the protocol wars around that problem aren't finished yet.
author: Omprakash Ramesh
date: 2026-12-07 09:00:00 +0530
categories: [Technical Deep Dive, AI Infrastructure]
tags: [mcp, function-calling, utcp, agents, protocols]
image: /assets/img/posts/from-function-calls-to-mcp/mcp-timeline.svg
image_alt: "Timeline of function calling, MCP, connectors, and UTCP"
---

![A short history of getting AI to act](/assets/img/posts/from-function-calls-to-mcp/mcp-timeline.svg)
_Function calling to MCP to connectors to UTCP, in under two years._

I remember the first week I had real access to ChatGPT, and it was genuinely fascinating. It could write, summarize, explain, draft something better than I would have managed on my first attempt. That part never stopped being useful. But pretty quickly, the question I actually cared about shifted: could I put this to work? Not just have it write me something, but have it go get the data itself: call an API on its own, pull the real number straight from the source, reason over it, and come back with an answer I could act on. That's the question this whole post is really about: how do you get a model to go do something, not just say something.

**It started with a JSON trick.** In June 2023, OpenAI shipped function calling, and the core idea is simple once you see it: you hand the model a list of functions it's allowed to use, described as JSON Schema, right there in the request. The model doesn't run anything itself. It looks at your prompt, decides a function is relevant, and replies with a JSON object naming that function and the arguments to call it with. Your own code parses that, runs the real function behind it, and feeds the result back in as the next message. **The model points, you pull the trigger.**

In practice, that looks like a small JSON schema going in:

```json
{ "name": "get_ticket_status", "parameters": { "ticket_id": "string" } }
```

and your own code is what actually handles it once the model asks for that function by name:

```python
import json

def get_ticket_status(ticket_id: str) -> str:
    return support_db.lookup(ticket_id)

if response.function_call:
    args = json.loads(response.function_call.arguments)
    result = get_ticket_status(**args)
```

It worked, and still works, but it doesn't travel well. Every team that wanted their agent to talk to Slack, or a ticketing system, or an internal database, had to write that glue code themselves, describe the same functions in their own prompt, and maintain all of it forever. There was no shared interface. A function-calling integration built for one app couldn't be reused by another without rebuilding it from scratch.

**MCP kept the same skeleton and standardized the wiring.** Anthropic released the Model Context Protocol in November 2024, built by David Soria Parra and Justin Spahr-Summers, and the core idea is recognizably the one above: describe available tools, let the model pick one, get structured arguments back. What's different is where the tools live, and who's driving. Your app is the host, something like Claude Desktop, an IDE, or your own agent runtime, and it still runs the conversation loop with the model exactly like before. Under the hood, the host creates an MCP client for each server it needs to talk to. The difference shows up the moment the model picks a tool: instead of your own code running the function directly, that client sends a request to a separate MCP server, over stdio if it's running locally or over HTTP if it's remote, and the server is the one that actually executes the action and hands back a result. Write the server once, and any MCP-aware host can use it without custom glue code. The same function, exposed as an MCP tool instead of a plain Python function, looks like this:

![AI agents reaching Slack, Jira, and Google Workspace through separate MCP servers acting as plugins](/assets/img/posts/from-function-calls-to-mcp/mcp-flow.png)
_Each MCP server is a reusable plugin: write it once, and any agent or coding tool that speaks MCP can plug into the same enterprise system._

```python
@mcp.tool()
async def get_ticket_status(ticket_id: str) -> str:
    """
    Look up the status of a support ticket by ID.
    """
    return support_db.lookup(ticket_id)
```

The first time I actually stood up an MCP server for something real, the part that surprised me wasn't the protocol. It was how little of my own glue code survived the move; years of bespoke per-app tool wiring collapsed into one server and a config file.

That's also, not coincidentally, the exact moment governance stopped being optional. Once a tool is reusable across every agent in the building, so is whatever mistake is sitting inside it. A single over-privileged token, a piece of unvalidated input, or a poisoned tool description doesn't stay contained to one feature anymore. **It becomes a shared blast radius across every workflow that touches that server.**

This is also worth being precise about, something I used to conflate myself: not every capability an agent has comes through a server like this. When Cursor reads a file on your disk or runs a shell command, that's an *implicit tool*, built straight into the agent's own runtime, no handshake, no published interface, because the capability was never something the model lacked. MCP exists specifically for the other category: *external tools*, things the agent genuinely doesn't have on its own, a Jira board, a production database, a payment system. That line matters more than it looks, because it's exactly the boundary where trust decisions get made, and we'll come back to that.

**Connectors are the same protocol wearing a friendlier face.** A connector, in Claude's product, isn't a separate technology from MCP. It's the user-facing toggle; the MCP server is the program running behind it. Directory connectors (reviewed, listed, discoverable) and custom connectors (point it at your own server) run on identical infrastructure. If you've ever been confused about whether connectors replace MCP, they don't: they're MCP, packaged for someone who doesn't want to think about servers at all.

> **Quick side note, since it's easy to lump these together:** Skills are a completely different layer from MCP. MCP gives an agent new tools and data to reach; a Skill is a packaged procedure that tells it how to actually use what it already has. Memory and project docs are a third layer again, even simpler: things the agent just already knows, nothing to call, nothing to run.

**UTCP is the one real challenge to the whole arrangement, and it's shipped further than people assume.** The Universal Tool Calling Protocol launched in July 2025, with working Python, TypeScript, and Go implementations, pitched explicitly as a direct alternative to MCP. Instead of a client-server-tool chain, a tool publishes a JSON "manual" describing how to call its own native interface, a REST endpoint, a CLI, whatever it already is, and the client calls that directly, no proxy server in the middle.

The code exists and works. What hasn't landed is adoption: none of the major hosts (Claude, ChatGPT, Cursor, VS Code) support it natively yet, while all of them support MCP. It's also worth being clear that *removing the proxy hop doesn't make security free.* Without a shared gateway in the middle, credential scoping, egress control, and policy enforcement all have to be handled by whoever wires up the call, instead of coming from one place by default. Will UTCP replace MCP in the next few years? I don't think the evidence says so, though it's a real architectural argument worth watching, and something newer again could show up before either one wins outright.

The same `get_ticket_status` tool, described as a UTCP manual instead of an MCP server, looks like this:

```json
{
  "tool": "get_ticket_status",
  "call": { "type": "http", "method": "GET", "url": "https://api.support.io/tickets/{ticket_id}" }
}
```

No separate server to run. The client reads that manual once and calls the real endpoint directly from then on.

If you're deciding where to spend effort today, the split is fairly practical. Standardizing tool access across multiple coding agents and assistants in one org is exactly the case MCP was built for. Wrapping a single legacy API you already control both ends of, without wanting a server in between, is closer to what UTCP's simpler model is for.

Which is why, right now, MCP is the one actually running in production. It's the protocol every major coding agent and assistant speaks natively, and that matters more in enterprise environments than anywhere else, because coding agents are exactly where external tool access compounds fastest: one assistant, dozens of internal systems it needs to reach, all day, across an entire engineering org.

And that's exactly where I want to leave this one hanging. An MCP server isn't just a connector, it's code your agent trusts and executes against, directly, inside your environment. Most companies I've looked at have no real inventory of which MCP servers are actually running against their agents, let alone what those servers are allowed to touch. That gap is not hypothetical, and it's where the next couple of posts are headed: what it actually looks like when enterprises lose track of their own MCP servers, what a poisoned or untrusted tool description can get away with, and what least-privilege access actually means at a tool-calling boundary.

> *An MCP server isn't just a connector. It's code your agent trusts and executes against, directly, inside your environment.*

![Function calling to MCP to connectors and skills to UTCP, with approximate dates and what changed at each step](/assets/img/posts/from-function-calls-to-mcp/evalution-timeline.png)
_The whole arc in one picture: proxy layers giving way, step by step, to more direct and more standardized ways of letting an agent reach a tool._

The honest caveat on this one: history like this always looks tidier in hindsight than it felt living through it, and both MCP and UTCP are still being actively shaped by the people building them. Anything I've described here as settled could look different a year from now. Treat the shape of the problem as the durable part, not today's protocol names.
