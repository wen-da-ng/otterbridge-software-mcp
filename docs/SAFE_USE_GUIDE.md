# Safe use guide

How to let Claude work in a live business app (an ERP client, an engineering tool, an in-house system) without
it changing something you did not want changed.

## The honest risk picture

Claude acts with **your** rights in the app. Whatever you could do by clicking, it can do by clicking. The server
stops the obvious risks (it asks before Save, Delete, Post, Submit, Approve, Print and the like, and before "Yes"
to "Delete this record?"), but it cannot know your app's own meaning of every button. A button called "Process" or
"Release" may be harmless in one app and irreversible in another.

## Recommended path

**1. Start read-only.** Set *Approval for risky actions* to `deny`. Claude can look up records, read grids into
tables, compare screens and explain errors, but every risky action is refused without asking. Most of the value is
here anyway. For a live business app, also switch on *Read-only means no clicks at all* (settings, Stricter safety):
then read-only refuses every click and key, not only the risky ones.

**2. Hand over one app at a time.** Leave *Act only in apps I hand over* on. Claude can read any window, but acts
only in an app you clicked when it asked (`pick_window`) or one it started for you.

**3. Make the rest of your apps read-only or off limits.** App rules, e.g.
`banking.exe=block; outlook.exe=read; *=ask`: `ask` makes every action in those apps need your OK, even in Full
Auto. A rule can also name a publisher, for all their programs: `publisher:Contoso Ltd=read` (it matches only
programs with a valid signature of theirs).

**4. Tell it the words your app uses for "commit".** In a policy file
(`%LOCALAPPDATA%\OtterBridge\software-mcp\policy.json`), `risky_words` adds them to the approval list and
`never_click` names buttons it must never press:

```json
{ "risky_words": ["release", "finalise"], "never_click": ["Purge", "#btnCloseMonth"] }
```

**5. Use a test company or a test database first** for anything that writes, and keep approval on `ask` there.

**6. Apps that run as administrator** (driver tools, configurators) bring a Windows prompt (UAC) once per
session, for OtterBridge's admin helper: say Yes only when you want Claude in such an app. Claude asks every
time before it starts one as administrator, even in Full Auto.

**7. Replay what works.** Once a task is right, record it (`record_flow`) or save its steps (`run_script`): replays
are the same steps every time, and still ask before anything risky.

## When it says no

A refusal ("needs approval", "read-only", "not handed over", "blocked by your app rules") is the server doing its
job. Claude is told to stop and ask you, never to look for another way. If it ever does try another way, stop it
and [open an issue](https://github.com/wen-da-ng/otterbridge-software-mcp/issues).

## What it never does

- Type passwords (log in yourself; recorded flows never keep a password).
- Move your mouse or type on your keyboard (unless you switch real input on).
- Listen in secret. `listen` records an app's sound only while a banner with a red microphone shows (an app you
  did not hand over asks you every time), never the microphone, and never an app that started other programs
  (Windows would record those too). In a call app a recording holds what the other people say too.
- Send anything off this PC.
