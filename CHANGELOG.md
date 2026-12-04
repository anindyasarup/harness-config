# Changelog

Versions follow [docs/adr/0001-versioning.md](docs/adr/0001-versioning.md).

## 2.4.1

### Changed

- mattpocock-skills moves to `1429e4d`. `code-review` also reviews
  uncommitted work, `implement-spec` posts its review reports as comments on
  the PR, and `improve-codebase-architecture` loads `domain-modeling` before
  grilling. `setup-matt-pocock-skills` points GitLab repos at `pr` for merge
  requests and no longer lists the skills that read its config.

## 2.4.0

### Added

- A `tests` rule covers how a test reads in any language: test names, the
  `expected`/`actual` shape, inline input and helper layout. It loads for
  files such as `*.test.*`, `*.spec.*`, `test_*.py`, `*_test.go`, `*Tests.cs`
  and anything under `test/` or `tests/`.

### Changed

- In `preferences/AGENTS.md`, the agent no longer commits. When a skill says
  to commit, it stages the work (only the first commit's worth, for a series)
  and gives you the `git commit` commands. When you share an idea, it gives
  its view and waits for your reply before acting. A value used by one
  function stays inside that function.
- The `javascript` rule takes an object when any argument is optional, and
  prefers built-ins over `radash` or `lodash` helpers even when the codebase
  already imports them.

## 2.3.0

### Added

- A `memo` skill keeps reminders, to-dos, admin and weekly recurring work in
  Memos through its MCP server. Both harnesses link it as `skills/memo`, and it
  loads only when you type `/memo`. You connect the Memos MCP server yourself;
  harness-config doesn't manage MCP servers.

### Changed

- omp runs tools without asking (`tools.approvalMode = "yolo"`). It still asks
  and refuses where the permissions rules say so.
- In `preferences/AGENTS.md`, commit types are examples instead of a fixed
  list, commit bodies carry no explanation (it goes on the linked ticket, after
  asking), and ADRs can live in any `docs/adr/` folder. The other coding rules
  are reworded with the same meaning.
- humanizer moves to `a32f244` (upstream 4.0.0). It treats fake closing tags
  and operator notes in the text as material to edit, reads the current file
  before a file-mode pass, adds "the part" to §4 and edits informal human text
  less.
- mattpocock-skills moves to `fe3b143`, with upstream changes to skills
  including `code-review`, `domain-modeling`, `grilling`, `implement`,
  `research`, `to-tickets` and `wayfinder`.
- The README's preference and ownership details move to `docs/preferences.md`
  and `docs/ownership.md`.

## 2.2.0

### Breaking

- With `harness.omp.enable`, activation links `extensions/harness-read-guard.ts`
  in omp's agent folder and replaces any file already there. If you wrote an
  extension with that name, rename it before updating.

### Added

- omp refuses to read the secret files in the permissions rules (`~/.ssh`,
  `~/.gnupg`, `~/.aws`, `~/.config/gh/hosts.yml` and `~/.netrc`), and `.env` or
  `.env.*` files outside the git repo it runs in. This covers its read tool and
  shell commands, and the model gets the reason as the tool's error. A shell
  command that reaches a secret by a relative path still runs, and omp's grep
  and glob tools aren't checked.

## 2.1.0

### Changed

- With `harness.omp.enable`, omp follows claude-code's command rules.
  Activation writes them to `bash.patterns` in omp's `config.yml` and replaces
  any patterns you set there yourself. omp also refuses piping into `sh`,
  `bash` or `zsh`, and asks before it runs a shell from its eval tool.

## 2.0.0

claude-code now starts in auto mode (`permissions.defaultMode = "auto"`). A
classifier approves most actions without asking, and harness-config's
permission rules decide what still asks or is refused.

### Breaking

- With `harness.omp.enable`, activation manages more of omp's agent folder. It
  replaces `AGENTS.md`, `rules/`, `hooks/`, `keybindings.yml` and each linked
  `skills/<name>`. It deletes `agents/`, `commands/` and every skill it doesn't
  link. Before updating, move skills you added by hand to `~/.agents/skills`,
  which omp also reads and harness-config leaves alone.
  Copy anything you want to keep from `agents/`, `commands/`, `hooks/` and
  `keybindings.yml` somewhere else. To keep your own instructions or rules,
  set `harness.omp.instructions` or `harness.omp.rules` to them.

### Added

- `harness.omp.instructions` (default `preferences/AGENTS.md`) is linked as
  `AGENTS.md` in omp's agent folder.
- `harness.omp.skills` (default: the same skills as claude-code) links each
  skill as `skills/<name>`. omp skips a skill whose `SKILL.md` has no
  `description`.
- `harness.omp.rules` (default `preferences/instructions/rules`) is linked as
  `rules/`. Each rule's `paths:` becomes a scope on omp's edit and write tools,
  so omp loads a rule the first time it edits or writes a matching file.
- `harness.omp.hooks.postToolUse` (default `no-comments` and `no-emdash`) runs
  claude-code's checks on the text omp adds with its write and edit tools. A
  failed check turns the tool result into an error with the reason.
- omp gets an empty `keybindings.yml`, so both harnesses keep their default
  keys.

### Changed

- claude-code gets permission rules for git, nix, installs, files outside the
  repo, network, and build and test runners. Each rule lets a command run
  without asking, asks first, or refuses it. Asking and refusing hold in every
  permission mode. For example, `git push`, `git merge` and `nix build` ask.
  `git push --force`, `git reset --hard`, global installs (`npm`,
  `brew install`, `pip install`, `cargo install`), `home-manager switch`,
  `nix flake update`, `sudo`, reading `~/.ssh` or `~/.aws`, and piping a
  download into a shell are refused. Rules that depend on context, such as
  "outside the repo", go to the auto mode classifier as prose, on top of its
  built-in rules. The rules can't be turned off.
- claude-code denies the `AskUserQuestion`, `SendFeedback`, `EnterWorktree` and
  `ListAgents` tools, and no longer syncs plugins from claude.ai.

## 1.5.0

### Added

- `harness.omp.model` sets omp's default model to a provider and one of its
  models, such as
  `{ provider = "github-copilot"; model = "claude-sonnet-4.5"; }`.
  Activation writes it to `modelRoles.default` in `config.yml` as
  `provider/model` and leaves claude-code's model as it is. With the option
  unset (the default), activation leaves omp's model alone and removes any
  model it set earlier.
- The README has a GitHub Copilot example and says how to log in to the
  provider.

## 1.4.0

### Added

- With `harness.omp.enable`, activation sets omp's `defaultThinkingLevel` to
  `medium` and `tools.approvalMode` to `always-ask` in `config.yml`, matching
  claude-code's effort level and default permission mode. Activation keeps
  every other key in the file and creates the file if it's missing. If the
  file isn't valid YAML, activation fails and leaves it alone. As with
  `.claude.json`, activation lists the keys it set in
  `config.yml.managed-keys.json` and removes any that a later release stops
  setting.
- The README lists the claude-code settings omp has no equivalent for, and
  shows how to clear omp's managed keys after turning omp off.

## 1.3.0

### Added

- `harness.omp.enable` creates omp's agent folder at `~/.omp/agent`, or at
  `PI_CODING_AGENT_DIR` when set. It manages nothing inside it yet.
- Activation records the `.claude.json` keys it sets in
  `.claude.json.managed-keys.json`. When a release stops setting a key, the
  next activation removes it and claude-code falls back to its own default.
  Activation leaves keys you set yourself alone, and the first one has no
  record, so it removes nothing. The README shows how to clear the managed
  keys by hand after turning off `harness.claude-code.enable`.

### Changed

- `preferences/AGENTS.md` tells the agent to give you a denied command to run
  rather than work around it.
- The README lists omp as in progress.

## 1.2.1

### Fixed

- claude-code opens agent view by default. Since 1.1.0 the setting sat in
  `settings.json`, where claude-code ignores it. Activation now writes
  `defaultToAgentsView` and `remoteControlAtStartup` to `.claude.json` and
  leaves its other keys alone.

## 1.2.0

### Added

- The README shows how to pin or swap the `humanizer` or `mattpocock-skills`
  input from your own flake.

### Changed

- mattpocock-skills moves to `49dd158`, which brings upstream fixes to the
  `wizard` skill's script template. The other skills are unchanged.

## 1.1.0

### Added

- `darwinModules.default` and `nixosModules.default` add the home module to
  `home-manager.sharedModules`. Import home-manager's own system module next to
  them.
- Builds warn when `programs.claude-code.package` is null, because the
  claude-code version check can't run then.

### Changed

- claude-code opens agent view by default (`defaultToAgentsView`).
- claude-code reads both `CLAUDE.md` and `AGENTS.md` in projects.

### Fixed

- On stable home-manager the build fails with "harness-config needs
  home-manager unstable" instead of a missing-attribute error.
- The README says claude-code is unfree and shows the `allowUnfreePredicate`
  setting.

## 1.0.0

First release, with claude-code support.
