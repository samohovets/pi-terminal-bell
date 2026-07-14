# 🔔 pi-terminal-bell implementation plan

Based on [`RESEARCH.md`](./RESEARCH.md).

## 1. Goal

Distribute a dependency-free Pi extension through GitHub that emits one ASCII BEL after Pi has fully settled, without writing terminal control bytes in non-interactive modes.

The terminal—not the extension—decides whether BEL produces sound, a visual indicator, window attention, or nothing.

## 2. V1 decisions

- Listen to `agent_settled`, never `agent_end` or turn-level events.
- Emit exactly one `"\x07"` per eligible settled run.
- Require both `ctx.mode === "tui"` and `output.isTTY === true`.
- Use `process.stdout`, matching Pi’s active TUI output path.
- Keep the runtime dependency-free.
- Do not add OSC, native OS notifications, focus detection, commands, persistent settings, or reminders.
- Suppress runs shorter than **10 seconds** by default to reduce noise.
- Allow overriding the threshold with `PI_TERMINAL_BELL_MIN_DURATION` in seconds; `0` rings after every settled run.
- Treat notification delivery as best-effort: a synchronous write failure must not disrupt Pi.

The 10-second threshold is a product default, not a terminal standard. It can be revisited after real-world use without changing the event or transport model.

## 3. Planned repository layout

```text
.
├── index.ts
├── index.test.ts
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── tsconfig.json
├── README.md
├── LICENSE
├── RESEARCH.md
└── IMPLEMENTATION_PLAN.md
```

Git installs clone the repository, so tests and project documents remain available to contributors. Pi loads only `index.ts`, as declared by the package manifest.

## 4. Extension design

### Public/testable structure

`index.ts` should export:

- `BELL`, the constant `"\x07"`;
- a narrow `BellOutput` interface with `isTTY` and `write()`;
- `createTerminalBell(options?)`, which returns the Pi extension factory;
- the default Pi extension created with production defaults.

Inject these dependencies through `options`:

- `output`, defaulting to `process.stdout`;
- `now`, defaulting to a monotonic clock;
- `minimumDurationMs`, defaulting to the parsed environment setting.

This keeps tests deterministic without monkey-patching globals.

### Lifecycle algorithm

1. On the first `agent_start` in a run sequence, record the monotonic start time.
2. Ignore additional `agent_start` events before settlement so retries, compaction, and queued continuation remain part of the original elapsed time.
3. On `agent_settled`:
   - calculate elapsed time;
   - clear timing state before any early return;
   - require TUI mode;
   - require a real TTY output;
   - require elapsed time to meet the threshold;
   - write exactly one BEL.
4. If settlement occurs without a recorded start, emit only when the configured threshold is `0`; otherwise fail quietly.
5. Catch synchronous write failures so notification problems never interrupt an agent session.

No timers are needed. Duration is evaluated only at lifecycle events, so there is no shutdown cleanup.

### Environment parsing

`PI_TERMINAL_BELL_MIN_DURATION` rules:

- unset or empty: `10` seconds;
- finite number `>= 0`: convert to milliseconds;
- `0`: disable duration suppression;
- negative, malformed, or non-finite value: fall back to `10` seconds.

Read the value once when the extension module loads. Do not mutate environment variables or create configuration files.

## 5. Package metadata

A `package.json` is still required because Pi uses its `pi` manifest when installing Git repositories. Create it with:

- name: `pi-terminal-bell`;
- `private: true` to prevent accidental npm publication;
- version: `0.1.0`, aligned with the first Git tag;
- `type: "module"`;
- `license: "MIT"`;
- `keywords` including `pi-package`, `pi-coding-agent`, `terminal`, `bell`, and `notification`;
- `pi.extensions: ["./index.ts"]`;
- `peerDependencies["@earendil-works/pi-coding-agent"]: "*"`;
- no runtime `dependencies`;
- development dependencies for Pi types, TypeScript, Node types, and Vitest;
- Node engine compatible with Pi’s requirement (`>=22.19.0`);
- repository, bugs, and homepage URLs for `samohovets/pi-terminal-bell`;
- `packageManager: "pnpm@11.1.2"`;
- scripts for `test`, `typecheck`, and `check` using pnpm.

Pin development dependencies through `pnpm-lock.yaml`; do not bundle Pi core packages. Record explicit build-script decisions in `pnpm-workspace.yaml` so installs stay non-interactive and reproducible. The project will not be published to a package registry.

### GitHub distribution

Use the existing repository as the only distribution channel:

```sh
pi install git:github.com/samohovets/pi-terminal-bell
```

For reproducible installs, releases should also document a tag:

```sh
pi install git:github.com/samohovets/pi-terminal-bell@v0.1.0
```

Create semantic version tags and GitHub releases. Users upgrading between pinned releases explicitly install the newer tag.

## 6. Tests

Use Vitest with a tiny fake `ExtensionAPI` that captures registered handlers and an injected output object that records writes.

### Event registration

- registers `agent_start` and `agent_settled`;
- does not register `agent_end`, `turn_end`, or unrelated events.

### Bell emission

- a TUI run meeting the threshold writes once;
- the write contains exactly one byte, `0x07`;
- each completed eligible run produces one bell;
- repeated low-level starts before settlement do not reset elapsed time;
- timing state resets after settlement.

### Noise suppression

- a run just below the default threshold does not ring;
- a run at the threshold rings;
- a zero threshold rings immediately after settlement;
- settlement without a start fails quietly when the threshold is positive.

### Output safety

- `rpc`, `json`, and `print` never write, even with a TTY-like output;
- TUI with `isTTY: false` does not write;
- TUI with missing `isTTY` does not write;
- a synchronous output error is swallowed.

### Configuration parsing

- unset and empty values use 10 seconds;
- valid integer and decimal seconds are accepted;
- zero is accepted;
- negative, malformed, `Infinity`, and `NaN` values use the default.

## 7. README

Keep `README.md` concise—approximately 40–60 lines—with tasteful emoji use.

Recommended sections:

1. title and one-sentence description;
2. GitHub installation, with an optional pinned-tag example;
3. behavior: settled event, TUI-only, and 10-second default;
4. one-line threshold override;
5. Ghostty configuration examples;
6. `printf '\a'` setup test;
7. a short “Why BEL?” explanation;
8. MIT license.

Avoid compatibility matrices and Zed-specific setup. Link to Ghostty’s BEL and `bell-features` documentation instead.

Document that BEL may be silent or visual-only and that this is controlled by the user’s terminal configuration.

## 8. Implementation sequence

### Phase A — Scaffold

1. Confirm the GitHub remote and default branch.
2. Add a private `package.json`, `tsconfig.json`, and `.gitignore` if generated artifacts require it.
3. Install and lock development dependencies.
4. Add the MIT license after confirming the copyright holder.

### Phase B — Core extension

1. Define the BEL and output abstractions.
2. Implement threshold parsing.
3. Implement injected clock/output options.
4. Register `agent_start` and `agent_settled`.
5. Add TUI, TTY, duration, and write-safety guards.

### Phase C — Tests

1. Build fake event registration and output helpers.
2. Add lifecycle and exact-byte tests.
3. Add mode/TTY safety tests.
4. Add duration and environment parsing tests.
5. Run typechecking and tests until clean.

### Phase D — Package and documentation

1. Write the compact README with GitHub install commands.
2. Confirm the Pi manifest loads only `index.ts`.
3. Confirm no runtime dependencies are present.
4. Run a Pi extension-load smoke test without invoking a model.
5. Perform a manual Ghostty BEL test.

### Phase E — Release readiness

1. Verify repository metadata and clean Git status.
2. Test installation from a fresh local clone.
3. Push the implementation to GitHub.
4. Create the `v0.1.0` tag and GitHub release after all checks pass.
5. Test Pi installation from the tagged GitHub repository.

## 9. Validation commands

```sh
pnpm install
pnpm typecheck
pnpm test
pnpm check
pi -e . --list-models
printf '\a'
git diff --check
git status --short
```

After pushing a release candidate, also test:

```sh
pi -e git:github.com/samohovets/pi-terminal-bell@v0.1.0 --list-models
```

Manual integration validation should run Pi in Ghostty, execute work lasting longer than the threshold, and confirm that exactly one terminal bell occurs only after all automatic continuation has settled.

## 10. Definition of done

- One BEL is emitted after an eligible `agent_settled` event.
- No BEL is emitted from `agent_end` or turn-level events.
- No terminal bytes are written in RPC, JSON, print, or redirected-output scenarios.
- Short runs are suppressed by default and the threshold can be set to zero.
- Runtime has no dependencies, timers, child processes, or platform-specific branches.
- Unit tests and strict typechecking pass.
- Pi can load the extension directly from TypeScript.
- Pi loads the package from both a local checkout and the tagged GitHub repository.
- README installation instructions use the GitHub repository and correct release tag.
- Ghostty behavior and terminal-controlled audibility are documented accurately.

## 11. Explicitly deferred

- OSC 9/99/777 desktop notifications;
- OS-native notification tools;
- focus tracking or focus stealing;
- permission/input-required detection;
- periodic reminders;
- commands and persistent settings;
- terminal auto-detection;
- tmux configuration or passthrough handling;
- telemetry.
