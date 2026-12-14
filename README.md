# paidiea

This monorepo uses [Moon](https://moonrepo.dev/) to run tasks across projects.
With [proto](https://moonrepo.dev/proto) installed, run `proto install` from the
repository root to install the version pinned in `.prototools`.

## Add a project

Create `apps/<name>/moon.yml` for an application or `packages/<name>/moon.yml`
for a shared package. Moon discovers each project by its `moon.yml` file.

Run `moon projects` to list projects and `moon tasks` to see their tasks.
For example, if `apps/web/moon.yml` defines a `build` task, run `moon run web:build`.
