# Example Prismatic repository structure

[![Deploy Custom Components](https://github.com/prismatic-io/example-project-structure/actions/workflows/components.yml/badge.svg)](https://github.com/prismatic-io/example-project-structure/actions/workflows/components.yml)
[![Deploy Code-Native Integrations](https://github.com/prismatic-io/example-project-structure/actions/workflows/integrations.yml/badge.svg)](https://github.com/prismatic-io/example-project-structure/actions/workflows/integrations.yml)
[![Deploy Low-Code Integrations](https://github.com/prismatic-io/example-project-structure/actions/workflows/low-code-integrations.yml/badge.svg)](https://github.com/prismatic-io/example-project-structure/actions/workflows/low-code-integrations.yml)

This repository is a recommended layout for the custom connectors, code-native integrations, and low-code integrations you build on [Prismatic](https://prismatic.io/docs/), with GitHub Actions workflows that deploy them to multiple regions.
Copy it as a starting point and adapt the workflows to your own CI/CD system.

For a walkthrough, [watch the webinar on project structure and CI/CD](https://vimeo.com/1129318603).

## Project structure

```text
.github/workflows/        Build and deploy on push to main
components/               Custom connectors
  acme/                   Wraps the API of "Acme", which stands in for your product
  todoist/                Wraps the Todoist API
integrations/             Code-native integrations
  slack/                  Sends incomplete Acme todo items to a Slack channel
  todoist/                Imports Todoist tasks into Acme
low-code-integrations/    Low-code integrations, exported as YAML
  hooli.yml               Syncs Acme todo items to Hooli
shared-libs/              TypeScript packages shared by connectors and integrations
  acme/                   Used by the Acme connector and both code-native integrations
  todoist/                Used by the Todoist connector and the Todoist integration
```

`components/*`, `integrations/*`, and `shared-libs/*` are [npm workspaces](https://docs.npmjs.com/cli/using-npm/workspaces), so one `npm install` at the root installs and links everything.
Connectors were formerly called components, and directory names and CLI commands still use that term.

## Get started

You need Node.js (this repo pins the version in [.tool-versions](./.tool-versions)) and the [Prism CLI](https://prismatic.io/docs/cli/), logged in to your Prismatic tenant.

```bash
git clone https://github.com/prismatic-io/example-project-structure.git
cd example-project-structure
npm install
```

Build and publish a connector:

```bash
cd components/todoist
npm run publish
```

Build and import a code-native integration. From the repository root:

```bash
cd integrations/todoist
cp .env.example .env   # then add your OAuth client ID and secret
npm run import
```

Set every variable listed in the integration's `.env.example`. The integration checks for them when it loads, so if one is missing the build still succeeds but the import fails.
The Acme connector's tests also need a key; see [components/acme/.env.example](./components/acme/.env.example).

## Shared libraries

Each shared library holds an API client, connection definition, and types.
For example, the [Todoist connector](./components/todoist) and the [Todoist integration](./integrations/todoist) both get their authentication and API requests from [shared-libs/todoist](./shared-libs/todoist).

A code-native integration can also call [existing connectors](https://prismatic.io/docs/integrations/code-native/existing-components/).
That works well for Prismatic's built-in connectors. For your own connectors, a shared library is often simpler:

- When you change a shared library, connectors and integrations pick up the change the next time you build them. You don't have to publish a connector first and then update each integration that references it.
- The code your integration calls is in the same repository, so you can read and trace it there.
- Connectors and integrations use the same API client and connection definition, so you don't maintain two copies.

The [Slack integration](./integrations/slack) shows both approaches: it reads from Acme through the shared library, and posts messages with the built-in Slack connector.
It references that connector through a [component manifest](https://prismatic.io/docs/integrations/code-native/component-manifests/), which is now deprecated. In new projects, install built-in connectors as [npm packages](https://prismatic.io/docs/integrations/code-native/existing-components/) where available.

## CI/CD workflows

All three workflows run on every push to `main` and deploy to two example regions, Australia and Canada.
The connector and code-native workflows skip packages that haven't changed.

| Workflow | What it deploys | What triggers a deploy | Action used |
| --- | --- | --- | --- |
| [components.yml](./.github/workflows/components.yml) | Each directory in `components/` | A change to the connector or the shared library with the same name | [component-publisher](https://github.com/prismatic-io/component-publisher) |
| [integrations.yml](./.github/workflows/integrations.yml) | Each directory in `integrations/` | A change to the integration, the shared library with the same name, or `shared-libs/acme` | [integration-publisher](https://github.com/prismatic-io/integration-publisher) |
| [low-code-integrations.yml](./.github/workflows/low-code-integrations.yml) | Each `.yml` file in `low-code-integrations/` | Any push to `main`, even if the file didn't change | [integration-publisher](https://github.com/prismatic-io/integration-publisher) |

The connector workflow runs `npm run test` before it builds.
If one of your connectors or integrations depends on a shared library with a different name, add that path to the workflow's `filters`, in both the build and publish jobs.

### Before the first deploy

- **Import each integration once by hand** in every region. The integration publisher updates an existing integration, so it needs that integration's ID, which is different in each region. Save each ID as an `INTEGRATION_ID_<NAME>` variable, described in the next section.
- **Export low-code integrations with the latest component versions**, using **Save to file with latest component versions** or `prism integrations:export --latest-components`. Version numbers differ between tenants: v5 of your connector in development may not be v5 in production.
- **Publish connectors before the integrations that use them.** The workflows run independently, so an integration can deploy before a connector it needs. For example, `hooli.yml` uses the Acme connector, which must already be in the tenant. See [ensuring your components are published first](https://prismatic.io/docs/api/github-actions/#ensuring-your-components-are-published-before-your-integrations).

### Environments, variables, and secrets

Create a [GitHub environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) for each region. This repository uses `australia` and `canada`, and each workflow lists those names in its publish job.

| Name | Type | Scope | Value |
| --- | --- | --- | --- |
| `PRISMATIC_URL` | Variable | Environment | The region's URL, such as `https://app.ap-southeast-2.prismatic.io` |
| `PRISM_REFRESH_TOKEN` | Secret | Environment | A [refresh token](https://prismatic.io/docs/api/ci-cd-system/) for that region |
| `INTEGRATION_ID_<NAME>` | Variable | Environment | The integration's ID in that region. `<NAME>` is the directory name, or the YAML file name without its extension, in uppercase, such as `INTEGRATION_ID_SLACK` |
| `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET`, `SLACK_SIGNING_SECRET` | Secret | Repository | Slack OAuth app credentials, used to build the Slack integration |
| `TODOIST_CLIENT_ID`, `TODOIST_CLIENT_SECRET` | Secret | Repository | Todoist OAuth app credentials, used to build the Todoist integration |
| `ACME_TEST_API_KEY` | Secret | Repository | API key for the Acme connector's tests |

## Documentation

- [GitHub Actions for Prismatic](https://prismatic.io/docs/api/github-actions/)
- [Custom connectors](https://prismatic.io/docs/custom-connectors/)
- [Code-native integrations](https://prismatic.io/docs/integrations/code-native/)
- [Low-code integration designer](https://prismatic.io/docs/integrations/low-code-integration-designer/)
- [Managing integrations in multiple regions](https://prismatic.io/docs/configure-prismatic/integrations-multiple-regions/)

## Related repositories

- [spectral](https://github.com/prismatic-io/spectral): the TypeScript SDK used by the connectors and code-native integrations here
- [agent-skills](https://github.com/prismatic-io/agent-skills): skills that help AI coding assistants build connectors and integrations. Install with `npx skills add prismatic-io/agent-skills`

## License

This repository is [MIT licensed](./LICENSE).
