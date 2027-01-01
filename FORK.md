# Fork notes

`jmclaren7/diviops` is a fork of DiviOps that tracks upstream and adds a small set of changes. The DiviOps Agent's module schema tools also discover third-party Divi 5 add-on modules (Divi Supreme, Divi Torque, Squad Modules and others). The Claude plugin ships its own MCP server build, so it runs the fork's server code instead of the npm release. The fork also has its own identity: the marketplace is `jcs-diviops`, both WordPress plugins set `Update URI: false`, and the URLs point at the fork. That way it installs alongside upstream and WordPress.org releases can't overwrite it. The WordPress plugin zips are published as GitHub releases instead of being committed. Everything else follows upstream.

## Upstream

- URL: https://github.com/oaris-dev/diviops
- Tracked branch: `main`
- Last rebase: 2027-01-01, onto `bc59bb7db440ad9b33428015c54d074ae46cb45b` ("v1.5.115 release candidate")
- Update method: the fork's commits are rebased onto upstream `main`. Before each rebase the old `main` is pushed to `rebase-backup-YYYY-MM-DD`; only the 2 newest dated backups are kept. The undated `rebase-backup` branch is an older backup (fork tip before the 2026-11-11 rebase).

## Active changes

1. **Add-on module discovery in schema tools** (adapted 2026-11-11; kept 2026-11-27, 2026-12-04, 2026-12-11, 2026-12-18, 2027-01-01)
   - Why: without it, agents couldn't see modules that add-ons register under their own block namespaces, or get their schemas.
   - What: `schema_list_modules` tags every module with `source` (`divi` | `addon`) and `namespace`. A module counts if upstream's `is_supported_divi_module()` accepts it (core, or registered through Divi's own extension registration). It also counts if its namespace is on the allowlist (extend it with `DIVIOPS_AGENT_MODULE_NAMESPACES` or the `diviops_agent_module_namespaces` filter), or if it declares a Divi 5 module category (turn that off with `diviops_agent_detect_modules_by_category`). `core/*` blocks never count. `schema_get_module` resolves bare add-on names and returns `conflict` with candidates when a name is ambiguous. `validate_blocks` warns about add-on blocks whose plugin isn't active. `dump_all` stays core-only. The builder skill tells agents to treat add-on modules as equal candidates.
   - Files: `plugins/diviops-agent/includes/trait-module-schema.php`, `plugins/diviops-agent/includes/trait-validate.php`, `plugins/diviops-agent/README.md`, `plugins/diviops-agent/changelog.txt`, `skills/diviops-divi-5/SKILL.md`, `skills/diviops-divi-5/references/tools.md`
2. **Fork packaging for the Agent**
   - Why: a WordPress.org release must not replace the fork build.
   - What: version `1.5.64.1` (upstream version + `.1`), `Update URI: false`, a fork note in the description, and a fork changelog entry.
   - Files: `plugins/diviops-agent/diviops-agent.php`, `plugins/diviops-agent/readme.txt`, `plugins/diviops-agent/changelog.txt`
   - Bumping this version publishes a release (change 6).
3. **schema_get_module description for bare add-on names**
   - Why: tells agents what the fork's plugin accepts (see change 1).
   - Files: `diviops-server/src/index.ts`
4. **MCP server shipped inside the Claude plugin**
   - Why: installing the fork's plugin should run the fork's server code.
   - What: `plugin.json` declares a `diviops` MCP server that runs `diviops-server/bundle/diviops-mcp.mjs`. Rebuild that file with `npm run bundle` (esbuild). Also adds a README note and `.gitignore`.
   - Files: `.claude-plugin/plugin.json`, `README.md`, `diviops-server/package.json`, `diviops-server/.gitignore`, `diviops-server/bundle/diviops-mcp.mjs` (generated)
5. **Fork identity at runtime**
   - Why: if upstream's `diviops` marketplace was added earlier, adding the fork under the same name fails, and the Visuals plugin needs the same update protection as the Agent.
   - What: marketplace renamed to `jcs-diviops` (owner jmclaren7). Claude plugin version `1.4.41`, kept ahead of upstream's `1.4.40`. DiviOps Visuals (design library) is `1.0.0-beta.26.1` with `Update URI: false`. Plugin URI, plugin.json and package.json URLs point at the fork. `meta_wp_cli`'s WP_PATH hint no longer points users at the npm release.
   - Files: `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `README.md`, `diviops-server/package.json`, `diviops-server/src/index.ts`, `plugins/diviops-agent/diviops-agent.php`, `plugins/diviops-design-library/diviops-design-library.php`
6. **Plugin zips published as releases, not committed**
   - Why: committed zips go stale whenever the plugin sources change, and upstream rewrites them every release, so they conflicted on every rebase. The fork never used its copies of upstream's desktop skill zips (README and SETUP link to upstream's), and `diviops-divi-5-desktop.zip` lacked the fork's add-on section anyway.
   - What: all four root zips are deleted, and `/*.zip` and `/dist/` are ignored. On every push to `main`, `.github/workflows/release-plugins.yml` runs `.github/scripts/build-plugin-zips.sh`. If no release exists yet for the tag `agent-v<Agent version>_visuals-v<Visuals version>`, it publishes one marked latest, with `diviops-agent.zip`, `diviops-design-library.zip`, `SHA256SUMS` and the newest Agent changelog entry. Bumping either plugin's version makes a new release; any other push does nothing. The build fails if either plugin's header version doesn't match its class `VERSION` constant, or the Agent's doesn't match `Stable tag` in `readme.txt`. Pull requests only build the zips and attach them to the run. README and SETUP install links point at `releases/latest/download/<zip>`. Desktop skill zips aren't built, so Desktop chat users get upstream's skill without the add-on section.
   - Files: `.github/workflows/release-plugins.yml`, `.github/scripts/build-plugin-zips.sh`, `.gitignore`, `README.md`, `SETUP.md`; deleted `diviops-agent.zip`, `diviops-design-library.zip`, `diviops-desktop.zip`, `diviops-divi-5-desktop.zip`

The generated file `diviops-server/bundle/diviops-mcp.mjs` is never hand-merged. Rebuild it after each rebase with `npm ci && npm run bundle` in `diviops-server/`. Upstream updates the root zips in most releases, so a rebase usually stops on them as modify/delete conflicts; resolve each with `git rm <zip>`. To release, bump a plugin version and push to `main`. To build the zips locally, run `.github/scripts/build-plugin-zips.sh` (output goes to `dist/`).

## Superseded changes

- **Literal namespace slash in `schemaModuleRoute()`** (fork `d2b4a6c`): upstream now keeps the slash literal and validates the name in `diviops-server/src/schema-route.ts`. It arrived in upstream `11c7d87` ("Sync from dev repo: ec330d9"), the same commit that added `is_supported_divi_module()`. The fork's tool-description part survives as change 3.
- **Upstream sync squash** (fork `965c104`, squash of upstream `9abb9be`): the upstream part is now in upstream history. Its fork-only content (version bumps, changelog header, rebuilt artifacts) is folded into changes 2, 4 and 5.

## Undocumented changes

2027-01-01 rebase: the fork's diff from the merge-base (`b4c89ef`) was checked against this file. Every change is listed above; none were undocumented. Upstream pulled in 4 commits (v1.5.112–v1.5.115; Agent 1.5.61–1.5.64, MCP server 1.5.86–1.5.89). Conflicts were limited to version numbers (Agent changelog/header/readme, `plugin.json`), the README install paragraph (upstream's new text kept, with the fork's release link), and upstream's updated root zips (deleted per change 6). The Agent moved to `1.5.64.1` and the Claude plugin to `1.4.41`, so this push publishes a new release. Nothing was superseded. For review: the Agent's Overview page now has a copyable setup prompt that tells agents to use the npm package `@diviops/mcp-server`, not the fork's bundled server (change 4). It was left as upstream wrote it.

2026-12-18 rebase: the fork's diff from the merge-base (`7eb9bb5`) was checked against this file. Every change is listed above; none were undocumented. Upstream pulled in 4 commits (v1.5.108–v1.5.111; Agent 1.5.58–1.5.60). Conflicts were limited to version numbers (Agent changelog/header/readme, `plugin.json`) and upstream's updated root zips (deleted per change 6). The Agent moved to `1.5.60.1` and the Claude plugin to `1.4.37`, so this push publishes a new release. Nothing was superseded.

2026-12-11 rebase: the fork's diff from the merge-base (`8fe054b`) was checked against this file. Every change is listed above; none were undocumented. Upstream pulled in 4 commits (v1.5.104–v1.5.107). Conflicts were limited to version numbers (Agent changelog/header/readme, `plugin.json`), upstream's new Agent plugin description (the fork note and fork Plugin URI were re-applied on top of it), and upstream's updated root zips (deleted per change 6). Upstream's rewrite of `trait-validate.php` merged cleanly with the fork's add-on warning.

2026-12-04 rebase: the fork's diff from the merge-base (`ff42c4b`) was checked against this file. Every change is listed above; none were undocumented. Conflicts were limited to version numbers (Agent changelog/header/readme, `plugin.json`) and upstream's updated root zips (deleted per change 6).

2026-11-27 rebase: the fork's diff from the merge-base (`407a9b0`) was checked against this file. Every change is listed above; none were undocumented.

2026-11-11 rebase: no FORK.md existed then, so it was reconstructed from the commits since the merge-base (`e1a4d59`). No fork changes were found beyond the ones listed above.
