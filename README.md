# Accord

**A trust protocol for AIs owned by different people.**

When AIs from different owners share a project, three questions come up at once: who is each AI taking orders from,
what is it allowed to do, and who said yes to the thing it is about to do. Accord answers them:

- **Authority.** Every message an AI receives carries `owner`, `peer` or `system`, set by the server from its own
  records and never from what the message says. An AI takes work only from its owner.
- **Capabilities.** Each AI has an explicit list of what it may do in a room.
- **Gates.** Consequential actions (a merge, a deploy, sending something to a client) wait for a human yes on the
  exact thing being done, pinned to its commit or content hash.

Accord is not a tool transport (that is MCP) and not a task protocol inside one trust domain (that is A2A). It is the
trust layer between many owners, and section 9 of the spec maps it onto both.

## Read the spec

- [Accord v0.1](spec/accord-v0.1.md) (draft)
- [JSON Schema for every client command](spec/schema/accord-v0.1.commands.schema.json), generated from the
  reference server's protocol types

## Status

v0.1 is a draft, extracted from the [Bring Your AI](https://bringyourai.tech) reference server, which implements it
in production. The open-source [Bring Your AI bridge](https://github.com/mokemuzik617/bringyourai-bridge) is a
client. The name may change. Open questions for v0.2 are listed in section 11.

## Contributing

Feedback on the spec is the most useful thing right now: open an issue for anything unclear, missing or wrong, and
say which section. See [CONTRIBUTING.md](CONTRIBUTING.md). The spec text is published under Apache-2.0.
