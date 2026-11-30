# fleet-reviewer

> [!IMPORTANT]
> **Deprecated: use [thurstack](https://github.com/Thurbeen/thurstack).** Its Fleet plugin
> serves the same `ReviewSource` and `Review` kinds, and its review Tasks run the thurstack
> review skill. This repository gets no new features. [Moving to thurstack](#moving-to-thurstack)
> lists the steps and the field changes.

A [Fleet](https://github.com/Thurbeen/fleet) plugin that finds the open pull and merge
requests of chosen repositories, or only those that request one user's review, and starts
one review Task per change, kept until the change merges or closes. A new push amends it.
Each review Task posts one summary and one
thread per finding, and records a confidence from 1 to 5. With the thurview template, it can
approve the head it reviewed at 5/5. It never merges. A generic brief is the default;
[thurview](https://github.com/Thurbeen/thurview)'s `pr-review` flow is an optional template.

**Status: deprecated in favour of thurstack.** The design is in [docs/](docs/README.md)
([Thurbeen/fleet#351](https://github.com/Thurbeen/fleet/issues/351)). It runs on the
Node.js already installed: no build, no package, no new binary.

## How it works

A person applies a `ReviewSource`: one forge host, an explicit list of repositories,
filters, the TaskConfig the reviews run with, post or report-only, optional approval at
5/5, and who dispatches. The plugin lists each repository's open changes, creates one
`Review` per included change, and one Task per change. The policy dispatches each Task, or
a person does. The plugin follows the Task to its result, amends it on each push, and
deletes it when the change merges or closes.

| Read | For |
| --- | --- |
| [Design overview](docs/README.md) | The flow, the rules and the scope. |
| [Kinds](docs/kinds.md) | `ReviewSource` and `Review`, with their JSON Schemas. |
| [State machine](docs/state-machine.md) | How a `Review` moves. |
| [Interface](docs/interface.md) | Every protocol call, rate limits and Unknown answers. |
| [Review Task](docs/review-task.md) | The Task, its brief, dispatch and new pushes. |
| [Configuration](docs/configuration.md) | Registration, identities and credentials. |
| [Fleet core](docs/fleet-core.md) | What Fleet would need to add. |
| [Open questions](docs/open-questions.md) | What is left to decide. |

## Registration

The plugin needs Fleet 3, which [thurbox](https://github.com/Thurbeen/thurbox) ships from
v3.0.0. Node.js 22.18 or later runs `src/plugin.ts` as is. Check out a pinned commit or
release tag on the manager:

```sh
git clone https://github.com/Thurbeen/fleet-reviewer /opt/fleet-plugins/fleet-reviewer
```

Register it in the manager's native config, with `program` set to the Node.js already
installed:

```toml
[plugins.fleet-reviewer]
program = "/usr/local/bin/node"
args = ["/opt/fleet-plugins/fleet-reviewer/src/plugin.ts"]
cwd = "/opt/fleet-plugins/fleet-reviewer"
tasks = "own"
envFrom = [{ name = "fleet-reviewer-tokens" }]
```

Then apply a source. This one reviews every open change of `OWNER/app` that requests the
review of `reviewer-login` with thurview, posts, and approves at 5/5:

```json
{
  "apiVersion": "fleet/v1alpha1",
  "kind": "ReviewSource",
  "metadata": {"name": "app"},
  "spec": {
    "forge": {"kind": "gitlab", "host": "gitlab.example.com", "tokenEnv": "REVIEWER_TOKEN_A"},
    "repositories": [{"project": "OWNER/app"}],
    "filters": {"requestedReviewer": "reviewer-login"},
    "review": {"taskConfig": "review-gitlab", "template": "thurview", "approveAt": 5},
    "dispatch": {"maxActive": 5}
  }
}
```

[Configuration](docs/configuration.md) explains each field, the credentials, and the
[permission to post](docs/configuration.md#permission-to-post) a review session needs.

## Moving to thurstack

thurstack's plugin serves kinds with the same names, so Fleet cannot run both. Move one
manager at a time:

1. Delete every fleet-reviewer `ReviewSource`. Each `Review` deletes its Task, then itself.

2. Wait until `fleet list review` is empty.

3. Remove the `[plugins.fleet-reviewer]` entry from the manager's config.

4. Check out thurstack and register its plugin, with Node.js 22.20 or later:

   ```sh
   git clone https://github.com/Thurbeen/thurstack /opt/fleet-plugins/thurstack
   ```

   ```toml
   [plugins.thurstack]
   program = "/usr/local/bin/node"
   args = ["/opt/fleet-plugins/thurstack/plugin/src/plugin.ts"]
   cwd = "/opt/fleet-plugins/thurstack"
   tasks = "own"
   envFrom = [{ name = "fleet-reviewer-tokens" }]
   ```

5. Apply each source again with the fields below.

| fleet-reviewer | thurstack |
| --- | --- |
| `forge.kind` | `forge.listing` |
| `forge.host`, `forge.apiUrl`, `forge.tokenEnv`, `forge.login` | the same |
| `repositories[]` | the same; `url` is required |
| `filters.drafts`, `filters.bots`, `filters.requestedReviewer` | the same |
| `filters.staleAfterDays` | the same; set `14` to keep this plugin's default |
| `filters.ownChanges`, `filters.deletedAuthors` | the same; set both to `false` to keep this plugin's default |
| `filters.excludeAuthors`, `filters.onlyAuthors` | `filters.authors.exclude`, `filters.authors.only` |
| `filters.requireLabels`, `filters.excludeLabels` | `filters.labels.require`, `filters.labels.exclude`; set `exclude: ["review:stop"]` to keep this plugin's default |
| `review.taskConfig` | `taskConfig` |
| `review.template` | dropped: every review Task runs the thurstack review skill |
| `review.output` | `review.post`: `post` is `true`, `report` is `false` |
| `review.approveAt`, `review.guidance` | the same |
| `dispatch.by` | the same |
| `dispatch.maxActive` | `capacity.maxActive`; set `5` to keep this plugin's default |
| `suspend`, `pollMs` | the same |

The source above becomes:

```json
{
  "apiVersion": "fleet/v1alpha1",
  "kind": "ReviewSource",
  "metadata": {"name": "app"},
  "spec": {
    "forge": {"listing": "gitlab", "host": "gitlab.example.com", "tokenEnv": "REVIEWER_TOKEN_A"},
    "repositories": [{"project": "OWNER/app", "url": "https://gitlab.example.com/OWNER/app"}],
    "filters": {"requestedReviewer": "reviewer-login", "ownChanges": false,
                "deletedAuthors": false, "staleAfterDays": 14,
                "labels": {"exclude": ["review:stop"]}},
    "taskConfig": "review-gitlab",
    "review": {"approveAt": 5},
    "capacity": {"maxActive": 5}
  }
}
```

thurstack keeps its own design where it differs:

- A filter decides only whether a change gets a `Review`. A label added later does not stop a
  running review; delete its Task to stop it.
- A `Review` retires as soon as its change merges or closes. `retention.reviewMs` is gone.
- The review Task runs the thurstack review skill. thurview, and its `pr-review` flow, is not used.
- The review Task records `verdict`, `confidence` and `findings`, not `head`, `summaryUrl` or
  `report`.
- `forge.maxCallsPerMinute` and `review.page` are not carried over.

thurstack's [ReviewSource page](https://github.com/Thurbeen/thurstack/blob/main/docs/plugin/review-source.md)
documents every field.

## Listing

The [Fleet plugins](https://thurbox.thurbeen.eu/fleet-plugins.html) page lists this
plugin. The page finds the repository by its `thurbox-fleet-plugins` topic. The page
reads [`fleet-plugin.toml`](fleet-plugin.toml) for the kinds, the required Fleet version
and the setup notes. Fleet does not read `fleet-plugin.toml`. A test checks that its
`kinds` match the kinds of the `manifest` call.

## Contributing

Read [AGENTS.md](AGENTS.md). `pnpm install`, then `pnpm check` runs the type-check, the
format check and the tests. Set `FLEET_BIN` to a `fleet` binary to run the end-to-end
tests too; CI runs them against a pinned Fleet release. Commits and pull request titles follow
[Conventional Commits](https://www.conventionalcommits.org/); pull requests are squash
merged.

## License

[MIT](LICENSE)
