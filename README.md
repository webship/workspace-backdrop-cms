# @webship.co/workspace-backdrop-cms

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship.co/workspace-backdrop-cms) · [GitHub](https://github.com/webship/workspace-backdrop-cms) · [Issues](https://github.com/webship/workspace-backdrop-cms/issues) · [Releases](https://github.com/webship/workspace-backdrop-cms/releases) · [Docs](https://webship.co/docs/webship-workspace/1.0.x/plugins/backdrop-cms) · [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x)
<!-- links:end -->

Backdrop CMS for the [Webship Workspace](https://github.com/webship/workspace) dashboard: a builder
that makes a real Backdrop CMS site in a container, a Bee tool for the sites it built (Bee is the command line tool of Backdrop CMS), the default
accounts, the [Backdrop CMS step pack](https://github.com/webship/backdrop-cms-steps) wired into the
workspace's testing setup, and its AI items — two agents, a skill, a command and a prompt —
each listed in the workspace folder of its kind.

The workspace is container-based (DDEV by default): a Backdrop CMS project is a row like any other, so
the row menus the core draws (start, stop, launch, backup, clone, remove, tests) work on it unchanged.

It is made from the reference platform plugin,
[`@webship.co/workspace-wordpress`](https://github.com/webship/workspace-wordpress).

## Install

```bash
cd ~/workspace
bash core/scripts/plugins.sh --require @webship.co/workspace-backdrop-cms   # npm install into the dashboard
bash core/scripts/plugins.sh --activate backdrop-cms                            # plugins.backdrop-cms in settings.yml
bash core/scripts/plugins.sh --install backdrop-cms                             # commands, functions, args, AI items
bash core/scripts/plugins.sh --configure backdrop-cms                           # nothing to configure: it has no settings file
```

Or the same steps with the core's command line, from the workspace: `webship-workspace plugin require backdrop-cms --with-needs`, then `plugin activate`, `plugin install` (and `plugin configure`) with the same name.

The same four steps are buttons on the dashboard's **Settings → Plugins** page. `--install` is
idempotent. `--uninstall` removes what it placed; an AI item you edited stays.

Everything the plugin carries lands in the folder it belongs to, when that folder is an active
workspace folder:

| What | Lands in |
| --- | --- |
| `cmd-backdrop-cms-project.sh`, `cmd-tools-backdrop-cms-cli.sh` | every active sites folder: `dev/`, `test/`, `sandboxes/`, `demos/` |
| The agents `backdrop-cms-site-builder`, `backdrop-cms-tester` | `ai-agents/` |
| The skill `backdrop-cms-scenarios` | `ai-skills/` |
| The command `/backdrop-cms-test` | `ai-commands/` |
| The prompt `backdrop-cms-build-and-test` | `ai-prompts/` |

There they are listed like any other item of the folder, and installed into Claude Code from there.

It needs a Webship Workspace 1.0.7 or later.

## What it needs

A workspace starts empty, so the manifest says what else this plugin needs (`needs`):

- one sites folder, for the builder and the tool: `dev`, `test`, `sandboxes`, `demos` (`dev` is the one added when none is there). The folder also carries `cmd-tools-testing.sh` and the Users tools this plugin's hooks answer to.
- `ai-agents`, `ai-skills`, `ai-commands` and `ai-prompts`: the AI folders its agents, its skill, its command and its prompt are placed in.

`--require` says so, `--activate` and `--install` stop until the workspace has them, and `--with-needs` adds what is missing first:

```bash
bash core/scripts/plugins.sh --activate backdrop-cms --with-needs   # dev and the four AI folders are required, activated and installed first
bash core/scripts/plugins.sh --install backdrop-cms
```

Everything the builder runs for a site runs in the site's own container, through the container tool the workspace already needs; the plugin asks for no command of its own on the machine.

A workspace that knows none of this (Webship Workspace 1.0.8 and older) ignores the keys: add a sites folder and the AI folders yourself, then `--install backdrop-cms` again. A kind whose folder is not there is skipped, and the install says so.

## What the package holds

| Path | What it is |
| --- | --- |
| `commands/cmd-backdrop-cms-project.sh` | The builder, in the Build list as **Backdrop CMS (latest 1.x)**, installed into every sites folder |
| `commands/cmd-tools-backdrop-cms-cli.sh` | Bee for one project: what the site is, a command, updates, caches, cron, the default accounts |
| `scripts/functions/fun-backdrop-cms.sh` | The bash functions behind both, sourced by bootstrap once installed; the names the core's tools look for (`set_backdrop_users`, `add_backdrop_users`, `cancel_backdrop_users`, `testing_configure_backdrop`, named after the DDEV project type `backdrop`) |
| `scripts/args/arg-backdrop-cms.sh`, `arg-backdrop-cms-cli.sh` | Their argparse; the Build form draws the builder's flags from the first |
| `testing/site.feature` | The first feature a Backdrop CMS project gets when testing is set up |
| `ai/agents/backdrop-cms-site-builder.md` | The agent that builds and maintains Backdrop CMS sites with these commands |
| `ai/agents/backdrop-cms-tester.md` | The agent that writes and runs scenarios with the Backdrop CMS step pack |
| `ai/skills/backdrop-cms-scenarios/` | The skill: the step pack's phrases by area, the traps found on a real site, three example features |
| `ai/commands/backdrop-cms-test.md` | The slash command `/backdrop-cms-test <site>`: set up, match every step, run, report |
| `ai/prompts/backdrop-cms-build-and-test.md` | The prompt: a whole launch command for a new session |
| `docs/plugin-items-pattern.md` | How a plugin carries its own commands and AI items, and how to prove it |
| `src/index.ts` | `register(api)`: what the assistant is told about Backdrop CMS here |
| `features/backdrop-cms.feature` | Scenarios for the dashboard's own browser suite |
| `features/backdrop-cms-runtimes.feature` | The row, the test users and two pages of a site built on Docker Compose and on Kubernetes |

The `workspacePlugin` block in `package.json` is the manifest the installer reads.

## Users and roles

The accounts the plugin makes on a site, the ones a scenario signs in as, each with a real role of Backdrop CMS (the build makes them with its own tools).

| User | Role in Backdrop CMS | What they can do |
| --- | --- | --- |
| `administrator` | administrator | Everything |
| `editor` | editor | Creates and edits content |
| `member` | (authenticated) | Own account only |

Roles as Backdrop CMS documents them: https://docs.backdropcms.org/documentation/users-roles-and-permissions

## The commands

Run them from a sites folder. `--help` is safe on both.

### Build a site

```bash
cd ~/workspace/dev
bash cmd-backdrop-cms-project.sh mysite --install --add-users
```

| Flag | What it does |
| --- | --- |
| `--version <x>` | The release to download: `latest` (the default: the current stable release), or a number such as `1.32.0` |
| `--install` | Install the site, with the workspace account as its administrator |
| `--add-users` | With `--install`: add the default accounts, one per role |
| `--profile <name>` | The install profile: `standard` (the default) or `minimal` |
| `--php-version <x>` | The PHP of the project container (`8.3`) |
| `--runtime <name>` | The container runtime to build on: `ddev` (the default), `docker`, `kubernetes`, `podman`, `lando` or `docksal`. See [Runtimes](#runtimes) |
| `--launch` | Open the site when it is ready |

On DDEV the site answers at `https://mysite.ddev.site`; log in at `/user/login`. The build runs
`ddev config --project-type=backdrop` with the Node.js of the workspace (24), adds Bee to the
container with its add-on (`backdrop-ops/ddev-backdrop-bee`), downloads the release with Bee and
installs the site with `bee site-install`. The container tool writes `settings.ddev.php` for the
database, and the installer is given the same container values (`db` / `db` / `db`): nothing
personal is written. Cron runs once at the end, so the search has an index. A project of the same
name is deleted first.

Bee asks for the current release with a question that has an hourly limit for an address. When it
is refused, the build fetches the package of the latest release instead and goes on.

### Runtimes

```bash
bash cmd-backdrop-cms-project.sh mysite --install --add-users                        # DDEV, the default
bash cmd-backdrop-cms-project.sh mysite --install --add-users --runtime docker       # Docker Compose
bash cmd-backdrop-cms-project.sh mysite --install --add-users --runtime kubernetes   # a Kubernetes cluster
bash cmd-backdrop-cms-project.sh mysite --install --add-users --runtime lando        # Lando
bash cmd-backdrop-cms-project.sh mysite --install --add-users --runtime docksal      # Docksal
```

Without `--runtime` a build takes `container.runtime` of the workspace's `settings.yml`, then DDEV.
It needs a Webship Workspace with the container runtimes
([webship/workspace#694](https://github.com/webship/workspace/issues/694)); on an older one the
builder refuses `--runtime` and builds on DDEV only. Lando and Docksal need a Workspace whose runtime
layer has them ([webship/workspace#729](https://github.com/webship/workspace/issues/729),
[#730](https://github.com/webship/workspace/issues/730)), and Lando one whose Landofile gives the
site an empty `BACKDROP_SETTINGS`
([webship/workspace#801](https://github.com/webship/workspace/issues/801)): Lando's Apache passes
that variable to every site, and Backdrop stops on every page when it is not valid JSON.

| | DDEV | Docker Compose | Kubernetes | Podman | Lando | Docksal |
| --- | --- | --- | --- | --- | --- | --- |
| Build with `--install --add-users` | Yes | Yes | Yes | Not yet run | Yes | Yes |
| The pages, and a login as the workspace account and the default accounts | Yes | Yes | Yes | Not yet run | Yes | Yes |
| `cmd-tools-backdrop-cms-cli.sh` (Bee): status, `--run`, the accounts | Yes | Yes | Yes | Not yet run | Yes | Yes |
| Test users, added and cancelled | Yes | Yes | Yes | Not yet run | Yes | Yes |
| Mail caught by Mailpit (the site's password reset) | Yes | Yes | Yes | Not yet run | Yes | Yes |
| The testing setup and the first feature | Yes | Yes | Yes | Not yet run | Yes | Yes |
| The step pack's examples, with its seed (151 scenarios) | Yes (*) | Yes (*) | Yes (*) | Not yet run | Yes (*) | Yes (*) |
| Export and import the database | Yes | Yes | Yes | Not yet run | Yes | Yes |
| The row in the dashboard, and remove | Yes | Yes | Yes | Not yet run | Yes | Yes |

"Yes" means it was run on a real site of that runtime. Podman runs the same code as Docker Compose
and was not run yet. (*) With the seed of the step pack's README, run once the test users are there
(cancelling them takes what they wrote with them): on every runtime, DDEV included, all but the two
lines its README names for a site of this plugin (the account "admin" of its own test site on the
administration bar, and the rows of the account listing).

| Runtime | The site's address | What the project carries |
| --- | --- | --- |
| DDEV | `https://mysite.ddev.site` | `.ddev/config.yaml` |
| Docker Compose | `http://127.0.0.1:<port>`, printed by the build | `compose.yaml`, `.webship/runtime/Dockerfile` |
| Kubernetes | `http://<node address>:<port>`, printed by the build | The same, and `k8s/` (the namespace `ws-mysite`) |
| Lando | `http://127.0.0.1:<port>`, printed by the build | `.lando.yml` (Lando's proxy stays off) |
| Docksal | `http://mysite.docksal.site`, on Docksal's own proxy | `.docksal/docksal.env`, `.docksal/docksal.yml` |

What differs on Docker Compose, Kubernetes, Lando and Docksal:

- **Bee** is not DDEV's add-on there: the builder fetches the same branch the add-on fetches (`backdrop-contrib/bee`, `1.x-1.x`) into the project's `.webship/bee` and runs it from there, told the site's root and its address. Bee then says it is inside the Backdrop root (Backdrop's docroot is the project root); the web server refuses `.webship/` (Backdrop's own `.htaccess` rule for hidden folders), and `bee.php` does not run outside the command line.
- **Where the project is in its container** (`/var/www/html`, `/app` on Lando, `/var/www` on Docksal) is asked of the container, for the code's unpacking, Bee and `--update`.
- **The database** is the stack's own, `db`/`db`/`db` on the host `db`, which Bee's `site-install` is given on every runtime. PHP's mail goes to each runtime's mail catcher.
- **HTTPS and a host name** are DDEV's: a runtime's address is plain HTTP.

The same commands work on every runtime: `cmd-tools-backdrop-cms-cli.sh`, `cmd-tools-add-users.sh`,
`cmd-tools-testing.sh`. The pattern is the Workspace's
[`core/docs/plugins-on-runtimes.md`](https://github.com/webship/workspace/blob/1.0.x/core/docs/plugins-on-runtimes.md).

### Work on a site

```bash
bash cmd-tools-backdrop-cms-cli.sh mysite                                    # version, address, status, accounts
bash cmd-tools-backdrop-cms-cli.sh mysite --run "projects --type=module"
bash cmd-tools-backdrop-cms-cli.sh mysite --run "help"                       # every command of Bee
bash cmd-tools-backdrop-cms-cli.sh mysite --flush                            # flush every cache
bash cmd-tools-backdrop-cms-cli.sh mysite --cron                             # run cron once
bash cmd-tools-backdrop-cms-cli.sh mysite --update                           # the core to the latest release, database updates, caches
bash cmd-tools-backdrop-cms-cli.sh mysite --add-users                        # the default accounts
bash cmd-tools-backdrop-cms-cli.sh mysite --cancel-users                     # delete them
```

### The default accounts

| Account | Role | Handle in the tests |
| --- | --- | --- |
| `administrator` | Administrator | `admin` |
| `editor` | Editor | `editor` |
| `member` | none beyond Authenticated | `member` |

Each has the address `<account>@example.com` and the password of the workspace's other default
lists. They are for local sites and for tests; the site's own administrator is the workspace
account and is never written into a test. The row's Users menu (**Add the test users**),
`bash cmd-tools-add-users.sh mysite backdrop` and `bash cmd-tools-cancel-users.sh mysite backdrop`
add and remove the same list: it is named `backdrop`, after the DDEV project type.

### Test a site

```bash
bash cmd-tools-testing.sh mysite                 # webship-js, the step pack, the users registry, a first feature
bash cmd-tools-testing.sh mysite --run           # run the suite in the container
bash cmd-tools-testing.sh mysite --run --path tests/features/site.feature
```

`cmd-tools-testing.sh` is the workspace's own. For a Backdrop CMS project it also adds
`@webship-js/backdrop-cms-steps` to `package.json`, lists its step definitions in `cucumber.js` after
webship-js's own, writes the users registry (the handles above, overridable with
`SITE_<HANDLE>_USER` and `SITE_<HANDLE>_PASSWORD`), places `tests/features/site.feature` when the
project has none, and makes sure the default accounts are on the site. Run it again and it adds what
is missing and keeps what you changed.

## The AI items

`ai/` in the package holds one folder per kind, the manifest's `ai` block names each item, and
`--install` places it in the workspace folder of that kind.

| Kind | Item | Use it to |
| --- | --- | --- |
| Agent | `backdrop-cms-site-builder` | Build, update, maintain or remove a Backdrop CMS site with the commands above, in containers only |
| Agent | `backdrop-cms-tester` | Set the testing stack up, look at the site in the Playwright MCP browser first, write scenarios from the pack's steps and run them; it never creates an account in a suite and never writes a platform name into a step phrase |
| Skill | `backdrop-cms-scenarios` | Write a scenario from phrases that exist: the pack's steps by area (sessions and access, the administration, content, terms and menu links, the public site), the handles of the users registry, the traps found on a real site, and three features that pass on a fresh site |
| Command | `/backdrop-cms-test <site> [feature or @tag]` | Run the suite of a site from inside a session: set up when missing, match every step, run, report what failed and why |
| Prompt | `backdrop-cms-build-and-test` | Start a session that builds a site, says what it is, sets the testing stack up and runs the first feature |

After `--install` each is in its folder on the dashboard. **Install** there puts an agent, a skill
or a command into Claude Code (`~/.claude/agents`, `~/.claude/skills`, `~/.claude/commands`), or
from the command line:

```bash
cd ~/workspace/ai-agents   && bash cmd-tools-ai-items.sh backdrop-cms-tester --install
cd ~/workspace/ai-skills   && bash cmd-tools-ai-items.sh backdrop-cms-scenarios --install
cd ~/workspace/ai-commands && bash cmd-tools-ai-items.sh backdrop-cms-test --install
```

A prompt is not installed: it is the whole `claude …` launch command of a new session, and the
dashboard's **New screen** form lists it as a template. By hand, fill the placeholders in and run
the command of the file from the folder it names.

The items are written for any AI CLI, with Claude Code as the default shape: the frontmatter and
the file layout are Claude Code's, the body of each item is plain Markdown that names no tool or
feature of one CLI, a command says in words what its arguments are, and the text between the
triple quotes of a prompt can be given to another AI CLI as it is.

Every step phrase the items show is checked against the definitions of the step pack and of
webship-js (`tests/fixtures/step-definitions.txt`), and every command and flag against the
plugin's own. The shape is the reference's: [`docs/plugin-items-pattern.md`](docs/plugin-items-pattern.md).

## Develop it

```bash
npm install     # builds dist/ (TypeScript)
npm run lint
npm test        # the manifest, the commands, the AI items, the functions against a scaffolded project
```

## Languages

The strings this plugin draws are in `i18n/en.json`, written from the sources by the core's extractor, and translated in `i18n/ar.json`, which the manifest's `translations` ships. On a dashboard drawn in Arabic the plugin's menus, pages and settings labels are in Arabic; an older dashboard shows the English text.

After changing a text a person reads, run `WORKSPACE_APP=<core>/core/workspace-app npm run i18n` and add its translation to each catalog: `npm test` fails on a string that is not in the catalogs.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.
