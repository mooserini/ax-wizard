<div align="center">

# ax-wizard

### The reply to the bitter blue pill.

**macOS 27.3 put a permanent informant in your menu bar. ax-wizard shows it the door.**

![macOS](https://img.shields.io/badge/macOS-27.3%20beta%203-tested-blue)
![shell](https://img.shields.io/badge/shell-zsh-green)
![license](https://img.shields.io/badge/license-MIT-yellow)
![SIP](https://img.shields.io/badge/SIP-untouched-brightgreen)
![admin](https://img.shields.io/badge/admin-not%20required-brightgreen)
![permissions](https://img.shields.io/badge/your%20permissions-untouched-brightgreen)

</div>

---

Apple's macOS 27.3 added a **transparency indicator** — a blue pill, with a
white status item behind it — that appears whenever an app uses the
**System & App Protection Override** permission. It is on purpose. It is also
permanent, it takes menu bar space, and **Apple offers no setting to turn it
off.**

If you run automation, window managers, remote-access tools, or AI agents —
the exact people this permission exists for — the pill never leaves. It's a
counter of your own choices, reported back to you, forever, whether you asked
to be reported to or not.

**ax-wizard is the complete fix.** Not two loose Terminal commands from a
blog post — the whole job, end to end, in one tool:

| | Pasting commands from an article | The beta-2 feature flag | **ax-wizard** |
|---|:---:|:---:|:---:|
| Works on 27.3 beta 3 | ✅ | ❌ *(Apple killed it)* | ✅ |
| Hides the blue pill | ✅ | — | ✅ |
| Hides the white fallback icon | ✅ | — | ✅ |
| Cleans up the dead beta-2 flag | ❌ | — | ✅ |
| One-command restore | ❌ *(hunt the article again)* | ❌ | ✅ |
| Check current state (`--status`) | ❌ | ❌ | ✅ |
| Interactive, stepped, abort at any point | ❌ | ❌ | ✅ |
| Needs admin / sudo for the main fix | ❌ | ✅ | ❌ |
| Touches SIP or your app permissions | ❌ | ❌ | ❌ |

<img width="963" height="371" alt="Screenshot 2026-12-03 at 7 02 16 AM" src="https://github.com/user-attachments/assets/8c7266cd-5f19-46c7-8972-9f3eec98b649" />

## Install

```zsh
curl -fsSL "https://raw.githubusercontent.com/mooserini/ax-wizard/main/install-ax-wizard.zsh" | zsh && source ~/.zshrc
```

Or clone this repo and run `./install-ax-wizard.zsh` yourself.
It's a plain zsh script. **Read it before you run it** — that's the point of
it being a script.

The installer puts `ax-wizard` in `~/.local/bin`, adds it to your PATH, and
wires up full tab-completion.

## Use

```zsh
ax-wizard              # the wizard: stepped apply, abort at any point
ax-wizard --hide       # apply, non-interactive
ax-wizard --status     # show the current configuration, change nothing
ax-wizard --cleanup    # also remove the legacy beta-2 flag (sudo)
ax-wizard --restore    # put Apple's defaults back, exactly
```

Changes take effect after a restart.

## What it actually does

The indicator is presented by a named system agent —
`AXVisualSupportAgent` — as a Live Activity with a menu bar fallback.
ax-wizard speaks to that agent in its own language:

1. Sets the agent's Live Activity authorization record
   (`com.apple.liveactivitiesd` → `AppAuthorizationRecords`) to `0`.
2. Sets the agent's menu bar status item (`NSStatusItem VisibleCC Item-0`)
   to hidden in its own defaults domain.
3. Optionally removes the legacy `AX_TRANSPARENCY_INDICATOR` feature flag
   left over from the beta-2 workaround.

That's all. User-level preferences, written with the system's own
`defaults` tool. **No SIP changes. No patching. No revoked permissions** —
every grant you made stays made and keeps working. You just stop being
narrated at. Review your grants any time in
**System Settings → Privacy & Security → System & App Protection Override**.

## The story

Beta 3 landed on the author's machine uninvited — self-installed during
dinner — and the pill survived everything: the old feature flag, a clean
reboot, and a long night of process-table archaeology that ended with the
pill declared "tolerated permanently."

It wasn't. The pill had a name and an address the whole time. ax-wizard is
what came back for it.

## FAQ

**Is this safe?**
It writes two user-level preferences and ships a restore that reverses them
exactly. The riskiest thing it does is delete a flag *you* wrote, and only
when you ask it to.

**Does it weaken my security?**
It hides a *notification*. Your permissions, grants, and SIP are untouched.
If you rely on the pill to notice new grants, don't use this — and review
the Override pane in System Settings regularly either way.

**Will Apple break it?**
Possibly, in some future build — these are undocumented preferences, and
Apple has already moved this mechanism once between betas. That's the
difference between a blog post and a maintained tool: when the mechanism
moves, the wizard moves. (`ax-wizard --push` even re-publishes its own
installer.)

**Couldn't I just paste the two commands?**
You could — they circulated widely from December 1, 2026 (see the 9to5Mac
and MacObserver write-ups), and this project claims no ownership of them.
What it claims is the whole job: cleanup, restore, status, completion, and
an installer that stays current. Nobody should have to re-derive this from
an article at 2 a.m. We already did that part.

## License

MIT — see `LICENSE`.

---

<div align="center">

*Built after as much work as this took, so nobody else has to.*

</div>
