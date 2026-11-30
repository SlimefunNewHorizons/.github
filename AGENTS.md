# AGENTS.md: working context for SlimefunNewHorizons

Read this before changing any repository in the organization. It applies to people and to AI agents.
A repository's own `AGENTS.md` adds to it; if the two disagree about production branches or the core, this file wins.

Last verified: 2026-11-30. Check the repository itself before relying on a detail that may have changed.

**This file is public.** Never add secrets, tokens, server or panel identifiers, internal addresses or player data.

## 1. Production is the 26.x line

Production runs Paper/Purpur 26.2 on Java 25. The 1.21.11 / Java 21 branches are the previous line.
Some READMEs and badges still present 1.21.11 as production. They are out of date.

| Repository | Role | Production branch | Other branch |
|---|---|---|---|
| [`Slimefun6`](https://github.com/SlimefunNewHorizons/Slimefun6) | Slimefun core (default) | `main` | none |
| [`Drakes-Suites`](https://github.com/SlimefunNewHorizons/Drakes-Suites) | StarSuites monorepo | `26.x` | `main`: 1.21.11 |
| [`DrakesPurpur`](https://github.com/SlimefunNewHorizons/DrakesPurpur) | Server engine | see its README | |
| `NetworksV6-drake` and other ported addons | Addons | `port-26x` | `main`: 1.21.11 |
| `MultiverseNets`, `MultiverseGambling` | Standalone plugins | `main` (only branch) | none |

Send work to the production branch first. Backport to 1.21.11 only when someone needs it there.
A fix merged only into a 1.21.11 branch does not reach the 26.x server.

## 2. Core: Slimefun6

`Slimefun6` replaces `Slimefun4-Drake` as the core for the suites and every 26.x addon.

- New core work goes to `Slimefun6` `main`. Do not add new work to `Slimefun4-Drake`.
- Coordinates: `com.github.drakescraft_labs:slimefun-core:11.0-Universal-26.x-SNAPSHOT`.
- It exposes the upstream packages `io.github.thebusybiscuit.slimefun4.*`.
- Addons built against the 1.21.11 Drake packages (`com.github.drakescraft_labs.slimefun4.*`, `dev.drake.dough`)
  need `Slimefun4-Drake` and do not load on the 26.x core. Port them; do not mix the two.

### Migration status

Update this list as each item lands.

- [x] Bring `Slimefun4-Drake` `port-26x` (up to `772c6dc`) into `Slimefun6` `main`
      ([Slimefun6#1](https://github.com/SlimefunNewHorizons/Slimefun6/pull/1)).
- [ ] Decide on Modrinth for `Slimefun6`: `modrinth-publish.yml` fails because it builds with JDK 21 and the core
      needs release 25. Nothing has been published. Fixing the JDK enables publishing, and the workflow lists game
      version `1.21.x`; review both first.
- [x] Publish `slimefun-core` 26.x built from `Slimefun6` to
      [`maven-repo`](https://github.com/SlimefunNewHorizons/maven-repo) and to the builds mirror: build 4 from
      `a5bf21f` (2026-11-30), mirror project `Slimefun6`, `dev` channel, not tested on a server. No workflow does this
      yet, so publish again by hand after core changes.
- [x] Point `Drakes-Suites` `26.x` at `slimefun-core`
      ([Drakes-Suites#4](https://github.com/SlimefunNewHorizons/Drakes-Suites/pull/4)). `DrakesTech` built after
      this change needs a core with the covariant `SlimefunItemStack.clone()`, which upstream `RC-37` lacks. Not tested
      on a server.
- [ ] Publish a `Slimefun6` release and make the organization CI use it
      (`compatibilidad.yml` and `detectar-core.py` still choose `Slimefun4-Drake` or `Slimefun4-Igdrassil`).

## 3. Drakes-Suites

Modules: `drakes-core` (shared base), `drakes-tech`, `drakes-magic`, `drakes-bio`, `drakes-combat`,
`drakes-generators`, `drakes-multiverse`, `drakes-utility`, `drakes-server`.

- `drakes-multiverse` can run next to the standalone `MultiverseNets`. When the standalone is installed,
  `/mvnets` runs the standalone command. The `/mvn` alias was removed.

## 4. Merging can publish

Read the repository's workflows, on the branch you target, before you push or merge.

| Trigger | What it publishes |
|---|---|
| `Drakes-Suites` `26.x`: changes in `pom.xml`, `drakes-*/src/**` or `drakes-*/pom.xml` | Every module in the publish matrix, to the builds mirror |
| Repositories with `publicar.yml` | GitHub Release and Modrinth, when code changes reach the line threshold or the commit message marks a hotfix |
| Repositories with `modrinth-publish.yml` (includes `Slimefun6` `main`) | Modrinth, under a similar threshold |
| Repositories that call `publish-blob.yml` | Builds mirror, and Blob Builds when enabled |
| `release.yml` in the Slimefun cores | GitHub Release, only on a `v*` tag or a manual run |

- Publishing needs a maintainer's approval.
- The [builds mirror](https://pack.drakescraft.cl/builds/) rejects jars that contain the 1.21.11 Drake Slimefun
  packages or class files newer than Java 25.
- Reusable workflows live in this repository; see [docs/CI_ORG.md](docs/CI_ORG.md). Changing one changes every caller.
- Never silence a failure by removing tests. Skipping CI (`.github/ci-skip`) is for repositories that are out of use,
  with the reason written in the repository.

## 5. Branches

- Each repository keeps `main` and at most **one** permanent auxiliary branch: `port-26x`, `26.x` (Drakes-Suites)
  or `dev`.
- Do not create branches per ticket or per agent. If a pull request needs a temporary branch, merge it and delete it
  the same day.
- Before deleting a branch with commits of its own, archive it (`git bundle`) and note what it contained.
- Merge (if it builds) or close Dependabot pull requests the same day.
- Pull with `--ff-only`. Never force-push `main` or a production branch.
- Do not archive repositories unless a maintainer asks; mark retired ones as legacy in their README.

## 6. Language and commits

- GitHub content (code comments, documentation, commits, issues, pull requests, release notes) is written in English.
  Explicit translations such as `README_ES.md` are the exception.
- Everything players see (menus, item names and lore, messages) is in English. Do not rename existing commands.
- Use Conventional Commits.
- No AI `Co-Authored-By` trailers or generated-by footers; the security workflow checks new commits for trailers.
- Disclose AI assistance in the pull request description, with the tools used and what was verified.

## 7. Verification

- Attach evidence that the build and tests ran (`mvn -B -ntp verify`, or the command the repository's CI uses),
  with the JDK of the target branch.
- A green build does not prove a plugin works on a server. Say what was not tested.
- On some Windows machines, Slimefun tests fail with `Unable to establish loopback connection`. Run them with
  `-Djdk.net.unixdomain.tmpdir=<short folder>`.
- Do not invent Bukkit, Paper, Purpur or Slimefun APIs, add empty scaffolding, or rewrite working code without a
  measured reason. Such pull requests are closed.
- The author of a pull request is responsible for all of its code, whatever tool produced it.

## 8. Production and player data

- No deploys, restarts or changes on the live server without explicit authorization from a maintainer.
- Never lose player data: block storage, inventories, vaults, economy or islands. Do not change persistent data keys
  without a backward-compatible migration.
- If in doubt about a data migration, back up first and keep the change reversible.

## 9. Attribution and conduct

- Keep the credits block (`<!-- credits:start -->`) at the top of each README, `docs/UPSTREAM_ATTRIBUTION.md` with the
  original authors linked, and the upstream license unchanged. Never invent authors; write "in verification".
- The Multiverse plugins are authored by [Chagui68](https://github.com/Chagui68).
- See [CREDITS.md](CREDITS.md), [RIGHTS_AND_ATTRIBUTION.md](RIGHTS_AND_ATTRIBUTION.md) and
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
