# mise-setup

Provision a repo's dev tools with [mise](https://mise.jdx.dev) so later steps in
the job can call them directly. It is a thin composite wrapper around
[`jdx/mise-action`](https://github.com/jdx/mise-action) that adds the two pieces
every caller otherwise repeats: an `actions/cache` entry over the mise install
dirs, and a `mise prune` pass afterwards.

Tool versions come from the project's own mise config (`mise.toml`,
`.mise.toml`, `.tool-versions`), so there is nothing to keep in sync between the
workflow and that config.

Installs land in a per-repository directory. The default for `jdx/mise-action`
is the runner-wide `~/.local/share/mise`, which causes problems on a self-hosted
runner: every repo's tool versions pile up in one tree that nothing ever fully
cleans, and `mise prune` runs against whatever tree it is pointed at, so one
repo's housekeeping can remove versions another repo installed. A per-repository
directory gives each repo its own set and limits what `mise prune` can reach to
that set.

## Requirements

- `actions/checkout@v7` before this step, so mise can see the project config.
- A mise config in the checked-out repo.
- Nothing preinstalled on the runner: `jdx/mise-action` installs mise itself.

## Inputs

| Input        | Required | Default | Description                                                             |
| ------------ | -------- | ------- | ----------------------------------------------------------------------- |
| `global`     | no       | `false` | Install into the runner-wide mise dirs instead of a per-repository dir. |
| `cache`      | no       | `false` | Cache the install dirs. `false` installs fresh into a throwaway dir.    |
| `version`    | no       | pinned  | mise version to install. Renovate keeps the default current.            |
| `task-state` | no       | `true`  | Cache mise task freshness state so unchanged tasks skip.                |

Where things land:

| `cache` | `global` | Data dir                       | Cache dir                       |
| ------- | -------- | ------------------------------ | ------------------------------- |
| `true`  | `false`  | `$RUNNER_WORKSPACE/.mise/data` | `$RUNNER_WORKSPACE/.mise/cache` |
| `true`  | `true`   | `~/.local/share/mise`          | `~/.cache/mise`                 |
| `false` | any      | `$RUNNER_TEMP/mise/data`       | `$RUNNER_TEMP/mise/cache`       |

`$RUNNER_WORKSPACE` is the runner's per-repository work dir, one level above the
checkout, so nothing lands in the git tree and no `.gitignore` entry is needed.
The paths are exported as `MISE_DATA_DIR`, `MISE_CACHE_DIR` and `MISE_STATE_DIR`
through `GITHUB_ENV`. This makes every later `mise` call in the job agree with
what was cached.

Use `global: true` only when the goal is to share one set of tool versions
across every repo on the runner, for example a runner dedicated to a single
project family, where per-repository isolation isn't worth the extra downloads
it causes.

With `cache: false` the `actions/cache` step is skipped and `$RUNNER_TEMP/mise`
is wiped before install, so the job reuses nothing from the cache or from
earlier jobs on the runner and every tool downloads fresh. It overrides
`global`: the shared runner-wide tree is left untouched.

## Outputs

None. The effect is on the job: mise-managed tools are available to the steps
that follow.

## Usage

```yaml
jobs:
  build:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v7

      - uses: DataLabHell/ci-actions/mise-setup@mise-setup-vX.Y.Z

      - name: Run a project task
        shell: bash
        run: mise run build
```

To install every tool fresh with no cache:

```yaml
- uses: DataLabHell/ci-actions/mise-setup@mise-setup-vX.Y.Z
  with:
    cache: "false"
```

To share one tool tree across every repo on the runner instead:

```yaml
- uses: DataLabHell/ci-actions/mise-setup@mise-setup-vX.Y.Z
  with:
    global: "true"
```

## Notes

- Caching is handled here rather than by mise-action. The wrapped action runs
  with `cache: false` and `actions/cache` covers `<data-dir>/installs`,
  `<data-dir>/plugins` and the cache dir instead, wherever the `global` input
  put them. Background:
  [jdx/mise-action#537](https://github.com/jdx/mise-action/issues/537).
- The cache key is `mise-<repo>-<os>-<config-hash>`. The hash covers
  `mise.lock`, `mise*.toml`, `.mise*.toml` and `.tool-versions`. GitHub only
  saves an entry when the key is new, so hashing the config lets an added tool
  reach the cache: edit the config, get a new key, and the updated tool set is
  written back. A `restore-keys` prefix of `mise-<repo>-<os>-` seeds that new
  key from the most recent previous entry, so a one-tool change installs one
  tool instead of all of them.
- `task-state` caches `<state-dir>/task-sources`, so a task whose `sources` are
  unchanged since its last green run skips on a fresh checkout. It applies only
  when the project sets `task.source_freshness_hash_contents = true` (mise
  2026.7.15 or later); otherwise the step logs a notice and every task runs.
  Under mtime freshness, restored state would skip a commit created before the
  last green run but pushed after it. The key is
  `mise-tasks-<repo>-<os>-<arch>-<job>-<run_id>-<attempt>`, restored by the
  `mise-tasks-<repo>-<os>-<arch>-<job>-` prefix: the newest entry the ref can
  see. mise keys the state by checkout path, so the path must be stable, which
  the default `$GITHUB_WORKSPACE` is. It also caches file hashes by size and
  mtime, so don't put sources in place with preserved mtimes (`cp -p`,
  `rsync -a`) before running tasks.
- `version` defaults to a pinned mise release, bumped by Renovate in this repo,
  so callers pick up a new mise with the next `mise-setup` release. Renovate's
  release-age delay keeps the pin clear of releases whose assets are not
  published yet. The release age of tools in the caller's config is mise's own
  `minimum_release_age` setting.
- A `mise.lock` written by a newer mise than the default can use a lockfile
  format the default cannot read. Tools then fail as not in the lockfile. Set
  `version` to at least the mise that wrote the lock until a `mise-setup`
  release ships it.
- `experimental: true` is passed to mise-action because mise needs it for
  features the org's projects use.
- Pruning keeps the cache small: `mise prune -y` drops versions the config no
  longer references, which matters because the cached install dirs are otherwise
  append-only. With the default per-repository dir it can only touch this repo's
  installs; under `global: true` it operates on the shared tree.
- Both wrapped actions are pinned to a commit SHA, so a moved upstream tag
  cannot change what runs here.
