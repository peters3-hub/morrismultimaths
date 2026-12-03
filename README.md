# MMM — Morris Multi Maths

Voice-driven times tables practice with medal levels, timed mastery tests, and a
teacher dashboard. Runs two ways:

- **On its own** — open `index.html` in a browser. Everything works, but accounts
  live in that one browser.
- **As a class server** — run `node server.js` on a laptop. Every device on the
  wifi signs in against the same accounts, and the teacher dashboard updates live.

The only personal detail stored about anyone is a **first name**.

---

## Putting it on the web

**[DEPLOY.md](DEPLOY.md)** walks through publishing the standalone version on
GitHub Pages with your own domain, assuming no prior GitHub knowledge, and what
changes when you move to the class server.

In short: GitHub Pages can serve `index.html`, which gives a working practice
site where each browser keeps its own medals. It cannot run `server.js`, so
shared accounts and the teacher dashboard need a host that runs Node.

---

## Quick start (class server)

You need [Node.js](https://nodejs.org) 18 or newer. There is nothing to install
beyond that — the server has no dependencies.

```bash
./make-cert.sh          # Windows: powershell -ExecutionPolicy Bypass -File make-cert.ps1
node server.js
```

The server prints something like:

```
  On this computer:   https://localhost:8443
  For the class:      https://192.168.1.24:8443
  Curfew:             closed 8:00 pm to 7:00 am, Australia/Sydney (teachers exempt)
  Right now:          open
```

Give students the second address. Open it yourself first to create the
administrator account.

Stop the server with `Ctrl+C`. Progress is saved continuously to `data.json`.

### Options

| Command | What it does |
|---|---|
| `node server.js` | HTTPS on port 8443 (HTTP if no certificate exists) |
| `node server.js --port 9000` | different port |
| `node server.js --http` | plain HTTP — **microphones will not work** except on localhost |
| `node server.js --data /path/class.json` | store accounts somewhere else |

### On a managed host

Set `PORT` (Render, Railway and Fly all do this themselves) and the server
binds it, serves plain HTTP and leaves HTTPS to the platform in front — so the
certificate scripts and the whole "ask IT to install `ca.crt`" job are not
needed there. `DATA_FILE` does the same job as `--data`.

There is nothing to build: no dependencies, no bundler. Where a host demands a
build command, `echo "nothing to build"` is the honest one. The accounts file
must sit on a mounted disk, and the server prints a warning at startup if it
does not — the default path is wiped on the next deploy, taking the school
with it.

---

## The overnight curfew

The site closes to students between **8:00 pm and 7:00 am**, and this is on by
default. Everything is adjustable under **Policy & data**: the hours, whether
teachers are exempt, and whether a test already running is allowed to finish.

Practice stops dead at closing time. **A mastery test already running gets five
more minutes** — enough to finish — and if the clock beats them, the test ends
and the day's attempt is *not* used up, so nothing is lost. Both the grace and
its length are adjustable.

**Where it is enforced decides whether it works.**

| Running as | What enforces it | Can a child get around it? |
|---|---|---|
| Class server | The server's own clock | **No.** Changing the time on an iPad does nothing — the server refuses the sign-in, and it closes student sessions still open at 8pm. |
| Standalone file / hosted page | The device's clock | **Yes.** There is no server to ask, so it reads the device. A useful fence, not a lock. |

**The clock is Sydney's, everywhere, and it is not a setting.** A child opening
the site in London, Dubai or Los Angeles is shut out at 8pm Sydney time, whatever
their own clock says and whether it is day or night where they are. The zone is
stored as a name rather than a fixed offset, so 8pm stays 8pm on the wall clock
when daylight saving starts and ends — pinning it to AEST would make the curfew
begin at 9pm every summer.

If the browser or server has no timezone database at all, the app falls back to
Sydney's published daylight-saving rules rather than giving up. A curfew that
fails open is not a curfew.

What a student sees after 8pm is a "closed for the night" screen telling them
when it opens again and that their streak and medals are safe. Teachers can still
sign in — there's a button on that screen for it.

---

## Why the certificate is not optional

Browsers only allow microphone access on a **secure origin**. `https://` and
`http://localhost` count. **`http://192.168.1.24` does not** — the microphone is
blocked outright, no prompt, no error the student can act on.

So a plain HTTP server on a LAN IP gives every student the keypad and nothing
else. That is the single most common reason this kind of app "doesn't work on the
other computers".

`make-cert.sh` creates two things:

- **`certs/ca.crt`** — a small certificate authority for your school. **This is
  the file to give IT.** They install it as a trusted root on student devices
  (Intune, Jamf, Group Policy, or by hand). Once installed, students see no
  warnings at all.
- **`certs/server.crt`** and **`certs/server.key`** — the server's own
  certificate, signed by that authority. The server picks these up
  automatically. Never share `server.key`.

Because the server certificate is *signed by* the CA, you can re-run
`make-cert.sh` whenever the laptop's IP changes and restart the server —
students need nothing reinstalled.

**Until IT installs `ca.crt`,** students will see a "Your connection is not
private" warning. They can click **Advanced → Proceed** once per device and voice
will work, but the warning teaches exactly the wrong habit, so it is worth
getting the certificate pushed properly.

### What to send IT

> Please install the attached `ca.crt` as a **trusted root certificate authority**
> on student devices in Years 3–5. It is a locally generated CA used by a
> classroom maths app (Morris Multi Maths) served from a staff laptop over HTTPS
> on the school network. It signs one certificate, for that laptop only, and is
> required because browsers block microphone access on non-HTTPS origins.

---

## Browser support

Voice recognition uses the Web Speech API, which is **not** supported everywhere.
Global support sits around 88%, and one common browser reports support it does
not actually deliver.

| Browser | Voice practice | Notes |
|---|---|---|
| **Chrome** (desktop) | ✅ Works | The reference implementation. Best choice. |
| **Chrome** (Android) | ✅ Works | |
| **Safari** (macOS 14.1+) | ✅ Works | |
| **Safari** (iOS/iPadOS 14.5+) | ✅ Works | **Siri must be enabled** in Settings — Apple's recognition is Siri's engine, and managed school iPads often have it off. |
| **Samsung Internet** | ✅ Works | |
| **Edge** | ❌ **Do not use** | Exposes `webkitSpeechRecognition`, starts listening, and never returns a result. No error is thrown, so it just appears frozen. |
| **Firefox** | ❌ No support | Never shipped; disabled by default since version 22. |
| **Opera** | ❌ No support | |

The app detects all of these. Edge, Firefox and Opera get a banner naming the
problem and the keypad opens automatically.

**Recommendation: standardise the class on Chrome, or Safari on iPads.**

---

## The microphone

Most of the work in this app is not the maths. It is getting a browser's speech
engine to behave the same way twice, and none of what follows is theoretical —
every item is something that happened on a real device.

### The order of the first question

A student should never have to press anything to answer. The first question
follows a fixed order, and it is the order a person would use:

1. The page loads and the question appears on screen.
2. The browser asks for the microphone. **Nothing else happens until that is
   answered** — not the question being read out, not listening.
3. The question is read aloud.
4. The microphone opens and listens for the answer.

Reading the question over the top of the browser's permission prompt means the
student misses the question and then answers into a microphone that is not open
yet, and Chrome reports nothing at all while its prompt is up — no audio, no
error. So the app asks for the microphone *in the tap that opens it*, holds the
question until that is settled, and will not tear down a recognition session
that has never had the microphone open. Identical on Safari and Chrome.

If the microphone is **refused**, the question is still read, the clock still
runs in a test, and the keypad opens with a line saying why. If there simply
*is* no microphone — a desktop with none fitted, or one already in use — that is
treated as a different thing from a refusal, and recognition is still given its
chance to work.

### The swallowed first utterance

Both engines drop the first utterance of a page, and **cancelling an idle speech
queue is a known way to wedge Chrome's synthesiser**. Between them, the first
question was never read aloud while every question after it was fine — which is
why touching "New question" appeared to fix it.

So the queue is only cleared when there is something in it, and an utterance
that is swallowed anyway — nothing speaking, nothing pending — is said once
more before the app gives up on it. A wedged voice can hold a question for a few
seconds at most, never the twenty it used to, so a stuck synthesiser cannot hold
a test clock hostage.

### Picking the microphone back up

A speech engine drops sessions. It gives up on silence with `no-speech`, it
loses the network, it hands back a session that heard sound and understood none.
Over thirty questions that happens repeatedly, and it used to end voice for the
rest of the run — partly by exhausting a retry budget, and partly by tripping
the "this browser cannot do speech recognition" warning, which a child thinking
or mumbling looks exactly like.

There is now **one recovery path, shared by mixed practice, one-table practice
and the mastery test**: if the microphone stops while the student still owes an
answer, it is picked straight back up, quietly, up to four times per question,
and the budget resets with every question. A browser that has already understood
one answer is never written off, and the warning clears if an answer arrives
after it.

Two more browser habits that made voice feel broken:

- **Chrome waits for silence before calling an answer final.** To a child that
  is being ignored. Once a spoken answer parses as a number and nothing changes
  for 700ms, the app takes it.
- The app says *"Listening — say your answer"* the moment the microphone is
  actually open, because anything said before that point is not recorded, and an
  answer that has to be repeated feels like a broken app.

### iPhones and iPads

Apple releases the microphone lazily. Start a new recognition the instant the
previous one ends — or the instant the spoken question ends — and iOS hands back
a session that never opens the microphone and never reports a thing. The first
answer is heard and every answer after it is ignored.

So access to the engine is serialised: nothing starts listening until the audio
session has had time to unwind (450ms on Apple devices, 80ms elsewhere), a
session that fails to open the microphone is retried with a longer gap, and if
that fails too the student is asked to tap the microphone for each question — a
tap is user activation, which iOS always honours. That last fallback latches
only on Apple devices; on a laptop a dead session is a hiccup, not a rule.

Separately, Apple's recognition **is** Siri's engine, so Siri has to be enabled
in Settings for the microphone to exist at all. Managed school iPads routinely
have it off. The app says so rather than shrugging.

### Tests

| Suite | What it holds down |
|---|---|
| `sequence.mjs` | The order. Stubs the prompt, the voice and the recogniser, records everything the app asks them to do in one list, and requires it to read `ask-mic, allow, read-question, listen` — under a Safari user agent and a Chrome one. Also the swallowed utterance, the refused microphone and the missing microphone. |
| `longrun.mjs` | Endurance. Runs a full thirty-question mastery test, and a stretch of each practice mode, against an engine rigged to fail three different ways on a schedule. Every question must still be answered by voice and the browser must never be written off. |
| `diag.mjs` | The Voice check panel: that the record is true, complete, ordered, capped, and reachable through the Copy button. |
| `hosted.mjs` | Behaving on a managed host: binding the port the platform gives it, writing the accounts to the mounted disk, warning when they are going somewhere that will be wiped, and leaving a laptop's own flags alone. |
| `oneclass.mjs` | One teacher and a class: setup with a single year level, a whole class added in one go with a different PIN each, a child's work reaching the teacher's class list and surviving a reload — in the browser and against the server. |

### Voice check, and knowing which build is running

**Settings → Voice check** shows what this browser has actually done with the
microphone: every permission request, utterance, listening session, error,
recovery and answer, timestamped from when the page opened. **Copy** puts the
whole thing on the clipboard as text, with the build, the browser, whether the
page is secure, whether recognition exists and whether a word has ever been
understood. If voice misbehaves, that report is worth more than any
description of the symptoms.

The build date also sits in the footer of the first screen. That is not
decoration: three rounds of microphone fixes were reported against a site that
was still serving the old `index.html`, and nothing on screen could say so.
**Check the footer before reporting a fault** — if it does not show the build
you were sent, the fix is not on that site yet.

Two more things worth knowing:

- In Chrome, recognition is **not on-device** — audio goes to a Google speech
  service. The laptop and the student devices need internet access for voice to
  work, even though the app itself is served locally. The keypad works offline.
- Each device asks for microphone permission once, per site. On a fresh device
  the student must click **Allow**.

---

## How the rules work

**Levels.** Bronze (×2 ×5 ×10) → Silver (×3 ×4) → Gold (×6 ×8) → Platinum
(×7 ×9) → Diamond (×11 ×12).

**Mixed practice.** Untimed, unlimited, no clock. Questions are randomised from
the current level, with about 30% drawn from levels already mastered, so earlier
tables stay fluent. Nothing about response speed is recorded.

**One table.** Drill a single table — pick any of ×1 to ×12 and work through the
twelve facts, shuffled or in order from 1 to 12. A strip along the top shows
which ones you've had right and wrong, and a summary appears at the end of each
full pass. Untimed, and it counts towards both your practice record and test
readiness, so a student can grind the ×7s they keep missing and still make
progress towards the medal.

**Mastery test.** 30 questions, **8 seconds each**, every one must be right.
Running out of time counts as wrong. Five perfect tests in a row earns the medal
and unlocks the next level; one mistake resets the run to zero.

**PIN rotation.** Students and teachers are asked for a new PIN every **90 days**.
On the first sign-in after that, the right PIN still gets them in, but the only
thing they can do is set a new one — on the class server the token issued at that
point can reach nothing else. The last three PINs are remembered, so a forced
change cannot just be a toggle between two favourites. A teacher resetting a
student's PIN restarts that student's 90 days. Set the period to 0 under
**Policy & data** to switch it off.

> Worth knowing: forced rotation is no longer considered good practice for
> passwords — people respond with small predictable changes (1234 → 1235), which
> is weaker than one good PIN left alone. At 90 days the friction is mild and it
> satisfies most school policies; the field accepts any number, and 0 switches it
> off.

**One test per 24 hours.** *Starting* a test uses the attempt, whether or not it
is finished — the student is warned before they begin. The lock is enforced by
the server, so clearing browser data does not reset it. Teachers can change the
period, or set it to 0 for unlimited tests, under **Policy & data**.

**Test suggestion.** The app watches practice and only suggests a test when five
signals are met: enough questions since the last test, 80% fact coverage, 90%
accuracy, a sharp last 15 answers, and no shaky facts left. Students can still
start a test early.

**Practice licence.** Counts distinct practice days in a rolling 183-day window
against a 60-day target, and flags accounts due for review on the dashboard.
Both numbers are configurable.

---

## Accounts

- **One to ten teacher accounts.** Each has its own first name and PIN, and
  access to the year levels an administrator gives them. The first account
  created is the administrator and manages the others.
- **One to three year levels, 40 student accounts in each**, up to 120 in all.
  One teacher with a single class of 35 is a perfectly ordinary setup: fill in
  one year level at setup and leave the other two boxes empty. The ten and the
  120 are ceilings, not requirements.
- Students sign in by tapping their **first name** in their year level and
  entering a **PIN**. First names must be unique within a year level; if you have
  two Avas, call one "Ava B".

**Adding a class.** Students → **Add several…** takes a pasted list of names,
one per line, and gives **each child a different four-digit PIN**, avoiding the
ones a child would guess first. The list of name and PIN is shown once, with
Copy and Print buttons — once saved the PINs are hashed and cannot be shown
again, though a teacher can reset any of them from the Students tab.

PINs are hashed (scrypt on the server, SHA-256 in standalone mode) and are never
sent to any browser. That said, treat this as a **classroom convenience, not real
security**: anyone with the `data.json` file or physical access to the laptop can
reset a PIN.

---

## Backups

`data.json` is the whole school. Copy it anywhere to back up; drop it back in
place to restore. Written atomically, so it is never left half-finished.

**Policy & data → Export everything** downloads the same thing from the browser,
and **Class results (CSV)** exports a spreadsheet of the current dashboard.

---

## Troubleshooting

**"Not secure" warning on student devices.** Expected until IT installs
`ca.crt`. Click Advanced → Proceed to test in the meantime.

**Microphone does nothing, no error.** Almost certainly Edge. Switch to Chrome.

**The first question is not read aloud.** Fixed — but if it ever returns, it is
the browser swallowing the first utterance of the page. Pressing "New question"
is the workaround.

**Voice stops partway through a test.** Also fixed. The app now picks the
microphone back up after a dropped session rather than giving up, in every mode.

**The site says it's closed when it shouldn't be.** It runs on Sydney time, which
is the point — check the closing hours under Policy & data. The server prints its
curfew state on startup.

**A student is stuck on "time for a new PIN".** They must set one they haven't
used recently. If they can't manage it, a teacher can reset their PIN from the
Students tab, which also restarts their 90 days.

**Voice worked yesterday, not today.** Check the laptop's IP hasn't changed
(`node server.js` prints it). If it has, re-run `make-cert.sh`, restart, and give
out the new address.

**Students can't reach the server.** They must be on the same wifi. School
networks often have "client isolation" turned on, which blocks device-to-device
traffic — IT can make an exception for the laptop.

**Port already in use.** `node server.js --port 8444`.

**A student is locked out of their test by accident.** Set the lock to 0 hours in
Policy & data, have them take the test, then set it back to 24.

---

## Files

```
index.html      the whole app — works standalone or served
server.js       the class server (no dependencies)
DEPLOY.md       putting it on the web, for a first-time GitHub user
make-cert.sh    certificate generator, macOS/Linux
make-cert.ps1   certificate generator, Windows
data.json       created on first run: accounts and progress
certs/          created by make-cert: ca.crt, server.crt, server.key
```

Storage sits behind one `Store` object with a pluggable adapter — `LocalAdapter`
for the standalone page, `ServerAdapter` for the class server. The page picks the
right one at startup by asking `/api/public`; nothing else in the app touches
storage.
