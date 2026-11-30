## Matara

Matara is a system for handing work to AI agents and keeping track of it. You describe a job as a Work Order, and Matara runs it on a Floor: a set of Stations where agent sessions do the work and report what they did. It is for individuals and small teams who want agent work to be consistent, budgeted and reviewable.

- Create Work Orders with a request, input files and a budget.
- Organize work on Floors made of Stations, with Station Workers doing the tasks.
- Follow assignments, questions, spending and results on screens in the browser.
- Drive everything through a REST API at `/rest/v1` or the `matara` command line.
- Run on your own machine with Docker.

### Install and use Matara

You need Docker and the `matara` command. The command downloads and runs everything else.

```sh
curl -fsSL https://raw.githubusercontent.com/arig-si/matara-cli/main/install.sh | sh
matara docker up
```

Then follow the **[quickstart](https://arig-si.github.io/getting-started/quickstart/)** to run your first Work Order on an example Floor. The guides are on the **[Matara website](https://arig-si.github.io)**.

### Integrate with Matara

- **REST API**: every Matara serves its OpenAPI document at `/rest/v1/openapi.json`. See [REST API](https://arig-si.github.io/integrate/rest-api/).
- **Command line**: the [`matara` command](https://arig-si.github.io/integrate/command-line/) works against a local Matara or any Matara you have a token for. Scripts and agents can use it too.

### Develop Matara

[Matara Community Edition](https://github.com/arig-si/matara-ce) is the development environment for Matara's open components, with the list of components and how to contribute. Pull requests are welcome, with a DCO sign-off.

Status: early preview. Questions and ideas are welcome in [Discussions](https://github.com/arig-si/matara-ce/discussions).

Matara is built by Engineering Freedom Ltd. Apache-2.0.
