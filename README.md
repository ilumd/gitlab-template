# The ilumd docs check for GitLab CI

`ilumd-docs.gitlab-ci.yml` adds two jobs to a GitLab pipeline:

- **`ilumd-docs:merge-request`** checks the docs a merge request changes, and warns when it changes code a doc's `covers` names without touching that doc. Findings show in the merge request's code quality widget and in the job log.
- **`ilumd-docs:scheduled`** checks the whole repository on a pipeline schedule (CI/CD > Schedules), in the job log and the pipeline's code quality report.

Only problems not in `.ilumd-docs/baseline.json` count. Both jobs warn and pass; set `ILUMD_DOCS_ARGS` to `--strict` to fail on new problems at `error`. A draft merge request, or one from a fork, isn't judged by the "code changed, doc not" rule.

## Use

Run `npx ilumd-docs init --ci gitlab`, or add the include by hand, pinned to a release tag and its sha256:

```yaml
include:
  - remote: "https://raw.githubusercontent.com/ilumd/gitlab-template/v0.1.0/ilumd-docs.gitlab-ci.yml"
    integrity: "sha256-<the release's digest>"
```

## Variables

| Variable               | Default            | What it does                                                 |
| ---------------------- | ------------------ | ------------------------------------------------------------ |
| `ILUMD_DOCS_VERSION`   | the pack's version | The `ilumd-docs` version the jobs run.                       |
| `ILUMD_DOCS_IMAGE`     | `node:22-bookworm` | The image the jobs run in. It needs Node and git.            |
| `ILUMD_DOCS_ARGS`      | empty              | More options for the check, such as `--strict`.              |
| `ILUMD_DOCS_SCHEDULED` | unset              | `false` on a pipeline schedule that shouldn't run the check. |

There is no weekly issue on GitLab yet: the scheduled job's findings are in its log and report.

## Licence

MIT. See [LICENSE](LICENSE).
