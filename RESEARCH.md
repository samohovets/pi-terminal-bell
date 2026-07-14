# 🔔 pi-terminal-bell research

## Recommendation

Build **`pi-terminal-bell` as a tiny, terminal-native extension**:

> Pi emits one standard BEL character. Your terminal decides whether that means sound, a title badge, a border, dock attention, or nothing.

No OS-specific scripts, OSC protocols, dependencies, or Zed-specific behavior.

## Why it’s better than `zed-notify`

[`zed-notify`](https://github.com/ssdiwu/zed-notify/blob/a0a1bd07278063e6912de12674db5c411b3599ab/index.ts#L1-L7) is admirably small, but:

| `zed-notify` | `pi-terminal-bell` |
|---|---|
| Uses `agent_end` | Uses `agent_settled` |
| May ring before retries or follow-ups | Rings only when Pi is truly waiting |
| Writes in every Pi mode | TUI + real TTY only |
| Focused on Zed configuration | Works through the terminal standard |
| Rings after every run | Optionally suppresses trivial short runs |
| Long, Zed-specific README | Short, terminal-oriented README |

`agent_settled` is especially important: Pi documents it as the event after retries, compaction, and queued continuations have finished.

## Product principles

### 1. BEL is the feature

Emit exactly:

```ts
process.stdout.write("\x07");
```

BEL means “raise the user’s attention”—not necessarily “make a sound.” That distinction is central to [Ghostty’s documentation](https://ghostty.org/docs/vt/control/bel).

The terminal remains responsible for accessibility and presentation.

### 2. Avoid OSC and desktop-notification backends

OSC 9/777/99 and `osascript`, `notify-send`, PowerShell, etc. create:

- inconsistent terminal support;
- tmux passthrough complications;
- duplicated notifications;
- payload sanitization concerns;
- much more configuration and documentation.

Other Pi notification packages already cover that larger scope. This package can stand out by being **small, native, and predictable**.

### 3. Don’t implement application-level focus detection

macOS process-name checks are inaccurate with multiple terminal windows. DEC focus reporting adds terminal state and input-handling complexity.

Ghostty already makes its `attention` behavior focus-aware. Let the terminal do its job.

### 4. Prevent notification fatigue

The Claude Code discussion correctly separates:

- **“I’m done”** — routine completion
- **“I need you”** — blocked on permission/input

Pi currently exposes a reliable completion event, but no universal “permission dialog opened” event. We should not pretend we can identify that state.

For v1, notify only on completion. A small minimum-runtime policy—perhaps **10 seconds**—could avoid bells for trivial answers:

```sh
PI_TERMINAL_BELL_MIN_DURATION=10
```

Alternatively, the purest v1 can ring after every settled run and leave filtering entirely to the terminal.

## Minimal architecture

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("agent_settled", (_event, ctx) => {
    if (ctx.mode !== "tui") return;
    if (!process.stdout.isTTY) return;

    process.stdout.write("\x07");
  });
}
```

For testability, inject the output stream through an exported factory while keeping the default export equally small.

### Tests worth having

- registers `agent_settled`, not `agent_end`;
- writes exactly one `\x07`;
- does nothing in `rpc`, `json`, and `print`;
- does nothing when stdout is redirected;
- tests runtime-threshold behavior, if included;
- verifies the Git package loads only its declared extension.

## Ghostty experience 👻

Ghostty’s current defaults enable `attention` and `title`, depending on version and platform. A quiet visual setup could be documented as:

```ini
bell-features = attention,title,border
```

Users wanting the system alert can opt in:

```ini
bell-features = system,attention,title
```

Verification remains pleasantly universal:

```sh
printf '\a'
```

Relevant reading:

- [Ghostty BEL](https://ghostty.org/docs/vt/control/bel)
- [Ghostty `bell-features`](https://ghostty.org/docs/config/reference#bell-features)
- [Using the bell as a modern notification](https://anarc.at/blog/2022-11-08-modern-bell-urgency/)
- [Claude Code attention discussion](https://github.com/anthropics/claude-code/issues/36850)

## README direction

Aim for roughly 35–50 lines:

```md
# 🔔 pi-terminal-bell

A tiny Pi extension that rings your terminal when Pi is ready.

## Install

pi install git:github.com/samohovets/pi-terminal-bell

## How it works

Pi emits one standard BEL character after it fully settles.
Your terminal decides what happens next: sound, badge, border,
desktop attention—or nothing.

## Ghostty 👻

bell-features = attention,title,border

Test your setup:

printf '\a'

## Why BEL?

One byte. No dependencies. Works through SSH and terminal
multiplexers. Your terminal keeps control of accessibility and sound.

## License

MIT
```

## Suggested v1 scope

- ✅ `agent_settled`
- ✅ TUI/TTY safety
- ✅ one BEL
- ✅ optional minimum-runtime threshold
- ✅ compact README with Ghostty example
- ✅ unit tests and a Git-installable Pi manifest
- ❌ OSC notifications
- ❌ native OS APIs
- ❌ focus stealing
- ❌ terminal auto-detection
- ❌ periodic reminders
- ❌ pretending Pi exposes permission/input events
