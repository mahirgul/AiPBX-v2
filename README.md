# AiPBX v2

Early design and exploration for the next generation of [AiPBX](https://github.com/mahirgul/AiPBX).

**Status: nothing is decided or built yet.** This repository is for planning only. The production system stays in [AiPBX](https://github.com/mahirgul/AiPBX) and keeps getting releases.

## Ideas under study

- **A small core, everything else a module:** SIP, queues, users, the panel, menus and chat as plugins on a minimal core.
- **MCP for AI agents:** MCP servers defined on the PBX, whose tools an AI agent can use (next to knowledge/RAG tools).
- **Stack choices decided by measurement,** not fashion: Asterisk or FreeSWITCH, MariaDB or PostgreSQL, a plain or a React front end.

Ideas as they come: [fikirler.md](fikirler.md).

## How decisions are made

Each big choice gets a short, time-boxed trial with the success measures written down first (call capacity, latency, install time), then a decision.

## License

MIT, like AiPBX. See [LICENSE](LICENSE).
