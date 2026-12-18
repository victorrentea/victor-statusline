# Victor's Claude Code Status Line

Reference for the custom status line rendered at the bottom of every Claude Code
turn. The canonical script lives at `~/.claude/statusline-command.sh` and is
wired up in `~/.claude/settings.json`; its **full source is embedded at the
bottom of this file** (so it ships with the course materials and students get the
exact status bar to then polish):

```json
"statusLine": { "type": "command", "command": "/Users/victorrentea/.claude/statusline-command.sh", "refreshInterval": 1 }
```

The bar has a sibling that is **not** a status line at all and is wired into the
same file: `~/.claude/hooks/quota-gate.sh`, the request gate that suspends a
terminal when the subscription's 5-hour or weekly window runs out and releases it
when quota comes back. The bar only *draws* that state (`💤`, §2 and §4); the
hook is what produces it, and it needs its own `hooks` entry — see
"Wiring the gate" in §2. It and its two supporting scripts are **embedded
verbatim at the bottom of this file** as well, after the status line's own
source, so a single markdown file still reproduces the whole setup.

Claude Code pipes a JSON blob to the script's stdin on every render (once per
second, `refreshInterval: 1`); the script prints one line. This file documents
what that line means **and** the engineering lessons baked into the script.

> **Keep this in sync.** The script carries a maintenance rule in its header:
> *whenever the script changes, this markdown must be updated in the same change.*
> Treat the two as one unit — a behaviour change that isn't reflected here is a
> bug in the change, not a follow-up.

## Example

Actively working, current turn already billing (the flower is **animated**: it
blooms `·` → `✢` → `✳` → `✻` → `✽` and closes again, one frame per second, the
same spinner Claude Code draws in front of "Working…"):

```
Opus 5xh 50K ↗98% / 4h47 ✻0.5 ⊂ $25 ai · +24=70% / 1d1h
```

Idle, waiting on you (note the ticking "-N" clock and no flower):

```
Opus 5xh 50K 98% / 4h47 $0.1 -3m ⊂ $25 ai · +24=70% / 1d1h
```

Just after you hit Enter, before the first response has billed anything — **no
turn price at all**, only four stars holding its place:

```
Opus 5xh 50K · 98% / 4h47 · ★★★★ ⊂ $25 · ai · +24=70% / 1d1h
```

Idle long enough that the prompt cache is gone. The loss is priced either way;
what changes with the amount is whether it moves. Below $2 it just sits there:

```
Opus 5h 170K · ↑87% / 1h41 · $7.8 (>1h⇒+=$1.6) ⊂ $10 · ai · +15=82% / 3wd8h
```

Above $2, `220K`, `>1h` and `$2.1` turn **steady red** together (§1.1); they
used to blink, and stopped on 7 Oct 2026 — the colour alone is the alarm:

```
Opus 5h 220K · ↑87% / 1h42 · $1.5 (>1h⇒+=$2.1) ⊂ $23 · ai · +15=82% / 3wd8h
```

Five-hour quota nearly exhausted and confirmed by the account: `quota-gate.sh`
has parked this terminal. The arrow is the next live check; the duration is
time until the window resets:

```
Opus 5h 3%💤 → 21:15 / 4h51 · ai · +15=82% / 3wd8h
```

The same gate also parks at **1% or less weekly quota** — the account-wide
budget or a per-model cap, whichever runs out first — but marks the weekly cell
instead. Its wake clock is the next five-minute live quota probe, not a blind
multi-day sleep to the cached reset:

```
Opus 5h 60% / 3h22 ai -6=0%💤 → Fri 17:08 / 7h
```

Five segments: **model/effort/context**, **5h quota + burn-rate**, **spend**,
**location**, **7-day quota**. Two of them — the 5h quota and the location — sit
on a **colour chip**, a painted background block, and a chip is its own
separator: those cells have no `·` around them, only a space. The result is a
**zebra**, plain / chipped / plain / chipped / plain, which the eye sorts before
it has resolved a single glyph. There is **no leading emoji** on the model
segment.

**The order is by how fast each figure moves.** The model line is fixed; the 5h
window and the spend move within a single turn; the folder changes when you
`cd`; the weekly figure barely moves at all. Reading left-to-right you can stop
as soon as you have what you came for — and the most static segment is the one
that falls off the right edge first on a narrow terminal.

**`·` separates *unpainted* segments; `/` joins readings of the *same* window;
`⊂` says one figure is part of the next** — the 5h pair `↗98% / 4h47`, the
weekly triple `+24=70% / 1d1h` (pace, then what's left, then how long the window
has to run), and `$0.5 ⊂ $25` / `$312 today ⊂ $2152`. The `·` is there because
two runs of plain text a space apart read as one run; where a segment is
painted, it has nothing left to do — which is why neither chipped cell carries
one (§2, §5). It used to be a `|` here and a bare space or a `·` elsewhere;
three dividers meaning the same thing was two too many (22 Nov 2026), and the
dot is the lightest of them.

---

## 0. The remote-control dish — `📡`

The very first glyph, present only while **/remote-control is on** for this
session — i.e. while it can be driven from claude.ai or the phone app. With half
a dozen identical terminals open, *which one did I bridge?* otherwise has no
answer short of scrolling back to the `/remote-control is active` line.

The signal is Claude Code's own presence file, `~/.claude/sessions/<pid>.json`,
which carries a `bridgeSessionId` exactly while the session is bridged. `<pid>` is
`$PPID` — the same handle the mic's tty lookup below uses — so it is one builtin `read` of a
one-line file and no fork, on a bar that re-renders every few seconds.

Bare, not on a badge like the mic below: it is a standing mode, not a target the
eye has to find in a hurry, and it sits at column 0 where nothing competes with it.

## 0. The kamikaze badge — `☠️`

A ☠️ alone on a red badge (no word beside it), in front of the model name, present only when this session has
been told to **close its own Terminal window once the task lands** (the
`close-terminal` skill, triggered by "kamikaze").

The window is about to vanish with its scrollback, so the row has to warn
whoever glances at it not to leave anything there they still want to read. The
same ☠️ marks that session in Walkie Talkie's session menu.

**No new marker.** A PostToolUse hook on the `Skill` tool already appends every
loaded skill's name to `/tmp/claude-skills-<session_id>.txt`; the badge is a
line ending in `close-terminal` in that file. It appears the moment the skill
loads — and earlier still: the UserPromptSubmit hook `~/.claude/hooks/kamikaze-skull.sh`
writes the same line as soon as a prompt contains "kamikaze" (any case), before the
model does anything. It is read with a builtin `read` loop, not `grep`, so it costs no
fork on a bar that re-renders every second.

## 0. The bound-session microphone — `🎙️`

A white-on-red badge in front of the model name, present only when **Walkie
Talkie is bound to this exact session**.

The relay's chip already says where the dictation goes, and it says it *beside
the cursor* — the one place Victor is not looking while an agent works, and which
macOS hides the moment he touches the keyboard. In a screen of identical
terminals that left *which of these is bound?* with no answer anywhere in the
window itself. This bar is always at the bottom of the right terminal, so it is
the receipt that cannot be missed.

**On a background, not as a bare emoji.** A lone 🎙️ is one more glyph in a row
already full of them — there and unseeable, the same failure the relay's own
selection row had once. A space either side makes it a badge: the eye finds it
without reading the row.

**Yellow means aimed here.** The one fact the relay publishes — this is the
session its words would come to — on the one row that is always on screen. Black
on the 226: yellow that bright cannot carry white text, and a badge that has to
be squinted at is the failure the background was added to fix.

The marker is one line with one word — `ttys006` — read with a single
`read -r _bt`.

**The tty is the only handle both sides hold**, which is §5.1's argument run
backwards. The relay binds a Terminal tab by tty and writes it to
`~/.walkie-talkie/bound-tty`; this bar resolves its own the same way the cwd
publisher does — from **`$PPID`**, since Claude Code spawns this script without a
controlling terminal of its own but keeps one itself. A tmux pane publishes the
*client's* tty, which is the outer tab and not the pty the agent is on, so it
fails to match rather than matching the wrong session; a blind-paste target has
no tty at all.

**A file, not the relay's `GET /target` route that already answers this.** The
bar re-renders every second in every open session, and an HTTP call on that beat
is exactly the per-second cost §"Making `refreshInterval: 1` affordable" exists
to avoid.

**The fast path is a file that is not there.** Nothing bound — the ordinary state
— costs one failed builtin `read` and no fork. The `ps` runs only when a binding
exists *and* this session's tty has not been resolved yet: once per session,
memoised in `~/.claude/cwd/.tty-$PPID` beside the cwd markers.

**The relay clears the marker at launch and at quit**, so a relay that was killed
rather than quit cannot leave a microphone on a row with nothing behind it. The
badge is only worth anything if it can be trusted.

## 1. Model & context — `Opus 5xh 50K`

| Piece | Meaning | Source (stdin JSON) |
|-------|---------|---------------------|
| `Opus 5` | model display name (with ` context)` trimmed to `)`) | `.model.display_name` |
| `xh` | reasoning effort, abbreviated lower-case (`l`/`m`/`h`/`xh`/`max`), glued straight onto the name before any `(size)` | `.effort.level` |
| `50K` | absolute context tokens used (blue) = `used% × size` | `.context_window.used_percentage` × size |
| `/200K` | context window size — **omitted on Opus and Fable**, whose window is always 1M | model's `(size)` suffix, else `.context_window.context_window_size` |

- The effort letters carry **no separator**. It used to read `Opus 5/XH`, and
  that slash was a delimiter solving a problem that does not exist: the effort is
  always a trailing letter or two and no model name ends in one, so nothing was
  ever ambiguous. All it did was put a stroke of noise on the first thing the eye
  lands on — and split *one* thought ("which brain, at what setting") into two.
- **The letters are lower-case**, and that is what makes the gluing safe.
  `Opus 5XH` and especially `Opus 5M` read as part of the *name* — a model called
  5M — which is precisely the misreading a capital `M` invites on a line that
  also prints `66K/200K` two cells later. `Opus 5m` cannot be read that way: a
  lower-case tail is visibly a modifier hanging off the name instead of
  competing with it.
  `max` stays spelled out; `m` is medium, and a silent collision between the
  cheapest and the most expensive setting is the one abbreviation that must never
  happen.
- The absolute token count (`50K`) is rendered **blue** when there is nothing to
  worry about — and turns **red/orange** when there is (§1.1).
- **On Opus and Fable the window size is not printed at all** — neither the
  `(1M)` the display name arrives with (`Opus 5 (1M context)`,
  `Fable 5.1 (1M context)`), nor the `/1M` after the token count. Both families
  only ever run at 1M here, so both labels were repeating, on every render of
  every session, a fact that was never in doubt; the segment reads
  `Opus 5xh 330K` or `Fable 5.1h 330K`, and 330K against a window you already
  know is the whole message. It survives everywhere it is still a variable:
  **Sonnet keeps `/200K`**, because a small window is exactly the case where
  "how much room is left" needs its denominator spelled out, and any other
  family on a 1M window keeps `/1M`. An Opus or Fable deliberately run at 200K
  would keep its label too — the suffix is dropped only when it is the one that
  says nothing.
- The explicit `• N%` follows the same line: it is **dropped on any 1M window**,
  where the ratio is self-evident (`330K` out of a million, or the `used/size`
  pair spelling it out), and **kept on smaller windows**, where it is not. There
  it turns **orange ≥ 65%** and **red ≥ 95%**.

### 1.1 The blink

The token count alternates its **foreground** between a warning hue and the
terminal's normal colour, **one second on, one second off**, in three cases, in
priority order:

| Trigger | Colour |
|---------|--------|
| the cached prefix has **expired** (idle ≥ TTL, §3.1) | red / normal |
| it is **about to expire** (idle ≥ 0.8 × TTL) | orange / normal |
| context is simply **enormous** (> 300K tokens) | red, **static** — on Opus/Fable **orange** > 300K, red only **≥ 650K** |

The first two **also colour the `-N` clock and its `+=$…` price**, in the
same colour, and that pairing is the entire point: the clock
says how much time the cache has left, the token count says how much that cache
is *worth*, and the price says it in money. Each alone answers a fraction of "is
sitting here about to cost me a dollar", which is why they light up together
rather than separately. The third trigger is standalone and does **not** touch the clock —
an oversized context is a standing fact, not an event, and there is nothing to
do about it mid-turn.

On Opus and Fable the size rule is split in two. Their window is always 1M, so
300K is a third of the room — worth a glance, not an alarm — and a flat red
there cried wolf for most of every long session. They turn **orange** above
300K and keep **red** for **650K** and up, where compaction is genuinely close.
Every other model keeps the single red step at 300K.

Two deliberate choices:

- **Two states, not a gradient.** This replaced a six-step background ramp that
  breathed from black up to full hue and back over a 6-second cycle. It had the
  failure mode of every gradient pressed into service as an alarm: adjacent
  frames differ so little that the movement only registers *if you are already
  looking at it* — precisely the case where you did not need to be told. A hard
  on/off is unmissable in peripheral vision, which is the only place this warning
  is ever actually seen.
- **Foreground, not background.** Losing the wash gives the digits back the
  terminal's own contrast instead of white-on-dark-red, and on the off-beat the
  text is simply *normal* — fully legible half the time by construction, so the
  figure never has to be read through the alarm.
- **Only the variables blink.** In `(-51m > 5m⇒+=$1.7)`, the parts that
  move are `-51m` and `$1.7`. The scaffolding around them (`> 5m`, `⇒+=`)
  says how to read those two figures and holds still; blinking it too
  just widened the flashing block into a bar of moving text you had to wait out.

### Reporting and alarming are two different thresholds

The **price is always reported**. Every expired or expiring cache prints its
`(…⇒+=$…)`, at any size, because that figure answers a question you may be
asking on purpose — *what did stepping away just cost me?* — and a number
withheld below an arbitrary line makes the bar useless for checking.

The **blink** is the part that is rationed: it only starts once losing the cache
would cost more than **$2** (`CLAUDE_MISS_FLOOR` to change it). So a cheap miss
sits there in plain text and a dear one starts moving:

```
… · $7.8 (>1h⇒+=$1.4) ⊂ $10 · …    ← states the loss, stays still
… · $7.8 (>1h⇒+=$2.1) ⊂ $10 · …    ← ">1h" and "$2.1" turn red
```

The alarm threshold used to be a flat 100K tokens, which is the wrong unit: what
makes a miss worth interrupting you over is the **money**, and the same 100K on a
1h TTL is ~19c of Haiku and ~78c of Opus 5.5. It is the *same* figure the bar is
already printing, so the rule explains itself on screen — you see a blinking
`⇒+=$2.1` beside a still `⇒+=$1.4` and the reason is the number itself,
not a token count you would have to convert in your head.

`cache_phase()` therefore knows nothing about money — it answers a pure question
about *time*. Folding the threshold into it made the cheap case indistinguishable
from "the prefix is fine", so the clock could not report a $1.40 miss it knew
perfectly well had happened. Callers ask `cache_phase()` what the state is, then
ask `miss_big()` whether to shout about it. The **context counter** asks both,
which is why it can stay quietly blue while the clock beside it reports a
sub-threshold loss.

The one figure never printed is `$0.0`: below 5 cents it rounds to zero, and a
price of zero says less than no price at all.

Where the blink threshold actually falls, per model — in tokens that would be
**rebuilt**, i.e. the live context minus the ~25K system prefix a cold start
still reads back (§3.1). Below these the price is still printed, just calmly:

| Model (input, read) | 5m TTL | 1h TTL |
|-------|----------------|----------------|
| Fable 5.1 ($10, 0.025×) | ~163K | ~101K |
| Fable 5 ($10, 0.1×) | ~174K | ~105K |
| Opus 5.5 ($4, 0.05×) | ~417K | ~256K |
| Opus 5 / 4.x ($5, 0.1×) | ~348K | ~211K |
| Sonnet 5 / 5.5 ($2, 0.1×) | ~870K | ~526K |
| Sonnet 4.x ($3, 0.1×) | ~580K | ~351K |
| Haiku 4.5 ($1, 0.1×) | never (1M caps out at $1.15) | ~1.05M — never |

Haiku never blinking is the rule working, not a bug: a rebuilt Haiku prefix costs
less than a dollar even at a full 1M window, so there is no decision to interrupt
for — and the price is on screen anyway if you want to look. A bar that blinks
during cheap sessions is a bar you stop reading.

Implementation note: the counter is emitted into the segment as a literal
`@@CTX@@` placeholder and substituted at the very end of the script, because
whether it should sit still or blink depends on the prompt-cache TTL and the
idle age — neither known until the transcript has been parsed, a hundred lines
further down. Substituting last keeps layout in the layout block and the blink
rule next to the rest of the cache logic. The substitution is plain shell
parameter expansion, not `sed`: `$ctx_render` is full of ESC and `&` bytes that
`sed`'s replacement syntax would mangle.

---

## 1.2 Subagents in flight — `+2×O5h +S5m`

Glued onto the model segment while subagents are running, and absent otherwise:

```
Opus 5h 60K +2×O5h +S5m · ↓48% / 4h44 · $0.3 -2m ⊂ $1.1 · victor-statusline · -1=-1% / 0m
```

Two Opus-5 agents at high effort plus one Sonnet-5 at medium. Each group is
`+N×<model><effort>`, the `N×` dropped when the group is a single agent, biggest
group first. It reads as a sum added onto the session's own model — no braces,
the count in front like a coefficient, a space then `+` between groups — because that
is what it is: the extra brains working on top of this one. The space is there
because `+2×O5.5h+2×S5.5m` runs together into one token: the eye can't tell where
one group's effort letter ends and the next group's count begins. (It used to be
`+{O5h×2,S5m}`, which put the count after the model where the eye reaches it
last, and spent two columns on braces that said nothing.)

**Why it exists.** Claude Code's own agent list under the bar names the agents
and shows their progress, but never says which model any of them got — and that
is the fact that decides what a fan-out costs and how good its answers will be.
The same `Task` lands on Opus, Sonnet, Fable or Haiku depending on the agent's
frontmatter, an explicit `model` override at the call site, or the configured
default subagent model, and none of those three is visible anywhere on screen.
A 24-way fan-out on Fable and a 24-way fan-out on Opus look identical while they
run and differ by an order of magnitude on the bill.

**Grouped, not listed.** One line per agent is a roster; the bar has room for
the *shape* of the fan-out, which is what you actually act on. `+21×F5.1h +3×O5h`
says "the bulk of this is Fable, with three Opus stragglers" in seventeen columns.

**Where the data comes from.** Files Claude Code already writes, under
`<transcript-dir>/<session-id>/subagents/`:

| File | Carries |
|------|---------|
| `agent-<id>.meta.json` | `toolUseId` *or* `name`, `agentType`, the *requested* model alias, `parentAgentId` for a nested agent |
| `agent-<id>.jsonl` | the agent's own transcript: `message.model` and `effort` |

The alias in the meta file (`"model":"opus"`) is a stand-in used only for the
seconds between spawn and the agent's first completed response — it names a
family, not a version, and it is absent entirely when the agent inherits. Once
the agent's own transcript exists it says exactly what it got
(`claude-fable-5-1`, `high`), and that supersedes the guess. Effort falls back
to *this* session's level, because that is what an agent inherits unless its own
definition overrides it.

A model with no reasoning-effort setting at all — Haiku — writes no `effort`
field, and renders bare: `+2×H4.5 +S5h` is two Haiku 4.5 agents and one
Sonnet 5 at high. This was found by running the thing: requiring `effort`
alongside `model` when reading an agent's transcript meant every Haiku agent
failed to resolve, was never cached, and fell back to the alias — rendering as
`Hh`, which loses the version *and* claims an effort level Haiku does not have.

**Who is still running** is the only hard part, and it is a race between two
clocks. An agent *stops* when the transcript it reports to records the fact —
the session's own transcript for an agent the session spawned, the *parent
agent's* transcript for an agent spawned by an agent:

- a **synchronous** `Task` is done the moment its `toolUseId` shows up as a
  `tool_result`;
- an **async** agent is done when a task-notification carries its id in a
  `<tool-use-id>` block;
- either one is *also* done when a notification names it in a `<task-id>` block,
  which is the same stop seen through its other id;
- the one `tool_result` that does **not** mean done is the *"Async agent
  launched successfully"* receipt, which lands at spawn time.

So the scan splits each transcript line on the `"tool_use_id":"` delimiter and
discounts that receipt chunk alone, instead of skipping the whole line — one
user turn can batch a synchronous result and an async launch together, and
skipping the line would lose the real result sitting next to the receipt. The
`tool_use` block that *starts* an agent carries the same id under `"id"`, never
`"tool_use_id"`, so a spawn can never read as a completion.

**A forked skill has no `toolUseId` at all.** A slash-command run in the
background — `/code-review` answering as `@code-review-2` under the bar — is an
agent like any other and writes the same two files, but its meta file carries a
`name` and no `toolUseId` whatsoever:

```json
{"agentType":"general-purpose","description":"/code-review origin/main",
 "name":"code-review-2","spawnDepth":1,"requestShape":"background"}
```

Keying the scan on that one field dropped such an agent before it was ever
counted, and the chip stayed blank through an hour-long review while the native
list showed the agent working (15 Sep 2026). So the key is the `toolUseId` when
there is one and the `agentId` when there is not: all the scan needs is the
string the reporting transcript will use when this agent stops. For a forked
skill that string is the `<task-id>` of its notification — its `<tool-use-id>`
belongs to the `Skill` call that launched it, not to the agent. The `<task-id>`
rule is applied to every agent, not only these ones: an ordinary async agent's
notification carries both ids, so the extra rule costs nothing and gives that
stop an independent witness.

**Nested agents count.** An agent spawned *by* an agent writes its two files
into the same `subagents/` directory, with `"spawnDepth":2` and a
`"parentAgentId"`. It stops into its parent's transcript, not the session's:
a synchronous child returns as a `tool_result` there, and an async child's
notification is delivered there (and, as it happens, queued through the
session's transcript as well). So the scan tails the session transcript *plus*
the transcript of every parent agent named by a fresh nested agent, and
markers carry absolute timestamps, so the order the tails are concatenated in
does not matter.

**A stop is not final — and that is what every earlier version of this scan
got wrong.** An async agent whose turn has ended and been notified is woken
again: by a `SendMessage` from whoever spawned it, or, with no one's hand on
it, by a background task of its own returning — a `run_in_background` Bash or
a child agent re-invokes it when it finishes, exactly as they re-invoke the
main session. Seen on 20 Sep 2026: a nested agent notified *completed* at
18:53, was woken by its own background screenshot sweep thirty seconds later,
and worked ten more minutes to a second *completed* — while the chip read
`+F5.1m` for the parent alone and Claude Code's list under the bar showed
two agents. The previous design remembered a marker as permanent and looked
for a `SendMessage` to undo it; a wake with no `SendMessage` had no witness at
all. (The 13 Sep 2026 incident — one agent resumed seven times over three
hours, the chip showing one agent while the native list showed two — was the
`SendMessage` kind of the same blindness.)

**So the two clocks.** Every wake, of any kind, from anywhere, appends lines to
the *agent's own* transcript; every stop stamps a marker into the transcript it
reports to; both carry ISO timestamps. An agent is idle exactly when its latest
stop-marker is at least as recent as the last line it wrote — anything written
after that marker means it is running again, and it will earn a newer marker
when it stops again. That is one comparison per agent: no line ordering, no
resume detection, no assumption that a marker is monotonic. The agent side is
one `tail -q -n 1` over every fresh transcript (each line names its `agentId`,
so no per-file bookkeeping); the newest UTC timestamp on a line is taken as the
line's own, because a line may *quote* older ones — a tool result that dumped a
transcript, a report that mentions a time — and none of them can be later than
the line itself. `CLAUDE_SUB_SLACK` (5 s) covers the interval between an agent's
final write and the harness stamping its stop (0.1–3 s observed); a wake inside
that window is missed only until the agent's next line lands, seconds later.

The mtime filter (`CLAUDE_SUB_STALE`, 900s) is only a floor against corpses: an
agent killed with Esc, or orphaned by a crash, may never get a marker, and with
no cutoff it would sit in the chip forever.

**A marker found once is remembered** with its timestamp, one `key stamp` line
in `/tmp/claude-statusline-agentdone-v2-<session>.txt`. Only the last
`CLAUDE_SUB_TAIL` bytes (2 MB) of each scanned transcript are read, and a marker
does not stay inside that window: a busy session writes past it, the marker
scrolls out, and from that render on the scan can no longer tell that the agent
ever stopped — it would report it live until the mtime floor buried it a
quarter of an hour later, precisely the thing this segment exists to prevent
(10 Sep 2026: one async agent, notified, its five `<tool-use-id>` markers
sitting 2.2 MB from the end of a 7.6 MB transcript). Raising `CLAUDE_SUB_TAIL`
is not the fix — *any* fixed window is outrun by a long enough session. So the
stamp is written down the first time it is seen, merged with whatever the
window still holds, newest wins, and a line is appended only when a stamp is
newer than the remembered one, so the file grows by one line per stop and never
repeats itself. Remembering is safe because the comparison is against the
agent's own last line, never against the cache alone: a remembered stop cannot
hide a later wake.

**Cost.** Model and effort never change for a given agent, so they are resolved
once and cached in `/tmp/claude-statusline-agents-v1-<sid>.txt` for the rest of
the session; without that, a 24-way fan-out re-reads 24 agent transcripts every
refresh to learn something settled the first time. The directory is stat'ed in
one `stat(1)` call rather than one per agent, and the per-agent read stops after
40 lines (`nextfile`) because both facts are on the first completed response —
a long-running agent's transcript is megabytes, and none of it past the opening
entries says anything new about which model it is on. Measured on a real
24-agent session with a 1.1 MB parent transcript: **+80 ms** on a render that
otherwise costs 320 ms, and nothing at all for a session that never spawned an
agent (one `stat` on a directory that is not there).

---

## 2. Quota & burn-rate — `↗98% / 4h47`

Tracks the rolling **5-hour** rate-limit window.

### Plans with no 5-hour window — the cell disappears

Since 2026-10-31 the account's plan has no 5-hour window: the usage endpoint
answers `"five_hour": null` and sessions stop sending `rate_limits.five_hour`.
Before this was handled, the bar kept the last 5h reading it had ever seen and
showed it forever under the stale marker — a grey `100%?` for a window that no
longer exists. A `?` says "unconfirmed"; here the honest answer is "not a
thing", so the cell is **dropped**, not greyed.

The probe is what decides: a `null` five_hour in an otherwise good answer is
recorded in `quota.json` as `source: "none"`, and it outranks session readings
exactly like a probe reading does (see Hook 1), so a terminal idle since the old
plan cannot re-publish its frozen 5h figure and bring the cell back. If the plan
regains a 5h window, the next probe writes a number and the cell returns on its
own.

A related fix rode along: a render only counted as having seen *fresh* headers
when the payload had a 5h figure, so on such a plan the weekly reading could
never be fresh either. Freshness is now keyed on either window.

| Piece | Meaning | Source |
|-------|---------|--------|
| `↗` | burn-rate indicator (see below), colored, **leading** the number | derived |
| `98%` | quota remaining = `100 − used%` | `.rate_limits.five_hour.used_percentage` |
| `4h47` | time until the window resets (`HhMM`, or `Mm` under an hour) | `.rate_limits.five_hour.resets_at` |

### The cell sits on a chip, and the chip is what warns

The whole cell is painted on a **colour chip** — the second one in the bar,
alongside the folder's (§5) — and so it carries **no `·` on either side**; a
space and the chip's own edge do the separating. That is what makes the bar a
zebra rather than a fence of dividers.

The ground is **dark, in the window's own blue-grey family** (`60`, `#5f5f87`,
one step up from Nord polar night `#2e3440`), with the text left **light** on
it. A *pale* chip with dark text was tried first — the inverse of what shipped —
and it read as violent: this cell sits mid-bar, it is on screen every second of
every session, and a pale block there pulled the eye to it before anything the
eye was actually looking for. The folder chip is the loud one **on purpose**: it
changes per folder, so it has to be told apart from nineteen others. This one
never changes, so it only has to be *found*.

**Low quota is a change of ground, not of digits.** The block goes **dark amber
(`94`) under 15%** and **dark maroon (`88`) under 5%**, text staying `231`
throughout. It used to paint the two figures orange/red instead, and that never
actually worked: `↗98%` already ends in a colour reset from the arrow, so the
wrapping colour died before it reached the number it was meant to warn about. A
ground cannot be cancelled from the inside, and it changes the whole cell at a
glance rather than two digits within it.

Everything drawn *inside* the chip — the arrow, the `💤`, the stale `?` — carries
the ground along with its own colour and returns to the chip rather than to a
reset, because a reset would punch a hole straight through the block. The hues
are the bar's usual green/orange/red (they were tuned for a dark terminal, and
this ground *is* a dark terminal); only the grey climbs, `244` → `248`, since
`244` on a lifted ground stops reading as muted and starts reading as dim.

**There is no `left` label any more, on either figure.** The word used to trail
the pair (`98% / 4h47 left`), on the argument that one label could cover both
readings at once. It could — and it was still dead weight. Neither figure has
ever meant anything else here: a percentage that only counts down and a duration
that only counts down are both self-evidently remainders, and the word never
once resolved a real ambiguity. What it did do was cost five columns and wedge a
word between the segment and the next divider, on the segment that changes fastest
and gets read most. Dropped in both shapes — with a countdown (`98% / 4h47`) and
without it (`98%`). `/` is now the only separator left inside the cell; where the
cell itself ends is said by the chip's edge.

**The countdown is a duration, not a clock time.** `1h23`, not `1:23`. A colon
is how a wall clock is written, and this segment *has* a wall clock in it (the
reset hour), so `1:23` invited exactly one misreading: a time of day rather than
the time still to run. Unit letters cannot be misread that way. Under an hour it
was already `23m` and stays so — the `h` only appears when there are hours to
show — and the minutes stay zero-padded behind it (`1h05`) so the field does not
change width as the hour drains.

### Parked on 5-hour quota — `3%💤 → 21:15 / 4h51`

When a live account check confirms the 5-hour window is nearly exhausted,
`quota-gate.sh` parks the terminal until the next probe, at most five minutes
away by default. The quota segment shows both clocks explicitly:

| Piece | Answers | Source |
|-------|---------|--------|
| `💤` glued to the `%` | *is this terminal parked on this window?* | `five_hour` in `~/.claude/quota-park/<session_id>` |
| `→ 21:15` before the countdown | *when does it recheck the account?* | the wake epoch from that file, as a local 24h clock |
| `/ 4h51` | *how long until the advertised window reset?* | the five-hour `resets_at` |

The next check and the reset are different events. A plan upgrade or an early
allowance change can release the terminal at the next probe. The old, separate
sleep countdown would add a third duration without helping decide when the
terminal might resume. The moving reset countdown still shows that the render
loop is alive while the gate's `sleep` runs in a child process.

Every epoch-to-clock conversion goes through one helper that tries BSD `date -r`
first and GNU `date -d @` second, so the same file runs on macOS and on Linux.
The clock falls back to a short sleep countdown glued to `💤` if neither
spelling can resolve the wake epoch. Near the window reset, the gate may use
`resets_at` plus a buffer and jitter as its next deadline.

The marker is one line, `<wake-epoch> <window>`. A legacy marker containing only
the epoch means `five_hour`, so upgrading the renderer while an old gate is
already sleeping does not move its glyph to the weekly cell.

**The arrow leads, it doesn't trail.** In a left-to-right line the glance lands
on the first glyph of a segment, so that slot goes to the part you read *without
parsing digits* — the trend — and the exact figure follows for when you actually
care. Same principle drives the weekly segment (§4).

### Wiring the gate

The gate is not part of the status line and is not started by it. It is a hook,
registered on the **three events that immediately precede an API request**:

```json
"hooks": {
  "UserPromptSubmit": [
    { "hooks": [ { "type": "command", "command": "~/.claude/hooks/quota-gate.sh", "timeout": 605040 } ] }
  ],
  "PreToolUse": [
    { "hooks": [ { "type": "command", "command": "~/.claude/hooks/quota-gate.sh", "timeout": 605040 } ] }
  ],
  "PostToolUse": [
    { "hooks": [ { "type": "command", "command": "~/.claude/hooks/quota-gate.sh", "timeout": 605040 } ] }
  ]
}
```

**Why all three, when one would "work".** A hook can only hold a request that
has not been sent yet, and a turn can reach the next request from three
different places. `PostToolUse` is the tightest of them — the tool result is
already in hand and the very next thing that happens is a request carrying it,
so parking there wastes nothing. `PreToolUse` is the one that keeps a ten-minute
build or a `git push` from being launched a second before the window closes, only
to have its result sit unusable until the reset. `UserPromptSubmit` covers the
turn that ended in plain text, where there is no tool call to hang either of the
other two on. Registering only `UserPromptSubmit` — the obvious single choice —
gates the *start* of a turn and then lets a fifty-tool-call agentic run burn
through the boundary uninterrupted.

The hook takes no matcher: every tool, every prompt. It drains stdin and reads
the shared quota state (§"Cross-terminal quota state"). When that cache says a
window is low, the hook checks the account live before it can sleep. If the
probe fails, the hook lets Claude make its own request rather than blocking on
uncertain data.

**The timeout is the mechanism, not a safety margin.** `605040` seconds is a
week plus four minutes, and it has to cover the *whole* park, because Claude
Code kills a hook that overruns its timeout and then proceeds with the request
— precisely the outcome the gate exists to prevent. The figure is not the length
of one `sleep`: both windows sleep in ~5-minute hops between live probes (§4),
but it is **one hook process looping**, so what the timeout has to outlast is
the sum — up to a full weekly window. Left at the 60-second default, an
exhausted terminal would pause for a minute and then 429. The gate's own
`CLAUDE_QUOTA_MAX_SLEEP` (`604920` — the same week, two minutes less) is the
matching ceiling on the other side: a wake computed beyond it is declined and
logged rather than slept through, so the hook can never outlive its own
timeout.

**No `statusMessage`.** Claude Code shows a hook's `statusMessage` for every
run of the hook, not only a long one, and it is static text. The gate runs
before every request and lets ~all of them through in ~80 ms, so a
"💤 quota exhausted" message flashed in front of every prompt and tool call with
the quota nowhere near empty. The park is signalled by the `💤` glyph in the bar,
which is drawn from the park marker and so appears only while a terminal is
actually parked.

**Switches.** `CLAUDE_QUOTA_GATE=0` disables the gate without unwiring it —
useful when a long unattended run is *meant* to fail fast rather than sit for
five hours. `CLAUDE_QUOTA_MIN_PCT` (5) and `CLAUDE_WEEKLY_QUOTA_MIN_PCT` (1) are
the thresholds, `CLAUDE_QUOTA_PROBE_SECS` (300) the live re-check interval while
parked on either window (§4).

**On an API key there is nothing to gate.** The quota windows only exist on a
subscription; on an API key Claude Code sends `rate_limits: null` (the schema
says so in as many words), the state read yields no usable percentage, and the
hook exits `0` on its first pass — the same input that makes the bar drop both
quota segments entirely.

`claude/test-quota-gate.sh` in the repo drives the gate against fabricated
state — exhausted, nearly-exhausted, released-by-probe — so the wiring can be
verified without waiting for a real window to close.

### Burn-rate indicator

Compares how much **quota** is left against how much **time** is left in the
5-hour (18000s) window, so you can see at a glance whether you're spending
faster or slower than the clock:

- `quota_left = (100 − used%) / 100`
- `time_left  = seconds_until_reset / 18000`
- `r = quota_left / time_left`

| ratio `r` | meaning | arrow | color |
|-----------|---------|-------|-------|
| ≥ 1.5 | **much more** quota than time — big surplus | `↑` | green |
| 1.15 – 1.5 | **more** quota than time | `↗` | green |
| 0.87 – 1.15 | **on par** — spending in step with the clock | *(none)* | — |
| 0.67 – 0.87 | **less** quota than time | `↘` | orange |
| < 0.67 | **much less** — burning too fast | `↓` | red |

Bands are reciprocal-symmetric (1.5 ↔ 0.67, 1.15 ↔ 0.87) so surplus and deficit
are treated evenly. No arrow means you're on track.

### The grey `?` — an unconfirmed reading, `78%?`

`rate_limits` is a per-process cache, so a figure can be badly out of date
(*Cross-terminal quota state*, below). When no terminal on the machine has seen
the 5h numbers **change** for `CLAUDE_QUOTA_STALE_SECS` (default 900 s), the
segment drops to `78%?` in grey and **the arrow is withdrawn**.

The arrow has to be the first thing to go, and that is the whole point of the
marker. It is computed from quota-left over time-left, so a reading frozen early
in the window scores an enormous surplus and paints a confident green `↑` — the
bar's single most reassuring glyph — at exactly the moment it knows least. The
failure this fixes read `↑78% / 19m` while the account was at 100 % used:
not a wrong number politely displayed, but a wrong number **endorsed**. You
cannot have 78 % of a 5-hour budget left with 19 minutes to go unless you have
barely worked, and the bar was asserting both at once.

A stale figure is still the best one available, so it is still shown. What it
loses is the right to be believed. `< 15%` orange and `< 5%` red still apply on
top — a reading that says you are nearly out is safe to act on even when old;
one that says you have plenty is not.

**Quick mental check:** convert time-left to a percentage with
`minutes_left / 300 × 100`, then compare to the `%`. If they're within ~13% of
each other, you're on-par (blank). E.g. `4h47` = 287 min → 96% time left;
against `98%` quota that's `r ≈ 1.02` → on par (no arrow).

---

## 3. Spend — `✻0.5 ⊂ $25` / `$0.1 -3m ⊂ $25`

The spend segment shows **cost only** (no token counts). Three parts: the
**current/last turn**, a **separator that doubles as the turn-state indicator**,
then the **session total**.

| Piece | Meaning |
|-------|---------|
| `✻0.5` | cost of the **current turn** (one decimal) — the **animated flower stands in for the `$`** while it is still adding up |
| *(or)* `$0.1 -3m` | when idle: the finished turn's cost, `$` restored, + a ticking "-N" clock |
| *(or)* `★★★★` | right after Enter, before this turn has billed: **no figure at all**, four stars hold the slot — as wide as the figure they stand in for |
| `(2.7⏱)` | red — this turn **missed the prompt cache**; $2.70 of the turn's price was the extra paid to write the old prefix again instead of reading it (see §3.1). `(13⏱×2)`: the prefix was rebuilt **twice** in the turn, the second time by something you did not send (a peer message, a late task notification) |
| `⊂` | subset: the turn's spend is *contained in* the session's (see below) |
| `$25` | session total, **truncated** — one decimal under `$10` (`$0.3`), whole dollars from `$10` up, never below the turn figure |

Turn cost is shown to **one decimal**, truncated like the total: at this
granularity the second decimal was noise you never acted on, and dropping it
keeps the segment narrow. Truncated rather than rounded because the two figures
have to be cut the same way — see below.

**The total is truncated, never rounded, and its resolution follows its size.**
Truncation is the rule because the figure must not claim money that hasn't been
spent, and because it should only ever tick *upward*. The resolution shifts at
`$10`: below it one decimal, above it whole dollars, since `$25.40`'s cents are
beneath the resolution of any decision the number feeds. A flat `int()` was the
earlier rule and it broke the `⊂` relation on its own terms — a 30-cent session
rendered `✻0.3 ⊂ $0`, a subset visibly *larger* than the set containing it,
which is precisely the misreading the separator exists to prevent. The decimal
also matches the turn figure beside it, so the two are directly comparable
instead of being two different roundings of the same money. The widest form
below `$10` is `$9.9` — same five cells `int()` occupied, so nothing shifts.

**Neither figure may ever exceed the total beside it.** The containment sign
makes `turn > session` a contradiction printed on screen, and two ways of
cutting one number produce exactly that. Rounding the turn while truncating the
total renders a `$3.26` session spent in a single turn as `✻3.3 ⊂ $3.2`, so the
turn truncates too. Whole dollars above `$10` produce the same contradiction one
place up — `$12.75` spent in one turn is `$12.7 ⊂ $12` — so when the dollar
truncation would fall below the turn figure, the total keeps its decimal
(`$12.7 ⊂ $12.7`) instead. It stays truncated either way; only the *resolution*
drops back to the turn's, which is the resolution the pair needs to read as a
subset at all. That only happens when one turn is essentially the whole session
— the first turn, or a resumed one — so the wider cell is rare.

**The flower replaces the `$`, not the separator.** The currency sign is the one
cell in the segment carrying no information — you know the units — which makes it
the right cell to spend on the animation. The bloom then sits *directly on* the
number that is still growing rather than off to one side, so the figure it
qualifies can never be mistaken for the total, and nothing shifts width when it
starts or stops.

**The separator is `⊂`, in every state.** The two figures aren't siblings — one
is contained in the other, and a bullet says nothing about that while `⊂` states
it in a single cell: `$0.6 ⊂ $3` can only mean "this turn is part of that total".
Subset rather than the element-of `∈` it replaced, because the left-hand figure
is not one *member* of the total but a *portion* of it — the same kind of
quantity, a piece of the same money.

> **Token counts are no longer displayed.** The transcript is still parsed and
> deduped by `requestId` (see below), but that machinery now feeds only
> turn-state detection; `turn_tok` / `total_tok` / `abbr_tok()` are computed yet
> unused in the rendered line.

### How each number is derived

- **Session total** (`$25`) comes straight from `.cost.total_cost_usd`, which is
  authoritative and matches `/usage` "Total cost" (includes subagents). It's a
  running session total, truncated to one decimal below `$10` and to `int(cost)`
  from `$10` up. The `+1e-9` in that truncation isn't cosmetic: `0.3*10` is
  `2.9999999999999996` in binary floating point, so a bare `int()` would print
  `$0.2` for thirty cents — the same understatement the decimal was added to fix,
  one place further down.
- **Current/last-turn cost** — the transcript stores **no** per-message cost
  (`costUSD` is `null`), so it can't be read directly. It's the **delta** of the
  session total since the current turn began. A per-session state file at
  `/tmp/claude-statusline-turn-<session-id>.txt` records the cost snapshot taken
  when the latest user prompt first appeared; the turn cost is
  `current_total − snapshot`.

### The flower vs `-N` switch

**Three** states, driven by whether the agent is working **and** whether the
**current turn has actually billed yet** (`turn_cost > 0`):

- **working, nothing billed yet** (the 10–20 s between hitting Enter and the
  first response) → **four stars in place of the figure**: `★★★★ ⊂ $25`.
  The previous turn's price disappears the instant you press Enter.

  This is the one place where showing a number is worse than showing none. The
  turn-cost slot is the figure you glance at without reading its label, so a
  stale value there doesn't read as "the last turn cost $1.4" — it reads as
  "this is costing $1.4", and it does so for twenty seconds, every turn. An
  empty slot cannot be misread. The stars carry the only true statement
  available at that moment: counting has started, no figure yet. (The session
  total stays: it is still correct.)

  **A row of stars, not one flower** (changed 2026-09-30). This state used to be
  a single bare flower, and a single flower is exactly the glyph that, one beat
  later, stands in for the `$` in front of the live figure — so "nothing yet"
  and "a number is arriving" were the same shape at a glance. `★` (U+2605) is
  deliberately none of the bloom glyphs, and the row is a fixed string: never
  one star, never the flower repeated to pad the slot. It still pulses through
  the bloom colours, so the segment says "working" exactly as the flower did.

  **Four stars, because the figure is four cells** (changed 2026-10-05). `✳0.1`,
  `✻0.7` — a flower and three characters — is what lands in that slot when the
  first cost arrives, so four stars make the placeholder exactly as wide as the
  thing it holds the place of, and the session total does not move at all when
  the stars give way to the figure. The first version used seven, three cells
  wider than any first figure, and paid for it with a one-time settle: every
  turn, the total stepped three cells left the moment the first cost landed —
  the same "the number you are watching moves when it starts to matter" fault
  the `⊂` rule below exists to prevent. (A turn of $10 or more prints one cell
  wider, but that figure has long since replaced the stars by then.)

  The `⊂` **stays** through this state, even with nothing on its left. Dropping
  it — the earlier rule — meant that the instant the first cost landed the
  separator appeared from nowhere and shoved the session total two cells to the
  right, so the one number on screen moved exactly when it started to matter.
  Keeping it costs one glyph and keeps the segment's shape from one state to the
  next; and the claim is still true with the left side empty — whatever this
  turn ends up costing is contained in that total.
- **working AND turn has cost** → live figure with the flower **in the `$`'s
  place** (e.g. `✻0.5 ⊂ $25`) — it's still adding up. That cell carries no
  information anyway, so the bloom costs no width and nothing shifts when it
  starts or stops. There is
  **no `current` word**: a glyph that visibly moves already says "in progress",
  and it says it in one cell instead of eight. The frames are Claude Code's own
  spinner — `·` `✢` `✳` `✻` `✽` (U+00B7, U+2722, U+2733, U+273B, U+273D) —
  ping-ponged over a 9-step cycle keyed off `now % 9`, so the flower blooms and
  closes in sync with the "Working…" spinner above the prompt. Every glyph is
  single-cell, so the line never shifts width; `refreshInterval: 1` is what
  advances the frame, so the animation adds zero extra work per render.

  **The hue rides the same frame index — and stops at the glyph.** Each frame
  carries a colour from a five-step clay/salmon ramp (`BLOOM0`–`BLOOM4`, 256-colour
  180 → 174 → 173 → 209 → 202), so the flower opens and warms together, closes and
  cools together: one animation, not two that happen to overlap. The ramp travels
  *pale → saturated*, never dark → light, because a luminance ramp only works
  against a known background and this bar is read on a white IntelliJ terminal as
  often as on a dark one — `#ffd7af` disappears on white, `#444` on black, while
  saturation survives both. **The digits stay in the terminal's normal colour.**
  Colouring the figure too was the earlier rule and it defeated itself: the money
  is the thing you are trying to read, and a number whose hue changes every second
  is a number you keep re-reading to check whether the colour means something. It
  never did — the hue is a clock, not a verdict. The movement belongs entirely to
  the cell that carries no information; the figure holds still to be read.

  **The ninth frame is a literal `$`.** Since the flower is standing in for the
  currency sign, letting the real one surface once per cycle re-states what the
  glyph is replacing: the units flash back for a beat, and the animation stays
  honest about the slot it occupies. Single-cell like the rest, so the width
  still never moves.

  **Dropped on purpose: `∗` (U+2217).** Claude Code's spinner includes it, but
  it is a *math operator* while the rest are *Dingbats* — the font centres it on
  the math axis, so it sags below the baseline the others sit on and that one
  frame of the bloom visibly twitches. Five frames that hold still beat six that
  don't. A useful reminder that "same-looking glyph" ≠ "same vertical metrics":
  mixing Unicode blocks in an animation is how you get a wobble.
- **idle** → the finished turn's figure with its `$` back, a ticking `-N` and
  **no** flower. The minus already says it's the last turn.

  **The clock is a minus, not the word `ago`.** `-29m` says in one glyph what
  ` ago` said in four: a signed offset from now, the convention a diff or a
  timeline already uses. In a bar where every other cell is a number, a lone
  English word was the only thing asking to be *read* rather than seen — and it
  spent three cells in the one segment that also has to fit a price
  (`$7.8 (-51m > 5m⇒+=$2.1) ⊂ $10` is tight enough already). `>1h` keeps its
  own shape: the `>` points the same direction the minus would, and `->1h` would
  stack two symbols onto one meaning.

The just-finished turn's cost is still snapshotted as "previous turn" **before**
the baseline rolls forward (`prev_turn_cost` in the state file). It now only
surfaces in the rare *idle-but-nothing-billed* corner; the ordinary
just-hit-Enter window deliberately shows nothing instead.

## 3.1 Prompt-cache miss — the red `(2.7⏱)` on the turn price

```
Opus 5xh 200K · 98% / 4h47 · $5.2(2.7⏱) ⊂ $34 · ai · +24=70% / 1d1h
```

A red `(2.7⏱)` glued to the turn price means **this turn did not reuse the cached
prompt prefix** — it paid to build it again. Read it as a whole and its part:
**of this turn's $5.20, $2.70 was the rebuilt prefix**, and the $5.20 is in turn
part of the session's $34. While the turn is still running the flower stands in
for the leading `$` exactly as it does without a miss (`✻5.2(2.7⏱)`), so nothing
about the animation or the width changes.

**The price comes first, because the price is what the segment is for.** You look
here to find out what the turn cost; the miss is the footnote that explains part
of that figure. Writing the sum out ahead of it — `$⏱+2.7=5.2`, tried and
dropped — inverted the reading order: the eye met a small red number before the
one it came for, and had to walk an expression to arrive at the total. The
parenthetical says the same thing without ever standing between you and the
price. (An earlier attempt at the containment, the mirrored subset sign
`(⊃ $2.7 miss)`, lost for a different reason: you have to know the glyph.)

**Glued on, no space.** A parenthetical touching its number is a qualifier *of*
that number; one with a space in front of it is a separate item on the line. The
whole point is that the $2.70 is inside the $5.20.

The **red stops at the parenthesis.** `$5.2` is the ordinary turn cost and keeps
the colour it has in every other state — colouring through it would paint the
whole turn as the alarm, when the alarm is the $2.70.

**Why a glyph works here when it didn't before.** The very first version of this
marker was a bare red `!`, and it failed: `!` is an *alarm*, a mark that says
"react" without saying to what, so there was nothing to remember it by between
one sighting and the next — and a lone `!` beside a number reads as "big number"
long before it reads as "cache". That got replaced by the word `cache miss`, then
by `miss` alone (the word `cache` restated context the segment already carries —
the only thing this line can miss *is* the prompt cache). `⏱` now replaces the
word entirely, and the objection to `!` does not transfer: the stopwatch names
the **cause**, not the severity. What kills a prompt cache is a clock running
out; it is the same clock the `-N` reading two cells over is already counting;
the glyph *is* that clock.

It **trails** the figure, where a unit goes: `2.7⏱` reads as "2.7 worth of
clock" — one quantity with its kind named after it, which is precisely what it
is. Trailing also parks the two numbers you actually compare, `5.2` and `2.7`,
three cells apart instead of pushing a label between them.

The **price** is not optional. A bare `(⏱)` leaves you doing the subtraction
yourself to find out whether the miss was most of the turn or a rounding error on
it — and those two cases call for completely different reactions. The figure
carries no `$` of its own (`miss_num`, not `miss_cost`) because the price it hangs
off already printed one, and both numbers are the same money in the same units —
a second currency sign four cells later would be claiming otherwise.

**It is priced off the request that paid it** (2026-09-30):

```
lost tokens = min( $prev − what the first request still read back,
                   what the first request wrote )
miss $      = lost × input rate × (write multiplier − read multiplier)
```

- **Not the whole of `$prev`.** A cold start is never fully cold: the system
  prompt and the tool list (measured at 25–28K on every real miss here) are
  shared by every session and kept warm, so they are read back even after an
  hour away. Only the rest of the old prefix was rebuilt.
- **Never more than what it wrote.** That write also carries the new user
  message and the previous answer, which a cache *hit* pays to write as well —
  so the cap only matters when the prompt shrank (see compaction below).
- **At the bucket it was billed in.** The request's `cache_creation` says how
  many tokens went into the 5-minute bucket (1.25×) and how many into the 1-hour
  one (2×); the multiplier is their weighted mix, not the session's TTL guess.
- **At the model's own rates.** Input rate *and* read multiplier: the read is
  0.1× on most models but **0.05× on Opus 5.5** and **0.025× on Fable/Mythos
  5.1 and 5.2** (pricing page, 2026-09-30; Fable 5.2 is also cheaper per token,
  $8 instead of $10). The script picks both off `.model.id`
  (`claude-opus-5-5`) before the display name, x.5 before x, because
  `opus-5` is a prefix of `opus-5-5`.

What this replaced: `$prev` × a flat `$5 × 1.9` for anything called Opus. On a
real Opus 5.5 turn — 227,473 tokens cached, 25,144 read back, 202,810 written to
the 1h bucket — Claude Code billed the turn **$1.63**, and the bar printed
`$1.6(2.2⏱)`: a miss dearer than the turn it was a part of, which the `⊂`
reading of the segment says is impossible. Priced correctly the rebuild is
202,329 × $4 × (2 − 0.05) = **$1.58**, and the bar prints `$1.6(1.6⏱)` —
nearly the whole turn was the rebuild, which is the true story.

The same mistake came back with Fable 5.2, which had no price row of its own
and fell through to the generic Fable one ($10, read at 0.1×). A 506 K session
resumed after a day billed **$7.76** for the whole turn while the bar printed
`$7.7(9.2⏱)`. At the real rate (483,355 × $8 × (2 − 0.025)) the rebuild is
**$7.63**, and the bar now prints `$7.7(7.6⏱)`. An eval over 38 cold resumes
on Fable, Oct 26 – Dec 7 2026, put the old forecast at 20% too high on every
Fable 5.2 resume and exact on 5.1.

**Every rebuild in the turn counts, not only the first request.** A turn can pay
for the prefix twice. A message from another session reaches the transcript as
a *meta* user entry, so it never opens a turn of its own. It can wake an idle
session hours after the TTL and rebuild everything inside the turn you already
finished. Real case, 2026-12-05: a 450 K Fable 5.2 session was resumed at 10:16
for a $6.84 rebuild. At 19:59 a peer that was closing asked it whether it needed
anything, which cost another $6.90 rebuild to answer "nothing". The turn came to
$14.16, and the tag, which priced only the first request, showed $6.8 of it.
Now each request of the turn gets the same test (read back under half of what
the request before it sent, prompt not shrunk), the losses add up at the bucket
each one was written to, and two or more rebuilds print their count:
`$14.1(13⏱×2)`.

Why it deserves a marker of its own: a cache *write* bills at 1.25× (5m) or 2×
(1h), a read at 0.05–0.1×. Re-sending a 200 K-token prefix is therefore about
$1.56 of pure waste on Opus 5.5 at a 1h TTL, and it is **completely invisible**
in the price — the turn just looks "expensive today". The label names the
reason.

### How the verdict is reached (deterministic, from the API's own numbers)

Every assistant message in the transcript carries `message.usage` with the three
input buckets — `input_tokens`, `cache_read_input_tokens`,
`cache_creation_input_tokens`. Two of those are compared:

| Symbol | What it is |
|--------|------------|
| `$cr` | `cache_read_input_tokens` of the **first request of the current turn** |
| `$prev` | total prompt size (all three buckets) of the **last request before that turn** |
| `$fp` | total prompt size of that **first request** of the turn |

`$prev` is precisely the prefix that *was* sitting in the cache. If the cache
held, the next request reads essentially all of it back, so `$cr ≈ $prev`. If
the TTL lapsed, it reads back nothing and re-creates the lot.

> **miss ⇔ `$prev ≥ 5000` and `$cr < $prev / 2` and `$fp ≥ $prev / 2`**

Only the turn's **first** request is judged: it is the one that either reuses
the prefix or pays to rebuild it, and everything after it re-hits what that
request just wrote.

Comparing against `$prev` — rather than against a fixed number, or against this
request's own creation count — is what makes the rule survive contact with real
sessions. A turn that just dumped a 60 K tool result into context legitimately
*creates* 60 K on the next request while still *reading* the whole 200 K prefix;
an absolute or ratio-vs-creation test calls that a miss, the `$prev` test does
not. Measured on real transcripts the two populations don't overlap anywhere
near the cut-off: genuine misses read back **0–7 %** of `$prev`, healthy turns
**80–100 %**.

Three guards keep it from crying wolf:

- **`$prev ≥ 5000`** — nothing worth caching existed yet. This also silences the
  session's very first turn (`$prev = 0`), where the miss is unavoidable and
  therefore not information.
- **`$cr = -1`** (no request in this turn yet) — no verdict to give. *Absence of
  data must never render as a miss*; that's how a warning glyph becomes noise
  and stops being read. Note this is exactly the four-stars window above, which
  shows no price and hence no label.
- **`$fp < $prev / 2`** — the prompt **shrank**: a `/compact` (or a rewind)
  replaced the old prefix on purpose, so reading little of it back is the point,
  not a lost cache. Real compactions here went 976K → 77K and 511K → 71K; the
  genuine misses all kept or grew their prompt.

Only the **main chain** is examined (`isSidechain != true`): a subagent has its
own cache and its own prefix, so its hits and misses say nothing about yours.

### The TTL is read, not assumed

The same `usage` blob states which bucket a cache write went into:

```json
"cache_creation": { "ephemeral_5m_input_tokens": 0, "ephemeral_1h_input_tokens": 17187 }
```

So the session **reports its own TTL** — no guessing, no configuration to keep
in sync. `300 s` is the fallback when nothing has been written yet.

**Which write decides is not "the last one".** A session writes into *both*
buckets: the stable prefix goes in at 1 h, and the conversational tail is
re-written every turn at 5 m. One real session put **245 K into a single 1-hour
write** and then a trickle of 1–3 K 5-minute writes — so last-write-wins reported
`300 s`, and the bar went red five minutes after you stepped away while a quarter
of a million cached tokens sat there for another hour. An alarm you cannot trust
is worse than no alarm.

The rule is therefore **by volume**: take the largest write in the session as the
yardstick, keep only writes within 4× of it, and let the last of *those* decide.
Tail deltas are ignored; a genuine mid-session switch still lands immediately,
because once the session drops to 5-minute caching the next big write goes into
the 5 m bucket and wins on its own.

That number then drives the **`-N` clock** (the price is always stated; the
blink only above **$2** — see §1.1):

| Age since the cache was last touched | Rendering | Meaning |
|-------------------------|-----------|---------|
| `< 0.8 × TTL` | plain, `-12m` | prefix is warm — no price, nothing at stake |
| `0.8 × TTL … TTL` | orange, `(-48m <= 1h⇒+=$2.1)` | last chance — send now and you still pay 0.1× |
| `≥ TTL` | red, `(-51m > 5m⇒+=$2.1)` | prefix is gone; your next message rebuilds it at the write price |
| `≥ 1 h` | red, `(>1h⇒+=$2.1)` | as above, and the exact age no longer matters |

The colour **blinks** on/off in the bottom three rows only when the price clears
$2; below that the same text is rendered once, in the terminal's normal colour.

**The clock starts at the last request that read the cache, not at the end of the
turn.** A few minutes after a turn ends, Claude Code writes a **recap**
(`system` / `away_summary` in the transcript): it sends the whole conversation
and asks for a summary. That request reads the cached prefix, which restarts its
TTL. So the clock restarts at the recap. It used to count from the end of the
turn, and on 2026-11-20 that was wrong by eight minutes: the turn ended 07:32,
the recap ran 07:40, the next prompt came 08:38. The bar showed `>1h` and
forecast a $2 rebuild, but the prompt read all 267K tokens back and the turn
cost 8 cents. It even read back 754 tokens *more* than the last main request
had sent: the reply that the recap had added to the cache.

**The clock states its own verdict.** `-51m` is a number with no conclusion
attached — the reader has to remember what the TTL is and do the comparison. So
the blinking form prints the comparison itself, `-51m > 5m` or
`-48m <= 1h`, which is also the one wording that survives the TTL being 1 h
instead of 5 m without quietly changing meaning.

**One bracket, one statement.** The age and the price live inside a single pair
of parentheses, joined by `⇒`, because they are cause and consequence rather
than two readings that happen to arrive together. The earlier shape set them
side by side — `-51m > 5m (miss=$2.1)` — and left the connective for the reader
to supply; printing it removes that step. The `+=` is doing the other half of
the work: it says the figure is what your **next** message adds on top of the
turn price immediately to its left, not a second total competing with it. The
brackets also fence the price off from the `⊂ $10` budget that follows, which it
would otherwise sit flush against and be read as part of.

**Past an hour it stops counting.** `2h`, `16h` and `3d` all mean one single
thing — you are rebuilding from scratch — so they collapse into `>1h`, rather
than three buckets inviting you to compare numbers that no longer differ in
consequence. `>1h` is also its own verdict, which is why the `> TTL` comparison
is dropped in that row: `>1h > 1h` is noise. Below the hour the minutes stay
unrounded, because that is the range where a 1 h cache is still the thing being
decided about and the gap between `41m` and `58m` is the gap between "later" and
"now".

**And it prices the loss — in the orange phase too, not just past the TTL.**
`+=$2.1` is the context re-written at the cache-**write** price instead of
read at the cache-**read** price — the spread between the two multipliers, at the
model's own input rate (Opus 5.5 $4/MTok, Opus 5 and 4.x $5, Sonnet 5.x $2,
Sonnet 4.x $3, Haiku $1, Fable $10) and its own read multiplier. The tokens are
the live prompt (`context_window.total_input_tokens`, exact; the rounded
`used_percentage` only when it is missing) **minus the part a cold start still
reads back** — the cache read of this session's latest *cold* request (one that
read back less than half of its own prompt: a fresh start, the turn after a miss
or a compaction), i.e. the shared system prefix, which survives the expiry and
is not part of the loss. Judged by that ratio rather than "the first request",
because a session resumed inside the TTL opens with a warm read of everything;
with no cold request seen yet nothing is subtracted.
Naming the price *while the prefix is still alive* is the entire point of the
orange phase: `-4m <= 1h` is a deadline with no stake attached, and a deadline
you cannot price is one you cannot decide about.

| TTL | write | read (most / Opus 5.5 / Fable 5.1) | spread charged on the rebuild |
|-----|-------|------|-------------------------------|
| 5 m | 1.25× | 0.1× / 0.05× / 0.025× | **1.15× / 1.20× / 1.225×** base input |
| 1 h | 2.00× | 0.1× / 0.05× / 0.025× | **1.90× / 1.95× / 1.975×** base input |

So 300 K of rebuilt Opus 5.5 context is **$1.4** to lose on a 5-minute cache and
**$2.3** on a 1-hour one. That inversion is the reason the figure is printed rather than left
to intuition: the longer TTL is the *safer* setting right up until you blow past
it, at which point it is the more expensive one.

The clock and the context counter share one predicate — `cache_phase()`,
returning `none` / `expiring` / `expired` — so the two can never disagree about
what state the cache is in. That predicate is also where the $2 floor lives, so
the clock, the counter and the gate are one decision made once. See §1.1 for the
blink itself.

On a 1-hour cache that reads: plain until 48 min, orange 48–60 min, red past the
hour. On a 5-minute cache: orange at 4 min, red at 5. The old hardcoded
"orange past ~5 min" is gone — it was simply wrong for a 1 h TTL, warning an hour
early, every turn.

The two signals are complements, not duplicates: the **orange clock is a
forecast** ("you are about to lose it"), the **red `(N⏱)` is a
post-mortem** ("you just did").

---

### Caveats

- Current/last-turn cost is a derived delta. If the very first render of a turn
  lands *after* the model already made an API call, that turn slightly
  undercounts (it self-corrects on the next turn).
- The `(N⏱)` marker and the TTL both need a **readable transcript**. In
  the newer per-session storage format (the cost-clock fallback branch) there is
  none, so no label is ever shown and the TTL falls back to 300 s.
- A **context compaction is not flagged** (changed 2026-09-30). The earlier
  rule flagged it and called that accurate, "it did cost you the rebuild" — but
  it did not: `/compact` throws the old prefix away on purpose and the turn after
  it writes only the new summary. Priced off `$prev`, a real 976K → 77K
  compaction printed `$1.1(9.3⏱)` on a turn that cost $1.13 in total. The
  verdict now requires the first request's prompt to be at least half of
  `$prev`; a prompt that shrank more than that was cut, not lost. The
  summarising call itself is still in the turn price, where it belongs.
- The session total *includes* subagent/sidechain cost (it comes from
  `.cost.total_cost_usd`), even though the transcript token parse only sees the
  main transcript. Minor inconsistency by design.
- The window length is hardcoded to 5h (18000s); the status input only provides
  `resets_at`, not the window size.

---

## 4. Weekly quota — `+24=70% / 1d1h`

The **last** segment, tracking the rolling **7-day** (604800s) rate-limit window.
Segment 2 answers *"can I keep going right now"*; this one answers the slower
question — *am I going to run out of week before the week runs out*. It sits at
the far end because it is the slowest-moving figure on the bar: you consult it
once in a while, not every turn.

Three readings of the one window, in the order you ask them: the **pace**, then
**what's left**, then **how long the window has to run**. The last join is a `/`,
the same separator the 5h pair uses (`98% / 4h47`) and meaning the same
thing here — one window, several readings. The first two are not joined at all:
the pace is **joined to it by an `=`**, with no spaces, see below.

| Piece | Meaning | Source |
|-------|---------|--------|
| `+24=` | pace: **percentage points** off a straight line, `elapsed% − used%`; joined by `=` to the figure it qualifies, unspaced; **absent when it is 0** (see below) | derived |
| `70%` | quota remaining this week, **account-wide** = `100 − used%` | `.rate_limits.seven_day.used_percentage` |
| `(F22%)` | the same week for **one model**, shown only while **that model is the one in play** (`Fable …` here); absent otherwise | `quota.json` `.weekly_scoped`, written only by `quota-probe.sh` |
| `1d1h` | **working** time until the weekly window resets (weekends excluded) | `.rate_limits.seven_day.resets_at` |

Pace **leads** the absolute figure, mirroring the 5h arrow: the signed number is
the "am I OK?" glance, the `% left` is the detail you read second.

There is **no space** between them: the pace is welded on with an `=`,
`+6=27%`. `+6% 27%`, two bare percentages jammed together, was never an option:
nothing signals they are different quantities, so the eye tries to relate them
and stalls. A bare `/` at least separated them, but put them on equal footing. A
spaced **`⊂`** got the *relation* right — the pace is a slice of what's left,
six of the twenty-seven points still in the window are slack you are ahead by —
yet it said so across two spaces, and a separator, whatever it means, makes two
readings out of what the eye should take as one.

Brackets — `(+6)27%`, the rule this replaced — bound tightly enough. What they
cost was two columns of punctuation carrying no reading of its own, in the one
cell already holding three readings, and a collision of meaning: the bar already
uses `(...)` for [the spend cell's](#3-spend--05--25) rider, `$5.2(2.7⏱)`, where
the brackets hold a **second** quantity riding on the figure before them. Here
they held the **first**, so one shape stood for two different relationships. The
`=` spends one column, keeps the pair unspaced so it still reads as one token,
and already means what is going on: two sides of the same window, "six points of
slack, hence 27% left".

The pace also **drops its own `%`**: it is glued to a figure that already carries
the unit, and both are percentage points of the same window, so one `%` serves
the pair.

`% left` uses the same thresholds as the 5h segment: **orange < 15%**, **red < 5%**.

### The clock is the *working* week — weekends are subtracted

Everything time-related in this segment ignores Saturday and Sunday: the window
is **5 working days**, not 7 calendar days, and both the elapsed fraction and the
displayed time-left are counted in working seconds only.

Calendar time lied in **both** directions. It called you "behind" all Friday,
when the two days you supposedly still had were days you would not work — and it
flattered you on Monday morning by counting a weekend you had already skipped.
`1d1h` on a Thursday night is a number you can act on; `3d1h` is not, because two
of those days aren't yours.

Consequences worth knowing:

- Monday 00:00 the segment starts at `5d`, not `7d`.
- From **Saturday 00:00 the time-left reads `0m`** and the pace freezes for the
  rest of the weekend. That is not a bug: there is no working time left before
  the reset, so whatever quota you still hold is pure surplus and cannot run out.
- A DST shift inside the window skews the accounting by an hour. Irrelevant
  against a 5-day budget, and not worth the code to correct.

Implementation note — macOS `awk` has no `strftime`, so the weekday is derived
arithmetically: 1970-01-01 was a **Thursday**, so for local day index `D`,
`dow = (D + 4) % 7` with `0 = Sunday`, `6 = Saturday`. The UTC offset is read
from `date +%z` once per render, and one awk pass walks the interval a day at a
time, returning *both* the working seconds left and the pace.

### Pace: a signed percentage, not an arrow

`elapsed% − used%` over the working window:

| pace | meaning | color |
|------|---------|-------|
| `+N=` | consumed **less** than the working week — `N` points of slack in hand | green |
| *(nothing)* | dead on the linear budget — the pace is **not printed at all** | — |
| `-N=` (N < 10) | running **ahead** of the working week | orange |
| `-N=` (N ≥ 10) | badly ahead — this week ends early | red |

**On pace prints nothing.** `0` and awk's `-0` (any pace between −0.5 and 0)
both mean *you are exactly where a straight line says you should be* — and that
is the window's **default** state, the one the bar is in most of the time. The
old rule spent the columns, in the cell that already carries three readings, to
announce that there was nothing to announce; worse, `+0=` drew a signed figure
shaped exactly like the `-12=` that *does* deserve a glance, so the eye had to
read it before it could throw it away. Absence says "on pace" faster than any
glyph can, and `94%` standing on its own is never ambiguous. The pace comes back
the moment it is a full point off in either direction — the only time it changes
what you do.

Two decisions here, both about **reading speed**:

- **Points, not a ratio** — deliberately not the ratio-with-bands used for the
  5h arrow. Over a week a ratio is unusable at both ends: in the first hours
  `time_left ≈ 1` makes it explode, and near the reset it goes numb. The
  point-difference stays readable throughout, and it matches the arithmetic
  people actually do in their heads ("it's Thursday, I should be about 57% in").
- **A signed `%`, not a `↑`/`↓` glyph** — the pace sits immediately next to the
  "% left" figure. Rendering both in the *same unit* lets you compare them
  without a mental conversion ("28% left, but 18% behind"); a bare `↓18` beside
  a `28%` invites reading the two as different kinds of quantity. The sign
  carries the direction an arrow would have, at the same width.

The `0%` case is printed rather than blanked so the segment doesn't change width
as you cross the line.

### Time left: mixed units, not a decimal day

`1d1h`, not `1.1d`. A decimal day needs mental arithmetic before it becomes an
hour you can plan around — and the whole point of the segment is deciding what to
do *today*. A zero tail is dropped (`5d`, never `5d0h`), and below a day it
degrades to `10h`, then `44m`, then `0m` across the weekend.

### The per-model cap — `(F22%)`

An account can hold **two weekly budgets at once**: the account-wide one, and a
`weekly_scoped` cap that governs a single model and has its own allowance
(Fable has carried one since September 2026). They are not two readings of the
same thing — spending on Opus does not touch Fable's cap, and Fable's cap
running out does not stop Opus.

For a while the bar pretended otherwise. `quota-probe.sh` took `max_by(.percent)`
across every weekly limit and wrote the winner into `seven_day`, on the
reasoning that the tighter cap is the one that will actually stop you. It is —
but the figure that reached the screen was then Fable's budget wearing the
account's label, with nothing to tell them apart. On 21 September 2026 the bar
read `86% left` on an account the `/usage` screen put at `92%`: both numbers
correct, both about different budgets, and no way to discover that from the bar.

So they are shown side by side. The account weekly is always the figure after
the `=`; the chip is always a model. Three columns buy the distinction outright.

- **One initial, not a name.** This is the last cell of an already crowded bar,
  the set of scoped models is tiny, and the letter only has to disambiguate
  against the figure it is glued to — `(F22%)` cannot be read as anything but
  "Fable, 22% left". The initial comes from the endpoint's own
  `scope.model.display_name`, so a cap on a different model names itself.
- **Brackets, not the `=` weld.** `=` means *two sides of one window* (§the
  pace). This is a **different window**, so it gets the shape the bar already
  uses elsewhere for a rider carrying its own quantity.
- **Probe-only.** A session payload's `rate_limits` carries the two
  account-wide windows and nothing else, so no terminal can ever observe this
  figure from its own headers. It comes from `quota.json`, which means it is
  there from the first render of a fresh terminal and survives renders where
  the probe has not run — `quota-state.sh publish` passes it through untouched
  rather than merging it. A stored reading whose own `resets_at` has passed is
  dropped rather than shown: that is last week's budget.
- **Absent when there is no cap.** An account with a single weekly limit gets
  exactly the cell it always had.
- **Absent while you are on another model.** Fable's cap is a number about
  Fable: on an Opus session it is a budget the turn cannot spend and cannot
  exhaust, so it is three columns of someone else's business in the cell the
  eye goes to for "how much room do I have" — and a figure that never moves
  while you watch it teaches the eye to skip the cell, taking the account
  weekly glued beside it along with it. The chip is therefore scoped to the
  session the way the cap is scoped to the model: it appears the moment this
  terminal switches to that model, which is the same moment it starts
  describing this terminal. The match is `display_name` against the endpoint's
  `scope.model.display_name`, case-folded, so a cap on any other model follows
  the same rule without a second line of code.
  The one exception is a **park** on this window (below): there the cap is the
  reason nothing is running at all, so it stays readable whatever model happens
  to be selected while you wait it out.

The colour thresholds are the weekly figure's (orange under 15%, red under 5%),
and a park caused by this cap puts its `💤` **inside the brackets** — hanging it
on the healthy account figure beside it would name the wrong budget.

### Why this segment can be trusted more than you'd expect

The weekly reading goes stale the same way the 5h one does — `rate_limits` is a
cache of *this session's* last API response — but **worse**, because a terminal
can sit idle for hours while the week keeps moving. That's exactly why it goes
through the same machine-wide merge (see *Cross-terminal quota state* below):
whichever of your terminals talked to the API most recently is the one whose
number you see. And because no session cache can notice an allowance that
*grew*, every five minutes some render also kicks `quota-probe.sh`, which asks
the account's usage endpoint directly and writes both windows as the one
reading a frozen payload cannot displace — so the cell converges on the site's
number within minutes of a plan switch instead of at the next window reset.

### Parked on weekly quota — `0%💤 → Fri 17:08 / 7h`

The request gate pauses when weekly quota remaining reaches **1% or less**
(`used_percentage >= 99`) — in the account-wide window or in a per-model cap,
since either one blocks the requests it governs, and the park marker records
which so the glyph lands on the right figure. This is a separate threshold from
the unchanged 5-hour rule: `CLAUDE_WEEKLY_QUOTA_MIN_PCT` defaults to `1`, while
`CLAUDE_QUOTA_MIN_PCT` still defaults to `5` and keeps its existing strict
comparison.

The weekly sleep state belongs here, not beside an otherwise healthy 5-hour
number. `💤` is therefore glued to the weekly percentage, followed immediately
by the next probe's weekday and local clock (`→ Fri 17:08`). The normal weekly
duration still describes working time until the advertised window reset, so it
stays after the probe clock. These are deliberately different facts: the arrow
says when the gate will check again; `/ 7h` says how much working time the cached
window claims remains.

A cached low reading is a reason to check, not a reason to stop execution. The
observed counterexample was a Max 5x → Max 20x upgrade: the shared cache said
`99%` used while Claude's live Usage endpoint said `11%`. Before either the
5-hour or weekly gate parks, it forces `quota-probe.sh` to check the account.
While parked, `CLAUDE_QUOTA_PROBE_SECS` (alias
`CLAUDE_WEEKLY_QUOTA_PROBE_SECS`) defaults to `300`, bounding each sleep. The
probe writes both windows into `quota.json` with `source: probe`; the next check
releases the queued request as soon as more quota exists. This works the same
way across Pro, Max 5x, and Max 20x because the decision uses the account's
current percentage, independent of the plan name. The OAuth token is read from
the same macOS Keychain item Claude Code uses; it is never written to the stamp
or the log.

`~/.claude/quota-probe` is the probe's stamp, `<epoch> pending|ok|failed`, the
epoch being when the attempt *started* — written before the request, so every
caller converges on the same next deadline even when it fails. Every parked
terminal uses it as its deadline; the value itself lives only in `quota.json`,
where the merge keeps it safe from all session payloads for two probe
intervals, including a first render falsely marked fresh. A `mkdir` lock keeps
concurrent callers from sending duplicate requests; a hook that cannot obtain
a live measurement lets Claude proceed. PID-derived jitter spreads parked
terminals around the next probe deadline.

If several windows are exhausted at once, the account weekly outranks the
scoped cap and both outrank the 5h one, so the sleep glyph lands on the slowest
window to come back. Each live check re-evaluates every window before parking
again. The `604920`-second
safety ceiling and `605040` hook timeout remain, although an individual sleep
is now only about five minutes.

---

## 4.1 Spend at API prices — `$312 today ⊂ $2152/4.6d`

The **very last** cell: what usage would have cost **if every token had been
paid for with an API key** — today so far, and the whole weekly window so far.
The weekly cell before it says how much of the *allowance* is gone; it never says
what that allowance is worth, and a subscription hides the money entirely. Dollars
are the one unit that compares across plans, models and people — "I burn ~$300 a
day" is a sentence anyone can weigh, "39% of a Max 20x week" is not.

| Piece | Meaning | Source |
|-------|---------|--------|
| `$312 today` | API-equivalent cost of every assistant message since **local midnight** | `~/.claude/week-spend.today`, written by `week-spend.py --today` |
| `$2152` | the same since the **weekly window opened** (the last quota reset), today included | closed days from `~/.claude/week-spend` + today |
| `/4.6d` | the span that total covers — window start → now; under a day it reads in hours, `/16h` | computed by the bar |

### Two counts: closed days once a day, today live

Pricing the week means reading every transcript touched since the window opened —
hundreds of MB under `~/.claude/projects/**/*.jsonl`, subagent transcripts
included — and that is a fine job once a day in the background and an absurd
one on every render of every terminal. So the closed days (window start → local
midnight) are counted once a day into `~/.claude/week-spend`, one line
`"<window_start> <date> <usd> <days>"`, keyed to **this** window and **today**:
any mismatch — a new day, or the window turning over — makes that render kick
`week-spend.py` in the background (one at a time, under a `mkdir` lock).

Today is the other half, and it is cheap: only the transcripts touched since
midnight, about a quarter of a second. `week-spend.py --today` writes
`"<window_start> <date> <usd> <written_at>"` to `~/.claude/week-spend.today`,
and the bar re-kicks it whenever that line is more than 5 minutes old. The
window total is the sum of the two.

The bar never counts anything itself; it reads the two lines. Until the
closed-days line for today lands, only `$312 today` shows — yesterday's total
under today's label would be a wrong number that looks right.

This cell used to show the closed days alone, stopping at midnight, and hid
itself while the window held no complete day. On 9 Nov 2026 the window opened
Sunday 23:00, so all of Monday the bar said nothing about money — on exactly
the day "how much have I burned since the reset, and today?" was the question.
Hence today as a live figure, and the total running to *now* rather than to
midnight.

### How a message is priced

Each assistant line carries the API's own `usage`; a response split into several
content blocks repeats the same `message.id` and the same usage on each line, so
messages are **deduplicated by id** before anything is added up. Each one is
priced at the list rates of the model that answered it, matched on the model ID
in the same order as the bar's own price table (x.5 before x — `opus-5` is a
prefix of `opus-5-5`): base input, output at 5×, cache writes at 1.25× (5m) or
2× (1h) from `cache_creation`'s TTL split, cache reads at the model's read
multiplier (0.05× Opus 5.5, 0.025× Fable 5.1, 0.1× the rest), plus $10 per
thousand web searches. `<synthetic>` messages cost nothing and are skipped.

### `·` in front, `⊂` inside

The cell follows the weekly reading with the bar's one divider: `/ 3wd11h · $312
today`. It used to be a bare space, on the argument that the `$` already marks
where a new figure starts — but the day and the weekly duration then sat closer
together than any other two cells, and the bar spoke three dividers (`|`, space,
`·`) for one idea. Since 22 Nov 2026 every unpainted join is a `·`.

The two figures inside the cell are joined by `⊂`, not a neutral dot: they are
not siblings. Today's dollars are *part of* the window's total — the same
relation as the turn inside the session (`$0.5 ⊂ $25`, §4), and the same sign
for it.

---

## 5. Location — `ai@fix-cache`

Second-to-last segment: the **repo**, plus `@branch` when the branch is not the
trunk. The name sits on a **colour chip** — a background hashed from its
path, one of twenty combinations, so a project always looks the same (see
below). The `@branch` sits outside the chip and is **not coloured at all** — it
renders in the bar's default foreground, like every other figure on the line.
The chip is the one painted thing in this segment; a coloured tail hanging off
it read as a second highlight competing with the folder name.

**No `·` on either side of it.** The divider earns its place between plain-text
cells, which would otherwise run together; a chipped cell is never plain text —
the chip's own edges are a harder boundary than a divider ever was. Carrying both
made the eye cross four separators (divider, chip edge, chip edge, divider) to read
one word. A single space on each side is all the air the chip needs, so the
segment now reads `⊂ $3.0 victor-skills -16=25%`. The `·` returns only when
there is no location at all, since then the neighbours really are two runs of
plain text. This was the first cell to drop its dividers (then pipes) on that argument; the 5h
quota (§2) followed, and the two of them together are the bar's zebra.

| cwd | Segment |
|-----|---------|
| not a repo | `workspace` |
| repo on `master`/`main` | `ai` |
| repo off the trunk | `ai@fix-cache` |
| **a directory inside the repo** — `petclinic/backend` | `petclinic@ing26` |
| detached HEAD | `ai` |
| fresh `git init`, no commits yet | `ai@fix-cache` |

- **It names the repo, not the directory.** `cd petclinic/backend` and the
  segment still reads `petclinic`. A bare `backend` is the one answer this
  segment can give that is actively *misleading*: half the repos here have a
  `backend`, a `docs`, a `src`, so the landmark used to vanish exactly when you
  had descended far enough to need it, and two windows in two unrelated projects
  printed the same word. The enclosing repo — `git rev-parse --show-toplevel` —
  is the coarsest thing that is still true, and it is what the eye is looking
  for. Outside a repo there is no root to find, so the directory's own name is
  what is left (`workspace`, `☢️ victorrentea`'s `victorrentea`). A linked
  worktree names *itself*, because `--show-toplevel` stops at the worktree, not
  at the main repo (§6).
- **The chip is hashed from that same string**, not from the cwd — otherwise
  `petclinic` and `petclinic/backend` would print one name in two colours, which
  is worse than either answer alone.
- **Trunk branches are omitted**: `master`/`main` is the default state, so naming
  it trains the eye to skip the field. No `@branch` ⇒ you're on the trunk, and any
  `@something` you *do* see is worth reading.
- **`git branch --show-current`, not `rev-parse --abbrev-ref HEAD`.** The latter
  fails on an **unborn branch** — a `git init` before the first commit — which is
  exactly when you most want to be told where you are.
- **One git call per render, not two.** The bar re-renders at
  `refreshInterval: 1`, so a subprocess here costs once a second, not once a
  prompt. Only the branch is asked for on every render; the repo root is a
  second `rev-parse` that runs **only when you `cd`**, cached in
  `~/.claude/cwd/.repo-$PPID` exactly like the chip below — two lines, the cwd
  first so a path containing spaces survives a builtin `read` with no quoting
  games, and an empty second line meaning *asked, not a repo* (worth caching
  too: `~/workspace` is not a repo and is where most sessions are launched).
  That budget is also why the segment does not resolve worktrees, which needs two
  more `rev-parse` calls; a worktree still shows its own directory name, just
  without the `<main-repo>@<branch>/<worktree>` expansion (§6).

> **This segment is now the only place the location appears.** It used to be on
> screen twice, because a sibling hook also wrote the location into the session
> title; that hook has since been removed precisely so the title could go back to
> holding Claude Code's own per-session summaries (§6).

### The folder chip — twenty combinations, hashed from the path

The name sits on a background colour picked from a hash of the full path it was
derived from — the repo root, or the cwd when there is no repo. Same project,
same chip, in every window and after every restart: `petclinic` is the same chip
in the session you opened this morning, in the one you open next month, and in
the one sitting three directories deep inside it.

**Twenty combinations, and half of them inverted** — dark text on a pale
background alongside white text on a dark one:

```
dark bg, white text   25  61  91  126  28  30  100  130  19  88
pale bg, black text   223 194 189 224  230 195 217  186  183 252
```

Sticking to dark backgrounds, as the first version did, capped the palette at
about a dozen hues that were both legible and still distinguishable from each
other — and twelve buckets over ~20 active folders collided constantly
(measured on the real folder list: 10 collisions at 12 hues; `walkie-talkie` and
`victor-mac`, the pair most often open side by side, landed on the same
orange). Opening up the pale half roughly doubles the range, and the light/dark
split is the fastest thing the eye sorts on — it lands before any hue has been
resolved. It also keeps the chip from sinking into the window: these sessions run
on Nord polar night (`#2e3440`), which is why the palette carries no mid-grey —
238 (`#444444`) was in the first draft and vanished straight into that
background, so 88 (`#870000`) took its slot.

It is still a **landmark, not an identifier**. Twenty buckets over twenty
folders still collide; the chip is what fires before you read, and the name is
right next to it for when you need to be sure.

**256-colour, not 24-bit.** Apple Terminal, where this bar spends its life, has
no truecolor: a `48;2;r;g;b` chip degrades there to no chip at all. Every value
is a cube colour, so they survive.

**The hash is computed only when the displayed path changes.** It costs a fork, and this bar
re-renders every second in every open session — the exact shape of load that once
made the whole machine feel slow. So it is cached in `~/.claude/cwd/.chip-$PPID`
and re-derived only when the directory actually changes; steady state is one
builtin `read` and no subprocess. The key is `$PPID` — claude's own pid: free,
stable for the life of the session, and per-session, so two windows in different
folders cannot invalidate each other's answer every render. Same key and same
reasoning as the cwd publisher below.

What is cached is the **raw checksum, not the palette index**. Taking the modulo
at render time is shell arithmetic with no fork, and it means editing
`FOLDER_CHIPS` takes effect immediately instead of leaving live sessions holding
an index that now points past the end of a shorter palette.

`cksum` and not `shasum`: the hash only has to spread paths over the palette, and
it is the cheaper fork.

**The branch stays outside the chip**, and unpainted. Outside, because colouring
it in would make one folder look like a different block depending on where its
HEAD is. Unpainted, because only the folder name earns colour here: the chip is
what the eye is meant to land on, and a teal branch beside it split that
attention in two.

### …and it publishes what it found, for anything outside the process

The bar also writes the directory to `~/.claude/cwd/<ttysNNN>`. Nothing in the
status line uses it; it exists because that value is **otherwise unobtainable
from outside**, and something else on this Mac needs it.

Claude Code keeps two directories. The session's — `.workspace.current_dir`,
what this segment shows, what moves when you move — and the process's, which
stays wherever the session was launched for as long as it lives. Measured on a
live session working in `walkie-talkie`: `lsof -d cwd` on the pid still answered
`~/workspace`. So an outside observer holding the pid learns the launch
directory and nothing else. Reading `~/.claude/projects/` instead means guessing
which of several sessions sharing a launch directory a given pid belongs to,
and a confidently wrong answer is worse than none.

**Keyed by the tty, because that is the only handle both sides hold.** The
consumer here is Walkie Talkie, which binds a Terminal tab *by tty* and draws its
folder on an overlay chip. `TERM_SESSION_ID` would have been the cheaper key —
free, already in the environment — and cannot be read back: macOS shows a
process's environment only to its own descendants, so a separately launched app
sees nothing (measured: 2926 bytes for a process in the caller's ancestry, 4 for
an unrelated terminal's). Note the tty published is **`$PPID`'s, not `$$`'s** —
Claude Code spawns this script without a controlling terminal of its own, but
keeps one itself.

**The write is guarded so the steady state costs nothing.** This bar re-renders
in every open session, which is exactly the shape of load that once made the
whole machine feel slow, and resolving the tty costs a `ps`. So the guard is a
bash builtin `read` against the last value published for this session — keyed by
`$PPID`, free and stable, and *not* a single shared file, which would have
sessions in different directories invalidating each other every render. The fork
happens only when the directory actually changes.

Everything about it is best-effort and silenced: a status line that breaks over
a publishing side-effect is a status line that broke for nothing. A stale entry
is harmless too — tty numbers are reused by the next tab, so the consumer is
expected to check the directory still exists.

---

## 6. The session title — left to Claude Code

Not part of the status line, but the other half of the same display: Claude Code
draws a **session title** on the prompt box border, one line above the bar, and
lists sessions by that same value in `/resume`.

**Nothing in this repo sets it any more.** The title is Claude Code's own
generated summary — "Fixed prompt-cache detection in the status line" rather than
`ai@fix-cache`. This section exists to record *why* that is the right default,
because the obvious-looking improvement is a trap that costs you the summaries.

### There was a hook here, and removing it was the plan all along

`~/.claude/hooks/session-title.sh` used to name each session after **where** it
was — `ai`, `ai@fix-cache`, `agentic-how@embabel-demo/kind-mendeleev-f33675`,
`☢️ victorrentea` for `$HOME` — resolving linked worktrees through
`--git-common-dir` so the title named the *main* repo and the worktree instead of
a generated `kind-mendeleev-f33675` that identifies nothing.

It was deleted because **the location segment in the bar (§5) already says all of
that**, on every render rather than once a prompt. Once the bar carried the
location, the hook was buying a duplicate — and paying for it with the summaries.
The bar's version is slightly weaker (no worktree expansion, to stay at one `git`
call per second), which is the whole of what was given up.

### Why setting it at all costs you the AI title

**Setting `sessionTitle` from a hook permanently disables the built-in session
summary.** In the 2.1.221 binary the native titler is gated on there being no
custom title:

```js
let bs = Dt();                    // session id
if (!Iw(bs)) {                    // Iw = get custom title -> only if UNSET
  hZe(Po, ba).then(Jr => { ...; Uwe(bs, Jr); uca(Jr) })   // generate + save + sync
}
```

and the hook path writes into that very store (`FXe(title, "hook")`, read back by
`Iw`). The AI title is generated **once, on the first user message** — not at
session exit — so a hook that fires on `SessionStart` closes the window before it
ever opens. Titles are persisted into the transcript as `custom-title` entries
(hook/rename) and `ai-title` entries (generated); the custom one wins wherever
both exist.

There is no way to have both through `sessionTitle` — the prompt-box title, the
terminal window title, and the `/resume` label are one single value. Deleting the
hook *is* the escape hatch the previous revision of this section described. If you
want the location back in the window title without paying for it again, don't
re-add the hook: set `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` and write an OSC 0
sequence to `/dev/tty` yourself, which leaves `sessionTitle` unset and the
prompt-box/resume label Claude's own.

### And do not replace it with a summarizer

Before the location hook there was an LLM summarizer that spawned a
`claude -p --model haiku` on every prompt to guess a 5-7 word topic. It is worth
knowing why it lost, since the AI title now fills that slot for free:

- it was **wrong often enough not to be trusted**, which makes a title worse than
  no title — you read it, believe it, and it's describing the previous topic;
- it **lagged one prompt behind by construction** (the CLI needs 10-15 s to cold
  start, so it could never sit on the blocking path);
- and it answered **the question you already know the answer to**. "What am I
  working on" is in your head; "which of these nine terminals is this" is not —
  and that one is now the bar's job, at no token cost and with no network.

> Unrelated historical note, to stop the next person drawing a false conclusion:
> the `~/.claude/projects/**/*.jsonl.auto-rename` sidecar files (240 of them,
> none newer than 2026-06-11) are **not** evidence of title suppression. That was
> an older storage mechanism; the string `auto-rename` does not appear in the
> 2.1.221 binary at all. They stopped because the product changed, not because of
> any hook.

---

## Implementation tricks

The interesting engineering isn't in *what* is shown but in squeezing accurate,
per-turn numbers out of an input that only ever gives a running **session**
total, and doing it cheaply enough to re-render every second. Highlights:

### Deriving a *per-turn* cost from a session-total-only input
- `.cost.total_cost_usd` is authoritative (matches `/usage`, includes subagents)
  but is a **monotonic session total**. The transcript stores no per-message cost
  (`costUSD` is `null`), so the turn cost can't be read — it's computed as the
  **delta** of the total since the turn began, with the baseline snapshotted in a
  per-session `/tmp` state file keyed by the last user prompt's UUID.
- When a new prompt appears, the just-finished turn's cost is snapshotted as
  "previous turn" **before** rolling the baseline forward — so the gap before the
  new turn's usage lands shows the old number instead of **flashing $0.00**.
- The displayed-cost switch keys off `turn_cost > 0`, not "am I working", so
  pressing Enter keeps showing `$X.X -<age>` (never the stars placeholder with
  no number) until this turn's first cost actually lands.

### Token counting that doesn't over-count (still parsed, no longer shown)
- Tokens are summed from the transcript JSONL, **deduped by `requestId`** via
  `group_by`. Streaming logs the *same* `usage` object on several lines per API
  request, so a naive sum inflates by ~2–3×.
- A jq predicate isolates the **last real user prompt** — excluding sidechain,
  meta, and messages whose content is only a `tool_result` — so "this turn" starts
  at the right message. This same parse yields the `idle` flag, the last user
  UUID, and the last-assistant timestamp that drive turn-state.

### Making `refreshInterval: 1` affordable
- The `jq -s` that slurps the **entire** (often multi-MB) transcript is far too
  costly to run every second. Its one-line output is **cached against the
  transcript's mtime** (`/tmp/claude-statusline-cache-<id>.txt`); while the file
  is untouched the cache is reused, and any new message bumps the mtime and forces
  a re-parse. This is what lets the idle "-N" clock tick per-second for free.

### Layered turn-state resolution (three fallbacks)
Knowing whether the agent is *thinking* or *waiting on you* — and when the last
turn ended — is hard because the status JSON has no live signal. Resolved in
priority order:
1. **Hook state (authoritative):** a `Stop` / `UserPromptSubmit` hook
  (`~/.claude/hooks/turn-state.sh`) writes `/tmp/claude-turn-<id>.state` that
  marks boundaries reliably for *every* storage format. While `working`, the
  fallback "-N" clock is kept ticking so it keeps running through the window
  right after you hit Enter — until this turn's first cost lands.
2. **Transcript fallback:** `stop_reason != "tool_use"` + no trailing user
  message ⇒ idle; age from the last assistant `timestamp`.
  In both 1 and 2, a later `away_summary` (the recap) restarts the age: it
  re-read the cached prefix, so the TTL counts from there.
3. **Cost-clock heuristic:** for Claude Code 2.1.x sessions whose `<id>.jsonl`
  path doesn't exist, turn state is inferred purely from the **cost clock** —
  cost rises while working, flat between turns. Flat ≥ `IDLE_GRACE` (3s) ⇒ idle;
  flat ≥ `NEW_TURN_GAP` (30s) ⇒ genuinely new turn (so a mid-turn tool pause
  doesn't split one turn in two).

### Cross-terminal quota state
`rate_limits` is **not a live feed** — it's a cache of the headers from *that
session's* last API response. A terminal idle for an hour keeps showing frozen
numbers, which is why two terminals openly disagree about how much quota is left.
`~/.claude/hooks/quota-state.sh` fixes this with a machine-wide `~/.claude/quota.json`
that every status line writes (~1×/sec) and reads back, for **both** windows:

- **Value order, as the tie-break.** During ordinary consumption within one
  allowance, `used` increases, and across windows `resets_at` increases — so
  comparing `(resets_at, used)` lexicographically orders frozen session payloads.
  It is not an absolute law: a plan switch changes the allowance inside the same
  window, and that is what the probe further down exists for.
- **…but value order alone cannot self-correct, and that was a real bug.** It is
  monotone by construction, so a reading that is *wrong but ahead* — one whose
  `resets_at` sits a few minutes past the true window boundary — can never be
  outranked by an honest one, and it pins **both** numbers (the percentage *and*
  the countdown) for every terminal on the machine for the rest of the window.
  Observed in the wild as `↑78% / 19m` while the account was actually at
  100 % used with 14 min to go — and, because `quota-gate.sh` gates on the same
  value, no terminal parked either.
- **So a reading now carries when it was seen live.** `measured_at` is *not* the
  file's write time; it is the moment some terminal watched these numbers
  **change**. Only the status line can tell: it sees the payload twice, so
  `rate_limits` differing from what that session published on the previous render
  means a new API response landed in between. Identical bytes mean a frozen cache
  re-read, which is evidence of nothing. Under-reporting freshness is the safe
  direction — it can only make the bar admit doubt it need not have.
- **Freshness outranks value.** A reading a caller just saw arrive beats a stored
  one that nobody has re-confirmed in `CLAUDE_QUOTA_STALE_SECS` (default 900 s).
  That clause is the only way a wrong-but-ahead value walks back down *among
  session readings*. 15 min: long enough that a quiet machine doesn't flap
  (nobody working means nobody burning, so an old reading is still a correct
  one), short enough that a window can't run to its end on a number seen once
  at the start.
- **A plan switch breaks the value order, and a probe repairs it.** On
  2026-09-11 the account went Max 5x → Max 20x mid-window. The site said 5 %
  used; `quota.json` held 94 % with the very same `resets_at`, and every idle
  terminal kept re-publishing its frozen 94 % — non-fresh, but ahead by value,
  so it won the merge on every render. Neither rule above can express *the
  allowance grew* (value order only walks `used` up; the stale hatch needs a
  fresh reading, and the frozen terminals had none), so the bar read
  `-3=6% / 10h` for hours and would have until the window reset. Hence
  `~/.claude/hooks/quota-probe.sh`: every `CLAUDE_QUOTA_PROBE_SECS` (300 s;
  `CLAUDE_WEEKLY_QUOTA_PROBE_SECS` is an alias) some status-line render kicks
  it in the background — one `stat(2)` of its stamp per render, a `mkdir` lock
  so a hundred terminals send one request — and it asks the authenticated usage
  endpoint behind Claude Code's `/usage` screen, then `quota-state.sh set`s
  **both** windows with `measured_at = now` and `source: probe`. The weekly
  figure is the account-wide cap (`limits[]` with `group == "weekly"` and no
  `scope`), falling back to `seven_day.utilization`; the tightest **scoped**
  cap is stored apart, as the `weekly_scoped` window behind the `(F22%)` chip,
  rather than folded into the same number; the 5h figure gets corrected by the
  same request,
  which is also why it never shows the grey `?` while the probe is healthy.
- **A measurement outranks a cache.** While a window's stored reading is the
  probe's and younger than two probe intervals, no session reading displaces
  it. A session's first render can mistake frozen headers for a fresh API
  response, so that flag alone cannot establish which plan the reading belongs
  to. If the probe ages out, session readings become the fallback. Before the
  gate parks on a low cache reading, it forces a live probe and requires the
  chosen window to carry that measurement. A failed probe lets Claude make its
  request rather than suspending it on uncertain data.
- **Self-healing instead of locking.** Every terminal writes unlocked, so two
  writers can interleave and lose an update — but the merge is monotone-or-fresher
  and re-runs a second later, so a lost update heals itself. A lock would cost more
  than the race does.
- **Never blanks out knowledge.** A non-numeric or absent new reading always loses
  the merge, so a terminal that has not yet seen a single header cannot wipe what
  the others already know.
- The merged value is shown **unmarked while it is fresh** — which terminal
  measured it stays bookkeeping, not worth a glyph. How *old* it is, is not: see
  the grey `?` in §2.
- `quota-state.sh read` emits `used resets_at measured_at source` for the 5h
  window; `read7` the weekly quadruple, `reads` the scoped one (`used resets_at
  measured_at label`). The sibling `quota-gate.sh` consumes all three.
  They are parsed with `cut -d' ' -f<n>`, **not** `${x%% *}`/`${x##* }` —
  when the output grew a third field the suffix-strip form silently started
  returning `measured_at` where `resets_at` was meant. Extending an output that
  others parse positionally is exactly where a "harmless" change breaks a consumer.

### Context-aware idle warning
- The "-N" clock and the context counter are coloured against **the session's
  real prompt-cache TTL** (read off `cache_creation.ephemeral_{5m,1h}_input_tokens`,
  see §3.1) via one shared `cache_phase()` predicate: orange in the last 20 %
  before it, red once past it. That predicate is deliberately **money-blind** — it
  answers a question about time only — and a second predicate, `miss_big()`,
  decides whether the state is worth *blinking* about (uncached re-send > **$2**,
  the same figure the bar prints as `⇒+=$2.1`). Splitting them is what lets
  the clock report a cheap miss in plain text instead of having to choose between
  shouting and staying silent; gating the alarm on money rather than tokens means
  the threshold means the same thing on Haiku as on Opus, and the reason for the
  alarm is legible in the alarm itself.
- The cached-transcript file is versioned in its **name**
  (`claude-statusline-cache-v2-<id>.txt`). It's keyed on the transcript's mtime
  alone, so when the cached line gained three fields, an old five-field line
  would have been served as "valid" until the transcript next changed. Bumping
  the filename retires the whole generation at once — cheaper than teaching the
  reader to detect its own staleness.

### Cheap shell/rendering touches
- **Free animation off the refresh clock:** the "billing" flower animates
  (`·` `✢` `✳` `✻` `✽` plus a `$` beat, ping-ponged) by deriving its frame from `now % 9` — a
  wall-clock value the script already fetches — and letting `refreshInterval: 1`
  advance it. No timers, no background process, zero extra work per render. All
  five glyphs are **single cell** *and* share a baseline (see the `∗` note
  above), so the line neither shifts width nor wobbles mid-animation. Reusing
  Claude Code's own spinner glyphs is deliberate: the status line then reads as
  part of the UI rather than as a bolt-on.
- ANSI colors are built once from `printf '\033'`; thresholds recolor each field
  (context %, quota left, burn arrow, idle age) inline.
- The `/effort` suffix is spliced **around** the model's `(context)` label using
  pure shell parameter expansion (`${model%% (*}` / `${model#* (}`) — no subshell.
- Size label comes from either the model's `(size)` suffix (sed) or is computed
  from `context_window_size` (bc), then abbreviated K/M — and is suppressed
  entirely when the model is Opus or Fable on a 1M window (`is_1m_family`, set
  by the same `case` that strips `(1M)` off the display name before the effort
  splice).
- **Burn-rate arrow** (`↑↗↘↓`): awk ratio `r = quota_left_frac / time_left_frac`
  over the hardcoded 18000s window, with reciprocal-symmetric bands so surplus and
  deficit are treated evenly; no arrow when on-track; arrow colored green/orange/red.
- The whole spend segment is **suppressed** when the session total rounds to
  `$0.00`.
- **`folder@branch` is second-to-last, between spend and the weekly quota** (§5),
  painted teal (256-colour 80, `#5fd7d7`) to match the border Claude Code draws
  around the prompt and the session title it writes on that border — so the two
  read as one frame.
- **The effort level is abbreviated to its lower-case initial(s)** — `l` / `m` /
  `h` / `xh` / `max`. It is a mode you set and rarely change, so the bar only has
  to *confirm* it, and lower case keeps the suffix from being read as part of the
  model name (§1). `max` is `max` and not `m` on purpose: `m` is `medium`, and a
  silent collision between the cheapest and the most expensive setting is the one
  abbreviation that must never happen. An unrecognised level prints raw.
- **The branch is printed only when it is neither `master` nor `main`.** The
  trunk is the default state, so naming it says nothing; printing it on every
  render trains the eye to skip that part of the line — which is exactly when
  you'd miss the one time it mattered. Absence of `@branch` therefore *means*
  "on the trunk", and any `@something` you do see is worth reading.
- **The spend segment is built early but emitted last.** It is computed next to
  the prompt-cache forensics it derives from (§3.1) and appended after the
  location, so the assembly order in the script is deliberately not the reading
  order of the bar.

---

## The full script — `~/.claude/statusline-command.sh`

To reproduce this exact status line: save the script below to `~/.claude/statusline-command.sh`, make it executable (`chmod +x`), and wire it up with the `statusLine` block shown at the top of this file. It is embedded here verbatim so it ships with the course materials — this copy is a snapshot and must be re-synced whenever the canonical script changes.

```sh
#!/bin/sh
# Claude Code status line:
#   "Model/e (ctx% of SIZE) [+N×agents +…] | 5h% / reset | spend folder[@branch] 7d quota $week/Nd"
#
# Ordered by how fast each figure moves: the model line is fixed, the 5h window
# and the spend change within a turn, the folder changes when you cd, and the
# weekly figure barely moves at all — so the eye can stop scanning left-to-right
# as soon as it has what it came for, and the most static segment is the one
# that falls off the right edge first on a narrow terminal.
#
# MAINTENANCE RULE: whenever this script changes (format, segments, colors,
# thresholds, turn-state logic — anything that alters behaviour), update its
# companion reference in the same change:
#   ~/workspace/victor-statusline/claude/victor-claude-statusline.md
#   (published at https://github.com/victorrentea/victor-statusline)
# The two are one unit; a behaviour change not reflected there is a bug in the
# change, not a follow-up.
# Epoch -> clock text. `date -r EPOCH` is the BSD/macOS spelling; on GNU (Linux)
# `-r` names a FILE and the epoch is spelled `date -d @EPOCH`. BSD goes first so
# macOS never pays for a second fork; on Linux the failed first call is silent.
# A non-numeric epoch is refused up front: BSD's `-d` is a DST flag, not a date,
# so junk must never fall through to it.
fmt_epoch() {
  case "$1" in ''|*[!0-9]*) return 1 ;; esac
  date -r "$1" "$2" 2>/dev/null || date -d "@$1" "$2" 2>/dev/null
}
# File mtime as epoch seconds. GNU spelling FIRST, and the order matters: on GNU
# `stat -f` means "filesystem status" -- it exits 1 but still writes a block of
# filesystem info to stdout, so trying the BSD form first would fill the caller's
# variable with that block. On BSD `stat -c` just fails, silently.
file_mtime() { stat -c %Y "$1" 2>/dev/null || stat -f %m "$1" 2>/dev/null; }
# "<mtime> <path>" per file, one stat(1) for the lot. Same GNU-first order.
files_mtime() { stat -c '%Y %n' "$@" 2>/dev/null || stat -f '%m %N' "$@" 2>/dev/null; }
# "2026-09-20T12:00:00" (UTC) -> epoch. BSD `date -j` first; the GNU `date -d`
# fallback runs only where `date --version` proves it is GNU, because on BSD `-d`
# is that DST flag and must not be reached with a string it cannot parse.
utc_epoch() {
  date -j -u -f "%Y-%m-%dT%H:%M:%S" "$1" +%s 2>/dev/null ||
    { date --version >/dev/null 2>&1 && date -u -d "$1" +%s 2>/dev/null; }
}
input=$(cat)
session_id=$(echo "$input" | jq -r '.session_id // empty')
# --- Diagnostic hatch, off unless ~/.claude/statusline-debug exists ---------
# Records what each terminal was HANDED and what it RENDERED, one line per
# render. Off by default (one stat(2) per render); `touch` the flag file to arm.
# Worth keeping wired in rather than re-adding ad hoc: every quota bug in this
# bar has been a disagreement between terminals, and the only way to see one is
# to watch all of them at the same instant — which is unreproducible after the
# fact, because the evidence is overwritten by the next window.
if [ -f "$HOME/.claude/statusline-debug" ]; then
  echo "$input" | jq -c --arg t "$(date +%s)" \
    '{t:$t,sid:(.session_id//""|.[0:8]),rl:.rate_limits}' \
    >> "$HOME/.claude/statusline-debug.log" 2>/dev/null
fi
# ---------------------------------------------------------------------------
model=$(echo "$input" | jq -r '.model.display_name // "Claude"' | sed 's/ context)/)/')
effort=$(echo "$input" | jq -r '.effort.level // empty')
# Kept before either one is rewritten below: $model grows a size label and a
# placeholder, $effort shrinks to a letter, and the subagent chip further down
# needs both in their original form — it inherits them for agents that have not
# said yet what they are running on.
model_name="$model"
effort_raw="$effort"
# --- The 1M families' window size is a constant, and a constant is not information
# Opus and Fable only ever run at 1M here, so "(1M)" in the name and "/1M" after
# the token count repeat, on every render of every session, a fact that was
# never in doubt. Both are dropped: the segment reads "Opus 5xh 330K" or
# "Fable 5.1h 330K", and 330K against a window everyone in the room already
# knows is the whole message. The label survives for every other family,
# because there it is a real variable — Sonnet's "/200K" is a smaller window,
# and a small window is exactly the case where "how much room is left" still
# needs its denominator spelled out. (An Opus or Fable run at 200K would keep
# its label too: the suffix is only stripped when it is the one that says
# nothing.)
is_1m_family=""
case "$model" in
  *Opus*|*Fable*) is_1m_family=1; model="${model% (1M)}" ;;
esac
# Abbreviated to its initial(s), in LOWER case. The effort level is a mode you
# set and then rarely change, so the bar only has to CONFIRM it, not teach it —
# and one letter buys back three or four columns on the most-read part of the
# line. Lower case because the abbreviation is glued straight onto the model
# name ("Opus 5m"): a capital there reads as part of the name — "Opus 5M" looked
# like a model called 5M, exactly the misreading a memory-size suffix invites on
# a line that also prints "66K/200K" — while a lower-case letter is visibly a
# modifier hanging off the name and never competes with it.
# "max" is max and not m, deliberately: m is medium, and a silent collision
# between the cheapest and the most expensive setting is the one abbreviation
# that must never happen. An unrecognised level prints raw rather than being
# guessed at — a new level is worth reading in full the first time you meet it.
case "$effort" in
  low)    effort=l ;;
  medium) effort=m ;;
  high)   effort=h ;;
  xhigh)  effort=xh ;;
  max)    effort=max ;;
esac
# Glued straight onto the name, no separator: "Opus 5h", not "Opus 5/H". The
# slash was doing the work of a delimiter in a place that has no ambiguity to
# resolve — the effort is always a trailing lower-case letter or two, and the
# model name never ends in one — so it only added a stroke of visual noise to
# the very first thing the eye lands on. Model and effort are also one thought
# ("which brain, at what setting"), and the separator kept splitting them into
# two.
if [ -n "$effort" ]; then
  case "$model" in
    *" ("*) model="${model%% (*}${effort} (${model#* (}" ;;
    *)      model="${model}${effort}" ;;
  esac
fi
# Price of the model in play, so the cache-miss figures below are this session's
# money and not a generic one: $in_rate is base input $/MTok, $rd_mult the cache
# READ multiplier. Writes are the same everywhere (1.25x for 5m, 2x for 1h); the
# read is NOT — 0.1x is the old universal rule, but Opus 5.5 reads at 0.05x and
# Fable/Mythos 5.1 and 5.2 at 0.025x. From the pricing page, 2026-09-30, plus
# Fable 5.2 (2026-11):
#   Opus 5.5  $4  in, $5 5m-write, $8 1h-write, $0.20 read, $20 out
#   Fable 5.2 $8  in, $10 5m-write, $16 1h-write, $0.20 read, $40 out
#   Opus 5/4.5-4.8 $5 · Sonnet 5/5.5 $2 · Sonnet 4.x $3 · Haiku 4.5 $1
#   Fable 5/5.1, Mythos $10 — 1M context at the standard rate, no long-context
#   premium on any of them.
# Fable 5.2 used to fall through to the generic "*fable*" row ($10, 0.1x read)
# and every rebuild it priced came out 20% too dear: a real 483K resume billed
# $7.76 for the WHOLE turn while the bar printed "$7.7(9.2⏱)", a miss bigger
# than the turn it was part of (2026-12-07).
# Matched on the model ID first (it names the exact version), then on the
# untouched display name ($model_name: $model already has the effort letter glued
# on, "Opus 5.5h", and further down grows a size label and a placeholder).
# ORDER MATTERS: "opus-5" is a prefix of "opus-5-5", so every x.5 comes before
# its x. A single "*Opus*) 5" once priced Opus 5.5 at Opus 5's $5 (25% high) and
# its reads at 0.1x instead of 0.05x — the whole miss figure was ~22% too dear.
model_id=$(echo "$input" | jq -r '.model.id // empty')
rd_mult=0.1
case "$model_id $model_name" in
  *fable-5-2*|*mythos-5-2*|*"Fable 5.2"*|*"Mythos 5.2"*) in_rate=8;  rd_mult=0.025 ;;
  *fable-5-1*|*mythos-5-1*|*"Fable 5.1"*|*"Mythos 5.1"*) in_rate=10; rd_mult=0.025 ;;
  *fable*|*mythos*|*Fable*|*Mythos*)                     in_rate=10 ;;
  *opus-5-5*|*"Opus 5.5"*)                               in_rate=4;  rd_mult=0.05 ;;
  *opus-4-1*|*opus-4-0*|*opus-4-2025*|*"Opus 4.1"*)      in_rate=15 ;;
  *opus*|*Opus*)                                         in_rate=5 ;;
  *sonnet-5-5*|*"Sonnet 5.5"*)                           in_rate=2;  rd_mult=0.05 ;;
  *sonnet-5*|*"Sonnet 5"*)                               in_rate=2 ;;
  *sonnet*|*Sonnet*)                                     in_rate=3 ;;
  *haiku-5-5*|*"Haiku 5.5"*)                             in_rate=0.1 ;;
  *haiku-3*|*"Haiku 3"*)                                 in_rate=0.8 ;;
  *haiku*|*Haiku*)                                       in_rate=1 ;;
  *)                                                     in_rate=5 ;;
esac

ctx=$(echo "$input" | jq -r '.context_window.used_percentage // empty')
total=$(echo "$input" | jq -r '.context_window.context_window_size // empty')
# The exact prompt size of the last request (input + cache write + cache read).
# used_percentage is Math.round()ed by Claude Code, so on a 1M window it moves in
# 10K steps; this is what the miss forecast is priced off when it is present.
ctx_in=$(echo "$input" | jq -r '.context_window.total_input_tokens // empty')
five=$(echo "$input" | jq -r '.rate_limits.five_hour.used_percentage // empty')
reset=$(echo "$input" | jq -r '.rate_limits.five_hour.resets_at // empty')
week=$(echo "$input" | jq -r '.rate_limits.seven_day.used_percentage // empty')
week_reset=$(echo "$input" | jq -r '.rate_limits.seven_day.resets_at // empty')

# `rate_limits` is NOT a live feed: it caches the headers of *this session's*
# last API response. A terminal that has been idle keeps showing frozen numbers,
# which is why two terminals disagree about how much quota is left. Merge with
# the machine-wide file so every terminal displays the freshest reading any of
# them has seen. Which terminal measured it stays bookkeeping -- not worth a
# glyph -- but HOW OLD the reading is is not, see the "?" below.
#
# Freshness is something only this script can report, because only it sees the
# payload twice: if `rate_limits` differs from what this session published on the
# previous render, a new API response landed in between and the numbers are being
# observed live. If it is byte-identical, we are re-reading a frozen cache and
# must not let it pass for evidence. (Under-reporting freshness is the safe
# direction: it can only make the bar admit doubt it need not have.)
rl_now="${five:-} ${reset:-0} ${week:-} ${week_reset:-0}"
rl_seen="/tmp/claude-statusline-rl-${session_id:-default}.txt"
fresh=0
# Keyed on EITHER window: a plan with no 5h window (2026-10-31 on) sends only
# the weekly one, and gating on $five alone left that reading never "fresh".
if [ -n "$five$week" ]; then
  [ "$(cat "$rl_seen" 2>/dev/null)" = "$rl_now" ] || fresh=1
  [ "$fresh" = 1 ] && printf '%s' "$rl_now" > "$rl_seen"
fi
merged=$("$HOME/.claude/hooks/quota-state.sh" publish \
  "${five:-}" "${reset:-0}" "${week:-}" "${week_reset:-0}" "$fresh" 2>/dev/null)
five_age=""
if [ -n "$merged" ]; then
  m_five=$(printf '%s' "$merged" | cut -d' ' -f1)
  m_reset=$(printf '%s' "$merged" | cut -d' ' -f2)
  m_week=$(printf '%s' "$merged" | cut -d' ' -f3)
  m_week_reset=$(printf '%s' "$merged" | cut -d' ' -f4)
  m_meas=$(printf '%s' "$merged" | cut -d' ' -f5)
  # "none": the account's plan has no 5h window at all (the probe saw
  # five_hour: null). The cell is dropped outright -- even if this session's
  # payload still carries a 5h figure cached from before the plan changed.
  if [ "$m_five" = none ]; then
    five=""
    reset=""
  elif [ "$m_five" != "-1" ]; then
    five=$m_five
    reset=$m_reset
    case "$m_meas" in ''|*[!0-9]*|0) five_age=999999 ;;
      *) five_age=$(( $(date +%s) - m_meas )); [ "$five_age" -lt 0 ] && five_age=0 ;;
    esac
  fi
  if [ -n "$m_week" ] && [ "$m_week" != "-1" ]; then
    week=$m_week
    week_reset=$m_week_reset
  fi
  # Fields 6-8 are the account's tightest PER-MODEL weekly cap -- Fable has had
  # one since 2026-09 -- with the model's name and its own reset. It is a
  # different budget from the weekly above, not a better reading of it, so it
  # gets its own chip rather than being folded in. Probe-only: a session's
  # `rate_limits` never carries it, which is why it survives a render where the
  # probe has not run (quota-state.sh passes it through untouched).
  wscoped=$(printf '%s' "$merged" | cut -d' ' -f6)
  wscoped_label=$(printf '%s' "$merged" | cut -d' ' -f7)
  wscoped_reset=$(printf '%s' "$merged" | cut -d' ' -f8)
fi

# The merge above is only as good as the freshest SESSION cache on the machine,
# and a cache cannot notice an allowance that GREW: after a plan switch (Max 5x
# -> 20x, 2026-09-11) every idle terminal kept re-publishing the old plan's 94%
# and the bar read "6% left" for hours while the account was at 5% used -- see
# the header of quota-state.sh. So every CLAUDE_QUOTA_PROBE_SECS (300) some
# render kicks quota-probe.sh, which asks the account's usage endpoint and
# writes BOTH windows into quota.json as the reading the merge lets no frozen
# payload displace; it lands in $merged on the next render, so the 5h figure is
# corrected by the same request and is fresh by construction (measured_at=now).
# Kicked in the background and only when the stamp's mtime is old, so a render
# costs one stat(2) here; the probe takes a lock, so a hundred renders racing
# across the boundary send one request between them.
probe_stamp="${CLAUDE_QUOTA_PROBE_FILE:-$HOME/.claude/quota-probe}"
probe_secs="${CLAUDE_QUOTA_PROBE_SECS:-${CLAUDE_WEEKLY_QUOTA_PROBE_SECS:-300}}"
case "$probe_secs" in ''|*[!0-9]*|0) probe_secs=300 ;; esac
probe_at=$(file_mtime "$probe_stamp")
case "$probe_at" in ''|*[!0-9]*) probe_at=0 ;; esac
if [ "$(( $(date +%s) - probe_at ))" -ge "$probe_secs" ] \
   && [ -x "$HOME/.claude/hooks/quota-probe.sh" ]; then
  nohup "$HOME/.claude/hooks/quota-probe.sh" >/dev/null 2>&1 </dev/null &
fi
# Past this, no terminal on the machine has re-confirmed the 5h figure and it is
# no longer a fact, only the last thing anybody saw. It is still the best number
# available -- so it is shown, but marked (see $STALE_5H use below).
STALE_5H="${CLAUDE_QUOTA_STALE_SECS:-900}"

ESC=$(printf '\033')
RESET="${ESC}[0m"
ORANGE="${ESC}[38;5;208m"
RED="${ESC}[31m"
BLUE="${ESC}[38;5;111m"
GREEN="${ESC}[38;5;78m"
# Claude Code paints the prompt box border and the session title on it in teal;
# 80 (#5fd7d7) is the closest 256-colour match, so the folder name in the status
# line reads as part of that same frame. Bump to 73/79/116 to taste.
TEAL="${ESC}[38;5;80m"
# Grey is the "do not act on this" colour: it says the figure is present but
# unverified, without borrowing the meaning of orange/red (which mean "low").
GREY="${ESC}[38;5;244m"

# --- Light page -------------------------------------------------------------
# The Claude theme is `custom:follow-macos`, whose `base` Victor Mac flips
# with the macOS appearance, and session-color.sh repaints the Claude tabs with
# it: #2e3440 polar night in dark mode, #eceff4 snow storm in light mode. Every
# colour above was tuned on the dark tint — 111/78/80 are pale enough to vanish
# on the light one, and the quota and folder chips turn into heavy dark blocks.
# So on a light page the text colours drop to their deep counterparts and every
# chip becomes a pastel ground under black text. Read from the theme file, not
# from `defaults`: a builtin read instead of a fork per render, and it is the
# exact switch Claude itself is following. CLAUDE_STATUSLINE_LIGHT=0/1 overrides.
LIGHT_UI="${CLAUDE_STATUSLINE_LIGHT:-}"
if [ -z "$LIGHT_UI" ]; then
  LIGHT_UI=0
  _theme_json=''
  [ -r "$HOME/.claude/themes/follow-macos.json" ] \
    && read -r _theme_json < "$HOME/.claude/themes/follow-macos.json" 2>/dev/null
  case "$_theme_json" in *'"base": "light"'*) LIGHT_UI=1 ;; esac
fi
if [ "$LIGHT_UI" = 1 ]; then
  ORANGE="${ESC}[38;5;166m"
  BLUE="${ESC}[38;5;25m"
  GREEN="${ESC}[38;5;28m"
  TEAL="${ESC}[38;5;30m"
fi

# --- Bloom ramp: the five brightness steps the running turn's cost breathes
# through, in step with the flower's own bloom (see the $((now % 9)) case below).
# The clay/salmon family, because that is what Claude Code paints "Working…" in
# — the two are not synchronised (the spinner redraws several times a second and
# does not expose its phase; this bar redraws once), but they should at least be
# the same colour of "busy".
#
# The ramp travels pale -> SATURATED, not dark -> light. A luminance ramp only
# works against a known background, and this bar is read on a white IntelliJ
# terminal as often as on a dark one: #ffd7af at the peak is invisible on white,
# #444 at the trough is invisible on black. Saturation survives both, so every
# frame stays legible and only the *urgency* of the hue moves.
BLOOM0="${ESC}[38;5;180m"   # #d7af87 palest — the closed "·"
BLOOM1="${ESC}[38;5;174m"   # #d78787 muted salmon
BLOOM2="${ESC}[38;5;173m"   # #d7875f clay, Claude's own
BLOOM3="${ESC}[38;5;209m"   # #ff875f coral
BLOOM4="${ESC}[38;5;202m"   # #ff5f00 peak — full bloom, and the "$" flash

# --- Warning hue (was: Blink) ------------------------------------------------
# No longer blinks (7 Oct 2026): the warning is a steady foreground hue. It used
# to alternate between the hue and the terminal's normal colour once a second;
# the history below explains why it was two states rather than a ramp.
#
# This replaces a six-step background ramp that breathed from black up to full
# hue and back. The ramp had the failure mode of all gradients used as alarms:
# adjacent frames differ so little that the movement only registers if you are
# already looking at it, which is precisely the case where you did not need to be
# told. Two states are unmissable in peripheral vision, which is the only place
# this warning is ever actually seen. Losing the background also gives the digits
# back the terminal's own contrast instead of white-on-dark-red.
#
#   pulse red|orange <text>
pulse() {
  _hue=$1; shift
  case "$_hue" in
    red) _col=$RED ;;
    *)   _col=$ORANGE ;;
  esac
  # STEADY since 7 Oct 2026: Victor asked for no more blinking — the warning
  # stays lit in its hue on every frame. The name and the call sites are kept
  # so the "which cells light up together" logic below is unchanged.
  printf '%s%s%s' "$_col" "$*" "$RESET"
}

if [ -n "$ctx" ]; then
  ctx_pct=$(printf '%.0f' "$ctx")

  # Resolve size label
  size_label=""
  if echo "$model" | grep -q '('; then
    size_label=$(echo "$model" | sed -n 's/.*(\(.*\)).*/\1/p')
    model=$(echo "$model" | sed 's/ *(.*)//')
  elif [ -n "$total" ]; then
    if [ "$total" -ge 1000000 ]; then
      size_label=$(printf '%.0fM' "$(echo "$total / 1000000" | bc -l)")
    else
      size_label=$(printf '%.0fK' "$(echo "$total / 1000" | bc -l)")
    fi
  fi

  if [ -n "$size_label" ] && [ -n "$total" ]; then
    used_tokens=$(printf '%.0f' "$(echo "$ctx * $total / 100" | bc -l)")
    if [ "$used_tokens" -ge 1000000 ]; then
      abs_label=$(printf '%.2fM' "$(echo "$used_tokens / 1000000" | bc -l)")
    elif [ "$used_tokens" -ge 1000 ]; then
      abs_label=$(printf '%.0fK' "$(echo "$used_tokens / 1000" | bc -l)")
    else
      abs_label="${used_tokens}"
    fi
    pct_str="${ctx_pct}%"
    if [ "$ctx_pct" -ge 95 ]; then
      pct_str="${RED}${pct_str}${RESET}"
    elif [ "$ctx_pct" -ge 65 ]; then
      pct_str="${ORANGE}${pct_str}${RESET}"
    fi
    # On a 1M window the denominator is dropped entirely for Opus and Fable
    # (see the is_1m_family note at the top) and the "• N%" goes with it: the
    # pair "330K" and "a window you already know is 1M" IS the ratio, and a
    # percentage would only restate it in a second unit. Any other family on a
    # 1M window keeps "used/size", which is likewise self-evident. Smaller
    # windows keep the explicit "• N%", where the ratio is not something the
    # eye can do on sight.
    # The token count is emitted as a PLACEHOLDER, not as final text: whether it
    # should sit still in blue or breathe orange/red depends on the prompt-cache
    # TTL and on how long you have been idle, and neither is known until the
    # transcript has been parsed a hundred lines below. Substituting at the end
    # keeps this block about layout and the pulse decision in one place with the
    # other cache logic, instead of splitting the rule across the file.
    if [ "$size_label" = "1M" ] && [ -n "$is_1m_family" ]; then
      model="$model @@CTX@@"
    elif [ "$size_label" = "1M" ]; then
      model="$model @@CTX@@/${size_label}"
    else
      model="$model @@CTX@@/${size_label} • ${pct_str}"
    fi
  fi
fi

# **A microphone in front of the row when Walkie Talkie is bound to THIS
# session.** The relay's chip already says where the words go, and it says it
# beside the cursor — the one place Victor is not looking while an agent works,
# and which macOS hides the moment he touches the keyboard. In a screen of
# identical terminals that left *which of these is bound?* unanswered anywhere in
# the window itself. This row is always at the bottom of the right terminal.
#
# **On a violent background, not as a bare emoji.** 🎙️ alone on the status line
# is one more glyph in a row already full of them — it was there and could not be
# seen, which is the same failure the chip's own selection row had. White on 196
# is a badge: the eye finds it without reading the row.
#
# **The tty is the only handle both sides hold.** The relay binds a Terminal tab
# by tty and publishes it; this bar already resolves its own tty for the
# `~/.claude/cwd/<ttysNNN>` publisher below, and for the same reason — $PPID's,
# not $$'s, since Claude Code spawns this script without a controlling terminal
# but keeps one itself.
#
# **The fast path is a file that is not there.** Nothing bound means one failed
# builtin `read` and no fork at all, which matters on a bar that re-renders every
# second in every open session. The `ps` runs only when a binding exists *and*
# this session's tty has not been resolved yet — once per session, memoised
# beside the cwd markers.
mic=""
_bt=""
[ -r "$HOME/.walkie-talkie/bound-tty" ] && read -r _bt < "$HOME/.walkie-talkie/bound-tty" 2>/dev/null
if [ -n "$_bt" ]; then
  _mytty=""
  _ttyf="$HOME/.claude/cwd/.tty-$PPID"
  [ -r "$_ttyf" ] && read -r _mytty < "$_ttyf" 2>/dev/null
  if [ -z "$_mytty" ]; then
    # tr, not ${_mytty// /}: this is a #!/bin/sh script and dash aborts the whole
    # render on that bash-only expansion ("Bad substitution").
    _mytty=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' ')
    case "$_mytty" in
      ttys*) { mkdir -p "$HOME/.claude/cwd" && printf '%s' "$_mytty" > "$_ttyf"; } 2>/dev/null || : ;;
    esac
  fi
  if [ -n "$_mytty" ] && [ "$_bt" = "$_mytty" ]; then
    # **Yellow means aimed here.** The one fact the marker carries — this is the
    # session the relay's words would come to — on the one row that is always on
    # screen. Black on the 226: yellow that bright cannot carry white text, and a
    # badge that has to be squinted at is the failure this background was added
    # to fix in the first place.
    mic="${ESC}[1;30;48;5;226m 🎙️ ${RESET} "
  fi
fi
unset _bt _mytty _ttyf

# 📡 = this session is reachable remotely (/remote-control is on). Claude
# Code's presence file `~/.claude/sessions/<pid>.json` — $PPID is that pid, as
# above — carries a `bridgeSessionId` exactly while the session is bridged to
# claude.ai. One builtin `read` of a one-line file, no fork.
rc=""
_ps=""
[ -r "$HOME/.claude/sessions/$PPID.json" ] && read -r _ps < "$HOME/.claude/sessions/$PPID.json" 2>/dev/null
case "$_ps" in *'"bridgeSessionId"'*) rc="📡 " ;; esac
unset _ps

# ☠️ (on red) = this session was told to close its own Terminal window when the
# task lands (the close-terminal skill). Worth a badge because the window is
# about to vanish with its scrollback: whoever glances at the row should know
# not to leave anything in it they still want to read. The marker is the log
# the PostToolUse `Skill` hook in settings.json already keeps,
# /tmp/claude-skills-<session>.txt, one skill name per line — so nothing new
# has to be written anywhere, and the badge appears the moment the skill loads
# (or earlier: hooks/kamikaze-skull.sh writes the line when a prompt says "kamikaze").
# A builtin `read` loop, not grep: no fork on a bar that re-renders every second.
kamikaze=""
_sk="/tmp/claude-skills-${session_id:-none}.txt"
if [ -n "$session_id" ] && [ -r "$_sk" ]; then
  while IFS= read -r _l || [ -n "$_l" ]; do
    case "$_l" in *close-terminal) kamikaze="${ESC}[1;97;48;5;196m ☠️ ${RESET} "; break ;; esac
  done < "$_sk"
fi
unset _sk _l

out="${rc}${mic}${kamikaze}${model}@@SUB@@"

# quota-gate.sh writes the wake epoch and the window that caused this terminal
# to park. Old one-field markers predate weekly gating and are therefore 5h.
# Read it once so the sleep indicator can be attached to the matching quota.
park_wake=""
park_window=""
park="$HOME/.claude/quota-park/$session_id"
if [ -n "$session_id" ] && [ -f "$park" ]; then
  IFS=' ' read -r park_wake park_window < "$park" || :
  [ -n "$park_window" ] || park_window=five_hour
  case "$park_window" in five_hour|seven_day|weekly_scoped) ;; *) park_wake=""; park_window="" ;; esac
  case "$park_wake" in
    ''|*[!0-9]*) park_wake=""; park_window="" ;;
    *)
      park_now=$(date +%s)
      if [ "$park_wake" -le "$park_now" ] 2>/dev/null; then
        park_wake=""; park_window=""
      fi
      ;;
  esac
fi

if [ -n "$five" ]; then
  left=$(printf '%.0f' "$(echo "100 - $five" | bc -l)")
  # --- The quota chip: this cell's own background block ----------------------
  # Same move as the folder chip further down, and for the same reason: a
  # painted block is a harder edge than a pipe, so the two pipes that used to
  # fence this cell off are gone and a single space on each side does the job.
  # With the folder already chipped, chipping this one turns the bar into a
  # ZEBRA -- model, [chip], spend, [chip], weekly -- and alternating ground is
  # something the eye sorts before it has read a single glyph, which is exactly
  # what a status bar wants from its separators.
  #
  # The ground is DARK and light text stays light, unlike the folder chip's pale
  # half. A pale block here was tried first and read as violent: it lands in the
  # middle of the bar, it is on screen every second of every session, and the
  # eye kept going to it instead of to the thing it was actually looking for.
  # 60 (#5f5f87) is one step up from the window's own polar night (#2e3440) in
  # the same blue-grey family -- close enough to sit quietly, far enough to
  # still read as a block. The folder chip is the loud one BY DESIGN (it changes
  # per folder, so it has to be told apart from nineteen others); this one never
  # changes, so it only has to be found.
  #
  # The ground carries the low-quota alarm, staying dark as it does so.
  # Painting the digits red inside the cell is the weaker signal of the two, and
  # it never worked anyway: $pct_part already ends in a colour reset from the
  # arrow, so the wrapping red died before it reached the number it was meant to
  # warn about. Moving the alarm to the background fixes that by construction --
  # no inner sequence can cancel a ground -- and the whole cell changes colour at
  # a glance instead of two digits inside it.
  #   >=15%  slate blue-grey (60) -- calm, the steady state, matched to the window
  #   <15%   dark amber      (94) -- spend it more slowly
  #   <5%    dark maroon     (88) -- about to run out
  # Text stays 231 on all three: the alarm is the hue of the block, not a
  # second thing to read.
  _qbg=60
  if [ "$left" -lt 5 ] 2>/dev/null; then
    _qbg=88
  elif [ "$left" -lt 15 ] 2>/dev/null; then
    _qbg=94
  fi
  # Every colour used INSIDE the chip carries the ground with it, and "back to
  # normal" means back to $QCHIP, never $RESET: a reset punches a hole straight
  # through the block, and the arrow, the 💤 and the stale "?" all sit in the
  # middle of it. The hues are the bar's usual green/orange/red -- they were
  # tuned for a dark terminal and this ground is a dark terminal -- except the
  # grey, which climbs from 244 to 248 because 244 on a lifted ground is no
  # longer muted, it is merely dim.
  _qb="${ESC}[48;5;${_qbg}m"
  QCHIP="${_qb}${ESC}[38;5;231m"
  QGREEN="${_qb}${ESC}[38;5;78m"
  QORANGE="${_qb}${ESC}[38;5;208m"
  QRED="${_qb}${ESC}[38;5;203m"
  QGREY="${_qb}${ESC}[38;5;248m"
  # Light page: the same three states as pastels — lavender 189 (calm), peach
  # 223 (<15%), pink 217 (<5%) — under black text, with the arrow hues deepened
  # to stay legible on a pale ground.
  if [ "$LIGHT_UI" = 1 ]; then
    case "$_qbg" in 88) _qbg=217 ;; 94) _qbg=223 ;; *) _qbg=189 ;; esac
    _qb="${ESC}[48;5;${_qbg}m"
    QCHIP="${_qb}${ESC}[38;5;16m"
    QGREEN="${_qb}${ESC}[38;5;28m"
    QORANGE="${_qb}${ESC}[38;5;166m"
    QRED="${_qb}${ESC}[38;5;160m"
    QGREY="${_qb}${ESC}[38;5;242m"
  fi
  ind=""
  dur=""
  until_time=""
  if [ -n "$reset" ]; then
    now=$(date +%s)
    diff=$((reset - now))
    if [ "$diff" -gt 0 ]; then
      h=$((diff / 3600))
      m=$(((diff % 3600) / 60))
      until_time=$(fmt_epoch "$reset" +%H:%M)
      # "1h23", not "1:23". A colon is how a WALL CLOCK is written, and this
      # segment has a real wall clock in it ($until_time, the reset hour), so
      # "1:23" invited exactly one misreading — a time of day rather than the
      # time still to run. Unit letters cannot be misread as an hour. Under an
      # hour it is already "23m" and stays that way; the "h" only shows up when
      # there are hours to show, and the minutes stay zero-padded behind it
      # ("1h05") so the field does not change width as the hour drains.
      if [ "$h" -gt 0 ]; then
        dur=$(printf '%dh%02d' "$h" "$m")
      else
        dur="${m}m"
      fi
      # Burn-rate vs time: compare quota-remaining to time-remaining within the
      # 5h (18000s) window. ratio r = quota_left_frac / time_left_frac.
      # r>1 => more quota than time left (surplus); r<1 => burning too fast.
      ind=$(awk -v five="$five" -v diff="$diff" 'BEGIN{
        q=(100-five)/100; t=diff/18000;
        if (t<=0){ exit }
        r=q/t;
        if (r>=1.5)       print "↑";
        else if (r>=1.15) print "↗";
        else if (r>=0.87) print "";
        else if (r>=0.67) print "↘";
        else              print "↓";
      }')
      # Color the burn-rate arrow: up/surplus green, mild deficit orange, hard deficit red.
      case "$ind" in
        "↑"|"↗") ind="${QGREEN}${ind}${QCHIP}" ;;
        "↘")     ind="${QORANGE}${ind}${QCHIP}" ;;
        "↓")     ind="${QRED}${ind}${QCHIP}" ;;
      esac
    fi
  fi
  # Arrow LEADS the number ("↗98%"), it does not trail it. The arrow is the
  # part you read at a glance without parsing digits, and in a left-to-right line
  # the glance lands on the first glyph of the segment — so the trend gets that
  # slot and the exact figure follows for when you actually care.
  #
  # Unless nobody has re-confirmed the reading in $STALE_5H, in which case both
  # of those glyphs are withdrawn and a grey "?" takes their place. The arrow is
  # the part that has to go FIRST: it is computed from quota-left over
  # time-left, so a reading frozen early in the window scores a huge surplus and
  # paints a confident green "↑" — the bar's single most reassuring glyph — at
  # precisely the moment it knows least. "↑78% / 19m" was that failure: not
  # a wrong number politely displayed, but a wrong number ENDORSED. A stale
  # figure is still the best one available and is still shown; what it loses is
  # the right to be believed.
  if [ -n "$five_age" ] && [ "$five_age" -gt "$STALE_5H" ] 2>/dev/null; then
    pct_part="${QGREY}${left}%?${QCHIP}"
  else
    pct_part="${ind}${left}%"
  fi
  # "↗98% / 1h23": quota-left and time-left are two readings of the SAME
  # window, joined with "/" rather than the "•" it replaces. "/" is the only
  # separator inside the cell; where the cell itself ends is said by the chip's
  # edge, which is why there is no pipe around it any more.
  #
  # The word "left" used to trail the pair, on the argument that one label could
  # cover both figures. It could -- and it was still dead weight. Neither figure
  # has ever meant anything else here: a percentage that only ever counts down
  # and a duration that only ever counts down are both obviously remainders, and
  # in months of reading this bar the word never once resolved an ambiguity. It
  # was five columns and a word-shaped speed bump between the numbers and the
  # next segment, on the segment that changes fastest. Dropped in both shapes,
  # with and without a duration.
  # Parked by quota-gate.sh: the account confirmed low quota, and the gate will
  # recheck at $pwake. The glyph stays glued to the quota figure; the next probe
  # clock precedes the reset countdown: "↓1%💤 → 23:21 / 2h20". The two clocks
  # describe different facts, just as they do in the weekly cell.
  #
  # The countdown is still what proves the terminal is alive rather than hung:
  # `refreshInterval` re-runs this script regardless of activity and the gate's
  # `sleep` runs in a child process, so $dur ticks down every render while the
  # turn is blocked.
  #
  # If neither `date -r` (BSD) nor `date -d @` (GNU) can resolve $pwake there is
  # no clock to land on, and the
  # sleep countdown comes back glued to the glyph ("💤2h22") rather than being
  # guessed at — the only case where the second duration earns its columns is
  # the one where it is the only absolute information available.
  sleep_mark=""
  sleep_tail=""
  if [ "$park_window" = five_hour ]; then
    pwake=$park_wake
    pnow=$park_now
    if [ -n "$pwake" ]; then
      pclock=$(fmt_epoch "$pwake" +%H:%M)
      if [ -n "$pclock" ]; then
        sleep_mark="${QORANGE}💤${QCHIP}"
        sleep_tail=" ${QORANGE}→ ${pclock}${QCHIP}"
      else
        pleft=$((pwake - pnow))
        ph=$((pleft / 3600))
        pm=$(((pleft % 3600) / 60))
        if [ "$ph" -gt 0 ]; then
          pfmt=$(printf '%dh%02d' "$ph" "$pm")
        elif [ "$pm" -gt 0 ]; then
          pfmt="${pm}m"
        else
          # Sub-minute: "0m" reads as "stuck", "<1m" reads as "about to wake".
          pfmt="<1m"
        fi
        sleep_mark="${QORANGE}💤${pfmt}${QCHIP}"
      fi
    fi
  fi
  # Low quota is painted by the CHIP'S GROUND, chosen with $_qbg above -- there
  # is no per-figure colouring left here. The old shape wrapped $pct_part and
  # $dur in red, and it could not work: both already end in a colour reset (the
  # arrow's, the 💤's), so the wrapping colour was cancelled before it reached
  # the digits. A ground cannot be cancelled from the inside, and it warns
  # across the whole cell instead of two characters within it.
  if [ -n "$dur" ]; then
    if [ -n "$sleep_tail" ]; then
      body="${pct_part}${sleep_mark}${sleep_tail} / ${dur}"
    else
      body="${pct_part}${sleep_mark} / ${dur}"
    fi
  else
    body="${pct_part}${sleep_mark}${sleep_tail}"
  fi
  five_str="${QCHIP}${body}${RESET}"
  # A space on each side, no pipes: the chip's own edges already say where the
  # cell starts and stops (same argument as the folder chip). The trailing space
  # is handed to whoever comes next through $_five_sep, so the pipe comes back
  # by itself on the days this cell is missing entirely.
  out="$out $five_str"
  _five_sep=' '
fi

# Session spend, broken down as: last turn + session total, each with its token count.
# cost.total_cost_usd is authoritative (matches /usage "Total cost", incl. subagents) but
# is only a running session total; the transcript has no per-message cost (costUSD is null).
# So the last turn's cost is tracked as the delta of the session total since the turn began,
# and the last turn's tokens are summed from the transcript's assistant messages after the
# most recent user prompt. Tokens are deduped by requestId (streaming logs the same usage
# on several lines per API request, so a naive sum over-counts ~2-3x).
abbr_tok() {
  t=$1
  if [ "$t" -ge 1000000 ] 2>/dev/null; then
    printf '%.2fM' "$(echo "$t / 1000000" | bc -l)"
  elif [ "$t" -ge 1000 ] 2>/dev/null; then
    printf '%.0fK' "$(echo "$t / 1000" | bc -l)"
  else
    printf '%s' "$t"
  fi
}

# Format seconds-since-the-turn-ended as " <rel>" (leading space included):
#   <60s -> "-Ns" (ticks -1s,-2s,-3s...), <60m -> "-Nm", else ">1h".
# The leading MINUS is what the word "ago" used to do, in one glyph instead of
# four: a signed offset from now, the same convention a diff or a timeline uses.
# It reads at a glance in a bar where every other cell is already a number, and
# it buys back three cells in the one segment that also has to fit a price.
# ">1h" keeps its own shape — the ">" already points the same direction the minus
# would, and "->1h" would stack two symbols onto one meaning.
# Colored against the ACTUAL prompt-cache TTL of this session ($ttl_secs, read
# off the API usage — 300s or 3600s, see below), not a hardcoded 5 minutes:
#   orange in the last 20% before the TTL (spend it or lose it),
#   red once the TTL has passed (the prefix is gone; your next message pays the
#   cache-WRITE price again — 1.25x or 2x — instead of the read price, $rd_mult).
# Concretely, on a 5-minute TTL: "-4m" is >= 240s and still under 300s, so it
# goes ORANGE — the prefix is alive and you have about a minute to use it.
# "-51m" is far past 300s, so it goes RED — that cache is already gone.
# On a 1-hour TTL the same two readings say the opposite thing: "-4m" is not
# coloured at all, and "-51m" is the orange one (48m is 80% of 60m) with red
# only from 60m on. Which is exactly why the TTL is detected rather than assumed
# — the same "-51m" is a shrug or an emergency depending on it.
# The colour BLINKS only above $MISS_FLOOR; below it the same verdict, price and
# all, is rendered once in the normal colour (see the report-vs-alarm note below).
# Uses globals $used_tokens/$ttl_secs/colors. Echoes nothing for invalid input.
fmt_age() {
  _secs=$1
  case "$_secs" in ''|*[!0-9]*) return 0 ;; esac
  _mins=$((_secs / 60))
  if [ "$_mins" -lt 1 ]; then
    _rel="-${_secs}s"
  elif [ "$_mins" -lt 60 ]; then
    # Minutes stay unrounded through the whole first hour — that is the range
    # where the 1h cache is still the thing being decided about, and where the
    # difference between 41m and 58m is the difference between "later" and "now".
    _rel="-${_mins}m"
  else
    # Past an hour every cache is gone and the reading stops being actionable:
    # 2h, 16h and 3d all mean the same single thing — you are rebuilding from
    # scratch — so they collapse into one glyph-cheap ">1h" rather than three
    # buckets that invite you to compare numbers that no longer differ in
    # consequence. It also reads as its own verdict, which is why the "> TTL"
    # comparison below is dropped in this case: ">1h > 1h" is noise.
    _rel=">1h"
  fi
  # Say WHY it is blinking, in the terms the reader would otherwise have to
  # supply from memory: the idle time, the TTL it is measured against, and what
  # crossing it costs. "-51m" alone is a number with no verdict attached —
  # "(-51m > 5m⇒+=$1.7)" is the verdict, and it is also the one form that
  # survives the TTL being 1h instead of 5m without silently changing meaning.
  #
  # The whole clause sits INSIDE one pair of brackets because it is one
  # statement, not two. The older shape — "-51m > 5m (miss=$1.7)" — put the age
  # and the price side by side as if they were separate readings you happened to
  # get at the same time, and left the reader to supply the connective. They are
  # not separate: the idle time is the CAUSE and the price is its CONSEQUENCE,
  # so "⇒" is printed rather than implied, and "+=" says the figure is what your
  # next message ADDS on top of the turn price to its left, not a second total
  # competing with it. Bracketing the pair also stops the price from floating
  # loose next to the "⊂ $10" that follows and reading as part of the budget.
  # The word "miss" used to sit between "⇒" and "+=" and was dropped (2 Oct 2026):
  # an age past the TTL, an arrow and an added price already say it, and the
  # word only made the clause wider.
  #
  # Only the two VARIABLES blink — the elapsed time and the price. The words
  # around them ("> 5m", "⇒+=") are fixed scaffolding that says how to
  # read those two figures, and blinking them too just widened the flashing block
  # until it was a bar of moving text you had to wait out to read. Held steady,
  # they stay legible during the off-beat and the eye lands straight on whichever
  # of the two numbers it came for.
  #
  # REPORTING and ALARMING are two different thresholds. The price is stated for
  # every expired cache, however small, because it is the answer to a question you
  # may be asking on purpose ("what did stepping away just cost me?") and a number
  # withheld below an arbitrary line is a bar you cannot use to check. The BLINK is
  # reserved for the ones worth interrupting you over ($MISS_FLOOR). So a cheap
  # miss prints "(-51m > 5m⇒+=$1.4)" in plain text and stays out of the way,
  # and only a dear one starts moving.
  _phase=$(cache_phase "$_secs")
  case "$_phase" in
    expired)  _hue=red ;;
    expiring) _hue=orange ;;
    *)        printf ' %s' "$_rel"; return 0 ;;
  esac
  # ">1h" is already its own verdict, so it does not also get compared to the TTL.
  _cmp=""
  if [ "$_rel" != ">1h" ]; then
    if [ "$_phase" = expired ]; then _cmp=" > $(fmt_ttl)"; else _cmp=" <= $(fmt_ttl)"; fi
  fi
  # One floor is not a policy choice but arithmetic: below 5 cents the figure
  # rounds to "$0.0", and printing a price of zero says less than printing nothing.
  _price=$(miss_cost)
  if [ "$_price" = '$0.0' ]; then
    printf ' %s%s' "$_rel" "$_cmp"
  elif miss_big; then
    printf ' (%s%s⇒+=%s)' \
      "$(pulse "$_hue" "$_rel")" "$_cmp" "$(pulse "$_hue" "$_price")"
  else
    printf ' (%s%s⇒+=%s)' "$_rel" "$_cmp" "$_price"
  fi
}

# The TTL as the reader thinks of it, not in seconds.
fmt_ttl() {
  if [ "${ttl_secs:-300}" -ge 3600 ]; then echo "1h"; else echo "5m"; fi
}

# What crossing the TTL just cost, in dollars, on the ONLY question that has a
# defensible answer: the cached prefix has to be written again at the cache-WRITE
# price instead of being read at the cache-READ price, so the loss is the spread
# between the two multipliers over the tokens that had to be rebuilt.
#
#   miss $ = tokens x $in_rate x (write - $rd_mult)
#   write = 1.25x on a 5m TTL, 2x on a 1h one; read = 0.1x, but 0.05x on Opus 5.5
#   and 0.025x on Fable/Mythos 5.1 and 5.2 (see $rd_mult at the top).
#   Opus 5.5, 1h TTL: 4 x (2 - 0.05) = $7.80 per MTok rebuilt.
#
# The spread is not "1.9x of whatever the input rate is": with the read at 0.05x
# it is 1.95x, and on the model that bills $4 — not the $5 the old flat Opus rate
# assumed — so the flat formula overstated every Opus 5.5 miss by ~22% before
# counting anything else.
#
# The 1h cache costs nearly twice as much to lose as the 5m one, which is the
# opposite of the intuition that a longer TTL is strictly the safer setting —
# reason enough to print the number rather than leave it to be guessed at.
#
# $1 = tokens that are (or were) rebuilt; $2 = the write multiplier they were
# (or will be) written at. The two callers price two different things:
#   * the idle clock FORECASTS losing what you are sitting on right now:
#     $fc_tokens = the live prompt MINUS the part a cold start still reads back
#     (the system prompt and tools, which other sessions keep warm — measured
#     25-28K on every real miss here), at the session's own TTL;
#   * the "(N⏱)" tag prices a rebuild that ALREADY happened, off the usage of
#     the request that paid it: what it wrote (never more than what was cached
#     before, never the new message on top), at the 5m/1h split it was billed at.
# Omit both and it is the forecast.
#
# Shown from the moment the cache is at risk (orange, still savable) as well as
# past the TTL, at any size. Naming the price while the prefix is still alive is
# the whole point of the orange phase: "-4m <= 1h" is a deadline with no stake
# attached, and a deadline you cannot price is one you cannot decide about.
#
# miss_usd is the raw number for arithmetic, miss_num the same figure formatted
# for the bar, miss_cost that with the "$" glued on, miss_big the blink threshold
# as a true/false. All of them off one expression, because the threshold test and
# the displayed price must be the same quantity — a gate computed one way and a
# price printed another is how you get a bar that blinks while showing a number
# below its own stated floor.
ttl_wmult() { if [ "${ttl_secs:-300}" -ge 3600 ]; then echo 2; else echo 1.25; fi; }
miss_usd() {
  awk -v t="${1:-${fc_tokens-${used_tokens:-0}}}" -v r="${in_rate:-5}" \
      -v w="${2:-$(ttl_wmult)}" -v rd="${rd_mult:-0.1}" \
    'BEGIN{ if (t < 0) t = 0; printf "%.4f", t/1000000 * r * (w - rd) }'
}
# The bare figure, no currency sign: the turn-cost segment prints its own "$"
# (or the flower standing in for it) at the head of the cell and then folds the
# miss in as a parenthetical — "$5.2(2.7⏱)" — so a second "$" inside it would
# be claiming a second unit for the same money.
miss_num() {
  awk -v c="$(miss_usd "$@")" \
    'BEGIN{ printf (c >= 10 ? "%.0f" : "%.1f"), c }'
}
miss_cost() { printf '$%s' "$(miss_num "$@")"; }
# One decimal, always TRUNCATED, never rounded — the same rule the session total
# obeys, applied to the turn figure sitting next to it. Both figures have to be
# cut the same way or the "⊂" starts lying: $3.26 of session spent entirely in
# one turn rounds the turn UP to 3.3 while the total truncates DOWN to 3.2, and
# the bar prints "✻3.3 ⊂ $3.2" — a subset larger than the set containing it.
# The +1e-9 defends against 3.2*10 = 31.999999999999996 in binary floating point.
trunc1() { awk -v v="${1:-0}" 'BEGIN{ printf "%.1f", int(v*10 + 1e-9)/10 }'; }
# Is the loss big enough to MOVE for? The gate used to be a flat 100K tokens,
# which is the wrong unit: what makes a miss worth interrupting you over is the
# MONEY, and the same 100K on a 1h TTL is ~19c of Haiku and ~78c of Opus 5.5.
# Testing the dollar figure the bar is about to print also makes the rule
# self-evident on screen — you see "⇒+=$2.1" blinking next to a "⇒+=$1.4"
# that does not, and the reason is the number itself, not a token count you would
# have to convert. Raise the floor if the bar still interrupts too eagerly:
#   export CLAUDE_MISS_FLOOR=5
MISS_FLOOR="${CLAUDE_MISS_FLOOR:-2}"
miss_big() {
  awk -v c="$(miss_usd "$@")" -v f="$MISS_FLOOR" 'BEGIN{ exit !(c > f) }'
}

# Which side of the prompt-cache TTL is this idle gap on? The single source of
# truth for both things that react to it — the "-N" clock and the context
# counter — so they can never disagree about what state the cache is in.
#   expiring = inside the last 20% before the TTL: the prefix is still warm, send
#              something NOW and you keep paying 0.1x
#   expired  = past the TTL: the prefix is gone, the next message rebuilds it at
#              1.25x
# Purely a question about TIME. It deliberately does NOT know about $MISS_FLOOR:
# what the cache is doing and whether that is worth an alarm are two separate
# facts, and folding the money into this predicate made the cheap case
# indistinguishable from "the prefix is fine" — so the clock could not report a
# $1.40 miss it knew perfectly well had happened. Callers ask this what the state
# is, then ask miss_big whether to shout about it.
cache_phase() {
  _s=$1
  case "$_s" in ''|*[!0-9]*) echo none; return ;; esac
  _t=${ttl_secs:-300}
  if [ "$_s" -ge "$_t" ]; then echo expired
  elif [ "$_s" -ge $((_t * 4 / 5)) ]; then echo expiring
  else echo none
  fi
}

cost=$(echo "$input" | jq -r '.cost.total_cost_usd // empty')
[ -n "$cost" ] || cost=0
tp=$(echo "$input" | jq -r '.transcript_path // empty')
spend_seg=""

if [ -n "$tp" ] && [ -f "$tp" ]; then
  tok_prog='
def utoks($u): ($u // {}) | ((.input_tokens//0)+(.output_tokens//0)+(.cache_read_input_tokens//0)+(.cache_creation_input_tokens//0));
# Everything that was SENT on a request (prompt side only, no output): the three
# input buckets. On a cache hit almost all of it lands in cache_read.
def ptoks($u): ($u // {}) | ((.input_tokens//0)+(.cache_read_input_tokens//0)+(.cache_creation_input_tokens//0));
def isprompt: (.type=="user") and (.isSidechain!=true) and (.isMeta!=true)
  and (((.message.content|type)=="string")
       or (((.message.content|type)=="array") and ((.message.content|map(.type)|index("tool_result"))==null)));
. as $all
| ([ range(0; ($all|length)) as $i | select($all[$i]|isprompt) | $i ] | last) as $lu
| ([ range(0; ($all|length)) as $i | select($all[$i].type=="assistant" and ($all[$i].isSidechain != true)) | $i ] | last) as $lastA
| ($lastA != null
   and (($all[$lastA].message.stop_reason // "") != "tool_use")
   and ([ range(($lastA + 1); ($all|length)) as $j
          | select($all[$j].type=="user" and ($all[$j].isSidechain != true) and ($all[$j].isMeta != true)) ] | length) == 0
  ) as $idle
| ([ $all[] | select(.type=="assistant" and .requestId!=null) ] | group_by(.requestId) | map(utoks(.[0].message.usage)) | add // 0) as $total
| ([ ($all[ (($lu // -1)+1) : ])[] | select(.type=="assistant" and .requestId!=null) ] | group_by(.requestId) | map(utoks(.[0].message.usage)) | add // 0) as $turn
| (if $lu==null then "" else ($all[$lu].uuid // "") end) as $lu_uuid
| ([ $all[] | select(.type=="assistant" and (.isSidechain != true)) | .timestamp // empty ] | last) as $last_ts
# --- Prompt-cache forensics, main chain only (a subagent has its own cache, so
#     sidechain requests say nothing about whether YOUR prefix survived).
# $cr    = cached tokens READ by the FIRST request of the current turn. That one
#          request is the whole story: it is the one that either reuses the
#          prefix or pays to rebuild it; later requests in the turn re-hit what
#          it just wrote.
# $prev  = prompt size of the LAST request before this turn — i.e. exactly the
#          prefix that WAS cached and that this turn should have read back.
#          Comparing $cr against $prev (rather than against a fixed number) is
#          what makes the verdict robust: normal turn-over-turn growth still
#          reads back ~all of $prev, while an expired prefix reads back ~none.
| ([ ($all[(($lu // -1)+1):])[] | select(.type=="assistant" and .requestId!=null and (.isSidechain!=true)) ] | first | .message.usage) as $fu
| ([ $all[0:(($lu // 0))][] | select(.type=="assistant" and .requestId!=null and (.isSidechain!=true)) ] | last | .message.usage) as $pu
| (if $fu == null then -1 else ($fu.cache_read_input_tokens // 0) end) as $cr
| (ptoks($pu)) as $prev
# What that first request WROTE, and into which bucket: on a miss this is the
# rebuild, and the 5m/1h split is what it was billed at (2x vs 1.25x). $fp is
# its whole prompt, which is how a COMPACTION is told apart from a miss: after
# /compact the prompt shrinks to a fraction of $prev and reads back little of
# it, exactly like an expired cache, but nothing that was cached is being
# rebuilt; the old prefix was thrown away on purpose. Real ones, 2026-09-27:
# 976K -> 77K and 511K -> 71K, each of which the bar priced as a $7-9 miss on a
# turn that cost about a dollar.
| (($fu // {}).cache_creation_input_tokens // 0) as $fcc
| (($fu // {}).cache_creation // {}) as $fsplit
| ($fsplit.ephemeral_1h_input_tokens // 0) as $fc1h
| ($fsplit.ephemeral_5m_input_tokens // 0) as $fc5m
| (ptoks($fu)) as $fp
# The part of the prompt a COLD start still reads back: the cache_read of the
# latest request that found no prefix of its own, i.e. read back less than half
# of its own prompt (a fresh session, the first request after a miss or after a
# compaction). What it reads is the system prompt and tool list, which every
# session shares and keeps warm, so it survives an expired TTL and does not
# belong in the forecast of the loss. Judged against the request OWN prompt, not
# by position: a session resumed inside the TTL opens with a WARM read of the
# whole prefix, and taking that as the survivor would forecast a $0 loss. No
# cold request seen yet -> 0, and the forecast prices the whole prompt.
| ([ $all[] | select(.type=="assistant" and .requestId!=null and (.isSidechain!=true))
     | .message.usage | select(((.cache_read_input_tokens // 0) * 2) < ptoks(.))
     | (.cache_read_input_tokens // 0) ] | last // 0) as $keep
# TTL is not guesswork: the API reports which ephemeral bucket the cache write
# went into (`cache_creation.ephemeral_5m_input_tokens` vs `..._1h_...`), so the
# session states its own TTL. 0 = nothing written yet / unknown.
#
# But a session writes into BOTH buckets, so "whichever bucket the most recent
# write landed in" is the wrong reading — and it was wrong in the common case. A
# real session here put 245K into one 1h write and then a trickle of ~1-3K 5m
# writes for the conversational tail; last-write-wins reported 300s, so the bar
# went red five minutes after you stepped away while a quarter-million cached
# tokens were still sitting there for another hour. An alarm you cannot trust is
# worse than no alarm.
#
# What the pulse is actually about is the EXPENSIVE rebuild, so the TTL that
# matters is the one guarding the bulk of the prefix. Take the largest write in
# the session as the yardstick and keep only writes within 4x of it — that
# ignores the tail deltas while still tracking a genuine mid-session switch (if
# the session drops to 5m caching, the next big write lands in the 5m bucket and
# wins on its own). Then `last` of those, so a switch takes effect immediately.
# NOTE: no apostrophes below or above inside this program — it is one big
# single-quoted shell string, and one stray quote ends it mid-jq.
| ([ $all[] | select(.type=="assistant" and (.isSidechain!=true)) | .message.usage.cache_creation
     | select(. != null)
     | {h: (.ephemeral_1h_input_tokens//0), m: (.ephemeral_5m_input_tokens//0)}
     | select((.h + .m) > 0) ]) as $ccs
| (($ccs | map(.h + .m) | max) // 0) as $ccmax
| ([ $ccs[] | select((.h + .m) * 4 >= $ccmax) ] | last) as $cc
| (if $cc == null then 0 elif ($cc.h > $cc.m) then 3600 else 300 end) as $ttl
# EVERY rebuild in the current turn, not just the first request. A turn can pay
# for the prefix more than once: a message from another session arrives as a
# meta user entry (isMeta, so it never starts a turn of its own), wakes the idle
# session hours later and rebuilds the whole prefix again, inside the SAME turn.
# Real one, 2026-12-05: a 450K Fable 5.2 session, resumed at 10:16 ($6.84
# rebuild), was woken at 19:59 by a peer asking whether it needed anything
# ($6.90 rebuild to answer "nothing"). The turn cost $14 while the tag, which
# priced only the first request, explained half of it. Same test per request
# as for the first one: read back under half of what the request before it
# sent, and the prompt did not shrink (a compaction is not a miss). The lost
# part is split into 1h and 5m tokens by the bucket each write landed in.
| (reduce ([ ($all[(($lu // -1)+1):])[]
             | select(.type=="assistant" and .requestId!=null and (.isSidechain!=true)) ])[] as $e
    ({seen: {}, pp: $prev, h: 0, m: 0, n: 0};
     if .seen[$e.requestId] then . else
       ($e.message.usage // {}) as $u
       | ptoks($u) as $p
       | ($u.cache_read_input_tokens // 0) as $r
       | .seen[$e.requestId] = true
       | (if ($p > 0) and (.pp >= 5000) and (($r * 2) < .pp) and (($p * 2) >= .pp) then
            ([(.pp - $r), ($u.cache_creation_input_tokens // 0)] | min) as $lost
            | (($u.cache_creation // {}).ephemeral_1h_input_tokens // 0) as $wh
            | (($u.cache_creation // {}).ephemeral_5m_input_tokens // 0) as $wm
            | (if ($wh + $wm) > 0 then $lost * $wh / ($wh + $wm)
               elif $ttl == 3600 then $lost else 0 end) as $lh
            | .h += $lh | .m += ($lost - $lh) | .n += 1
          else . end)
       | (if $p > 0 then .pp = $p else . end)
     end)) as $rb
# The last RECAP (system/away_summary): a few minutes after a turn ends, Claude
# Code asks the model to summarise the session for when you come back. That
# request carries the whole conversation, so it READS the cached prefix and
# extends it with the last reply, and a read restarts the TTL. Measured
# 2026-11-20: turn ended 07:32:35, recap 07:40:57, next prompt 08:38:14 -- 65m
# after the turn, yet it read back 267,377 tokens, 754 MORE than the last main
# request had sent (the reply the recap had appended). The bar had forecast a
# $2 miss; the turn cost 8 cents. Only one past the last assistant counts.
| ([ $all[] | select(.type=="system" and .subtype=="away_summary" and (.isSidechain != true)) | .timestamp // empty ] | last) as $recap_ts
| "\($total)\t\($turn)\t\($lu_uuid)\t\($last_ts // "")\t\(if $idle then 1 else 0 end)\t\($cr)\t\($prev)\t\($ttl)\t\($fcc)\t\($fc1h)\t\($fc5m)\t\($fp)\t\($keep)\t\(if ($recap_ts // "") > ($last_ts // "") then $recap_ts else "" end)\t\($rb.h | floor)\t\($rb.m | floor)\t\($rb.n)"'
  sid=$(basename "$tp" .jsonl)
  # The jq -s above slurps the ENTIRE transcript (often multi-MB) — far too
  # costly to re-run on every 1s idle refresh. Cache its single-line output and
  # reuse it while the transcript file is untouched (same mtime); any new
  # message bumps the mtime and forces a fresh parse. This keeps
  # refreshInterval=1 cheap so the idle "-N" clock can tick per-second.
  # -v3: the cached line grew five more fields (the first request's write and
  # its 5m/1h split, its prompt size, the cold-start read). The cache is keyed by
  # mtime alone, so an older line would be served as valid until the transcript
  # next changes; the version in the name retires it.
  # -v4: field 14, the recap timestamp.
  # -v5: fields 15-17, every rebuild of the turn (1h tokens, 5m tokens, count).
  cache="/tmp/claude-statusline-cache-v5-${sid}.txt"
  mtime=$(file_mtime "$tp")
  cached_mtime=""; tok_line=""
  if [ -f "$cache" ]; then
    cached_mtime=$(sed -n '1p' "$cache")
    tok_line=$(sed -n '2p' "$cache")
  fi
  if [ -z "$tok_line" ] || [ "$cached_mtime" != "$mtime" ]; then
    tok_line=$(jq -s -r "$tok_prog" "$tp" 2>/dev/null)
    printf '%s\n%s\n' "$mtime" "$tok_line" > "$cache"
  fi
  total_tok=$(printf '%s' "$tok_line" | cut -f1)
  turn_tok=$(printf '%s' "$tok_line" | cut -f2)
  last_user=$(printf '%s' "$tok_line" | cut -f3)
  last_ts=$(printf '%s' "$tok_line" | cut -f4)
  idle=$(printf '%s' "$tok_line" | cut -f5)
  turn_cache_read=$(printf '%s' "$tok_line" | cut -f6)
  prev_prompt=$(printf '%s' "$tok_line" | cut -f7)
  ttl_secs=$(printf '%s' "$tok_line" | cut -f8)
  first_write=$(printf '%s' "$tok_line" | cut -f9)
  first_w1h=$(printf '%s' "$tok_line" | cut -f10)
  first_w5m=$(printf '%s' "$tok_line" | cut -f11)
  first_prompt=$(printf '%s' "$tok_line" | cut -f12)
  keep_tokens=$(printf '%s' "$tok_line" | cut -f13)
  recap_ts=$(printf '%s' "$tok_line" | cut -f14)
  rb_1h=$(printf '%s' "$tok_line" | cut -f15)
  rb_5m=$(printf '%s' "$tok_line" | cut -f16)
  rb_n=$(printf '%s' "$tok_line" | cut -f17)
  [ -n "$total_tok" ] || total_tok=0
  [ -n "$turn_tok" ] || turn_tok=0

  # Track the cost delta for the current turn in a per-session state file.
  state="/tmp/claude-statusline-turn-${sid}.txt"
  prev_uuid=""; base=""; prev_turn_cost=""
  if [ -f "$state" ]; then
    prev_uuid=$(sed -n '1p' "$state")
    base=$(sed -n '2p' "$state")
    prev_turn_cost=$(sed -n '3p' "$state")
  fi
  if [ "$prev_uuid" != "$last_user" ] || [ -z "$base" ]; then
    # New user prompt => the turn that just finished becomes the "previous
    # turn". Snapshot its cost (cost - old base) before rolling the baseline
    # forward, so the brief window before the new turn's usage lands can keep
    # showing the previous turn's number instead of flashing $0.00.
    if [ -n "$base" ]; then
      prev_turn_cost=$(echo "$cost - $base" | bc -l)
      [ "$(echo "$prev_turn_cost < 0" | bc -l)" = "1" ] && prev_turn_cost=0
    fi
    base="$cost"
    printf '%s\n%s\n%s\n' "$last_user" "$cost" "$prev_turn_cost" > "$state"
  fi
  turn_cost=$(echo "$cost - $base" | bc -l)
  if [ "$(echo "$turn_cost < 0" | bc -l)" = "1" ]; then turn_cost=0; fi
  [ -n "$prev_turn_cost" ] || prev_turn_cost=0

  # Fallback idle/age from the transcript's stop_reason + last-message timestamp.
  # Used only until the Stop hook has run on this session (the hook state in the
  # shared block below is authoritative once present).
  fb_idle="$idle"
  fb_age_secs=""
  if [ -n "$last_ts" ]; then
    ts_clean=${last_ts%%.*}; ts_clean=${ts_clean%Z}
    ts_epoch=$(utc_epoch "$ts_clean")
    if [ -n "$ts_epoch" ]; then
      _now=$(date +%s); fb_age_secs=$((_now - ts_epoch)); [ "$fb_age_secs" -lt 0 ] && fb_age_secs=0
    fi
  fi
  spend_ready=1
elif [ -n "$cost" ]; then
  # === No readable transcript. Claude Code 2.1.x stores some sessions in a
  # per-session directory and still hands the status line a "<id>.jsonl" path
  # that doesn't exist, and there's no documented way to find the real one. With
  # no stop_reason we infer turn state from the COST CLOCK: total_cost_usd rises
  # while the agent works and goes flat between turns, and refreshInterval=1
  # re-runs us every second. So cost flat for >= IDLE_GRACE seconds => idle, and
  # the age is the time since cost last moved (~ when the turn ended). Only a flat
  # stretch over NEW_TURN_GAP rolls the baseline to a genuinely new turn, so a
  # tool/think pause mid-turn doesn't split one turn's cost in two.
  # Caveat (accepted): a long mid-turn step with no API billing (cost flat) can
  # briefly read as "previous turn" + a ticking age; it snaps back when cost moves.
  IDLE_GRACE=3          # seconds of flat cost before we call it idle
  NEW_TURN_GAP=30       # flat-cost gap that marks a real new user turn
  state="/tmp/claude-statusline-heur-${session_id:-default}.txt"
  now=$(date +%s)
  # State lines: 1) cost-last-changed epoch  2) turn baseline cost
  #              3) previous turn's cost      4) cost at the previous render
  change_epoch=""; turn_base=""; prev_turn_cost=""; prev_cost=""
  if [ -f "$state" ]; then
    change_epoch=$(sed -n '1p' "$state")
    turn_base=$(sed -n '2p' "$state")
    prev_turn_cost=$(sed -n '3p' "$state")
    prev_cost=$(sed -n '4p' "$state")
  fi
  case "$change_epoch" in ''|*[!0-9]*) change_epoch="" ;; esac
  if [ -z "$turn_base" ] || [ -z "$change_epoch" ] || [ -z "$prev_cost" ]; then
    # First render (or migrating from an older state file): start a turn here.
    turn_base="$cost"; change_epoch="$now"; prev_cost="$cost"
    [ -n "$prev_turn_cost" ] || prev_turn_cost=0
  elif [ "$(echo "$cost != $prev_cost" | bc -l)" = "1" ]; then
    # Cost moved. If it had been flat long enough to be a genuine new turn, roll
    # the baseline forward (the just-finished turn becomes the "previous turn").
    if [ "$((now - change_epoch))" -ge "$NEW_TURN_GAP" ]; then
      prev_turn_cost=$(echo "$prev_cost - $turn_base" | bc -l)
      [ "$(echo "$prev_turn_cost < 0" | bc -l)" = "1" ] && prev_turn_cost=0
      turn_base="$prev_cost"
    fi
    change_epoch="$now"
  fi
  [ -n "$prev_turn_cost" ] || prev_turn_cost=0
  printf '%s\n%s\n%s\n%s\n' "$change_epoch" "$turn_base" "$prev_turn_cost" "$cost" > "$state"

  turn_cost=$(echo "$cost - $turn_base" | bc -l)
  [ "$(echo "$turn_cost < 0" | bc -l)" = "1" ] && turn_cost=0
  secs_idle=$((now - change_epoch)); [ "$secs_idle" -lt 0 ] && secs_idle=0
  if [ "$secs_idle" -ge "$IDLE_GRACE" ]; then fb_idle=1; else fb_idle=0; fi
  fb_age_secs="$secs_idle"
  spend_ready=1
fi

# --- Idle + age (shared): prefer Claude Code's lifecycle hooks (Stop /
#     UserPromptSubmit, written by ~/.claude/hooks/turn-state.sh), which mark turn
#     boundaries reliably for EVERY storage format. The status-line JSON has no
#     live "is the agent thinking?" signal, and new-format sessions have no
#     readable transcript — so the hook state is authoritative whenever it exists.
#     The per-branch signal (transcript stop_reason / cost heuristic) is only a
#     fallback until this session's first Stop hook has run.
if [ -n "$spend_ready" ]; then
  now=$(date +%s)
  idle="$fb_idle"; age_secs="$fb_age_secs"

  # --- Prompt-cache verdict for the CURRENT turn, rendered as a red parenthetical
  # glued to the turn price: "$5.2(2.7⏱) ⊂ $34" — of this turn's $5.20, $2.70 was
  # the rebuilt prefix. The PRICE COMES FIRST because the price is what the
  # segment is for: you look here to learn what the turn cost, and the miss is the
  # footnote explaining part of it. Spelling the sum out ahead of it
  # ("$⏱+2.7=5.2") made the reading order wrong — the eye met a small red number
  # before the figure it came for, and had to walk the whole expression to reach
  # the total. Glued with no space so the two are one cell-group: a parenthetical
  # touching its number is a qualifier, one with a space in front is a new item.
  # The question it answers is the one you can't see
  # from the price alone: did this turn reuse the cached prefix at the read
  # price, or did it rebuild it at the write price? A rebuilt 200K prefix on Opus
  # 5.5 at a 1h TTL is $1.56 of pure waste, and it is invisible unless something
  # points at it.
  #
  # Deterministic, not guessed: compare what the turn's first request READ back
  # ($turn_cache_read) with what the request before it had cached
  # ($prev_prompt). Half is the cut-off — measured misses read back ~0-7% of the
  # prefix, while healthy turns read back 80-100% even after a fat tool result,
  # so nothing real lands near the line. Two guards keep it quiet:
  #   * $prev_prompt < 5000 -> there was nothing worth caching yet (and the
  #     session's very first turn, where a miss is unavoidable, has $prev = 0);
  #   * $turn_cache_read = -1 -> the turn has issued no request yet, so there is
  #     no verdict to give. Absence of data must not read as a miss;
  #   * $first_prompt < half of $prev_prompt -> the prompt SHRANK: a /compact
  #     (or a rewind) replaced the old prefix on purpose. Reading little of it
  #     back is the point, not a lost cache — see $fp in the jq program.
  case "$turn_cache_read" in ''|*[!0-9-]*) turn_cache_read=-1 ;; esac
  case "$prev_prompt" in ''|*[!0-9]*) prev_prompt=0 ;; esac
  case "$ttl_secs" in ''|*[!0-9]*|0) ttl_secs=300 ;; esac
  case "$first_write"  in ''|*[!0-9]*) first_write=0 ;; esac
  case "$first_w1h"    in ''|*[!0-9]*) first_w1h=0 ;; esac
  case "$first_w5m"    in ''|*[!0-9]*) first_w5m=0 ;; esac
  case "$first_prompt" in ''|*[!0-9]*) first_prompt=0 ;; esac
  case "$keep_tokens"  in ''|*[!0-9]*) keep_tokens=0 ;; esac
  # The forecast the idle clock prices: the live prompt minus what a cold start
  # still reads back. Exact size when Claude Code sends it, else the rounded %.
  _live=${ctx_in:-${used_tokens:-0}}
  case "$_live" in ''|*[!0-9]*) _live=${used_tokens:-0} ;; esac
  fc_tokens=$((_live - keep_tokens)); [ "$fc_tokens" -lt 0 ] && fc_tokens=0
  miss_tag=""
  case "$rb_1h" in ''|*[!0-9]*) rb_1h=0 ;; esac
  case "$rb_5m" in ''|*[!0-9]*) rb_5m=0 ;; esac
  case "$rb_n"  in ''|*[!0-9]*) rb_n=0 ;; esac
  if [ "$rb_n" -gt 0 ]; then
    # With the price attached, not just the fact: a bare "⏱" makes you do the
    # subtraction yourself to find out whether the miss was most of the turn or a
    # rounding error on it — and the two cases call for completely different
    # reactions.
    #
    # Priced off the request that PAID it, not off $prev_prompt. What was lost is
    # the part of the old prefix that was written again instead of read: the
    # previous prompt minus what this request still read back (the ~25K system
    # prompt and tools survive every expiry), and never more than it actually
    # wrote (its write also carries the new message, which a hit pays for too).
    # At the write multiplier it was billed at, from its own 5m/1h split. The
    # old "whole $prev_prompt at a flat rate" printed "$1.6(2.2⏱)" on a real
    # Opus 5.5 turn: a miss dearer than the turn it was part of.
    #
    # No "$" on the inner figure: the turn price it hangs off already printed one
    # (or the flower standing in for it), and both numbers are the same money in
    # the same units. A second currency sign four cells later would be claiming
    # otherwise.
    #
    # "⏱" where the word "(cache miss)" used to be. A glyph failed here once
    # before — the original bare red "!" — but for a reason this one does not
    # repeat: "!" was an ALARM, a mark that says "react" without saying to what,
    # so there was nothing to remember it by. The stopwatch names the CAUSE. What
    # kills a prompt cache is a clock running out, it is the same clock the "-N"
    # segment two cells over is already counting, and the glyph is that
    # clock. It TRAILS the figure, where a unit goes: "2.7⏱" reads as "2.7 worth
    # of clock", one quantity with its kind named after it, which is exactly what
    # it is — and it puts the two numbers, the ones you actually compare, nearer
    # each other than any leading label can.
    #
    # Summed over EVERY rebuild of the turn (see $rb in the jq program), each
    # at the bucket it was written to. Two or more get the count after the
    # glyph, "(13.7⏱×2)": a second rebuild is the one you did not ask for (a
    # peer message, a task notification landing after the TTL), and the count
    # is what tells you the prefix was paid for twice, not once at a higher
    # price.
    _lost=$((rb_1h + rb_5m))
    _wm=$(awk -v h="$rb_1h" -v m="$rb_5m" -v d="$(ttl_wmult)" \
      'BEGIN{ print (h + m > 0) ? (h*2 + m*1.25) / (h + m) : d }')
    _times=""; [ "$rb_n" -ge 2 ] && _times="×${rb_n}"
    [ "$_lost" -gt 0 ] && miss_tag="${RED}($(miss_num "$_lost" "$_wm")⏱${_times})${RESET}"
  fi
  hookstate="/tmp/claude-turn-${session_id:-default}.state"
  if [ -f "$hookstate" ]; then
    hstate=$(sed -n '1p' "$hookstate"); hts=$(sed -n '2p' "$hookstate")
    case "$hstate" in
      # Keep age_secs (the fallback "time since last activity") ticking even while
      # working, so the "-<age>" clock keeps running through the window right
      # after you hit Enter — until this turn's first cost actually lands.
      working) idle=0 ;;
      idle)    idle=1; case "$hts" in ''|*[!0-9]*) ;; *) age_secs=$((now - hts)); [ "$age_secs" -lt 0 ] && age_secs=0 ;; esac ;;
    esac
  fi
  # The clock is a CACHE clock (it is compared to the TTL and priced as a miss),
  # so it counts from the last request that touched the prefix, not from the end
  # of the turn. A recap after the turn is such a request: it re-reads the prefix
  # and restarts the TTL, so the clock restarts with it. Without this the bar
  # went red at 60m and forecast a $2 rebuild that never came (see $recap_ts).
  if [ "$idle" = 1 ] && [ -n "${recap_ts:-}" ]; then
    _r=${recap_ts%%.*}; _r=$(utc_epoch "${_r%Z}")
    case "$_r" in ''|*[!0-9]*) ;; *)
      _ra=$((now - _r)); [ "$_ra" -lt 0 ] && _ra=0
      { [ -z "$age_secs" ] || [ "$_ra" -lt "$age_secs" ]; } && age_secs=$_ra ;;
    esac
  fi
  # Displayed cost + label. Three states, driven by "am I working" AND by whether
  # the current turn has actually billed yet (turn_cost>0):
  #   working, nothing billed yet (you just hit Enter) -> FOUR STARS in place
  #     of the figure ("★★★★ ⊂ $12"). The previous turn's price vanishes the
  #     instant you press Enter: for the 10-20s before the first response lands
  #     there is no current cost, and leaving the old number on screen means the
  #     one figure you look at is silently stale — you read "$1.4" and attribute
  #     it to the thing you just asked for. Better an empty slot that is honestly
  #     empty. It used to be ONE bare flower, and one flower is exactly the glyph
  #     that, a second later, stands in for the "$" in front of the live figure —
  #     so "no number yet" and "a number is on its way" looked the same at a
  #     glance (2026-09-30, Victor: never a single flower when the turn has just
  #     started). A row of stars is a different SHAPE, not a different frame, so
  #     the empty state cannot be misread as the first beat of the figure; and
  #     it is a fixed string, never the flower repeated to pad the slot.
  #   working AND the current turn has cost -> live figure with the animated
  #     flower STANDING IN FOR THE "$" ("✻0.7 ⊂ $12"). The currency sign is the
  #     one cell in the segment that carries no information — you know the units
  #     — so it is the right place to spend on the animation: the bloom sits
  #     directly ON the number that is still growing, rather than off to one
  #     side, and the figure it qualifies cannot be mistaken for the total.
  #     Nothing shifts width when it starts or stops.
  #   idle -> the finished turn's figure, its "$" back, plus a ticking
  #     "-<age>" — the minus already says it's the last turn.
  # The separator between the two figures is ALWAYS "⊂", in every state.
  if [ "$idle" != "1" ]; then
    # Claude Code's own "Working…" spinner: the asterisk-flower blooming and
    # closing again (· ✢ ✳ ✻ ✽ then back down), so the status line pulses in
    # sync with the spinner above the prompt. Every glyph is a single cell, so
    # the segment never changes width. The frame index comes from the wall clock
    # ($now, already fetched) and refreshInterval=1 is what advances it — the
    # animation costs no extra work per render.
    #
    # ∗ (U+2217) is deliberately NOT in the cycle even though Claude Code uses
    # it: it is a MATH OPERATOR, not a Dingbat like the others, so the font
    # centres it on the math axis and it visibly sags below the baseline next to
    # ✳/✻/✽ — one frame of the bloom dropping half a pixel-row. Five frames that
    # sit still beat six that twitch.
    #
    # "$" is the ninth frame, treated as just another bloom in the cycle: since
    # the flower is standing in for the currency sign anyway, letting the real
    # "$" surface once per cycle re-states what the glyph is replacing — the
    # units flash back for a beat and the animation stays honest about the slot
    # it occupies. Single cell like the rest, so the width still never moves.
    #
    # The COLOUR rides the same case, on the same frame index, so the hue and the
    # glyph are two readings of one number rather than two animations that happen
    # to overlap: the bloom opens and warms together, closes and cools together.
    #
    # The bloom stops at the glyph: the DIGITS stay in the terminal's normal
    # colour. Colouring the figure too was the earlier rule and it defeated
    # itself — the money is the thing you are trying to read, and a number whose
    # hue changes every second is a number you keep re-reading to check whether
    # the colour means something. It never did; only the glyph is animated, and
    # the glyph is the cell that carries no information anyway. Now the movement
    # sits entirely in the decoration and the figure holds still to be read.
    case $((now % 9)) in
      0) flower="·"; bloom=$BLOOM0 ;;
      1|7) flower="✢"; bloom=$BLOOM1 ;;
      2|6) flower="✳"; bloom=$BLOOM2 ;;
      3|5) flower="✻"; bloom=$BLOOM3 ;;
      8) flower="$"; bloom=$BLOOM4 ;;
      *) flower="✽"; bloom=$BLOOM4 ;;
    esac
    # The flower stands in for the "$". No cost yet on this turn => print no
    # figure at all; the four stars below hold the slot instead.
    if [ "$(echo "$turn_cost > 0" | bc -l)" = "1" ]; then
      turn_disp=$(trunc1 "$turn_cost")
      turn_money=$(printf '%s%s%s%s' "$bloom" "$flower" "$RESET" "$turn_disp")
    else
      turn_money=""
    fi
    turn_suffix=""
    # ★ (U+2605), not one of the bloom glyphs: ✢ ✳ ✻ ✽ are the flower, and the
    # placeholder must not read as a flower. Exactly four, one cell each: the
    # width of the figure it stands in for ("✻0.7" is four cells), so the slot
    # is the same size empty or full. The hue still breathes with the bloom, so
    # the bar says "working" as before.
    lone="${bloom}★★★★${RESET}"
  else
    # idle after a finished turn -> that turn's cost is in turn_cost; just after
    # Enter (turn_cost==0) -> fall back to the previous turn's cost.
    if [ "$(echo "$turn_cost > 0" | bc -l)" = "1" ]; then disp_cost="$turn_cost"; else disp_cost="$prev_turn_cost"; fi
    turn_disp=$(trunc1 "$disp_cost")
    turn_money=$(printf '$%s' "$turn_disp")
    age_str=""
    [ -n "$age_secs" ] && age_str=$(fmt_age "$age_secs")
    turn_suffix="$age_str"
    lone=""
  fi
  # "⊂", not a neutral bullet: the two figures are not siblings — the turn's
  # spend is CONTAINED IN the session's. The subset sign states that in one cell,
  # so "$0.6 ⊂ $3" reads as "this turn is part of that", not as "0.6 and 3".
  # Subset rather than the element-of "∈" it replaced, because what is on the
  # left is not a single member of the total but a *portion* of it — the same
  # kind of quantity, a piece of the same money.
  sep="⊂"
  # The total is always TRUNCATED, never rounded — it may not claim money that
  # has not been spent, and it should only ever tick upward. What changes with
  # size is the RESOLUTION: one decimal below $10, whole dollars from $10 up.
  #
  # A flat int() was the earlier rule and it broke the "⊂" relation on its own
  # terms: a 30-cent session rendered "✻0.3 ⊂ $0" — a subset visibly LARGER than
  # the set containing it, i.e. the one reading the separator exists to prevent.
  # Truncating to the dollar is right at $25.40, where the cents are below the
  # resolution of any decision it feeds; at $0.34 that same truncation eats the
  # entire number. The decimal also matches the turn figure sitting next to it,
  # so the pair is directly comparable instead of being two different roundings.
  #
  # The +1e-9 is not cosmetic: 0.3*10 is 2.9999999999999996 in binary floating
  # point, so a bare int() would print "$0.2" for thirty cents — the same
  # understatement being fixed here, one decimal place down. Below $10 the widest
  # output is "$9.9", so the segment never grows past the 5 cells int() used.
  #
  # Above $10 the whole-dollar truncation can drop the total BELOW the turn
  # figure printed beside it — a $12.75 session spent in one $12.7 turn renders
  # "$12.7 ⊂ $12". The containment sign makes that a contradiction on its face,
  # so when whole dollars would fall short of the turn, the total keeps the
  # decimal instead. Truncation is preserved either way (the total still never
  # claims unspent money); only the RESOLUTION drops back to the turn's, which
  # is exactly the resolution needed for the pair to stay readable as a subset.
  # This only ever fires when one turn accounts for essentially the whole
  # session — the first turn, or a resumed one — so the wider cell is rare.
  total_money=$(awk -v c="$cost" -v t="${turn_disp:-0}" \
    'BEGIN{ d = int(c); tr = int(c*10 + 1e-9)/10
            if (c >= 10 && d >= t) printf "$%d", d; else printf "$%.1f", tr }')
  if [ -n "$turn_money" ]; then
    spend_seg="${turn_money}${miss_tag}${turn_suffix} ${sep} ${total_money}"
  else
    # Nothing billed yet: the stars stand in for the missing figure, but the
    # "⊂" stays ("★★★★ ⊂ $12"). Dropping it was the earlier rule and it made the
    # segment jump: the moment the first cost landed, "⊂" appeared out of nowhere
    # and shoved the total two cells right, so the one number you were watching
    # moved exactly when it started mattering. Keeping the separator through the
    # empty state keeps the segment's shape, and it is still true — whatever this
    # turn ends up costing IS contained in that total, figure or no figure. The
    # stars are four for the same reason: "✻0.7" is four cells, so when the
    # first cost lands the figure drops into exactly the room the stars held
    # and the total does not move at all. (It used to be seven stars, three
    # cells wider than the figure, and the total stepped left once on the
    # first cost -- a settle that four removes. A turn of $10 or more prints
    # one cell wider, but such a turn has long since replaced the stars.)
    spend_seg="${lone} ${sep} ${total_money}"
  fi
fi

if [ -n "$spend_seg" ] && [ "$(printf '%.2f' "$cost")" != "0.00" ]; then
  out="$out${_five_sep:- · }$spend_seg"
fi

# --- Weekly quota, last cell of the bar: "+6=27% / 1wd1h"
# The 5h segment answers "can I keep going right now"; this one answers the
# slower question — am I going to run out of week before the week runs out.
# Three numbers, in the order you actually ask them:
#   +6=   pace, in percentage POINTS off a straight line: elapsed% − used%.
#         Positive = consumed less than the clock, i.e. points of slack in hand;
#         negative = burning ahead of the week. Points, not a ratio, because
#         over a whole week the linear budget is the mental model people
#         actually use ("it's Thursday, I should be ~80% in").
#   27%   quota left in the 7-day window (the absolute figure)
#   1wd1h WORKING time until the window resets — weekends excluded, see below
# Deliberately NOT the ratio-with-bands used for the 5h arrow: on a 7-day window
# a ratio is wildly unstable in the first hours (tiny elapsed => huge ratio) and
# numb at the end, whereas the point-difference stays readable throughout.
if [ -n "$week" ]; then
  wleft=$(printf '%.0f' "$(echo "100 - $week" | bc -l)")
  wleft_str="${wleft}%"
  if [ "$wleft" -lt 5 ]; then
    wleft_str="${RED}${wleft_str}${RESET}"
  elif [ "$wleft" -lt 15 ]; then
    wleft_str="${ORANGE}${wleft_str}${RESET}"
  fi

  # A weekly park belongs on the weekly percentage, never on the healthy 5h
  # figure. Include the weekday so the probe deadline remains unambiguous next
  # to a potentially multi-day weekly reset; a bare clock suffices for 5h.
  if [ "$park_window" = seven_day ]; then
    week_wake=$(fmt_epoch "$park_wake" '+%a %H:%M')
    week_sleep="${ORANGE}💤${RESET}"
    [ -n "$week_wake" ] && week_sleep="${week_sleep} ${ORANGE}→ ${week_wake}${RESET}"
    wleft_str="${wleft_str}${week_sleep}"
  fi

  # --- The per-model weekly cap, riding the weekly cell as "(F86%)"
  # An account can hold two weekly budgets at once: the account-wide one, which
  # is the figure beside this chip, and a per-model cap with its own allowance
  # (Fable's, since 2026-09). Until now the bar showed whichever was tighter and
  # said nothing about which, so it read "86% left" on an account /usage put at
  # 92% -- the right number for the wrong budget, and no way to tell from the
  # bar. Two figures side by side cost three columns and remove the ambiguity
  # entirely: the weekly number is always the account, the chip is always a
  # model.
  # The model is one INITIAL, not a name: this chip sits in the last cell of an
  # already crowded bar, the set of scoped models is tiny, and the letter only
  # has to disambiguate against the account figure it is glued to -- "(F86%)"
  # cannot be read as anything but "Fable, 86% left". The chip disappears with
  # the cap, so an account with no scoped weekly shows the weekly cell it always
  # had.
  wchip=""
  # --- ...and only while that model is the one in play
  # The cap is a number about Fable. On an Opus session it is a budget this
  # turn cannot spend and cannot exhaust: three columns of someone else's
  # business parked in the cell the eye goes to for "how much room do I have",
  # and a figure that never moves while you watch it teaches the eye to skip
  # the cell -- taking the account weekly glued beside it along with it. So the
  # chip is scoped to the session the way the cap is scoped to the model: it
  # appears the moment this terminal switches to that model, which is the same
  # moment it starts describing this terminal.
  # The one exception is a park on this very window: there the cap is the
  # reason nothing is running at all, so it has to stay readable whatever model
  # happens to be selected while you wait it out.
  wscoped_mine=""
  case "$wscoped_label" in
    ''|-) ;;
    *)
      # Matched on the UNTOUCHED display name (§the model cell rewrites $model)
      # and case-folded both ways, because the label is the endpoint's
      # `scope.model.display_name` and nothing promises the two spell the
      # family with the same capitals.
      mlc=$(printf '%s' "$model_name" | tr '[:upper:]' '[:lower:]')
      slc=$(printf '%s' "$wscoped_label" | tr '[:upper:]' '[:lower:]')
      case "$mlc" in *"$slc"*) wscoped_mine=1 ;; esac
      ;;
  esac
  [ "$park_window" = weekly_scoped ] && wscoped_mine=1
  case "$wscoped" in
    ''|-|-1|*[!0-9.]*) ;;
    *)
      # A stored reading whose window has already turned over is last week's
      # budget; drop it rather than show a figure the account no longer holds.
      if [ -n "$wscoped_mine" ] \
         && { [ -z "$wscoped_reset" ] || [ "$wscoped_reset" = 0 ] \
              || [ "$wscoped_reset" -gt "$(date +%s)" ] 2>/dev/null; }; then
        case "$wscoped_label" in
          ''|-) ;;
          *)
            sleft=$(printf '%.0f' "$(echo "100 - $wscoped" | bc -l)")
            sinit=$(printf '%s' "$wscoped_label" | cut -c1 | tr '[:lower:]' '[:upper:]')
            schip="${sinit}${sleft}%"
            if [ "$sleft" -lt 5 ]; then
              schip="${RED}${schip}${RESET}"
            elif [ "$sleft" -lt 15 ]; then
              schip="${ORANGE}${schip}${RESET}"
            fi
            # A park caused by the scoped cap belongs on the scoped figure: the
            # account weekly beside it is not what stopped the terminal.
            if [ "$park_window" = weekly_scoped ]; then
              s_wake=$(fmt_epoch "$park_wake" '+%a %H:%M')
              schip="${schip}${ORANGE}💤${RESET}"
              [ -n "$s_wake" ] && schip="${schip} ${ORANGE}→ ${s_wake}${RESET}"
            fi
            wchip="(${schip})"
            ;;
        esac
      fi
      ;;
  esac

  wpace=""
  wdur=""
  if [ -n "$week_reset" ] && [ "$week_reset" -gt 0 ] 2>/dev/null; then
    now=$(date +%s)
    wdiff=$((week_reset - now))
    if [ "$wdiff" -gt 0 ]; then
      # BOTH the pace and the time-left are measured in WORKING time: Saturday
      # and Sunday are subtracted from the window, from the time elapsed and
      # from the time remaining, because a weekend burns none of the quota.
      # Straight calendar time lied in both directions — it called you "behind"
      # all Friday when the two days you supposedly had left were days you would
      # not work, and it flattered you on Monday by counting a weekend you had
      # already skipped. "1wd1h" on a Thursday night is a number you can act on;
      # "3d1h" is not, because two of those days aren't yours.
      #
      # Local weekday without strftime (macOS awk has none): 1970-01-01 was a
      # Thursday, so for local day index D, dow = (D+4) % 7 with 0=Sun, 6=Sat.
      # The UTC offset comes from date(1) once. A DST shift inside the window
      # skews this by an hour — irrelevant against a 5-day budget.
      off=$(date +%z | awk '{ s=(substr($0,1,1)=="-")?-1:1;
        print s*(substr($0,2,2)*3600 + substr($0,4,2)*60) }')
      # One awk pass yields both numbers: "<work_seconds_left> <pace_points>".
      wcalc=$(awk -v u="$week" -v now="$now" -v r="$week_reset" -v off="$off" '
        # seconds in [a,b) that fall on a weekday, walked one local day at a time
        function work(a, b,   s, d, dow, ds, de, x, y) {
          if (b <= a) return 0;
          s = 0; d = int((a + off) / 86400);
          while (d * 86400 - off < b) {
            dow = (d + 4) % 7;
            if (dow != 0 && dow != 6) {
              ds = d * 86400 - off; de = ds + 86400;
              x = (a > ds) ? a : ds; y = (b < de) ? b : de;
              if (y > x) s += y - x;
            }
            d++;
          }
          return s;
        }
        BEGIN{
          ws = r - 604800; if (now < ws) now = ws;
          wt = work(ws, r); wl = work(now, r);
          # wt==0 is unreachable for a 7-day window (it always holds 5 weekdays),
          # but fall back to calendar time rather than divide by zero.
          e = (wt > 0) ? (wt - wl) / wt * 100 : (604800 - (r - now)) / 604800 * 100;
          if (e < 0) e = 0; if (e > 100) e = 100;
          printf "%d %.0f", wl, e - u;
        }')
      wsecs=${wcalc%% *}
      delta=${wcalc##* }
      # Time left as "1wd1h" -- mixed units rather than a decimal day, because
      # "1.1d" needs mental arithmetic to become an hour you can plan around.
      # The unit is "wd" (WORKING days), not "d": these are weekday-only seconds,
      # and a bare "d" invites reading them as calendar days -- the exact
      # confusion this segment exists to remove.
      # A zero tail is dropped ("3wd", not "3wd0h"); under a day it degrades to
      # "5h", then "45m". Across the weekend this legitimately reads "0m":
      # there is no working time left before the reset, which is the point.
      wdur=$(awk -v d="$wsecs" 'BEGIN{
        dd=int(d/86400); hh=int((d%86400)/3600);
        if (dd>0)      printf (hh>0 ? "%dwd%dh" : "%dwd"), dd, hh;
        else if (hh>0) printf "%dh", hh;
        else           printf "%dm", int(d/60) }')
      # Signed number rather than an arrow glyph: the pace sits right next to
      # the "% left" figure, and two numbers in the same unit compare instantly
      # ("28% left, but 18% behind") where a "↓18" invites reading the second one
      # as a different kind of quantity. The sign carries the direction, so no
      # glyph has to. The "%" is NOT repeated on the pace — it is glued to a
      # figure that already carries the unit, and both are points of the same
      # window, so one "%" serves the pair.
      # ON PACE PRINTS NOTHING. "0" and awk's "-0" (a pace between -0.5 and 0)
      # both mean the same thing -- you are where a straight line says you
      # should be -- and that is the DEFAULT state of the window, the one the
      # bar is in most of the time. A "+0=" spent three columns, in the one cell
      # that already carries three readings, to announce that there was nothing
      # to announce; worse, it drew a signed figure shaped exactly like the
      # "-12=" that IS worth a glance, so the eye had to read it before it could
      # discard it. Absence says "on pace" faster than any glyph can, and the
      # "% left" beside it is never ambiguous on its own. The pace reappears the
      # moment it is a full point off in either direction, which is the only
      # time it changes what you do.
      case "$delta" in
        0|-0) wtxt=""; wcol="" ;;
        -*) wtxt="-${delta#-}"
            if [ "${delta#-}" -ge 10 ]; then wcol="$RED"; else wcol="$ORANGE"; fi ;;
        *)  wtxt="+${delta}"; wcol="$GREEN" ;;
      esac
      if [ -n "$wcol" ]; then
        wpace="${wcol}${wtxt}${RESET}"
      else
        wpace="$wtxt"
      fi
    fi
  fi
  # Pace LEADS the absolute figure, same reasoning as the 5h arrow: the signed
  # number is the "am I OK?" glance, the "% left" is the detail you read second.
  # The two are JOINED BY "=" and left unspaced -- "+6=27%" -- rather than
  # bracketed ("(+6)27%") or separated by a spaced "⊂". All three forms said the
  # pace belongs to the figure beside it; they differ in what they cost and in
  # what else they look like. "⊂" said it across two spaces, which is exactly
  # what a separator does: it made two readings out of what the eye should take
  # as one. Brackets bound tightly enough, but they spent two columns on
  # punctuation that carries no reading of its own, and in a bar that already
  # uses "(...)" for the spend cell's rider ("$5.2(2.7⏱)") they claimed one
  # shape for two different relationships -- there the brackets hold a SECOND
  # quantity riding on the figure before them, here they held the FIRST. "="
  # spends one column, keeps the pair unspaced so it still reads as one token,
  # and means the right thing on its own: two sides of the same window, "6
  # points of slack, hence 27% left". The "/" before the duration stays -- the
  # time left really IS a separate reading of the window, which is what "/" means
  # everywhere else in this bar ("96% / 4h44").
  if [ -n "$wpace" ]; then
    week_seg="${wpace}=${wleft_str}"
  else
    week_seg="$wleft_str"
  fi
  [ -n "$wchip" ] && week_seg="${week_seg} ${wchip}"
  [ -n "$wdur" ] && week_seg="${week_seg} / ${wdur}"
fi
# $week_seg is BUILT here, next to the arithmetic that produces it, but APPENDED
# below the location segment — this is the last cell of the bar.

# --- Location: "folder" or "folder@branch" ----------------------------------
# Back in the bar after living in the session title: the title is being freed
# for Claude Code's own per-session names (it only auto-titles when no custom
# title is set), and once it is no longer pinned to the location, the location
# needs a home. TEAL is the deliberate choice — it is the closest 256-colour
# match to the prompt-box border, so the folder still reads as part of that
# frame even though it now sits a line below it.
cwd=$(echo "$input" | jq -r '.workspace.current_dir // .cwd // empty')
[ -n "$cwd" ] || cwd=$PWD

# THE NAME SHOWN IS THE REPO'S, NOT THE DIRECTORY'S: in petclinic/backend the
# segment still reads `petclinic`. A bare `backend` is the one answer this
# segment can give that is actively misleading — half the repos here have a
# `backend`, a `docs`, a `src`, so the landmark disappeared exactly when you had
# descended far enough to need it, and two windows in two different projects
# printed the same word. The enclosing repo is the coarsest thing that is still
# true and it is what the eye is actually looking for; a worktree names itself,
# since `--show-toplevel` stops at the linked worktree rather than the main
# repo (§6). Outside a repo (~/workspace itself, $HOME) there is no root to find
# and the directory's own name is all there is.
#
# CACHED, for the reason the chip below is cached: this is a fork, the bar
# re-renders every second in every open session, and the answer only changes
# when you cd. Two lines and the key first, so that a path containing spaces
# survives a builtin `read` with no quoting games. An empty second line means
# "asked, not a repo" — the miss is worth caching too, since ~/workspace is a
# non-repo and is where most of these sessions are launched.
_repo_file="$HOME/.claude/cwd/.repo-$PPID"
_repo_key=''
_repo_root=''
[ -r "$_repo_file" ] && { read -r _repo_key; read -r _repo_root; } < "$_repo_file" 2>/dev/null
if [ "$_repo_key" != "$cwd" ]; then
  _repo_root=$(git -C "$cwd" rev-parse --show-toplevel 2>/dev/null)
  { mkdir -p "$HOME/.claude/cwd" \
      && printf '%s\n%s\n' "$cwd" "$_repo_root" > "$_repo_file"; } 2>/dev/null || :
fi
# What the segment names, and what the chip is hashed from — the two have to be
# the same string, or petclinic and petclinic/backend would print one name in
# two colours.
locpath=${_repo_root:-$cwd}
loc=$(basename "$locpath")
unset _repo_file _repo_key _repo_root

# --- Publish it, keyed by the terminal ----------------------------------------
# Walkie Talkie draws the bound terminal's folder on its overlay chip and had no
# honest way to learn it. Claude Code keeps *two* directories: the session's,
# which is what `.workspace.current_dir` above carries and what this bar shows,
# and the process's, which never leaves wherever it was launched — verified on a
# live session working in walkie-talkie, where `lsof -d cwd` on the pid still
# answered ~/workspace. Reading ~/.claude/projects instead would mean guessing
# which of several sessions sharing a launch directory a pid belongs to, and a
# confidently wrong folder is worse than none.
#
# **The tty is the only handle both sides hold.** The relay knows it (it binds a
# Terminal tab by tty); this script can ask for it. `TERM_SESSION_ID` looked
# ideal — free, already in the environment — but the relay cannot read it back:
# macOS only lets `ps -E` show a process's environment to its own descendants,
# so an app launched separately sees nothing (measured: 2926 bytes for a process
# in this shell's ancestry, 4 for an unrelated terminal's).
#
# **The `ps` costs a fork, so it runs only when the answer changes.** This bar
# re-renders every second in every open session, which is exactly the shape of
# the load that made everything feel slow once before. The guard is a bash
# builtin `read` against the last value written — no subprocess — so the steady
# state costs nothing and the fork happens only when Victor actually changes
# directory. Everything is best-effort: a status line that breaks over a
# publishing side-effect is a status line that broke for nothing.
if [ -n "$cwd" ]; then
  _pubdir="$HOME/.claude/cwd"
  # Keyed by $PPID — claude's own pid, free and stable for the life of the
  # session. A single shared guard file would have several sessions in different
  # directories invalidating each other's answer every second, which is worse
  # than no guard at all.
  _guard="$_pubdir/.last-$PPID"
  _prev=""
  [ -r "$_guard" ] && read -r _prev < "$_guard" 2>/dev/null
  if [ "$_prev" != "$cwd" ]; then
    # **$PPID, not $$.** Claude Code spawns this script without a controlling
    # terminal of its own (measured: `??`), but it keeps one itself — so the tty
    # to publish under is the parent's, which is also the tty the relay binds by.
    # tr, not ${_tty// /}: this is a #!/bin/sh script and dash aborts the whole
    # render on that bash-only expansion ("Bad substitution").
    _tty=$(ps -o tty= -p $PPID 2>/dev/null | tr -d ' ')
    case "$_tty" in
      ttys*) { mkdir -p "$_pubdir" \
                 && printf '%s' "$cwd" > "$_pubdir/$_tty" \
                 && printf '%s' "$cwd" > "$_guard"; } 2>/dev/null || : ;;
      *) : ;;   # no controlling terminal: nothing the relay could look up
    esac
  fi
  unset _pubdir _guard _prev _tty
fi
# ONE git call, deliberately: this bar re-renders every second, so a subprocess
# here is a per-second cost, not a per-prompt one. Resolving worktrees properly
# would need two more rev-parse calls, and that is the one thing this segment
# gives up (see §6 of the companion doc).
# --show-current and not `rev-parse --abbrev-ref HEAD`: the latter FAILS on an
# unborn branch (a fresh `git init` before the first commit), which is exactly
# when you most want to be told which branch you are on.
# Trunk branches are omitted: master/main is the default state, so naming it
# trains the eye to skip the field.
branch=$(git -C "$cwd" branch --show-current 2>/dev/null)
case "$branch" in
  ''|master|main) branch_sfx= ;;
  *) branch_sfx="@${branch}" ;;
esac

# --- The folder chip: a background colour hashed from the folder's path ------
# Same folder, same chip, in every window and after every restart. It is a
# landmark to jump to, not an identifier: with ~20 active folders some pairs
# necessarily share a chip, and the name is right there for when you must be
# sure.
#
# TWENTY combinations, not twelve, and half of them INVERTED — dark text on a
# pale background alongside white text on a dark one. Sticking to dark
# backgrounds capped the palette at about a dozen hues that were still legible
# and still distinguishable from each other; opening up the pale half roughly
# doubles the range, and the light/dark split itself is the fastest thing the
# eye sorts on, before it has resolved any hue at all. It also stops the chip
# from disappearing into the window: these sessions run on Nord polar night
# (#2e3440), which is why the palette carries no mid-grey — 238 (#444444) was
# in the first draft and sank straight into that background; 88 (#870000) took
# its slot.
#
# 256-colour and not 24-bit: Apple Terminal, where this bar spends its life, has
# no truecolor, and a `48;2;r;g;b` chip degrades there to no chip at all.
#
# Each entry is background:foreground.
FOLDER_CHIPS='25:231 61:231 91:231 126:231 28:231 30:231 100:231 130:231 19:231 88:231 223:16 194:16 189:16 224:16 230:16 195:16 217:16 186:16 183:16 252:16'
# Light page: every slot becomes a pastel under black text, position by position,
# so a folder keeps its hue family across the flip (25 blue -> 153 pale blue, 28
# green -> 157 pale green, ...). The near-whites of the dark palette (230, 195,
# 252) each step one shade deeper, or they would melt into #eceff4.
if [ "$LIGHT_UI" = 1 ]; then
  FOLDER_CHIPS='153:16 147:16 219:16 218:16 157:16 158:16 229:16 222:16 117:16 181:16 223:16 194:16 189:16 224:16 187:16 159:16 217:16 186:16 183:16 250:16'
fi

# The hash costs a fork and this bar re-renders every second in every open
# session — the exact shape of load that once made the whole machine feel slow.
# So it is computed only when the directory actually CHANGES, cached in
# ~/.claude/cwd/.chip-$PPID; the steady state is one builtin `read` and no
# subprocess. $PPID is claude's own pid: free, stable for the life of the
# session, and per-session, so two windows in different folders cannot
# invalidate each other's answer every render. Same key, same reasoning, as the
# cwd publisher above.
#
# What is cached is the RAW checksum, not the palette index. Taking the modulo
# at render time costs nothing (shell arithmetic, no fork) and means editing
# FOLDER_CHIPS takes effect immediately, instead of leaving every session
# holding an index that may now point past the end of a shorter palette.
_chip_file="$HOME/.claude/cwd/.chip-$PPID"
_chip_sum=''
_chip_key=''
[ -r "$_chip_file" ] && read -r _chip_sum _chip_key < "$_chip_file" 2>/dev/null
if [ "$_chip_key" != "$locpath" ]; then
  # cksum, not shasum: the hash only has to spread paths over the palette, and
  # it is the cheaper fork. The sum is written FIRST so that `read sum path`
  # reassembles a path containing spaces (~/Library/Application Support/…) out
  # of the tail field.
  _chip_sum=$(printf '%s' "$locpath" | cksum 2>/dev/null | cut -d' ' -f1)
  case "$_chip_sum" in ''|*[!0-9]*) _chip_sum=0 ;; esac
  { mkdir -p "$HOME/.claude/cwd" \
      && printf '%s %s\n' "$_chip_sum" "$locpath" > "$_chip_file"; } 2>/dev/null || :
fi
_chip_n=0
for _pair in $FOLDER_CHIPS; do _chip_n=$(( _chip_n + 1 )); done
_chip=''
if [ "$_chip_n" -gt 0 ]; then
  _chip_idx=$(( ${_chip_sum:-0} % _chip_n ))
  _i=0
  for _pair in $FOLDER_CHIPS; do
    if [ "$_i" -eq "$_chip_idx" ]; then
      _chip="${ESC}[48;5;${_pair%:*}m${ESC}[38;5;${_pair#*:}m"
      break
    fi
    _i=$(( _i + 1 ))
  done
fi
# Anything unexpected above leaves the folder readable in the old teal rather
# than unpainted: the chip is a convenience, never a reason for a blank segment.
[ -n "$_chip" ] || _chip="$TEAL"

# The branch is UNPAINTED and OUTSIDE the chip. Outside, because the chip frames
# "which folder", and a branch name is not part of that — putting it inside would
# make the same folder look like a different block depending on where its HEAD is.
# Unpainted, because the chip is already the one coloured thing in this segment:
# a teal tail hanging off it read as a second highlight competing with the folder
# name, so the branch now uses the bar's default foreground like every other
# figure on the line, and the eye goes straight to the chip.
#
# NO " | " ON EITHER SIDE. A cell of plain text needs the pipe, because two such
# runs with only a space between them read as one run; a chipped cell does not,
# because a coloured block is already a harder edge than a pipe ever was. The
# folder was the first cell to drop its pipes on that argument and the 5h quota
# followed, which is what gives the bar its zebra. Keeping both
# meant the eye crossed three separators — pipe, chip edge, chip edge, pipe —
# to read one word. A single space on each side is enough air around the chip;
# the pipes are what the chip replaced.
if [ -n "$loc" ]; then
  out="$out ${_chip}${loc}${RESET}${branch_sfx}"
  _loc_sep=' '            # the next cell butts against the chip, not a pipe
fi

# --- Weekly quota, last cell (built above, next to its arithmetic) ----------
# Its leading separator is the folder's trailing one: a space when the chip is
# there to divide them, the usual pipe when there is no folder segment at all.
[ -n "$week_seg" ] && out="$out${_loc_sep:- · }$week_seg"

# --- Spend at API prices, the very last cell: "$71 today ⊂ $1840/6.4d" -------
# The weekly cell says how much of the ALLOWANCE is gone, never what it is worth.
# This is usage priced as if every token had gone through an API key, in two
# figures: TODAY (local midnight -> now) and the WHOLE WINDOW (start of the
# 7-day window -> now, today included), with the span that total covers.
#
# Two caches, both written by week-spend.py in the background under a lock, so
# the bar only ever READS one-line files:
#   ~/.claude/week-spend        window start -> midnight. Scans every transcript
#                               touched this week, so it runs once a day: a
#                               stale key (new day, window turned over) kicks it.
#   ~/.claude/week-spend.today  midnight -> now. Scans only what was touched
#                               today (~0.3 s), re-kicked when older than 5 min.
# The window total is their sum. Until the closed-days count lands, only the
# today figure shows -- never yesterday's total under today's label.
#
# It used to show the closed days alone and hide itself while the window held
# none. A window that opened Sunday 23:00 then said nothing about money all of
# Monday -- the day "how much have I burned since the reset" was most worth
# asking (9 Nov 2026).
#
# A "·" in front, like every other unpainted join: "/ 3wd11h · $71 today". It
# used to be a bare space, on the argument that the "$" marks where the cell
# starts -- but that left the bar with three different dividers (|, space, ·)
# for the eye to learn (22 Nov 2026). Inside the cell, "⊂", the same sign as the
# session spend: today's dollars ARE part of the window's total.
if [ -n "$week_reset" ] && [ "$week_reset" -gt 604800 ] 2>/dev/null; then
  _ws_file="${CLAUDE_WEEK_SPEND_FILE:-$HOME/.claude/week-spend}"
  _ws_start0=$((week_reset - 604800))
  _ws_key="$_ws_start0 $(date +%F)"
  _ws_now=$(date +%s)
  _ws_start='' _ws_date='' _ws_usd='' _ws_days='' _ws_closed=''
  [ -r "$_ws_file" ] && read -r _ws_start _ws_date _ws_usd _ws_days < "$_ws_file" 2>/dev/null
  if [ "$_ws_start $_ws_date" = "$_ws_key" ]; then
    _ws_closed=$_ws_usd
  elif [ -x "$HOME/.claude/hooks/week-spend.py" ]; then
    nohup "$HOME/.claude/hooks/week-spend.py" "$week_reset" >/dev/null 2>&1 </dev/null &
  fi
  _wt_start='' _wt_date='' _wt_usd='' _wt_at=''
  [ -r "$_ws_file.today" ] && read -r _wt_start _wt_date _wt_usd _wt_at < "$_ws_file.today" 2>/dev/null
  [ "$_wt_start $_wt_date" = "$_ws_key" ] || _wt_usd=''
  if { [ -z "$_wt_usd" ] || [ $((_ws_now - ${_wt_at:-0})) -gt 300 ] 2>/dev/null; } \
     && [ -x "$HOME/.claude/hooks/week-spend.py" ]; then
    nohup "$HOME/.claude/hooks/week-spend.py" "$week_reset" --today >/dev/null 2>&1 </dev/null &
  fi
  if [ -n "$_wt_usd" ]; then
    _ws_cell="\$$(printf '%.0f' "$_wt_usd") today"
    if [ -n "$_ws_closed" ]; then
      _ws_span=$((_ws_now - _ws_start0))
      if [ "$_ws_span" -lt 86400 ]; then
        _ws_span="$((_ws_span / 3600))h"
      else
        _ws_span="$(awk -v s="$_ws_span" 'BEGIN{printf "%.1fd", s/86400}')"
      fi
      _ws_cell="$_ws_cell ⊂ \$$(awk -v a="$_ws_closed" -v b="$_wt_usd" 'BEGIN{printf "%.0f", a+b}')/$_ws_span"
    fi
    out="$out · $_ws_cell"
  fi
  unset _ws_file _ws_key _ws_start _ws_start0 _ws_date _ws_usd _ws_days _ws_closed _ws_now \
        _wt_start _wt_date _wt_usd _wt_at _ws_cell _ws_span
fi

# --- Subagents in flight: "+2×O5h +S5m" glued onto the model segment --------
# WHAT IT SAYS: how many subagents are working right now, on which brain, at
# which effort — "+2×O5h +S5m" is two Opus-5-high agents plus one Sonnet-5-medium,
# written as a sum added onto the session's own model: no braces, the count as a
# coefficient in front, a plain "+" between groups.
# Claude Code's own agent list under the bar names the agents but never the model
# they got, and that is the fact which decides what a fan-out costs and how good
# its answers will be: the same Task lands on Opus, Sonnet, Fable or Haiku
# depending on agent frontmatter, an explicit model override, or the configured
# default subagent model — none of it visible anywhere on screen. Grouped rather
# than listed one-per-agent because a 24-way fan-out is one decision, not 24: the
# bar has room for its shape, not for the roster.
#
# WHERE IT COMES FROM: files Claude Code already writes, under
#   <transcript-dir>/<session-id>/subagents/
#     agent-<id>.meta.json   toolUseId, agentType, the requested model alias,
#                            and parentAgentId when another agent spawned it
#     agent-<id>.jsonl       the agent's own transcript: message.model + effort
# Nothing here probes a running process; it reads what the agents leave behind.
# Agents spawned BY an agent land in the same directory (spawnDepth 2, with a
# parentAgentId), so a fan-out inside a fan-out is counted like any other.
#
# WHO IS STILL RUNNING is the only hard part, and it is a race between two
# clocks. An agent STOPS when the transcript it reports to — the session's for a
# depth-1 agent, its parent agent's for a nested one — records the fact: its
# toolUseId as a tool_result (a synchronous Task returning) or inside a
# <tool-use-id> block, or its agentId inside a <task-id> block (the
# task-notification an async agent fires when its turn ends). The one tool_result
# that does NOT mean stopped is the "Async agent launched successfully" receipt,
# which lands at spawn time — so the scan splits each line on the id delimiter
# and discounts that chunk alone, rather than skipping the whole line: one turn
# can batch a sync result and an async launch together. A forked skill
# (/code-review run in the background, @code-review-2 under the bar) has no
# toolUseId at all, only a name; its key is its agentId and its stop is the
# <task-id> of its notification.
#
# But a stop is NOT final, and that is what every earlier version of this scan
# got wrong. An async agent whose turn has ended and been notified is woken
# again — by a SendMessage from whoever spawned it, or, with no one's hand on it,
# by a background task of its own returning: a `run_in_background` Bash or a
# child agent re-invokes it when it finishes, exactly as they re-invoke the main
# session. Seen 20 Sep 2026: a nested agent notified "completed" at 18:53, was
# woken by its own background sweep thirty seconds later, and worked ten more
# minutes to a second "completed" — while the chip, which had remembered the
# first stop as permanent, showed one agent fewer than the native list. A
# marker-then-resume scan (the previous design) only knew the SendMessage kind of
# wake, and only when it happened in the transcript being scanned.
#
# So the two clocks: every wake, of any kind, from anywhere, appends lines to the
# AGENT'S OWN transcript, and every stop stamps a marker into the transcript it
# reports to. An agent is idle exactly when its latest stop-marker is at least as
# recent as the last line it wrote; anything written after that marker means it
# is running again, and it will earn a newer marker when it stops again. Both
# sides carry ISO timestamps, so this is one comparison per agent — no line
# ordering, no resume detection, no assumption that a marker is monotonic.
# $SUB_SLACK seconds of tolerance cover the interval between the agent's final
# write and the harness stamping its stop (0.1–3 s observed); a wake inside that
# window is missed only until the agent's next line lands, seconds later.
#
# The mtime filter is only a floor against corpses — an agent killed with Esc,
# or orphaned by a crash, may never get a marker, and with no cutoff it would
# sit in the chip forever.
#
# A MARKER FOUND ONCE IS REMEMBERED, with its timestamp, in /tmp beside the
# model cache. Only the last $SUB_TAIL bytes of each scanned transcript are
# read, and a marker does not stay in that window: a busy session writes past
# it, the marker scrolls out, and from that render on the scan can no longer see
# that the agent ever stopped. Raising $SUB_TAIL only moves the threshold — any
# fixed window is outrun by a long enough session — so the timestamp is written
# down the first time it is seen and the cached value is merged with whatever
# the window still holds; the newest wins. Remembering is safe precisely because
# the comparison is against the agent's own last line, not against the cache:
# a remembered stop cannot hide a later wake.
SUB_STALE="${CLAUDE_SUB_STALE:-900}"   # s of silence before an agent counts as a corpse
SUB_TAIL="${CLAUDE_SUB_TAIL:-2000000}" # bytes of each reporting transcript scanned for stop-markers
SUB_SLACK="${CLAUDE_SUB_SLACK:-5}"     # s a stop-marker may precede the agent's last line and still count
sub_render=""
_sdir=""
[ -n "$tp" ] && _sdir="${tp%.jsonl}/subagents"
if [ -n "$_sdir" ] && [ -d "$_sdir" ] && [ -n "${sid:-}" ]; then
  # One stat(1) for the whole directory rather than one per agent: a wide
  # fan-out is exactly when this code runs, and exactly when forking twenty-odd
  # times per render would be felt.
  _now=$(date +%s)
  _fresh=""
  _stat=$(files_mtime "$_sdir"/agent-*.jsonl)
  while IFS=' ' read -r _mt _p; do
    case "$_mt" in ''|*[!0-9]*) continue ;; esac
    [ $((_now - _mt)) -le "$SUB_STALE" ] || continue
    _i=${_p##*/agent-}; _i=${_i%.jsonl}
    _fresh="$_fresh,$_i"
  done <<EOF
$_stat
EOF
  _meta=""
  if [ -n "$_fresh" ]; then
    # id -> key + the model ALIAS that was requested + the agent's name + the
    # parent agent, if one spawned it. The alias is a stand-in only: it says
    # "opus", not which Opus, and it is missing entirely when the agent
    # inherits. It carries the chip through the seconds between spawn and the
    # agent's first completed response; after that the agent's own transcript
    # says what it actually got, and the alias is never read again. The key is
    # the toolUseId when there is one and the agentId when there is not (a
    # forked skill) — the scan below only needs it to be the string the
    # reporting transcript will name when this agent stops.
    # "-" rather than an empty column: the reader splits on runs of blanks, so an
    # absent field would otherwise shift the ones after it left into its place.
    _meta=$(awk -v want="$_fresh" '
      BEGIN { n = split(want, a, ","); for (i = 1; i <= n; i++) if (a[i] != "") w[a[i]] = 1 }
      {
        id = FILENAME; sub(/.*\/agent-/, "", id); sub(/\.meta\.json$/, "", id)
        if (!(id in w) || (id in seen)) next
        seen[id] = 1
        t = ""; if (match($0, /"toolUseId":"[^"]*"/))      t = substr($0, RSTART + 13, RLENGTH - 14)
        m = ""; if (match($0, /"model":"[^"]*"/))          m = substr($0, RSTART + 9,  RLENGTH - 10)
        nm = ""; if (match($0, /"name":"[^"]*"/))          nm = substr($0, RSTART + 8, RLENGTH - 9)
        pa = ""; if (match($0, /"parentAgentId":"[^"]*"/)) pa = substr($0, RSTART + 17, RLENGTH - 18)
        if (t == "") t = id
        print id " " t " " (m == "" ? "-" : m) " " (nm == "" ? "-" : nm) " " (pa == "" ? "-" : pa)
      }' "$_sdir"/agent-*.meta.json 2>/dev/null)
  fi
  _running=""
  if [ -n "$_meta" ]; then
    # The agent side of the comparison: the last line each fresh agent wrote,
    # all in one tail(1) call. Every line names its agentId, so the output needs
    # no per-file bookkeeping. A last line with no timestamp (a transcript still
    # being born) reads as running.
    set --
    for _i in $(printf '%s' "$_fresh" | tr ',' ' '); do set -- "$@" "$_sdir/agent-$_i.jsonl"; done
    _last=$(tail -q -n 1 "$@" 2>/dev/null)
    # The transcripts an agent stops INTO: the session's own, plus the
    # transcript of every parent agent named by a fresh nested agent. Each is
    # tailed separately; markers carry absolute timestamps, so the order in
    # which the tails are concatenated does not matter.
    set -- "$tp"
    for _pa in $(printf '%s\n' "$_meta" | awk '$5 != "-" && !s[$5]++ { print $5 }'); do
      [ -r "$_sdir/agent-$_pa.jsonl" ] && set -- "$@" "$_sdir/agent-$_pa.jsonl"
    done
    # Markers already seen by earlier renders of THIS session, one "key stamp"
    # line each, newest appended last.
    _done_file="/tmp/claude-statusline-agentdone-v2-${sid}.txt"
    _done=""
    [ -r "$_done_file" ] && _done=$(cat "$_done_file" 2>/dev/null)
    # Through the environment, not -v: an awk -v assignment is a single line
    # and runs backslash escapes over the value, and these are tables.
    # Two kinds of line come back: "R <id> <alias>" for an agent still running,
    # "D <key> <stamp>" for a marker newer than anything remembered.
    _scan=$(for _f in "$@"; do tail -c "$SUB_TAIL" "$_f" 2>/dev/null; echo; done |
      _meta="$_meta" _done="$_done" _last="$_last" SLACK="$SUB_SLACK" awk '
      # ISO-8601 UTC "2026-09-20T18:53:34.378Z" -> a monotonic number in seconds.
      # Not an epoch (months are taken as 32 days) — only differences within a
      # day are ever looked at, and those it gets exactly.
      function iso2n(t,   y, mo, d, h, mi, s) {
        y = substr(t, 1, 4) + 0; mo = substr(t, 6, 2) + 0; d = substr(t, 9, 2) + 0
        h = substr(t, 12, 2) + 0; mi = substr(t, 15, 2) + 0; s = substr(t, 18) + 0
        return (((y * 12 + mo) * 32 + d) * 24 + h) * 3600 + mi * 60 + s
      }
      # The newest timestamp on a line. A line may quote older ones — a tool
      # result that dumped a transcript, an agent report that mentions a time —
      # and none of them can be later than the line itself, so the maximum is
      # the line’s own stamp. Only the UTC shape is accepted: a local-time
      # string quoted in a report would otherwise sort after the real one.
      function stamp(line,   best, s) {
        best = ""
        while (match(line, /"timestamp":"20[0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9](\.[0-9]+)?Z"/)) {
          s = substr(line, RSTART + 13, RLENGTH - 14)
          if (s > best) best = s
          line = substr(line, RSTART + RLENGTH)
        }
        return best
      }
      BEGIN {
        n = split(ENVIRON["_meta"], rows, "\n")
        for (i = 1; i <= n; i++) {
          if (split(rows[i], f, " ") < 5 || f[2] == "") continue
          live[f[2]] = f[1]
          alias[f[1]] = (f[3] == "-") ? "" : f[3]
          # The agentId is how a <task-id> names an agent — the only handle a
          # forked skill has, and a second witness for everyone else.
          aid[f[1]] = f[2]
        }
        n = split(ENVIRON["_done"], d, "\n")
        for (i = 1; i <= n; i++) {
          if (split(d[i], g, " ") < 2 || !(g[1] in live)) continue
          if (g[2] > mark[g[1]]) mark[g[1]] = g[2]
          cached[g[1]] = mark[g[1]]
        }
        n = split(ENVIRON["_last"], d, "\n")
        for (i = 1; i <= n; i++) {
          if (!match(d[i], /"agentId":"[^"]*"/)) continue
          a = substr(d[i], RSTART + 11, RLENGTH - 12)
          if (a in aid) last[a] = stamp(d[i])
        }
      }
      {
        ts = ""
        n = split($0, parts, /"tool_use_id":"/)
        for (i = 2; i <= n; i++) {
          p = parts[i]; q = index(p, "\""); if (q < 2) continue
          id = substr(p, 1, q - 1)
          # A launch receipt is not a return value.
          if (!(id in live) || index(p, "Async agent launched successfully")) continue
          if (ts == "") ts = stamp($0)
          if (ts > mark[id]) mark[id] = ts
        }
        n = split($0, g, /<tool-use-id>/)
        for (i = 2; i <= n; i++) {
          q = index(g[i], "<"); if (q < 2) continue
          id = substr(g[i], 1, q - 1)
          if (!(id in live)) continue
          if (ts == "") ts = stamp($0)
          if (ts > mark[id]) mark[id] = ts
        }
        n = split($0, k, /<task-id>/)
        for (i = 2; i <= n; i++) {
          q = index(k[i], "<"); if (q < 2) continue
          a = substr(k[i], 1, q - 1)
          if (!(a in aid)) continue
          if (ts == "") ts = stamp($0)
          if (ts > mark[aid[a]]) mark[aid[a]] = ts
        }
      }
      END {
        for (t in live) {
          id = live[t]
          if ((t in mark) && mark[t] != "" && mark[t] != cached[t]) print "D " t " " mark[t]
          if ((t in mark) && mark[t] != "" && (id in last) && last[id] != "" &&
              iso2n(mark[t]) >= iso2n(last[id]) - SLACK) continue
          print "R " id " " alias[id]
        }
      }')
    _running=$(printf '%s\n' "$_scan" | sed -n 's/^R //p')
    # Append rather than rewrite: a line is written only when the stamp is newer
    # than the one remembered, so the file grows by one line per stop of an
    # agent and never repeats itself. A failed write costs nothing but the old
    # behaviour.
    _newly_done=$(printf '%s\n' "$_scan" | sed -n 's/^D //p')
    [ -n "$_newly_done" ] && { printf '%s\n' "$_newly_done" >> "$_done_file"; } 2>/dev/null
    set --
  fi
  if [ -n "$_running" ]; then
    # Model and effort never change for a given agent, so they are resolved once
    # and remembered for the rest of the session. Without this a 24-way fan-out
    # re-reads 24 agent transcripts every five seconds to learn something that
    # was already settled the first time.
    _ac="/tmp/claude-statusline-agents-v1-${sid}.txt"
    _known="|"
    if [ -f "$_ac" ]; then
      while IFS= read -r _line; do
        [ -n "$_line" ] && _known="$_known$_line|"
      done < "$_ac"
    fi
    _rows=""
    set --
    while IFS=' ' read -r _id _alias; do
      [ -n "$_id" ] || continue
      case "$_known" in
        *"|$_id "*)
          _hit=${_known#*"|$_id "}; _hit=${_hit%%"|"*}
          _rows="$_rows
$_id $_hit"
          continue ;;
      esac
      set -- "$@" "$_sdir/agent-$_id.jsonl"
      # Alias fallback, so a just-spawned agent is in the chip immediately rather
      # than popping in once it has finished thinking. Effort is inherited from
      # this session, because that is what an agent gets unless its own
      # definition overrides it — and a wrong guess is corrected the moment the
      # agent's transcript becomes readable.
      [ -n "$_alias" ] || _alias="$model_name"
      _rows="$_rows
$_id $_alias $effort_raw"
    done <<EOF
$_running
EOF
    if [ "$#" -gt 0 ]; then
      # Both facts are on the agent's first completed response, so this reads
      # the head of each file and leaves: a long-running agent's transcript is
      # megabytes, and none of it after the opening entries says anything new
      # about which model it is on.
      # Model is required, effort is not: Haiku has no reasoning-effort setting
      # and writes no `effort` field at all, so demanding one meant every Haiku
      # agent failed to resolve, was never cached, and rendered as the bare alias
      # "H" carrying THIS session's effort — a letter it does not have.
      _new=$(awk '
        FNR > 40 { nextfile }
        /"type":"assistant"/ && /"model":"/ {
          id = FILENAME; sub(/.*\/agent-/, "", id); sub(/\.jsonl$/, "", id)
          m = ""; if (match($0, /"model":"[^"]*"/))  m = substr($0, RSTART + 9,  RLENGTH - 10)
          e = ""; if (match($0, /"effort":"[^"]*"/)) e = substr($0, RSTART + 10, RLENGTH - 11)
          if (m != "") { print id " " m " " e; nextfile }
        }' "$@" 2>/dev/null)
      set --
      if [ -n "$_new" ]; then
        printf '%s\n' "$_new" >> "$_ac"
        # Appended AFTER the guesses, and the aggregator keeps the last word per
        # agent: what the agent actually ran on overrides what was asked for.
        _rows="$_rows
$_new"
      fi
    fi
    sub_chip=$(printf '%s\n' "$_rows" | awk '
      # "claude-fable-5-1" -> F5.1, "claude-haiku-4-5-20251001" -> H4.5,
      # "Opus 5 (1M)" -> O5, the bare alias "opus" -> O. Family initial plus
      # whatever version the name carries: the initial is what the eye reads, the
      # digits are what tell two generations apart, everything else is noise.
      function abbr(s,   v, i, n, p) {
        s = tolower(s)
        sub(/^claude-/, "", s)
        sub(/ *\(.*\)$/, "", s)
        sub(/\[[^]]*\]$/, "", s)
        gsub(/[ _]/, "-", s)
        sub(/-2[0-9][0-9][0-9][0-9][0-9][0-9][0-9]$/, "", s)
        n = split(s, p, "-")
        v = ""
        for (i = 2; i <= n; i++) v = v (v == "" ? "" : ".") p[i]
        return toupper(substr(p[1], 1, 1)) v
      }
      # Same table as the main model segment above, and for the same reason: "m"
      # is medium, so "max" stays spelled out rather than colliding with it.
      function eff(e) {
        if (e == "low")    return "l"
        if (e == "medium") return "m"
        if (e == "high")   return "h"
        if (e == "xhigh")  return "xh"
        if (e == "max")    return "max"
        return e
      }
      NF >= 2 { mdl[$1] = $2; lvl[$1] = $3 }
      END {
        for (id in mdl) { k = abbr(mdl[id]) eff(lvl[id]); if (!(k in c)) ord[++n] = k; c[k]++ }
        if (!n) exit
        # Biggest group first: the chip answers "what is the bulk of this
        # fan-out running on" before it answers "what else is in there".
        for (i = 2; i <= n; i++) {
          k = ord[i]
          for (j = i - 1; j >= 1 && (c[ord[j]] < c[k] || (c[ord[j]] == c[k] && ord[j] > k)); j--) ord[j + 1] = ord[j]
          ord[j + 1] = k
        }
        s = ""
        for (i = 1; i <= n; i++) s = s (i > 1 ? " +" : "+") (c[ord[i]] > 1 ? c[ord[i]] "×" : "") ord[i]
        printf "%s", s
      }')
    [ -n "$sub_chip" ] && sub_render=" ${GREEN}${sub_chip}${RESET}"
  fi
fi
unset _sdir _stat _fresh _meta _running _known _rows _new _ac _line _id _alias _hit _mt _p _i _now _last _pa _f _scan _done _done_file _newly_done
out="${out%%@@SUB@@*}${sub_render}${out#*@@SUB@@}"

# --- Resolve the context counter's placeholder, now that the cache state is known.
# Three reasons the number stops being calm blue, in priority order:
#   1. the cached prefix has EXPIRED, dearly    -> red blink
#   2. it is about to expire, dearly            -> orange blink
#   3. the context is simply enormous (>300K)   -> static red
#      (Opus/Fable: static orange >300K, red only from 650K)
# (1) and (2) also blink the "-N" clock, and the pair is the whole point: the
# clock says how long the cache has left, the token count says how much it is
# worth. Watching either alone tells you half of "is idling here about to cost
# me a dollar" — so they light up together, in the same colour, on the same beat.
# (3) is the standalone case: an oversized context is expensive to carry whether
# or not it is cached, and it means compaction is coming.
#
# "Dearly" is miss_big, and it is asked HERE rather than inside cache_phase so
# the clock can still report a sub-threshold miss in plain text while this
# counter stays quietly blue. The alarm and the report have different floors on
# purpose; only the alarm is shared.
if [ -n "$abs_label" ]; then
  # TTL phase only counts while IDLE. While the agent is working it is hitting
  # the cache every few seconds, so the prefix is warm by definition and the
  # "time since the last turn" clock says nothing about it — blinking off a stale
  # age there would fire the warning during exactly the period when there is
  # nothing to warn about.
  ctx_phase=none
  if [ "${idle:-0}" = "1" ] && miss_big; then
    ctx_phase=$(cache_phase "${age_secs:-}")
  fi
  case "$ctx_phase" in
    expired)  ctx_render=$(pulse red "$abs_label") ;;
    expiring) ctx_render=$(pulse orange "$abs_label") ;;
    *)
      # Static, NOT a blink: an oversized context is a standing fact, not
      # an event. The blink is reserved for the cache-TTL cases above, which
      # are time-critical and only fire while idle — letting the size rule
      # blink too meant a 380K session flashing red for the whole turn, which
      # is exactly when there is nothing you can do about it.
      # On Opus/Fable (always a 1M window) 300K is a third of the room, not an
      # emergency: it goes orange there, and red only from 650K.
      if [ -n "$is_1m_family" ] && [ "${used_tokens:-0}" -ge 650000 ] 2>/dev/null; then
        ctx_render="${RED}${abs_label}${RESET}"
      elif [ "${used_tokens:-0}" -gt 300000 ] 2>/dev/null; then
        if [ -n "$is_1m_family" ]; then
          ctx_render="${ORANGE}${abs_label}${RESET}"
        else
          ctx_render="${RED}${abs_label}${RESET}"
        fi
      else
        ctx_render="${BLUE}${abs_label}${RESET}"
      fi
      ;;
  esac
  # Plain shell substitution, not sed: $ctx_render is full of ESC and & bytes
  # that sed's replacement syntax would mangle.
  out="${out%%@@CTX@@*}${ctx_render}${out#*@@CTX@@}"
fi

if [ -f "$HOME/.claude/statusline-debug" ]; then
  printf '%s OUT %s %s\n' "$(date +%s)" "${session_id%%-*}" \
    "$(printf '%s' "$out" | sed 's/\x1b\[[0-9;]*m//g')" \
    >> "$HOME/.claude/statusline-debug.log" 2>/dev/null
fi
echo "$out"
```

---

## The quota hooks — `~/.claude/hooks/`

The scripts the quota segments, the week's spend and the auto-suspend are built on, embedded
the same way and for the same reason as the status line above: so this one file
is enough to reproduce the whole thing. Save each to the path in its heading,
`chmod +x`, and — for the gate only — add the `hooks` block from §2. They are
snapshots of `claude/hooks/*` in the repo this file ships from and must be
re-synced whenever those change; `./check-sync.sh` is what notices when they
aren't.

---

## Hook 1 — `~/.claude/hooks/quota-state.sh`

The machine-wide quota state every other piece reads and writes. Claude Code
hands each session its own cached `rate_limits`, and a session that has been idle
carries a frozen one — so the honest reading is the *newest* one any terminal has
seen, not the one this terminal happens to hold. This script owns
`~/.claude/quota.json`: `read` returns the 5-hour triple, `read7` the weekly
quadruple, and the merge is what keeps a stale payload from painting `-1%` over
a fresh probe result. Both the status line and the gate go through it; nothing
parses `quota.json` directly.

```sh
#!/bin/sh
# Shared 5h/7d-quota state across every Claude Code terminal on this machine.
#
# WHY THIS EXISTS: `rate_limits` in the statusLine payload is not a live feed --
# it is a cache of the headers from *that session's* last API response. A
# terminal that has been idle shows frozen numbers, which is why two terminals
# disagree about how much quota is left. This file is the union of what all
# terminals have seen.
#
# MERGE RULE, and why it needs a clock. The original rule was purely
# value-based: within one window `used` only increases and across windows
# `resets_at` increases, so (resets_at, used) compared lexicographically is a
# total "which reading is newer" order -- no timestamps needed. That is true of
# any two readings *of the same account state*, and it is still the tie-break
# below. What it cannot survive is a reading that is simply WRONG-BUT-AHEAD: one
# whose resets_at sits a few minutes past the real window boundary. Nothing can
# ever outrank it (every honest reading has a smaller resets_at), so it pins
# BOTH numbers -- the percentage and the countdown -- for every terminal on the
# machine, for the rest of the window. The observed failure was exactly that
# signature: "78% left / 19m" while the account was at 100% used with 14m to go.
#
# So a reading now also carries WHEN IT WAS OBSERVED LIVE, and freshness
# outranks value: a reading a caller just saw arrive beats a stored one that no
# terminal has re-confirmed in $STALE seconds. That is the only rule that can
# walk a wrong value back down; the value order alone is monotone by
# construction and therefore cannot.
#
# `measured_at` is NOT the time we wrote the file -- it is the time some
# terminal saw these numbers change, i.e. the moment an API response actually
# carried them. The caller says so with the <fresh> flag (the statusline sets it
# when the payload differs from what that session published last). Readings that
# merely repeat what the caller already had do not refresh the clock, because
# re-reading a frozen cache is not evidence of anything.
#
# TWO KINDS OF READING. A *session* reading is what a status line lifted off its
# own payload -- a cache of that session's last response headers. A *probe*
# reading is what quota-probe.sh got by asking the account's usage endpoint
# directly, the one Claude Code's /usage screen reads. The probe is the only
# reading in here that is not a cache of something, and each window remembers
# which kind it holds (`source`: "probe" / "session").
#
# WHY THE PROBE OUTRANKS FROZEN SESSIONS: the rules above can only ever walk
# `used` UP inside one window, and a plan change walks it DOWN. On 2026-09-11
# the account went Max 5x -> Max 20x mid-window: the site said 5% used, this
# file held 94% with the very same resets_at, and every idle terminal kept
# re-publishing its frozen 94% payload -- non-fresh, but ahead by value, so it
# won the merge again and again. Neither the value order nor the stale hatch
# can express "the allowance grew", so the bar sat on the old plan's number
# ("6% left / 10h") until the window reset. The same happens on any
# Pro <-> Max 5x <-> Max 20x switch in either direction, and whenever Anthropic
# adjusts limits mid-window. Hence the rule: while a window's stored reading
# came from the probe and is younger than 2 x $PROBE_SECS, no session reading
# displaces it. The status line can mark a frozen payload as "fresh" on its
# first render, so that flag cannot establish that the session knows the current
# plan. After the probe ages out, session readings are the fallback.
#
# CONCURRENCY: every statusline writes this ~2x/sec with no lock. Two writers
# can interleave and one update can be lost, but the merge is monotone-or-fresher
# and re-runs a second later, so a lost update self-heals. A lock would cost more
# than the race does.
#
#   quota-state.sh publish <u5> <r5> <u7> <r7> <fresh>
#                                       -> echoes merged
#                                          "u5 r5 u7 r7 measured5 usScoped labelScoped rScoped"
#   quota-state.sh set <u5> <r5> <u7> <r7>
#                                       -> the probe's write: replaces both windows
#                                          unconditionally, measured_at=now, source=probe,
#                                          and stamps a top-level probed_at. A non-numeric
#                                          (or -1) <used> keeps that window's stored
#                                          reading instead of blanking it.
#                                          <u5>="none" records that the plan has
#                                          NO 5h window (source=none, used=-1);
#                                          publish/set then echo "none" as u5.
#                                          Echoes the same line as publish.
#   quota-state.sh read                 -> echoes stored "u5 r5 m5 source"  (five_hour)
#   quota-state.sh read7                -> echoes stored "u7 r7 m7 source"  (seven_day)
#   quota-state.sh reads                -> echoes stored "us rs ms label" (weekly_scoped)
#
# THE THIRD WINDOW. An account can carry more than one weekly cap: `weekly_all`
# plus a `weekly_scoped` one per model with its own allowance (Fable has had one
# since 2026-09). They are different budgets and only one of them is yours to
# spend on the model in play, so they are stored apart -- `seven_day` is always
# the ACCOUNT-WIDE weekly, and `weekly_scoped` holds the tightest per-model cap
# with the model's name in `label` (the bar renders it as "(F14%)"). Collapsing
# the two into one field, which is what the probe used to do by writing whichever
# was higher into `seven_day`, made the bar read 14% while /usage said 8% and
# gave no way to tell which budget the number belonged to.
#
# The scoped window has NO merge rule and no session reading to merge with: a
# session payload's `rate_limits` carries only the two account-wide windows, so
# the probe is the only thing that can ever know this figure. `publish` therefore
# passes it through untouched and `set` simply overwrites it.
#
# Both windows are merged independently by the rule above: the weekly reading
# goes stale in exactly the same way as the 5h one, and it is the *slower* of the
# two to refresh (a terminal can sit idle for hours), so sharing matters more
# there, not less. Both share ONE <fresh> flag because both come off the same
# response headers -- if one moved, the response was new, and the other was
# re-confirmed by that same response even when its value did not change.

F="${CLAUDE_QUOTA_FILE:-$HOME/.claude/quota.json}"
# How long a reading stays believable without any terminal re-confirming it.
# 15 minutes: long enough that a genuinely quiet machine does not flap (nobody
# working means nobody burning, so an old reading is still a correct one), short
# enough that a window cannot run to its end on a number seen once at the start.
STALE="${CLAUDE_QUOTA_STALE_SECS:-900}"
# How often quota-probe.sh asks the account (its own default, repeated here so
# the two agree on how long a probe reading stays authoritative: twice this, so
# one missed probe does not hand the bar back to the frozen caches).
PROBE_SECS="${CLAUDE_QUOTA_PROBE_SECS:-${CLAUDE_WEEKLY_QUOTA_PROBE_SECS:-300}}"
case "$PROBE_SECS" in ''|*[!0-9]*|0) PROBE_SECS=300 ;; esac

stored() {
  [ -f "$F" ] || { echo "-1 0 0 session"; return; }
  jq -r '"\(.five_hour.used // -1) \(.five_hour.resets_at // 0) \(.five_hour.measured_at // 0) \(.five_hour.source // "session")"' \
    "$F" 2>/dev/null || echo "-1 0 0 session"
}

stored7() {
  [ -f "$F" ] || { echo "-1 0 0 session"; return; }
  jq -r '"\(.seven_day.used // -1) \(.seven_day.resets_at // 0) \(.seven_day.measured_at // 0) \(.seven_day.source // "session")"' \
    "$F" 2>/dev/null || echo "-1 0 0 session"
}

storedS() {
  [ -f "$F" ] || { echo "-1 0 0 -"; return; }
  jq -r '"\(.weekly_scoped.used // -1) \(.weekly_scoped.resets_at // 0) \(.weekly_scoped.measured_at // 0) \(.weekly_scoped.label // "-")"' \
    "$F" 2>/dev/null || echo "-1 0 0 -"
}

stored_probed_at() {
  [ -f "$F" ] || { echo 0; return; }
  jq -r '.probed_at // 0' "$F" 2>/dev/null || echo 0
}

# merge <used> <resets> <fresh> <old_used> <old_resets> <old_measured> <old_source> <now>
#   -> echoes "used resets measured source"
# A non-numeric/absent new reading always loses, so a terminal that has never
# seen a header cannot blank out what the others know.
merge() {
  _u=$1; _r=${2:-0}; _f=$3; _ou=$4; _or=$5; _om=$6; _os=${7:-session}; _now=$8
  case "$_u" in ''|*[!0-9.]*) echo "$_ou $_or $_om $_os"; return ;; esac
  case "$_r" in ''|*[!0-9]*) _r=0 ;; esac
  case "$_om" in ''|*[!0-9]*) _om=0 ;; esac
  # A probe reading younger than two probe intervals is an account measurement.
  # Even a "fresh" session value may be an old-plan cache on first render.
  # "none" is the probe saying the plan has no such window at all; it outranks
  # sessions the same way, so a terminal idle since the old plan cannot bring
  # a dead 5h figure back.
  if { [ "$_os" = probe ] || [ "$_os" = none ]; } && [ "$((_now - _om))" -lt "$((2 * PROBE_SECS))" ]; then
    echo "$_ou $_or $_om $_os"; return
  fi
  # Take the new reading when it is newer BY VALUE (the original order), or when
  # it is FRESH and what we hold has gone unconfirmed past $STALE. The second
  # clause is the escape hatch: it is the only way a stored reading whose
  # resets_at is ahead of reality can ever be displaced.
  _take=$(awk -v u="$_u" -v r="$_r" -v f="$_f" -v ou="$_ou" -v orr="$_or" \
               -v om="$_om" -v now="$_now" -v st="$STALE" 'BEGIN{
    if (ou < 0)                        { print 1; exit }   # nothing stored yet
    if (r > orr)                       { print 1; exit }
    if (r == orr && u > ou)            { print 1; exit }
    if (f == 1 && (now - om) > st)     { print 1; exit }   # stale gets overruled
    print 0 }')
  if [ "$_take" = 1 ]; then
    # Only a FRESH reading may advance the clock. Winning on value alone proves
    # the reading is newer than ours, but not by how much -- and a timestamp we
    # cannot justify is worse than an old one we can, because it is the number
    # the display uses to decide whether to trust itself.
    if [ "$_f" = 1 ]; then echo "$_u $_r $_now session"; else echo "$_u $_r $_om session"; fi
  else
    # Losing on value does not mean the caller learnt nothing: if it re-observed
    # the very numbers we hold, they are confirmed as of now. The provenance
    # stays -- the value is still the probe's, it has merely been seen again.
    if [ "$_f" = 1 ] && [ "$_u" = "$_ou" ] && [ "$_r" = "$_or" ]; then
      echo "$_ou $_or $_now $_os"
    else
      echo "$_ou $_or $_om $_os"
    fi
  fi
}

# write_state <u5> <r5> <m5> <s5> <u7> <r7> <m7> <s7> <probed_at> <now> \
#             <us> <rs> <ms> <label>
# Built from arguments, not by editing the file in place, so a corrupt file is
# overwritten by the next write instead of wedging every terminal.
write_state() {
  tmp="$F.tmp.$$"
  if jq -n --argjson u "$1" --argjson r "$2" --argjson m "$3" --arg s "$4" \
          --argjson u7 "$5" --argjson r7 "$6" --argjson m7 "$7" --arg s7 "$8" \
          --argjson p "$9" --argjson n "${10}" \
          --argjson us "${11}" --argjson rs "${12}" --argjson ms "${13}" --arg ls "${14}" \
       '{five_hour:{used:$u,resets_at:$r,measured_at:$m,source:$s},
         seven_day:{used:$u7,resets_at:$r7,measured_at:$m7,source:$s7},
         weekly_scoped:{used:$us,resets_at:$rs,measured_at:$ms,label:$ls},
         probed_at:$p, updated_at:$n}' \
       > "$tmp" 2>/dev/null; then
    mv -f "$tmp" "$F"
  else
    rm -f "$tmp"
  fi
}

case "$1" in
  read)
    stored
    ;;
  read7)
    stored7
    ;;
  reads)
    storedS
    ;;
  publish)
    now=$(date +%s)
    fresh=${6:-0}
    case "$fresh" in 1) ;; *) fresh=0 ;; esac

    old=$(stored)
    old_used=$(printf '%s' "$old" | cut -d' ' -f1)
    old_resets=$(printf '%s' "$old" | cut -d' ' -f2)
    old_meas=$(printf '%s' "$old" | cut -d' ' -f3)
    old_src=$(printf '%s' "$old" | cut -d' ' -f4)
    old7=$(stored7)
    old7_used=$(printf '%s' "$old7" | cut -d' ' -f1)
    old7_resets=$(printf '%s' "$old7" | cut -d' ' -f2)
    old7_meas=$(printf '%s' "$old7" | cut -d' ' -f3)
    old7_src=$(printf '%s' "$old7" | cut -d' ' -f4)
    oldS=$(storedS)
    oldS_used=$(printf   '%s' "$oldS" | cut -d' ' -f1)
    oldS_resets=$(printf '%s' "$oldS" | cut -d' ' -f2)
    oldS_meas=$(printf   '%s' "$oldS" | cut -d' ' -f3)
    oldS_label=$(printf  '%s' "$oldS" | cut -d' ' -f4)

    new=$(merge "$2" "${3:-0}" "$fresh" "$old_used" "$old_resets" "$old_meas" "$old_src" "$now")
    new7=$(merge "$4" "${5:-0}" "$fresh" "$old7_used" "$old7_resets" "$old7_meas" "$old7_src" "$now")
    used=$(printf  '%s' "$new"  | cut -d' ' -f1)
    resets=$(printf '%s' "$new"  | cut -d' ' -f2)
    meas=$(printf   '%s' "$new"  | cut -d' ' -f3)
    src=$(printf    '%s' "$new"  | cut -d' ' -f4)
    used7=$(printf  '%s' "$new7" | cut -d' ' -f1)
    resets7=$(printf '%s' "$new7" | cut -d' ' -f2)
    meas7=$(printf  '%s' "$new7" | cut -d' ' -f3)
    src7=$(printf   '%s' "$new7" | cut -d' ' -f4)

    if [ "$new $new7" != "$old $old7" ]; then
      write_state "$used" "$resets" "$meas" "$src" \
                  "$used7" "$resets7" "$meas7" "$src7" "$(stored_probed_at)" "$now" \
                  "$oldS_used" "$oldS_resets" "$oldS_meas" "$oldS_label"
    fi
    [ "$src" = none ] && used=none
    echo "$used $resets $used7 $resets7 $meas $oldS_used $oldS_label $oldS_resets"
    ;;
  set)
    now=$(date +%s)
    old=$(stored)
    old7=$(stored7)
    oldS=$(storedS)
    u5=$2; r5=${3:-0}; u7=$4; r7=${5:-0}
    # The scoped triple is optional: a caller that does not know it (an older
    # probe, a test harness) leaves the stored one alone rather than erasing it.
    uS=${6:--}; rS=${7:-0}; lS=${8:--}
    case "$r5" in ''|*[!0-9]*) r5=0 ;; esac
    case "$r7" in ''|*[!0-9]*) r7=0 ;; esac
    case "$rS" in ''|*[!0-9]*) rS=0 ;; esac
    case "$lS" in ''|*[!A-Za-z0-9]*) lS=- ;; esac
    case "$uS" in
      ''|*[!0-9.]*) usedS=$(printf '%s' "$oldS" | cut -d' ' -f1)
                    resetsS=$(printf '%s' "$oldS" | cut -d' ' -f2)
                    measS=$(printf '%s' "$oldS" | cut -d' ' -f3)
                    labelS=$(printf '%s' "$oldS" | cut -d' ' -f4) ;;
      *)            usedS=$uS; resetsS=$rS; measS=$now; labelS=$lS ;;
    esac
    case "$u5" in
      none)         new="-1 0 $now none" ;;
      ''|*[!0-9.]*) new=$old ;;
      *)            new="$u5 $r5 $now probe" ;;
    esac
    case "$u7" in ''|*[!0-9.]*) new7=$old7 ;; *) new7="$u7 $r7 $now probe" ;; esac
    used=$(printf  '%s' "$new"  | cut -d' ' -f1)
    resets=$(printf '%s' "$new"  | cut -d' ' -f2)
    meas=$(printf   '%s' "$new"  | cut -d' ' -f3)
    src=$(printf    '%s' "$new"  | cut -d' ' -f4)
    used7=$(printf  '%s' "$new7" | cut -d' ' -f1)
    resets7=$(printf '%s' "$new7" | cut -d' ' -f2)
    meas7=$(printf  '%s' "$new7" | cut -d' ' -f3)
    src7=$(printf   '%s' "$new7" | cut -d' ' -f4)
    write_state "$used" "$resets" "$meas" "$src" \
                "$used7" "$resets7" "$meas7" "$src7" "$now" "$now" \
                "$usedS" "$resetsS" "$measS" "$labelS"
    [ "$src" = none ] && used=none
    echo "$used $resets $used7 $resets7 $meas $usedS $labelS $resetsS"
    ;;
  *)
    echo "usage: $0 {publish <u5> <r5> <u7> <r7> <fresh>|set <u5> <r5> <u7> <r7> [<us> <rs> <label>]|read|read7|reads}" >&2
    exit 64
    ;;
esac
```

---

## Hook 2 — `~/.claude/hooks/quota-probe.sh`

The live probe. It calls the same authenticated `/api/oauth/usage` endpoint
Claude Code's own Usage screen uses — OAuth token read from the macOS Keychain
item Claude Code already owns, never written to disk or to the log — and writes
both windows into `quota.json` with `source: probe`. It exists because a cached
`rate_limits` cannot discover a mid-window change: on a plan upgrade the cache
said 99% used while the account had already reset to 0%. A `mkdir` lock and the
`~/.claude/quota-probe` stamp make every parked terminal and every open status
line share one request between them. It is not wired to an event — the status
line and the gate both invoke it on their own schedule.

```sh
#!/bin/sh
# Ask the account what it really has left, and make that the reading every
# terminal shows. `rate_limits` in a session payload is a cache of that session's
# last response headers; the usage endpoint behind Claude Code's /usage screen is
# the account itself. This is the only reading in ~/.claude/quota.json that is
# not a cache of something, which is why quota-state.sh lets it outrank frozen
# session readings (see the plan-switch note in its header: "6% left" stuck on
# the bar for hours after Max 5x -> Max 20x, 2026-09-11, because a cache can
# only ever report the allowance it was cut from).
#
# Fired by the status line (in the background, whenever the stamp is older than
# CLAUDE_QUOTA_PROBE_SECS) and by quota-gate.sh (in the foreground, while it is
# parked on the weekly window). Either may fire from many terminals at once: a
# mkdir lock lets one request per interval leave the machine and the rest exit
# at once, so a caller never waits for anything but its own curl.
#
# Stamp `~/.claude/quota-probe`, first line "<epoch> <pending|ok|failed>". The
# epoch is when the attempt STARTED, written before curl so that concurrent
# callers converge on the same next deadline even when the request fails;
# `pending` identifies an in-flight request. A gate that cannot get its own
# confirmed reading lets Claude proceed rather than parking on uncertain data.
# A failed attempt keeps the interval: retrying on every status-line render
# would turn one outage into a request storm.
#
# The OAuth token comes from the Keychain item Claude Code itself uses and is
# never written anywhere. The 5h figure is `five_hour.utilization`.
#
# THE TWO WEEKLY FIGURES ARE REPORTED APART. `limits[]` holds one `weekly_all`
# cap plus, since 2026-09, a `weekly_scoped` one per model with its own
# allowance (Fable). This script used to hand the merge whichever was HIGHER as
# the single weekly number, which is why the bar sat at "86% left" while /usage
# said 92%: the figure on screen was Fable's budget wearing the account's label,
# and nothing distinguished the two. Now `weekly_all` (falling back to
# `seven_day.utilization`) is the weekly number, and the tightest SCOPED cap
# travels beside it with the model's display name, for the bar's "(F14%)" chip.
#
#   quota-probe.sh            probe if due   (exit 0 probed, 1 failed, 2 skipped)
#   quota-probe.sh --force    probe now, ignoring the interval (still one at a time)
#
# Env: CLAUDE_QUOTA_PROBE_SECS (default 300; CLAUDE_WEEKLY_QUOTA_PROBE_SECS is an
# accepted alias), CLAUDE_QUOTA_PROBE_FILE (the stamp),
# CLAUDE_WEEKLY_QUOTA_PROBE_COMMAND (test hook: a command that prints
# "u5 r5 u7 r7 us rs label" -- or "u5 r5 u7 r7", or just "u7 r7" -- instead of
# calling the endpoint; resets may be epochs or the endpoint's ISO form).

PROBE_SECS="${CLAUDE_QUOTA_PROBE_SECS:-${CLAUDE_WEEKLY_QUOTA_PROBE_SECS:-300}}"
case "$PROBE_SECS" in ''|*[!0-9]*|0) PROBE_SECS=300 ;; esac
STAMP="${CLAUDE_QUOTA_PROBE_FILE:-$HOME/.claude/quota-probe}"
LOCK="$STAMP.lock"
STATE="$HOME/.claude/hooks/quota-state.sh"
LOG="$HOME/.claude/quota-gate.log"

force=0
[ "${1:-}" = "--force" ] && force=1

iso_to_epoch() {
  # macOS date(1) cannot parse fractional seconds or the colon in +00:00.
  # The fraction is optional: the usage endpoint has sent resets_at both with
  # one ("…T13:30:00.123456+00:00") and without ("…T13:30:00+00:00"), and when
  # the colon survived, every reset parsed to 0 and the bar lost both clocks.
  _iso=$(printf '%s' "$1" | sed -E 's/(\.[0-9]+)?([+-][0-9][0-9]):([0-9][0-9])$/\2\3/')
  # GNU date parses the result as is; it is tried only where `date --version`
  # proves it is GNU, because BSD's `-d` is a DST flag, not a date.
  date -j -f '%Y-%m-%dT%H:%M:%S%z' "$_iso" +%s 2>/dev/null ||
    { date --version >/dev/null 2>&1 && date -d "$_iso" +%s 2>/dev/null; }
}

# Epochs pass through; anything else is tried as ISO; garbage becomes 0, which
# every reader already treats as "reset unknown".
to_epoch() {
  case "$1" in
    ''|-)       echo 0 ;;
    *[!0-9]*)   iso_to_epoch "$1" || echo 0 ;;
    *)          echo "$1" ;;
  esac
}

fetch() {
  if [ -n "${CLAUDE_WEEKLY_QUOTA_PROBE_COMMAND:-}" ]; then
    "$CLAUDE_WEEKLY_QUOTA_PROBE_COMMAND"
    return
  fi
  _credentials=$(security find-generic-password -s 'Claude Code-credentials' -w 2>/dev/null) || return 1
  _token=$(printf '%s' "$_credentials" | jq -er '.claudeAiOauth.accessToken' 2>/dev/null) || return 1
  _body=$(curl -fsS --max-time 15 \
    -H "Authorization: Bearer $_token" \
    -H 'anthropic-beta: oauth-2025-04-20' \
    -H 'User-Agent: claude-code/quota-probe' \
    'https://api.anthropic.com/api/oauth/usage' 2>/dev/null) || return 1
  printf '%s' "$_body" | jq -r '
    ([.limits[]? | select(.group == "weekly" and .scope == null
                          and (.percent | type) == "number")]
      | max_by(.percent)) as $w
    | ([.limits[]? | select(.group == "weekly" and .scope != null
                            and (.percent | type) == "number")]
      | max_by(.percent)) as $s
    | (($s.scope.model.display_name // "") | gsub("[^A-Za-z0-9]"; "")) as $lbl
    | "\(if has("five_hour") and .five_hour == null then "none" else (.five_hour.utilization // "-") end) \(.five_hour.resets_at // "-") \($w.percent // .seven_day.utilization // "-") \($w.resets_at // .seven_day.resets_at // "-") \($s.percent // "-") \($s.resets_at // "-") \(if $lbl == "" then "-" else $lbl end)"' \
    2>/dev/null
}

due() {
  [ "$force" = 1 ] && return 0
  _last=$(sed -n '1p' "$STAMP" 2>/dev/null | cut -d' ' -f1)
  case "$_last" in ''|*[!0-9]*) _last=0 ;; esac
  [ "$((now - _last))" -ge "$PROBE_SECS" ]
}

now=$(date +%s)
due || exit 2
mkdir -p "$(dirname "$STAMP")" 2>/dev/null
if ! mkdir "$LOCK" 2>/dev/null; then
  # A lock older than any request can take (curl gives up at 15s) belongs to a
  # prober that was killed mid-flight; reclaim it rather than never probe again.
  # GNU `stat -c` first: GNU's `stat -f` exits 1 yet still prints a block of
  # filesystem info to stdout, which would land in $_lock_at.
  _lock_at=$(stat -c %Y "$LOCK" 2>/dev/null || stat -f %m "$LOCK" 2>/dev/null)
  case "$_lock_at" in ''|*[!0-9]*) _lock_at=$now ;; esac
  [ "$((now - _lock_at))" -gt 60 ] && rmdir "$LOCK" 2>/dev/null && mkdir "$LOCK" 2>/dev/null || exit 2
fi
trap 'rmdir "$LOCK" 2>/dev/null' EXIT
trap 'exit 130' INT TERM
due || exit 2                     # someone else finished between our check and the lock

printf '%s pending' "$now" > "$STAMP"
# shellcheck disable=SC2046  # word-splitting the four fields is the point
set -- $(fetch 2>/dev/null)
case $# in
  2) u5=-; r5=-; u7=$1; r7=$2; us=-; rs=-; lbl=- ;;
  4) u5=$1; r5=$2; u7=$3; r7=$4; us=-; rs=-; lbl=- ;;
  7) u5=$1; r5=$2; u7=$3; r7=$4; us=$5; rs=$6; lbl=$7 ;;
  *) u5=-; r5=-; u7=-; r7=-; us=-; rs=-; lbl=- ;;
esac
case "$u7" in
  ''|*[!0-9.]*)
    printf '%s failed' "$now" > "$STAMP"
    printf '%s probe-failed\n' "$(date '+%Y-%m-%dT%H:%M:%S')" >> "$LOG"
    exit 1
    ;;
esac
# "none" is not a failed read: the account answered and its plan simply has no
# 5h window (five_hour: null -- the case since 2026-10-31). quota-state.sh
# records that as a fact so the bar drops the cell instead of keeping the last
# 5h reading forever under a grey "?".
case "$u5" in none) ;; ''|*[!0-9.]*) u5=-1 ;; esac
# An account with no scoped cap this week is not an error -- the window is left
# as "-", which quota-state.sh reads as "keep whatever you have" rather than
# "the cap is zero".
case "$us" in ''|*[!0-9.]*) us=- ;; esac
r5=$(to_epoch "$r5")
r7=$(to_epoch "$r7")
rs=$(to_epoch "$rs")
if ! "$STATE" set "$u5" "$r5" "$u7" "$r7" "$us" "$rs" "$lbl" >/dev/null 2>&1; then
  printf '%s failed' "$now" > "$STAMP"
  printf '%s probe-failed (quota-state.sh set)\n' "$(date '+%Y-%m-%dT%H:%M:%S')" >> "$LOG"
  exit 1
fi
printf '%s ok' "$now" > "$STAMP"
printf '%s probe five_hour=%s%% seven_day=%s%% %s=%s%%\n' \
  "$(date '+%Y-%m-%dT%H:%M:%S')" "$u5" "$u7" "$lbl" "$us" >> "$LOG"
exit 0
```

---

## Hook 3 — `~/.claude/hooks/quota-gate.sh`

The gate itself: the script that suspends a terminal when the subscription's
5-hour or weekly window runs out, and releases it when quota comes back. This is
the one that needs an entry in `settings.json` — on `UserPromptSubmit`,
`PreToolUse` and `PostToolUse`, with the long timeout, exactly as in
"Wiring the gate" (§2). Copying it into `~/.claude/hooks/` without that block
installs a script nothing ever calls.

```sh
#!/bin/sh
# Park this terminal when the 5h quota is nearly gone or a weekly quota has
# 1% or less left, but only after the account's live usage endpoint confirms it.
# Every window wakes at the next probe, so a plan change releases parked work.
#
# "A weekly quota" is two of them: the account-wide one and the tightest
# per-model scoped cap (Fable's, see quota-state.sh). They are displayed apart
# -- the bar's weekly cell and its "(F14%)" chip -- but either one hitting the
# floor blocks the requests it governs, so either one parks the terminal. The
# window recorded in the park marker says which, and the bar hangs the 💤 on
# the figure that caused it.
#
# Wired to UserPromptSubmit, PreToolUse and PostToolUse: those are the three
# points immediately before an API request. PostToolUse is the tightest (the
# tool result is already in hand), PreToolUse also avoids kicking off a long
# build right at the boundary, UserPromptSubmit covers a turn that ended in
# plain text.
#
# `rate_limits` in the hook payload and shared state can hold an old plan's
# allowance. Never block an API request based solely on that cache: force a
# probe before each park, then require its fresh result for the limiting window.
# If probing fails, let the request through. The probe's lock bounds concurrent
# requests from multiple hooks.
#
# Env knobs: CLAUDE_QUOTA_MIN_PCT (default 5),
# CLAUDE_WEEKLY_QUOTA_MIN_PCT (default 1), CLAUDE_QUOTA_MAX_SLEEP (604920),
# CLAUDE_QUOTA_PROBE_SECS (default 300; CLAUDE_WEEKLY_QUOTA_PROBE_SECS is an
# accepted alias), CLAUDE_QUOTA_GATE=0 to disable.

INPUT=$(cat)                       # always drain stdin, else the writer gets SIGPIPE

[ "${CLAUDE_QUOTA_GATE:-1}" = "0" ] && exit 0

THRESH="${CLAUDE_QUOTA_MIN_PCT:-5}"
WEEK_THRESH="${CLAUDE_WEEKLY_QUOTA_MIN_PCT:-1}"
MAXSLEEP="${CLAUDE_QUOTA_MAX_SLEEP:-604920}"
PROBE_SECS="${CLAUDE_QUOTA_PROBE_SECS:-${CLAUDE_WEEKLY_QUOTA_PROBE_SECS:-300}}"
LOG="$HOME/.claude/quota-gate.log"
PARKDIR="$HOME/.claude/quota-park"
PROBE_STAMP="${CLAUDE_QUOTA_PROBE_FILE:-$HOME/.claude/quota-probe}"
PROBE="$HOME/.claude/hooks/quota-probe.sh"

case "$PROBE_SECS" in ''|*[!0-9]*|0) PROBE_SECS=300 ;; esac

STALE="${CLAUDE_QUOTA_STALE_SECS:-900}"
JITTER="${CLAUDE_QUOTA_JITTER:-90}"
BUFFER="${CLAUDE_QUOTA_WAKE_BUFFER:-30}"
jitter=0
[ "$JITTER" -gt 0 ] 2>/dev/null && jitter=$(( $$ % JITTER ))
session=$(printf '%s' "$INPUT" | jq -r '.session_id // "unknown"' 2>/dev/null)
[ -n "$session" ] || session=unknown
verified=0

while :; do
  state=$("$HOME/.claude/hooks/quota-state.sh" read 2>/dev/null) || exit 0
  used=$(printf   '%s' "$state" | cut -d' ' -f1)
  resets=$(printf '%s' "$state" | cut -d' ' -f2)
  meas=$(printf   '%s' "$state" | cut -d' ' -f3)
  source=$(printf '%s' "$state" | cut -d' ' -f4)
  state7=$("$HOME/.claude/hooks/quota-state.sh" read7 2>/dev/null)
  used7=$(printf   '%s' "$state7" | cut -d' ' -f1)
  resets7=$(printf '%s' "$state7" | cut -d' ' -f2)
  meas7=$(printf '%s' "$state7" | cut -d' ' -f3)
  source7=$(printf '%s' "$state7" | cut -d' ' -f4)
  stateS=$("$HOME/.claude/hooks/quota-state.sh" reads 2>/dev/null)
  usedS=$(printf   '%s' "$stateS" | cut -d' ' -f1)
  resetsS=$(printf '%s' "$stateS" | cut -d' ' -f2)
  measS=$(printf   '%s' "$stateS" | cut -d' ' -f3)
  now=$(date +%s)

  # Preserve the existing 5h decision exactly: park only on confirmed data.
  go=0
  case "$used" in
    ''|-1|*[!0-9.]*) ;;
    *)
      case "$meas" in
        ''|*[!0-9]*|0) ;;
        *)
          if [ "$((now - meas))" -le "$STALE" ]; then
            go=$(awk -v u="$used" -v t="$THRESH" -v r="$resets" -v n="$now" \
              'BEGIN{ print ((100 - u) < t && r > n) ? 1 : 0 }')
          fi
          ;;
      esac
      ;;
  esac

  go7=0
  case "$used7" in
    ''|-1|*[!0-9.]*) ;;
    *)
      go7=$(awk -v u="$used7" -v t="$WEEK_THRESH" -v r="$resets7" -v n="$now" \
        'BEGIN{ print ((100 - u) <= t && r > n) ? 1 : 0 }')
      ;;
  esac

  # The scoped cap is probe-only -- nothing else can write it -- so there is no
  # `source` to check here, only that the reading is not left over from a window
  # that has already reset.
  goS=0
  case "$usedS" in
    ''|-1|*[!0-9.]*) ;;
    *)
      goS=$(awk -v u="$usedS" -v t="$WEEK_THRESH" -v r="$resetsS" -v n="$now" \
        'BEGIN{ print ((100 - u) <= t && r > n) ? 1 : 0 }')
      ;;
  esac

  [ "$go" = 1 ] || [ "$go7" = 1 ] || [ "$goS" = 1 ] || exit 0

  if [ "$verified" = 0 ]; then
    # A failed or concurrent probe is not proof of exhaustion. Let Claude make
    # its own request instead of parking it on uncertain data.
    "$PROBE" --force >/dev/null 2>&1 || exit 0
    verified=1
    continue
  fi
  verified=0
  # A concurrent status-line write could replace the probe before this read.
  # Require the chosen window itself to still carry the account measurement.
  if [ "$go" = 1 ]; then
    [ "$source" = probe ] && [ "$((now - meas))" -le 30 ] || exit 0
  fi
  if [ "$go7" = 1 ]; then
    [ "$source7" = probe ] && [ "$((now - meas7))" -le 30 ] || exit 0
  fi
  if [ "$goS" = 1 ]; then
    [ "$((now - measS))" -le 30 ] 2>/dev/null || exit 0
  fi

  probe_last=$(sed -n '1p' "$PROBE_STAMP" 2>/dev/null | cut -d' ' -f1)
  case "$probe_last" in ''|*[!0-9]*) probe_last=$now ;; esac
  wake=$((probe_last + PROBE_SECS + jitter))
  if [ "$go7" = 1 ]; then
    window=seven_day
    used=$used7
    reset_wake=$((resets7 + BUFFER + jitter))
  elif [ "$goS" = 1 ]; then
    window=weekly_scoped
    used=$usedS
    reset_wake=$((resetsS + BUFFER + jitter))
  else
    window=five_hour
    reset_wake=$((resets + BUFFER + jitter))
  fi
  [ "$reset_wake" -lt "$wake" ] && wake=$reset_wake

  secs=$((wake - now))
  [ "$secs" -le 0 ] && continue
  stamp=$(date -r "$wake" '+%H:%M' 2>/dev/null || date -d "@$wake" '+%H:%M' 2>/dev/null)

  if [ "$secs" -gt "$MAXSLEEP" ]; then
    printf '%s park-declined session=%s window=%s used=%s reset_in=%ss exceeds max=%ss\n' \
      "$(date '+%Y-%m-%dT%H:%M:%S')" "$session" "$window" "$used" "$secs" "$MAXSLEEP" >> "$LOG"
    exit 0
  fi

  mkdir -p "$PARKDIR"
  printf '%s %s' "$wake" "$window" > "$PARKDIR/$session"
  trap 'rm -f "$PARKDIR/$session"' EXIT
  trap 'exit 130' INT TERM

  printf '%s park session=%s window=%s used=%s%% sleeping=%ss until=%s\n' \
    "$(date '+%Y-%m-%dT%H:%M:%S')" "$session" "$window" "$used" "$secs" "$stamp" >> "$LOG"
  sleep "$secs"
  printf '%s wake session=%s window=%s\n' \
    "$(date '+%Y-%m-%dT%H:%M:%S')" "$session" "$window" >> "$LOG"
done
```

---

*Maintained by Victor. The live script is `~/.claude/statusline-command.sh`,
which is a symlink to the copy in this repo — they cannot drift. The three quota
hooks are plain copies and can, which is why `./check-sync.sh` now compares all
four against the blocks above. This file documents them **and embeds a verbatim
copy of each**, so the whole thing ships with the repo. Keep them in lockstep — a
behaviour change must update the script, this documentation, and the embedded
copy in the same change (see the rule in the script header).*

---

## Hook 4 — `~/.claude/hooks/week-spend.py`

The once-a-day counter behind [§4.1](#41-weeks-spend-at-api-prices--18406d):
prices every assistant message of the current weekly window, up to local
midnight, at API list rates, and writes the one line the bar reads. Kicked by
the status line, in the background, whenever that line's key is stale; needs
no `hooks` entry of its own.

```python
#!/usr/bin/env python3
# What this week's Claude Code usage would have cost at API prices -- the
# "$1840/6d" at the far end of the status line.
#
# The subscription hides the money: the weekly cell says how much of the
# ALLOWANCE is gone, never what that allowance is worth. This adds up every
# assistant message in ~/.claude/projects/**/*.jsonl (subagent transcripts
# included) at the per-MTok rates of the model that answered it, so the bar can
# say what the week has burned in the only unit that compares across plans,
# models and people.
#
# THE FIGURE STOPS AT LOCAL MIDNIGHT. It covers the weekly window from its start
# up to the end of YESTERDAY, never today. That makes it a once-a-day job: the
# scan reads every transcript touched this week (hundreds of MB), which is fine
# once a day in the background and absurd on every render of every terminal. A
# number that moves once a day also matches what it is for -- a rate to compare
# against the week's pace, not a meter to watch.
#
# Cached in ~/.claude/week-spend as one line:
#   "<window_start> <date> <usd> <days>"
# keyed by the window start AND today's local date: either changing (a new day,
# or the window turning over) makes the status line kick a recount; otherwise it
# reads the line and does no work at all. <days> is the span the dollars cover,
# window start -> midnight, in days rounded to one decimal.
#
#   week-spend.py <weekly_resets_at_epoch>   recount if the cache is stale
#   week-spend.py <epoch> --force            recount regardless
#   week-spend.py <epoch> --today            recount TODAY (midnight -> now)
#                                            into ~/.claude/week-spend.today
#
# Today has its own live figure since 9 Nov 2026: a window that opened Sunday
# 23:00 held one closed hour on Monday, the closed-days cell hid itself, and
# the bar said nothing about money at all on the day that mattered. The live
# part scans only what was touched since midnight, so it is cheap enough to
# redo every few minutes.
#
# Env: CLAUDE_WEEK_SPEND_FILE (the cache), CLAUDE_PROJECTS_DIR (the transcripts).
#
# Prices are the API list prices, $/MTok of base input, matched on the model ID
# in the same order as the status line's own table (x.5 before x, because
# "opus-5" is a prefix of "opus-5-5"). Output is 5x input, cache writes 1.25x
# (5m) / 2x (1h), cache reads the model's read multiplier. From the pricing
# page, 2026-09-30; Fable 5.2 ($8, reads $0.20), Sonnet 5.5 (reads $0.10) and
# Haiku 5.5 ($0.10) added 2026-12-07 -- before that 5.2 fell through to the
# generic Fable row and every Fable 5.2 dollar was counted ~25% high.
import datetime
import json
import os
import pathlib
import sys
import time

RATES = [  # (substring of the model id, input $/MTok, cache-read multiplier)
    ("fable-5-2", 8, 0.025), ("mythos-5-2", 8, 0.025),
    ("fable-5-1", 10, 0.025), ("mythos-5-1", 10, 0.025),
    ("fable", 10, 0.1), ("mythos", 10, 0.1),
    ("opus-5-5", 4, 0.05),
    ("opus-4-1", 15, 0.1), ("opus-4-0", 15, 0.1), ("opus-4-2025", 15, 0.1),
    ("opus", 5, 0.1),
    ("sonnet-5-5", 2, 0.05), ("sonnet-5", 2, 0.1), ("sonnet", 3, 0.1),
    ("haiku-5-5", 0.1, 0.1), ("haiku-3", 0.8, 0.1), ("haiku", 1, 0.1),
]
WEB_SEARCH_USD = 0.01  # $10 per 1000 searches


def rate(model):
    for key, inp, rd in RATES:
        if key in model:
            return inp, rd
    return 5, 0.1


def cost(model, u):
    inp, rd = rate(model)
    cc = u.get("cache_creation") or {}
    w5 = cc.get("ephemeral_5m_input_tokens")
    w1 = cc.get("ephemeral_1h_input_tokens")
    if w5 is None and w1 is None:  # older transcripts: no TTL split, assume 5m
        w5, w1 = u.get("cache_creation_input_tokens") or 0, 0
    tok = ((u.get("input_tokens") or 0) * inp
           + (w5 or 0) * inp * 1.25 + (w1 or 0) * inp * 2
           + (u.get("cache_read_input_tokens") or 0) * inp * rd
           + (u.get("output_tokens") or 0) * inp * 5)
    web = ((u.get("server_tool_use") or {}).get("web_search_requests") or 0) * WEB_SEARCH_USD
    return tok / 1e6 + web


def iso(epoch):
    return datetime.datetime.fromtimestamp(epoch, datetime.timezone.utc).strftime("%Y-%m-%dT%H:%M:%S")


def scan(root, start, end):
    """Dollars of every assistant message stamped in [start, end) epochs."""
    if end <= start:
        return 0.0
    lo, hi = iso(start), iso(end)
    usd, seen = 0.0, set()
    for f in root.rglob("*.jsonl"):
        try:
            if f.stat().st_mtime < start:
                continue
            fh = f.open(encoding="utf-8", errors="replace")
        except OSError:
            continue
        with fh:
            for line in fh:
                # Cheap filters first: almost every line is a user
                # message, a tool result or an attachment.
                if '"usage"' not in line or '"assistant"' not in line:
                    continue
                try:
                    d = json.loads(line)
                except ValueError:
                    continue
                ts = d.get("timestamp") or ""
                if not (lo <= ts[:19] < hi):
                    continue
                m = d.get("message") or {}
                model = m.get("model") or ""
                u = m.get("usage")
                if not u or model == "<synthetic>":
                    continue
                # Each content block of one response is its own line,
                # carrying the same message id and the same usage.
                mid = m.get("id") or d.get("requestId")
                if mid in seen:
                    continue
                seen.add(mid)
                usd += cost(model, u)
    return usd


def write(out, text):
    tmp = out.with_name(out.name + f".tmp.{os.getpid()}")
    tmp.write_text(text)
    tmp.replace(out)


def main():
    if len(sys.argv) < 2 or not sys.argv[1].isdigit():
        sys.exit("usage: week-spend.py <weekly_resets_at_epoch> [--today] [--force]")
    reset = int(sys.argv[1])
    start = reset - 604800
    out = pathlib.Path(os.environ.get("CLAUDE_WEEK_SPEND_FILE", pathlib.Path.home() / ".claude/week-spend"))
    root = pathlib.Path(os.environ.get("CLAUDE_PROJECTS_DIR", pathlib.Path.home() / ".claude/projects"))
    today = datetime.date.today()
    key = f"{start} {today.isoformat()}"
    live = "--today" in sys.argv
    if live:
        # TODAY is a second, live cache next to the daily one: only the
        # transcripts touched since midnight, so a recount is a few seconds,
        # and the bar re-kicks it every few minutes. Line:
        #   "<window_start> <date> <usd> <written_at_epoch>"
        out = out.with_name(out.name + ".today")
    if "--force" not in sys.argv:
        try:
            if out.read_text().startswith(key + " ") and not live:
                return
        except OSError:
            pass
    # One recount at a time: every terminal notices the new day on the same
    # render, and they must not all scan the same hundreds of MB at once. A lock
    # older than 10 minutes is a crashed run, not a running one.
    lock = pathlib.Path(str(out) + ".lock")
    try:
        lock.mkdir()
    except FileExistsError:
        if time.time() - lock.stat().st_mtime < 600:
            return
    try:
        midnight = int(time.mktime(today.timetuple()))
        if live:
            now = int(time.time())
            usd = scan(root, max(midnight, start), now + 60)
            write(out, f"{key} {usd:.2f} {now}\n")
        else:
            usd = scan(root, start, midnight)
            days = round((max(midnight, start) - start) / 86400, 1)
            write(out, f"{key} {usd:.2f} {days}\n")
    finally:
        try:
            lock.rmdir()
        except OSError:
            pass


if __name__ == "__main__":
    main()
```
