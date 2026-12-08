# dev-setup-porter

Installs a Porter CLI **dev build** from [`porter-dev/dev-releases`](https://github.com/porter-dev/dev-releases) and puts `porter` and `docker-credential-porter` on `PATH`. For the released CLI, use [`porter-dev/setup-porter`](https://github.com/porter-dev/setup-porter) instead.

Dev builds are published with `task release-porter-cli-dev` in `porter-dev/code`. Only Linux runners (`X64`, `ARM64`) are supported, and the [GitHub CLI](https://cli.github.com/) (`gh`) must be on `PATH`. GitHub-hosted runners include it; if the job runs in a `container:` or on a self-hosted runner, make sure the image has `gh`.

## Usage

```yaml
- name: Setup porter
  uses: porter-dev/dev-setup-porter@v1.1.0
  with:
    version: octocat-abc1234
    token: ${{ secrets.PORTER_DEV_RELEASES_TOKEN }}
```

To go back to the released CLI, replace the step with `porter-dev/setup-porter@v0.2.0`.

## Inputs

| Input     | Required | Description |
|-----------|----------|-------------|
| `version` | yes      | Tag of a release in `porter-dev/dev-releases`. There is no default and no fallback to the released CLI. |
| `token`   | yes      | Token with read access to `porter-dev/dev-releases`. Prefer a GitHub App token or a fine-grained token scoped to that repo only. |

## Access

This repo is public so workflows outside the `porter-dev` org can use it. The action is useless without the token: access to dev builds is controlled by who holds `PORTER_DEV_RELEASES_TOKEN`. Anyone with write access to a repo that stores the token can read it, so only add it to repos we trust.

## Upgrading from v1.0.0

`v1.1.0` also installs `docker-credential-porter`, and fails if the release does not include it. Publish older dev builds again with `task release-porter-cli-dev`, or stay on `v1.0.0` for them.

## Upgrading from v0.1.0

`v1.0.0` is a breaking change: it downloads from `porter-dev/dev-releases` (not `porter-dev/code`), uses `porter_<version>_linux_<arch>` asset names, and requires `version`.
