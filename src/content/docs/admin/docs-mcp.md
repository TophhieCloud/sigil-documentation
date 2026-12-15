---
title: Docs MCP
description: Search this documentation from Claude and other AI assistants, through a public MCP server listed in the Claude Directory.
sidebar:
  order: 14
---

If you already work with an AI assistant, the quickest route to an answer about
Sigil is often to ask it. The trouble is that a general model only half
remembers how Sigil works, and states the half it has wrong with the same
confidence as the half it has right.

The Docs MCP server fixes that. It gives your assistant a search tool over this
documentation, so when you ask how to exclude a shared mailbox or why a
signature isn't showing, it looks the answer up here and links you to the page
it used.

| | |
| --- | --- |
| Server URL | `https://docs-mcp.usesigil.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | None. No sign-in, no API key |
| Claude Directory | [Sigil by Tophhie Cloud Documentation](https://claude.ai/directory/connectors/sigil-by-tophhie-cloud-documentation) |
| Cost | Free |

MCP, the Model Context Protocol, is the open standard most AI assistants use to
connect to outside tools. Any assistant that supports remote MCP servers can use
this one.

## Where to find it in the portal

Choose **Docs MCP** under **Resources** in the portal sidebar. The page has the
Claude Directory link, the server address and the Claude Code command, each with
a copy button.

It is also linked from **Help** in the sidebar, under the documentation links.

Every portal role can open the page, including Viewers and partner staff. It
describes public documentation rather than your organisation, so there is
nothing to restrict.

## Add it to Claude

The server is listed in the Claude Directory as **Sigil by Tophhie Cloud
Documentation**.

1. Open the
   [listing in the Claude Directory](https://claude.ai/directory/connectors/sigil-by-tophhie-cloud-documentation),
   or choose **Open in the Claude Directory** on the Docs MCP page in the portal.
2. Add it to Claude from the listing.
3. Ask Claude a question about Sigil. It searches the documentation when the
   question is about Sigil, and cites the pages it used.

Once added, it is available in your Claude chats until you remove it. If your
organisation manages Claude centrally, your Claude administrator may need to
allow it first.

## Add it to Claude Code

Run this in a terminal:

```bash
claude mcp add --transport http sigil-docs https://docs-mcp.usesigil.app/mcp
```

`sigil-docs` is only the name Claude Code shows for the server. Call it whatever
you like.

## Add it to another assistant

Add a remote MCP server in your assistant's settings and give it the server URL:

```
https://docs-mcp.usesigil.app/mcp
```

If it asks for a transport, choose Streamable HTTP, which some clients label
simply HTTP. If it asks for authentication, choose none. The server has no
sign-in to offer, and a client told to expect one will fail to connect.

## What it can do

The server has one tool, `search`. It takes a question and returns the passages
of this documentation that best match it, each with its page title and URL.
Your assistant then writes its answer from those passages, and should link the
pages it used.

Specific questions work better than topic words. "How does an MSP onboard a new
client?" finds the right passages where "MSP partners" finds a scatter of them.
For a broad subject, several focused questions beat one wide one, and most
assistants work that out on their own.

The index is rebuilt from this site every twelve hours or so, so a search can
trail a very recent documentation change by up to half a day.

## What it will not do

It reads the documentation. It cannot read your organisation.

| Question | Where it goes instead |
| --- | --- |
| "Why isn't the signature showing for one person?" | It explains the reasons a signature does not apply, and cannot look up that mailbox. See [troubleshooting](/deploy/troubleshooting/) and [activity](/monitoring/activity/) |
| "Which template will Sam get?" | The rules simulator answers it against your real rules. See [assignment rules](/targeting/assignment-rules/) |
| "What are we paying?" | [Billing](/admin/billing/) in the portal. The documentation can only describe how billing works |
| "Change this setting for me" | It has no way to change anything. Every change is still yours to make in the portal |

It has no access to your templates, users, rules, invoices or anybody's
directory record, and nothing about it changes what your users receive.

If your assistant's answer and this documentation disagree, the documentation is
right. The assistant can still read a page badly, which is why it is asked to
link the pages it used. If the page itself is wrong, tell us through Help.

## What happens to your searches

The portal plays no part: your assistant talks to the search service directly.

| | |
| --- | --- |
| Stored by Sigil | No. Searches go to Tophhie Cloud's documentation search service on Cloudflare, are not written to any Sigil database, and Sigil records nothing about where a search came from |
| Sent to a model to write an answer | No. The server only returns passages. Models Cloudflare hosts read your search to find and rank the passages that match, and no answer is written on our side |
| Used to train a model | No. Cloudflare does not use content sent to its AI service to train models |
| Seen by your AI assistant's provider | Yes. Your assistant sends the search and reads the passages that come back, so its provider handles both under your own agreement with them |

Ask about the product, not about people. A search never needs a colleague's
name, address or tenant id to find the right page: "how do I exclude a shared
mailbox" finds the same passages as the version with the address in it, and
what you leave out of the question is never sent anywhere.

Tophhie Cloud handles these searches in its own right, on its legitimate
interest in helping people find their way round this documentation. The server
needs no sign-in, so it has no way of knowing who is searching. The privacy
policy in the portal has carried a row for these searches since 15 December
2026.

## How it differs from Ask the documentation

Both search the same index of this site. They differ in who writes the answer.

| | Docs MCP | [Ask the documentation](/admin/ask-the-documentation/) |
| --- | --- | --- |
| Where you ask | Your own AI assistant | The portal's Help dialog and sparkle button |
| Who writes the answer | Your assistant, from the passages it gets back | Sigil, from the passages it retrieves |
| Needs a Sigil account | No | Yes, with a portal role |
| Available now | Yes | Switched off for every organisation at the moment |

## Who can use it

Anyone. The documentation is public, so the search over it is too, and it needs
no Sigil account. That makes it as useful to someone evaluating Sigil, or to an
IT provider's engineer between clients, as to an administrator mid-setup.

## Limits

| Item | Value |
| --- | --- |
| Tools | One, `search` |
| Passages returned for a search | Up to 15 by default |
| Searches | Rate limited at 60 a minute |
| How soon a documentation change reaches the search | Within about twelve hours |
| Cost | None |

## When something goes wrong

| What you see | What it means |
| --- | --- |
| The assistant can't connect to the server | Check the URL ends in `/mcp` and the transport is Streamable HTTP |
| The assistant asks you to sign in to the server | It is set to expect authentication. Remove the server and add it again with authentication set to none |
| The assistant answers without searching | Ask it to search the Sigil documentation, or name Sigil in the question. Assistants decide for themselves when a tool is worth calling |
| The search finds nothing useful | Ask a specific question rather than a topic. If the documentation doesn't cover it, the search can't either |
| The assistant is told to slow down | More than 60 searches in a minute. Wait a minute and carry on |

Nothing here affects anything else. Signatures, publishing and delivery do not
depend on this server, and the documentation site is always there to read
directly.
