## Matara

Matara is a system for handing work to AI agents and keeping track of it. You describe a job as a Work Order, and Matara runs it on a Floor: a set of Stations where agent sessions do the work and report what they did. It is for developers and small teams who want agent work to be recorded, budgeted and reviewable.

- Create Work Orders with a request, input files and a budget.
- Organize work on Floors made of Stations, with Station Workers doing the tasks.
- Follow each Work Order's history as it happens, over Server-Sent Events or a WebSocket.
- Drive everything through a REST API (an MCP server is planned) or the `matara` command line. There is no web app.
- Run on your own machine with Docker.

**Start with [Matara Community Edition](https://github.com/arig-si/matara-ce)**, the development environment for the Matara components and the place to begin.

Status: early preview. Questions and ideas are welcome in [Discussions](https://github.com/arig-si/matara-ce/discussions).

Matara is built by Engineering Freedom Ltd. Apache-2.0.
