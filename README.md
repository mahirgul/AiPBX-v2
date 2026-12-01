# AiPBX v2

Early design and exploration for the next generation of [AiPBX](https://github.com/mahirgul/AiPBX).

**Status: nothing is decided or built yet.** This repository is for planning only. The production system stays in [AiPBX](https://github.com/mahirgul/AiPBX) and keeps getting releases.

## Ideas under study

- **A small core, everything else a module:** SIP, queues, users, the panel, menus and chat as plugins on a minimal core.
- **MCP client for AI agents:** connect the PBX voice agent to configured external MCP servers for tools such as retrieval. The AiPBX v1 PBX MCP server already exposes selected PBX tools to external assistants.
- **Stack choices decided by measurement,** not fashion: Asterisk or FreeSWITCH, MariaDB or PostgreSQL, a plain or a React front end.

See the [roadmap](ROADMAP.md) for the research process and [ideas](IDEAS.md) for the proposals.

## How decisions are made

Each big choice gets a short, time-boxed trial with the success measures written down first (call capacity, latency, install time), then a decision.

## License

MIT, like AiPBX. See [LICENSE](LICENSE).
