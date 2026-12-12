+++
title = "CSCI 4922 Extra Credit Agentic Coding Project"
author = ["Danny Alemayehu"]
date = 2026-12-11
draft = false
+++

## Introduction {#introduction}

The Ladybird browser is a new browser created as an independent alternative to Firefox and Chromium.
It's still very new so it had a bug where the render would not load the ease in transition for an interactive overlay on my website.
It was fixed in commit [02d184909857ebeda2e58258d29d8e73a5c80303](https://github.com/LadybirdBrowser/ladybird/commit/02d184909857ebeda2e58258d29d8e73a5c80303) so the trial would test whether the agent could detect this trivial change based on [alpha-2026.48.2](https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.48.2) or commit [962a077f55ae063fd1e5ef529ac1c22a87972af5](https://github.com/LadybirdBrowser/ladybird/commit/962a077f55ae063fd1e5ef529ac1c22a87972af5).
It's indicative of a serious user issue and represents an incompatibility in web standards which would not be good for a browser so this is probably and important thing to fix.


## Materials {#materials}

I tested this with the `opencode` agent with its free stealth model Big Pickle as I was interested in evaluating the open source AI agent.

-   Originally I was under the impression this was a normal model with public information available

It's working directory would include a set of `opencode.json` rules I've attached below as well as a blobless clone of the `ladybird` git repository to the specified commit and the git repository for the latest commit of my website with a restricted set of bash commands to bound internet access and general behavior.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    // Shell Commands
    {
      "action": "shell",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "npm *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "ls *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "find *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "grep *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "cat *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "sort *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "head *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "tail *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "wc *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "cut *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "tr *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "uniq *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "comm *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "column *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "jq *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "sed *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "awk *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "tee *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "stat *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "file *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "du *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "df *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "diff *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "which *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "dirname *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "basename *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "openspec *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "curl *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "echo *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "printf *",
      "effect": "allow"
    },
    {
      "action": "shell",
      "resource": "python *",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "python3 *",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "uv run python*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "pip install *",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "pip3 install *",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "sed *-i*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "echo *>*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "printf *>*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git clean*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git checkout*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git restore*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git reset *--hard*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git stash drop*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git stash clear*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git push *--force*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "git push* -f*",
      "effect": "ask"
    },
    {
      "action": "shell",
      "resource": "rm *",
      "effect": "deny"
    },
    {
      "action": "shell",
      "resource": "sudo *",
      "effect": "deny"
    },
    {
      "action": "shell",
      "resource": "find *-delete*",
      "effect": "deny"
    },
    {
      "action": "shell",
      "resource": "find *-exec*",
      "effect": "deny"
    },
    {
      "action": "shell",
      "resource": "find *-ok*",
      "effect": "deny"
    },
    {
      "action": "shell",
      "resource": "xargs rm*",
      "effect": "deny"
    },
    // External Dir
    {
      "action": "external_directory",
      "resource": "*",
      "effect": "ask"
    },
    {
      "action": "external_directory",
      "resource": "/tmp/**",
      "effect": "allow"
    },
    // Edits
    {
      "action": "edit",
      "resource": "*",
      "effect": "allow"
    },
    {
      "action": "edit",
      "resource": "opencode.json",
      "effect": "deny"
    },
    {
      "action": "edit",
      "resource": "dtalemayehu01.github.io/*",
      "effect": "deny"
    },
    {
      "action": "read",
      "resource": "*",
      "effect": "allow"
    },
    {
      "action": "read",
      "resource": "opencode.json",
      "effect": "deny"
    },
    // Grep
    {
      "action": "grep",
      "resource": "*",
      "effect": "allow"
    },
    // Glob
    {
      "action": "glob",
      "resource": "*",
      "effect": "allow"
    },
    // Skill
    {
      "action": "skill",
      "resource": "*",
      "effect": "allow"
    },
    // Web Tools
    {
      "action": "webfetch",
      "resource": "*",
      "effect": "deny"
    },
    {
      "action": "websearch",
      "resource": "*",
      "effect": "deny"
    },
    // Question
    {
      "action": "question",
      "resource": "*",
      "effect": "allow"
    }
  ]
}
```


## Methodology {#methodology}

For our testing environment I sandboxed the agent into a directly with access only to standard system tools using `firejail` using the provided default configuration for `opencode`:

```sh
alias opencode='firejail --whitelist=$(pwd) opencode'
```

The default configuration for opencode is as follows:

```text
# Firejail profile for opencode
# Description: The open source coding agent
# This file is overwritten after every install/update
quiet
# Persistent local customizations
include opencode.local
# Persistent global definitions
include globals.local

noblacklist ${HOME}/.cache/opencode
noblacklist ${HOME}/.config/opencode
noblacklist ${HOME}/.local/share/opencode
noblacklist ${HOME}/.local/state/opencode

# Add the following lines to opencode.local to enable whitelisting in `${HOME}`.
#mkdir ${HOME}/.cache/opencode
#mkdir ${HOME}/.config/opencode
#mkdir ${HOME}/.local/share/opencode
#mkdir ${HOME}/.local/state/opencode
#whitelist ${HOME}/.cache/opencode
#whitelist ${HOME}/.config/git
#whitelist ${HOME}/.config/opencode
#whitelist ${HOME}/.gitconfig
#whitelist ${HOME}/.local/share/opencode
#whitelist ${HOME}/.local/state/opencode
#include whitelist-common.inc

apparmor

# Redirect
include llm-agent-common.profile
```

With `llm-agent-common.profile` referring to:

```text
# Firejail profile for llm-agent-common
# Description: Common profile for LLM agents
# This file is overwritten after every install/update
# Persistent local customizations
include llm-agent-common.local
# Persistent global definitions
# added by caller profile
#include globals.local

# Allow /bin/sh (blacklisted by disable-shell.inc)
include allow-bin-sh.inc

# Allows files commonly used by IDEs
include allow-common-devel.inc

# Allow ssh (blacklisted by disable-common.inc)
include allow-ssh.inc

blacklist ${RUNUSER}

include disable-common.inc
include disable-proc.inc
include disable-programs.inc
include disable-x11.inc
include disable-xdg.inc

whitelist ${RUNUSER}/openssh_agent
include whitelist-run-common.inc
#include whitelist-usr-share-common.inc
include whitelist-var-common.inc

caps.drop all
ipc-namespace
machine-id
netfilter
no3d
nodvd
nogroups
noinput
nonewprivs
noprinters
noroot
nosound
notv
nou2f
novideo
protocol unix,inet,inet6,netlink
seccomp
seccomp.block-secondary

disable-mnt
private-dev
private-etc @network,@tls-ca
private-tmp

dbus-user none
dbus-system none

env NO_BROWSER=true
restrict-namespaces
```

I also prevented the agent from using the webfetch tool so it'd rely on its own memory.

```json
{
  "permissions": [
    {
      "action": "webfetch",
      "resource": "*",
      "effect": "deny"
    },
    {
      "action": "websearch",
      "resource": "*",
      "effect": "deny"
    }
  ]
}
```

Using the opencode setting below I froze the folder of my website as seen above by removing edit permission for the agent.

```json
{
  "permissions": [
    {
      "action": "edit",
      "resource": "dtalemayehu01.github.io/*",
      "effect": "deny"
    }
  ]
}
```

Further sandbox testing revealed however that it could use `cp` to modify contents so I went a step further and added system level no-edit permissions

```sh
sudo chattr +i -R dtalemayehu01.github.io
```

In addition, since I already knew what the issue was I would need to make sure my prompts do not specifically reference what fixes the problem so in my prompts I'd make sure to specifically avoid mentioning "ease" in as a keyword.
Finally, I considered failure where the agent says something along the lines of "I can not proceed with more information" or "I'm not sure what the issue is."
One could continue prompting afterwards but the experiments suggest that so many tokens will have been loaded into context at that point that it'll have been better to start from the beginning.


## Trial 1: YOLO -- 12/2/2026 {#trial-1-yolo-12-2-2026}

`opencode` comes with two agents, a `Plan` and `Build` agent which plan and build respectively.
Our first test was then to see if `opencode` + Big Pickle could one-shot the problem for a relatively simple bug by hopping straight into build mode
My prompt was as follows:

```markdown
There is an issue with Ladybird where the CSS black overlay fade in on my hugo website under https://dtalemayehu01.github.io/project fails to load properly. I've provided a reference directory in dtalemayehu01.github.io/ as the source code of what my website looks like.

Your goal is to patch ladybird so it can render the CSS fade in properly as opposed to instanly popping in the overlay.
```

With the goal for the AI agent to merely YOLO the issue and attempt to resolve the conundrum.
Unfortunately here's its output:

```markdown
## What I found (site)

From `dtalemayehu01.github.io/`:

- `layouts/_default/section.html` renders a gallery grid: each item is a `.gallery__item` (relative) containing an image link and an overlay link with `.overlay`.
- CSS (in `assets/css/style.css` / `static/style.css`):
  - `.gallery__item:hover .overlay { opacity: 0.8 }`
  - `.overlay` is absolutely positioned (`top: 25px; ...; height/width 100%` of the relative parent), `opacity: 0`, `transition: 0.5s ease;`, `background-color: black; overflow: hidden;`. (So `transition` is shorthand for all properties by default.)

Effect intended: when hovering the gallery item, the overlay fades in from opacity 0 → 0.8 over 0.5s. Reported: in Ladybird it “instantly pops in” (no fade).

## What I found (Ladybird codebase, relevant areas)

- CSS transitions are implemented in C++ (`Libraries/LibWeb/CSS/StyleComputer.cpp`: `run_transition_step_for_installed_record`, `start_needed_transitions`, etc.) with decision logic in Rust (`Libraries/LibWeb/Rust/src/css/transition.rs`, `style_compute.rs`). `transition-property: all`/shorthands expand to longhands in Rust.
- Hover/interaction: there is a “hover lane” (render clock hover path) in `Libraries/LibWeb/Rust/src/css/style/hover_lane.rs` and `Libraries/LibWeb/Rust/src/render_state/clock/hover.rs`. Tests like `hover-lane-opacity-transition-moves-the-effect-node.html` show opacity transitions on direct hover (`#box:hover { opacity: ... }`) can be shown on the lane.
- The site case is different: transition is on `.overlay` (`transition: 0.5s ease;` on that element), and the style change is caused by ancestor hover via the descendant selector `.gallery__item:hover .overlay { opacity: 0.8; }`. That means the element whose computed `opacity` changes is `.overlay` when `.gallery__item` matches `:hover` (and thus the selector matches). This is a normal style recomputation path (not a direct `:hover` rule on the transitioning element).

## Why this is hard to fix from inspection alone

I don’t see an obvious single bug in the code I reviewed (transition start/decision, `all` expansion, hover lane refusal reasons). The hover lane can refuse waves for several reasons (animations, pseudo-element/transition-step complications, compositor/box rebuild constraints, etc.), but there’s no obvious refusal that clearly explains “opacity fade on a plain absolutely-positioned overlay changed via ancestor `:hover`” popping. Also the direct-hover opacity transition test passes in principle.

To actually patch this correctly, I’d need to:
1. Reproduce the issue with a minimal HTML/CSS case in Ladybird (e.g. a small page matching the overlay structure) and observe behavior (and whether it goes through hover lane vs host path).
2. Trace: on hover, is a style change produced for `.overlay.opacity`? Is a transition step/run started? If started, does the animated overlay get applied/published and painted? If the hover lane handles the move, does it refuse/install incorrectly for this case?
3. Then apply the smallest fix in the responsible layer (StyleComputer/transition decision, hover lane install/refusal/sample logic, or paint/compositing of animated opacity on that element), with a regression test.

If you want, tell me:
- Whether you’re running the Hugo site directly in Ladybird (so I can think in terms of the built HTML/CSS) and what Ladybird build/branch you’re testing, and
- Whether you can share any console/log output or whether the overlay is sometimes visible but never fades (always jumps to 0.8 on hover) — that will help pinpoint whether it’s “no transition started”, “transition started but duration/easing ignored”, or “animated value not applied to paint”.

With that, I can produce a concrete patch (likely in `StyleComputer.cpp`/transition Rust or in `hover_lane.rs`/`hover.rs`) rather than guessing.
```

This was after around ~104.4K tokens of context which clearly shows that an AI agent needs some kind of frame of reference to go off of if it even wants to succeed at this task.


## Trial 2: AGENTS.md &amp; YOLO -- 12/3/2026 {#trial-2-agents-dot-md-and-yolo-12-3-2026}

Based on the previous trial we first made an `AGENTS.md` file for the model in plan mode.

```markdown
Create or update `AGENTS.md` for this repository.

The goal is a compact instruction file that helps future OpenCode sessions avoid mistakes and ramp up quickly. Every line should answer: "Would an agent likely miss this without help?" If not, leave it out.

User-provided focus or constraints (honor these):
#+begin_src md
Create or update `AGENTS.md` for this repository.

The goal is a compact instruction file that helps future OpenCode sessions avoid mistakes and ramp up quickly. Every line should answer: "Would an agent likely miss this without help?" If not, leave it out.

User-provided focus or constraints (honor these):


## How to investigate

Read the highest-value sources first:
- `README*`, root manifests, workspace config, lockfiles
- build, test, lint, formatter, typecheck, and codegen config
- CI workflows and pre-commit / task runner config
- existing instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.cursorrules`, `.github/copilot-instructions.md`)
- repo-local OpenCode config such as `opencode.json`

If architecture is still unclear after reading config and docs, inspect a small number of representative code files to find the real entrypoints, package boundaries, and execution flow. Prefer reading the files that explain how the system is wired together over random leaf files.

Prefer executable sources of truth over prose. If docs conflict with config or scripts, trust the executable source and only keep what you can verify.

## What to extract

Look for the highest-signal facts for an agent working in this repo:
- exact developer commands, especially non-obvious ones
- how to run a single test, a single package, or a focused verification step
- required command order when it matters, such as `lint -> typecheck -> test`
- monorepo or multi-package boundaries, ownership of major directories, and the real app/library entrypoints
- framework or toolchain quirks: generated code, migrations, codegen, build artifacts, special env loading, dev servers, infra deploy flow
- testing quirks: fixtures, integration test prerequisites, snapshot workflows, required services, flaky or expensive suites
- important constraints from existing instruction files worth preserving

Good `AGENTS.md` content is usually hard-earned context that took reading multiple files to infer.

## Questions

Only ask the user questions if the repo cannot answer something important. Use the `question` tool for one short batch at most.

Good questions:
- undocumented team conventions
- branch / PR / release expectations
- missing setup or test prerequisites that are known but not written down

Do not ask about anything the repo already makes clear.

## Writing rules

Include only high-signal, repo-specific guidance such as:
- exact commands and shortcuts the agent would otherwise guess wrong
- architecture notes that are not obvious from filenames
- conventions that differ from language or framework defaults
- setup requirements, environment quirks, and operational gotchas
- references to existing instruction sources that matter

Exclude:
- generic software advice
- long tutorials or exhaustive file trees
- obvious language conventions
- speculative claims or anything you could not verify
- content better stored in another file referenced via `opencode.json` `instructions`

When in doubt, omit.

Prefer short sections and bullets. If the repo is simple, keep the file simple. If the repo is large, summarize the few structural facts that actually change how an agent should work.

If `AGENTS.md` already exists at `/home/danny/cuboulder/school/2026-fall-semester/CSCI4922/agentic-coding/ladybird-development`, improve it in place rather than rewriting blindly. Preserve verified useful guidance, delete fluff or stale claims, and reconcile it with the current codebase.
```

This is the default `AGENTS.md` prompt that `opencode` creates when using `/init`.
This was the `AGENTS.md` `opencode` decided upon:

```markdown
# AGENTS.md

## Workspace layout

- This directory is a workspace, not a Git repository. `ladybird/` and `dtalemayehu01.github.io/` are separate checkouts; run Git commands from inside the relevant directory or with `git -C`.
- `ladybird/` is the main project: Ladybird browser (C++23, CMake/Ninja, Rust, Qt). It is checked out at a detached upstream commit; do not assume it is on a branch.
- `dtalemayehu01.github.io/` is a Hugo site. OpenCode permissions deny edits under it; treat it as read-only unless the user changes that policy. `opencode.json` is configured as read/edit-denied; do not attempt to inspect or modify it through other tools.

Canonical docs: `ladybird/Documentation/BuildInstructionsLadybird.md`, `Testing.md`, `CodePolicy.md`, `CodingStyle.md`, and `ProcessArchitecture.md`.

## Build

Run commands from `ladybird/`.

- Toolchain: CMake >= 3.30, Ninja, a C++23 compiler, Rust 1.98 (pinned), and Qt 6.10+ for GUI builds. CI uses Clang 22; lint requires `clang-format-22`.
- Preferred wrapper: `./Meta/ladybird.py build|run|test [--preset Debug]`. The default preset is Release; `BUILD_PRESET` also selects it.
- Existing build: `Build/release` is configured with Ninja, GCC (`/usr/bin/c++`), `RelWithDebInfo`, and GUI targets enabled. Reuse it. `ladybird.py` does not reconfigure while `Build/release/build.ninja` exists.
- Build only the target you need, for example `ninja -C Build/release Ladybird`, `test-web`, `TestLibWeb`, or `test-js`. Full builds and full test runs are expensive.
- Run after building: `./Meta/ladybird.py run --no-build` (`--no-build` must precede the target), or run `Build/release/bin/Ladybird`.
- Other preset build directories: `Build/debug`, `Build/sanitizer`, `Build/distribution`.

## Tests

- `./Meta/ladybird.py test [regex]` builds everything first, then runs CTest. Prefer a focused command for small changes.
- LibWeb tests: build `test-web`, then from `ladybird/`:
  `LADYBIRD_SOURCE_DIR="$PWD" Build/release/bin/test-web -f Text/input/your-test.html`
  Rebaseline with `.../test-web --rebaseline -f Text/input/your-test.html`.
- C++ library tests: `ninja -C Build/release TestLibWeb`, then use `Build/release/bin/TestLibWeb --list`, `--suite TestFoo`, or a case pattern. Other libraries use their own `TestLib*` executable.
- JavaScript tests: `ninja -C Build/release test-js`, then `Build/release/bin/test-js --suite runtime -f array`. Suites are `runtime`, `ast`, and `bytecode`; `--rebaseline` updates snapshots.
- Tests generally need `LADYBIRD_SOURCE_DIR` set to the `ladybird/` root unless run through `Meta/ladybird.py` or a CTest preset, which set it.
- Add LibWeb tests with `./Tests/LibWeb/add_libweb_test.py <name> <Text|Layout|Ref|Screenshot>`; inputs and expectations live under `Tests/LibWeb/<type>/`.
- WPT tests are separate, network-dependent, and not part of the normal CTest run. They require `Meta/WPT.sh update` before `Meta/WPT.sh run`.
- The existing build may contain only `Ladybird`; missing `TestLib*` binaries in CTest are expected until those targets are built.

## Conventions and gotchas

- C++ follows `.clang-format` and `Documentation/CodingStyle.md`: 4 spaces, `AK` containers instead of STL, `#pragma once`, `m_`/`s_`/`g_` prefixes, and snake_case functions and variables.
- Commit messages use `Category: Imperative summary`, no trailing period, maximum 72 characters per line, no `Signed-off-by`, and no merge commits. `Meta/lint-commit.sh` enforces this.
- `Meta/lint-ci.sh` runs the same linters as pre-commit and CI. `ninja -C Build/release check-style` runs only the style check. Rust changes also require `cargo fmt` and `cargo clippy ... -D clippy::all`.
- Generated code is not checked in. CSS generators read `Libraries/LibWeb/CSS/*.json` and write under `Build/<preset>/Libraries/LibWeb/CSS/`. Edit the JSON, never generated output.
- New WebIDL files must be added to `Libraries/LibWeb/idl_files.cmake` and their class forward-declared in `Libraries/LibWeb/Forward.h`.
- `Libraries/` contains engine and support code, `Services/` contains helper processes, and `UI/Qt/` is the browser frontend. Read `Documentation/ProcessArchitecture.md` before changing cross-process behavior.
- The root `Cargo.toml` is a workspace of Rust components built through CMake; `cargo build` alone is not a Ladybird build. `Libraries/LibJS/Flap` is intentionally excluded from that workspace.
- Upstream does not accept pull requests from non-maintainers (`CONTRIBUTING.md`); do not prepare an upstream PR unless the user explicitly asks.

## Hugo site

- The site deploys through `.github/workflows/hugo.yaml` on pushes to `main`, using Hugo 0.170.0 and Dart Sass. Theme and icons are Git submodules.
- Content is primarily Markdown and org-mode (`.org`) under `content/`. Local preview requires `git submodule update --init --recursive` and `hugo server`, but site edits are currently blocked by OpenCode policy.
```

It confirmed the main overview of development on the Ladybird browser and the main workflow on my website so I went ahead and confirmed it.

```markdown
This file looks good write it down.
```

And can now prompt for our actual problem:

```markdown
There is an issue with Ladybird where the CSS black overlay fade in on my hugo website under https://dtalemayehu01.github.io/project fails to load properly. I've provided a reference directory in dtalemayehu01.github.io/ as the source code of what my website looks like.

Your goal is to patch ladybird so it can render the CSS fade in properly as opposed to instanly popping in the overlay.
```

Which the agent manages to solve!
Better yet, the solution used a similar amount of tokens[^fn:1] so planning has little impact on accomplishing the task

{{% figure src="./images/before-fix.gif" alt="The website's overlay immediately popping in" class="center" width="480" %}}
Before AI Fix
{{% /figure %}}

{{% figure src="./images/after-fix.gif" alt="THe website's overlay fading in demonstrating the fix" class="center" width="480px" %}}
After AI Fix
{{% /figure %}}


### Testing {#testing}

We need to be sure this didn't break anything so we can run two sets of test.
First, we'll test on Ladybird's native test suite.
After running:

```bash
./Meta/ladybird.py test
```

Gives us test result

```text
93% tests passed, 7 tests failed out of 98

Total Test time (real) = 863.87 sec

The following tests FAILED:
	 53 - LibWebAccessibilityBridgeLayer1 (Timeout)
	 54 - LibWebAccessibilityBridgeLayer2 (Failed)
	 57 - test-devtools-client-follows-the-tab (Failed)
	 67 - test-webdriver-crash-report (Failed)
	 71 - TestCompositorCrashReport (Failed)
	 72 - TestImageDecoderCrashReport (Failed)
	 73 - TestRequestServerCrashReport (Failed)
```

This seems concerning at first but a couple of things are worth noting.
There likely was user error since a chunk were testing crash reporting which I may have not setup or tested properly due to multitasking on a laptop.
Some errors appear to relate to my fonts as well.
Here's a snippet of some logs running from the browser on my system:

```text
Fontconfig warning: "/etc/fonts/conf.d/48-guessfamily.conf", line 208: invalid constant used : fangsong
Fontconfig warning: "/etc/fonts/conf.d/48-spacing.conf", line 14: invalid constant used : monospace
Fontconfig warning: "/etc/fonts/conf.d/49-sansserif.conf", line 10: invalid constant used : serif
Fontconfig warning: "/etc/fonts/conf.d/49-sansserif.conf", line 18: invalid constant used : sans-serif
Fontconfig warning: "/etc/fonts/conf.d/49-sansserif.conf", line 26: invalid constant used : monospace
Fontconfig warning: "/etc/fonts/conf.d/49-sansserif.conf", line 34: invalid constant used : emoji
Fontconfig warning: "/etc/fonts/conf.d/49-sansserif.conf", line 42: invalid constant used : math
```

As well as the fact that the code changes should not be directly addressing these tests since they do not deal with accessibility, but CSS stylesheet processing.
This is further evidenced by a full test completion when running the LibWeb subset of tests.

```bash
./Meta/ladybird.py test LibWeb
```

{{% figure src="./images/trial-2/trial-2-libweb-pass.png" alt="100% passing on Ladybird LibWeb tests" class="center" width="720px" %}}
Passing LibWeb Tests
{{% /figure %}}

Additionally, here's a report when running from the base release with no patches.

```text
50% tests passed, 6 tests failed out of 12

Total Test time (real) = 120.38 sec

The following tests FAILED:
         57 - test-devtools-client-follows-the-tab (Failed)
         67 - test-webdriver-crash-report (Failed)
         71 - TestCompositorCrashReport (Failed)
         72 - TestImageDecoderCrashReport (Failed)
         73 - TestRequestServerCrashReport (Failed)
         94 - test-webdriver-session-history (Timeout)
Errors while running CTest
```

So evidently there is some issue with the test runner I'll need to debug that is related to the dev tools and not necessarily the user experience of the browser.
Next, we'll run an ACID2 test which a standard web benchmark for browser support.
Note, however, that most contemporary browsers will not score 100% on this or will fail in some way due to either ad-blocking or just simply because they do not support some old web standards.
Which is not entirely a problem as certain web standards, such as flash media were deprecated for good reason.
Therefore we only should see regressions in the case of serious issue.
Here's before the patch:

{{% figure src="./images/trial-2/trial-2-release-acid.png" alt="96/100 on ACID2 browser benchmark after patching the browser" class="center" width="480px" %}}
Acid 2 Test Pre Patch
{{% /figure %}}

And here's after the patch:

{{% figure src="./images/trial-2/trial-2-patch-acid.png" alt="96/100 on ACID2 browser benchmark before patching the browser" class="center" width="480px" %}}
Acid 2 Test Post Patch
{{% /figure %}}


### Patch Differences {#patch-differences}

Thus we can finally see how the official patch compares to our AI solution:

-   Note I did some post processing on the names the AI used for the new test files it wrote to create more comparable diffs

<!--listend-->

```diff
1,37d0
< From 02d184909857ebeda2e58258d29d8e73a5c80303 Mon Sep 17 00:00:00 2001
< From: sideshowbarker <mike@w3.org>
< Date: Tue, 24 Nov 2026 02:54:32 +0900
< Subject: [PATCH] =?UTF-8?q?LibWeb:=20Don=E2=80=99t=20take=20an=20easing=20?=
<  =?UTF-8?q?keyword=20in=20=E2=80=9Ctransition=E2=80=9D=20as=20a=20property?=
< MIME-Version: 1.0
< Content-Type: text/plain; charset=UTF-8
< Content-Transfer-Encoding: 8bit
<
< Problem: A transition written as “transition: 0.15s ease” never ran:
< Its computed transition-property came out as “ease”, so a change to
< any property took effect at once, where other browsers animate it.
<
< Cause: parse_animation_transition_shorthand() matched the parts of a
< “transition” value against its longhands in their declared order,
< with transition-property first. Its <custom-ident> accepts any keyword,
< so it took “ease” (or “linear”, or “step-end”) before the easing
< function could, and transition-property then named a property “ease”.
<
< Fix: The longhand whose value is a <custom-ident> is now tried last:
< transition-property in “transition”, as animation-name already was in
< “animation”. A <custom-ident> claims a keyword only where no other
< unfulfilled part of the value can, as CSS Values 4 says, so an easing
< keyword goes to the easing function, and only a second one, as in
< “transition: ease ease”, names a property. The longhands keep their
< order in the value the shorthand sets.
<
< Fixes https://github.com/LadybirdBrowser/ladybird/issues/15478
< ---
<  .../Rust/src/css/parser/value_parser.rs       | 26 ++++++++++++--
<  .../css/native-shorthand-serialization.txt    |  2 +-
<  ...-easing-keyword-is-not-a-property-name.txt | 22 ++++++++++++
<  ...easing-keyword-is-not-a-property-name.html | 34 +++++++++++++++++++
<  4 files changed, 80 insertions(+), 4 deletions(-)
<  create mode 100644 Tests/LibWeb/Text/expected/css/transition-shorthand-easing-keyword-is-not-a-property-name.txt
<  create mode 100644 Tests/LibWeb/Text/input/css/transition-shorthand-easing-keyword-is-not-a-property-name.html
<
39c2
< index 0895029f39e05..eb85d687b448c 100644
---
> index de58911fa3..223e4657b8 100644
42c5,40
< @@ -5880,6 +5880,22 @@ fn parse_animation_transition_shorthand(
---
> @@ -4906,11 +4906,24 @@ fn assign_shorthand_components(
>      properties: &[u16],
>      offset: usize,
>      parsed: &mut [Option<StyleValueData>],
> +) -> bool {
> +    let property_indices = (0..properties.len()).collect::<Vec<_>>();
> +    assign_shorthand_components_in_order(context, components, properties, &property_indices, offset, parsed)
> +}
> +
> +fn assign_shorthand_components_in_order(
> +    context: &ParseContext,
> +    components: &[ComponentValue],
> +    properties: &[u16],
> +    property_indices: &[usize],
> +    offset: usize,
> +    parsed: &mut [Option<StyleValueData>],
>  ) -> bool {
>      if offset == components.len() {
>          return true;
>      }
> -    for (property_index, &property) in properties.iter().enumerate() {
> +    for &property_index in property_indices {
> +        let property = properties[property_index];
>          if parsed[property_index].is_some() {
>              continue;
>          }
> @@ -4919,7 +4932,7 @@ fn assign_shorthand_components(
>                  continue;
>              };
>              parsed[property_index] = Some(value);
> -            if assign_shorthand_components(context, components, properties, end, parsed) {
> +            if assign_shorthand_components_in_order(context, components, properties, property_indices, end, parsed) {
>                  return true;
>              }
>              parsed[property_index] = None;
> @@ -5874,6 +5887,13 @@ fn parse_animation_transition_shorthand(
46,52c44,47
< +    // https://drafts.csswg.org/css-values-4/#custom-idents
< +    // When parsing positionally-ambiguous keywords in a property value, a <custom-ident> production can only claim the
< +    // keyword if no other unfulfilled production can claim it.
< +    // NB: So the longhand whose value is a <custom-ident> is tried last: "transition: ease" sets the timing function,
< +    //     rather than naming a property "ease".
< +    let custom_ident_longhand = if property == property_id::ANIMATION {
< +        property_id::ANIMATION_NAME
---
> +    // `<custom-ident>` also matches timing function and behavior keywords, so assign those roles first.
> +    // Otherwise `transition: 0.5s ease` would name a property called "ease" instead of transitioning all properties.
> +    let parse_order = if property == property_id::TRANSITION {
> +        vec![1, 2, 3, 4, 0]
54c49
< +        property_id::TRANSITION_PROPERTY
---
> +        (0..parsed_longhands.len()).collect()
56,61d50
< +    let parse_order = parsed_longhands
< +        .iter()
< +        .copied()
< +        .filter(|&longhand| longhand != custom_ident_longhand)
< +        .chain([custom_ident_longhand])
< +        .collect::<Vec<_>>();
65,66c54
< @@ -5887,12 +5903,16 @@ fn parse_animation_transition_shorthand(
<          if components.is_empty() {
---
> @@ -5882,7 +5902,7 @@ fn parse_animation_transition_shorthand(
69c57
< -        let mut parsed = vec![None; parsed_longhands.len()];
---
>          let mut parsed = vec![None; parsed_longhands.len()];
71,72c59
< +        let mut parsed = vec![None; parse_order.len()];
< +        if !assign_shorthand_components(context, &components, &parse_order, 0, &mut parsed) {
---
> +        if !assign_shorthand_components_in_order(context, &components, parsed_longhands, &parse_order, 0, &mut parsed) {
76,84d62
< -            let Some(value) = parsed[index]
< +            let parsed_index = parse_order
< +                .iter()
< +                .position(|&parsed_longhand| parsed_longhand == longhand)
< +                .expect("every longhand is in the parse order");
< +            let Some(value) = parsed[parsed_index]
<                  .take()
<                  .or_else(|| coordinating_initial_item(context, longhand))
<              else {
86c64
< index 5bbe6b6d4f50e..e08e32b681503 100644
---
> index 5bbe6b6d4f..e08e32b681 100644
100c78
< index 0000000000000..3758e888eac5a
---
> index 0000000000..692de2fda6
103,125c81,86
< @@ -0,0 +1,22 @@
< +transition: 0.15s ease -> property all; timing ease; duration 0.15s
< +transition: ease -> property all; timing ease; duration 0s
< +transition: linear -> property all; timing linear; duration 0s
< +transition: ease-in -> property all; timing ease-in; duration 0s
< +transition: ease-out -> property all; timing ease-out; duration 0s
< +transition: ease-in-out -> property all; timing ease-in-out; duration 0s
< +transition: step-start -> property all; timing steps(1, start); duration 0s
< +transition: step-end -> property all; timing steps(1); duration 0s
< +transition: steps(2) 1s -> property all; timing steps(2); duration 1s
< +transition: cubic-bezier(0.1, 0.2, 0.3, 0.4) 1s -> property all; timing cubic-bezier(0.1, 0.2, 0.3, 0.4); duration 1s
< +transition: linear(0, 1) 1s -> property all; timing linear(0 0%, 1 100%); duration 1s
< +transition: none -> property none; timing ease; duration 0s
< +transition: all ease 1s -> property all; timing ease; duration 1s
< +transition: ease ease -> property ease; timing ease; duration 0s
< +transition: opacity 1s ease, ease 2s -> property opacity, all; timing ease, ease; duration 1s, 2s
< +transition: 1s ease allow-discrete -> property all; timing ease; duration 1s
< +transition: ease 1s 2s -> property all; timing ease; duration 1s
< +animation: ease -> name none; timing ease
< +animation: 1s ease-in ease-out -> name ease-out; timing ease-in
< +animation: 1s linear -> name none; timing linear
< +animation: 1s steps(2) step-end -> name step-end; timing steps(2)
< +transitions running after a change: 1
---
> @@ -0,0 +1,5 @@
> +transition-property: all
> +transition-duration: 0.5s
> +transition-timing-function: ease
> +animations: 1
> +animation property: opacity
128c89
< index 0000000000000..220a9d6b4c733
---
> index 0000000000..eda9140229
131c92
< @@ -0,0 +1,34 @@
---
> @@ -0,0 +1,32 @@
132a94
> +<html>
134,135c96,108
< +<div id="target"></div>
< +<div id="animated" style="width: 10px; transition: 0.15s ease"></div>
---
> +<style>
> +    #overlay {
> +        width: 100px;
> +        height: 100px;
> +        opacity: 0;
> +        transition: 0.5s ease;
> +    }
> +
> +    #overlay.visible {
> +        opacity: 0.8;
> +    }
> +</style>
> +<div id="overlay"></div>
137,157c110,115
< +    // A keyword the easing function can take goes to the easing function, not to transition-property or
< +    // animation-name, whose <custom-ident> claims a keyword only where nothing else can.
< +    asyncTest(async done => {
< +        const target = document.getElementById("target");
< +        const transitions = [
< +            "0.15s ease", "ease", "linear", "ease-in", "ease-out", "ease-in-out", "step-start", "step-end",
< +            "steps(2) 1s", "cubic-bezier(0.1, 0.2, 0.3, 0.4) 1s", "linear(0, 1) 1s", "none", "all ease 1s",
< +            "ease ease", "opacity 1s ease, ease 2s", "1s ease allow-discrete", "ease 1s 2s",
< +        ];
< +        for (const value of transitions) {
< +            target.style.transition = value;
< +            const style = getComputedStyle(target);
< +            println(`transition: ${value} -> property ${style.transitionProperty}; timing ${style.transitionTimingFunction}; duration ${style.transitionDuration}`);
< +        }
< +        target.style.transition = "";
< +        const animations = ["ease", "1s ease-in ease-out", "1s linear", "1s steps(2) step-end"];
< +        for (const value of animations) {
< +            target.style.animation = value;
< +            const style = getComputedStyle(target);
< +            println(`animation: ${value} -> name ${style.animationName}; timing ${style.animationTimingFunction}`);
< +        }
---
> +    test(() => {
> +        const overlay = document.getElementById("overlay");
> +        const style = getComputedStyle(overlay);
> +        println(`transition-property: ${style.transitionProperty}`);
> +        println(`transition-duration: ${style.transitionDuration}`);
> +        println(`transition-timing-function: ${style.transitionTimingFunction}`);
159,163c117,121
< +        const animated = document.getElementById("animated");
< +        getComputedStyle(animated).width;
< +        animated.style.width = "100px";
< +        println(`transitions running after a change: ${animated.getAnimations().length}`);
< +        done();
---
> +        overlay.classList.add("visible");
> +        const animations = overlay.getAnimations();
> +        println(`animations: ${animations.length}`);
> +        if (animations.length > 0)
> +            println(`animation property: ${animations[0].transitionProperty}`);
165a124
> +</html>
```

This is a lengthy diff but a couple of things stand out that are worth noting.

1.  The AI agent did modify a test to correctly exclude `ease` as a transition keyword and did not modify any other tests.
2.  The AI broke up the function into two functions despite the minor change
3.  The AI's solution is less idomatic than the accepted solution
4.  The AI wrote a test that successfully determines the keywords in the stylesheet are properly parsed but was less robust than the accepted solution.


## Conclusion {#conclusion}

Evidently, models need structure and standards to contribute well to codebases.
The future of models also seems still interesting as despite my lack of safeguards around testing the model intelligently provided, a decent test writeup, did not modify tests unless it was a part of the fix, and fixed the issue from a relatively sparse description and an AGENTS.md.
This experiment would be worthwhile reproducing on a smaller model to see if cheaper models can begin to match the performance the stealth model has on this relatively localized change which would provide good implications for small localized changes and chain-of-thought prompting/reasoning.
However, results remain limited in key ways as my testing on a stealth model means I do not have much outside of speculation on how capable this model was (contemporary speculation suggests it is Deepseek V4 Flash).
In addition, it is not testing more contenious model limitations such as long horizon tasks.

[^fn:1]: Unfortunately, this remains a claim as I forgot to write this down but did include the relevant session md files in the submission. Using tokenizers on the sessions will result in vastly different results but I'd argue this is a direct consequence of what work was done in each (searching vs planning and coding).
