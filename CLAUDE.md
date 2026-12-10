# CLAUDE.md — secret-santa

Bilingual (English/Korean) Secret Santa web app. Plain HTML/CSS/JS, no build step, no npm.
Hosted on **GitHub Pages** (remote `git@github.com:josephwyang/secret-santa.git`, branch `main`, root folder).
Backend: **Firestore** plus **Firebase Auth (Google sign-in) for hosts only**, both on the free Spark plan. Participants never sign in; they use a per-group 4-digit PIN. No Firebase Hosting.

## Files
| File | Purpose |
| --- | --- |
| `index.html` | Page shell; loads `app.js` as an ES module |
| `app.js` | All logic: language toggle, Google sign-in, host home/groups list, create, host view, participant picker/PIN/wishlist. Imports Firebase SDK 10.12.2 (app, auth, firestore) from `https://www.gstatic.com/firebasejs/...` |
| `firebase-config.js` | Web app config. `configured` in `app.js` treats an `apiKey` starting with `YOUR_` as "not configured" |
| `firestore.rules` | Security rules; source of truth (deploy from here) |
| `style.css` | Grey-blue, mobile-first theme. The header is one flex row: brand on the left, `.header-actions` on the right (`#account` person icon with the `#account-menu` dropdown, then the `#lang` toggle). The header is a slim bar, and cards start below it with no overlap (the user asked for that). The body uses `min-height: 100dvh`, so there's no extra scroll space on phones. |
| `README.md` | User-facing setup/deploy docs |

## Data model (see header of `firestore.rules`)
- `groups/{code}` — `{ title?, names[], giftees[], ownerUid, createdAt }`, code matches `^[A-HJ-NP-Z]{6}$`. Anyone can `get`; `list` only where `ownerUid == auth.uid`; `create` requires sign-in with `ownerUid == auth.uid`; `update` only by the owner, only `names`/`giftees`, and existing names must stay as a prefix (add people + redraw); `delete` only by the owner. The subcollection docs can be deleted by the owner (rules function `isOwner(code)` reads the group doc). (The old `hostKeyHash` and `#host=` links were removed on 2026-11-26.)
- `groups/{code}/members/{i}` — `{ wishlist, updatedAt }`, created together with the PIN. `wishlist` is **one string with one gift per line** (`splitItems()` parses it; old free-text lists become one item per line). A gift with a link is stored as `label https://…` on its line; `parseItem()` splits it and `giftHtml()` renders the label as a link that opens in a new tab. Pasting a bare link into the Add box turns the link into a chip (site name + ×) at the top of the same box, and the input below it asks "What is it?" for the label (blank uses the site's name; Backspace on an empty input or × drops the link).
- `groups/{code}/marks/{owner}_{key}` — `{ owner, by, at, got? }`: "I'll get it" on one gift. `key = itemKey(text)` (16 hex, case- and space-insensitive). Create requires a proof by `by` in the same batch (`proven()` in rules) and `by != owner`. One claimer per item, because a second create is an update and is denied. Delete is allowed for the claimer (with a proof) or the host. **The owner's client drops marks where `owner == me`, so people never see what's been bought from their own list.** Marks are anonymous to others ("Taken"). `got` (bool) is the claimer's own "bought it" tick; only the claimer can update it (with a proof), and only that field.
- `groups/{code}/todos/{i}` — `{ items, updatedAt }`: person i's own extra gifts for the checklist (not from any wishlist), one per line as `got|to|text` (got 0/1, to = recipient index or empty; older `0 text` lines still parse). Anyone can `get`; write needs a proof by i in the same batch; the host deletes it with the group.
- `groups/{code}/pins/{i}` — `{ pinHash }`, never readable
- `groups/{code}/proofs/{i}` — `{ pinHash, at }`, never readable; written alongside each wishlist update

## Routes & UX
- Account: the person icon in the header opens a menu. Signed in, it shows the name, "My groups" (go home) and "Sign out"; signed out, it shows "Sign in with Google". `drawAccountMenu()` runs on every auth change. There is no in-page account bar.
- `/` — signed out: a single "Sign in with Google" card. Signed in: Create group plus **Your groups** list (query `where ownerUid == uid`, sorted by `createdAt` on the client so no composite index is needed). There is **no join-by-code form**; this is by design.
- `?g=CODE` — participant: pick name → PIN → dashboard (giftee + wishlist). The owner also sees a "Host view" button.
- **Vertical centering:** `render(html, { top })` wraps each view in `.view` inside `main`. Participant and create screens get `main.is-centered`. **It no longer centers or adds space**: every screen has the same 1.5rem gap under the header (`main` margin), as the user asked on 2026-11-30. The signed-in home and the host view pass `{ top: true }`.
- Participant dashboard (`renderDashboard`), top to bottom:
  1. Santa card, labelled "You're the Secret Santa for" / "내가 시크릿 산타가 되어줄 사람", with the giftee's gift rows. (Everyone gives small gifts to everyone, so the label avoids saying "gift". Don't use "Your Secret Santa is", which reverses the meaning.)
  2. "What do you want?": add one gift at a time with an Add button and a × to remove. Each change saves immediately and silently (the user removed the Saving/Saved indicator); only an error line shows, with an automatic retry.
  3. "Everyone else": an accordion of the other members, one open at a time, each with gift rows.
  4. "Gifts I need to give" / "내가 줄 선물" (`drawTodo`, always shown): stitched card like the Santa card, red title with the header's ribbon under it and a done/total pill. Grouped into small grey cards, one per recipient (giftee first, then others, then "Other" for gifts for no one; never me), each headed by the name; rows are compact with no per-item recipient label, and unchecked items sort above checked ones (toggling redraws). Items are every gift I've claimed (checkbox saves `got` on the mark) plus my own extra gifts (`todos` doc, with ×; tapping one edits it in place: Enter/blur saves, Esc cancels, blank reverts, a link keeps its URL and tapping the link itself opens it; `editingTodo` holds redraws meanwhile). A blank row with a dashed box and an input at the bottom adds one, like a wishlist link: Enter, leaving the field (blur) or tapping the dotted box turns the text into a chip (× cancels) and a compact "Who's it for?" pill `<select>` appears in the same row (giftee first, then others, then "No one"); picking an option adds it. `tx()` + `data-tx-en/ko` translates `<option>` text. Unchecked: blue box and gift text; checked: light grey box, gift text grey and struck through; a card whose gifts are all bought greys its name. Claims on gifts the owner has since removed aren't shown.

  Each gift row has a pill: "I'll get it" (outlined), "✓ You're getting this" (tap to undo; pill and gift text are green) or "Taken" (red pill; gift text grey and struck through). Live `onSnapshot` listeners on the `members` and `marks` collections drive it. Host "Delete group" also deletes all marks, in chunks of 400.
- The PIN screen is a minimal number pad with no card (`.card.pin-screen` makes it transparent) (`renderPin`): it moves on as soon as the 4th digit is entered. A new PIN is entered twice; a wrong PIN shakes the dots. It also accepts keyboard digits and Backspace. Zoom is disabled on this screen: `touch-action: manipulation`, plus `maximum-scale=1, user-scalable=no` added to the viewport meta and restored on cleanup. The keys are sized with `dvh` so the screen fits on a phone without scrolling.
- `?g=CODE&view=host` — host view: share/copy link and PIN progress, a blue **+** in the "Who's joined" header that opens an "Add people" popup (`openAddPeople`: add names as chips, then "Add and redraw" appends them to `names` and redraws, keeping existing indexes stable), a red **Redraw** chip at the bottom right of that card (asks first, then `updateDoc` with new `giftees`, guaranteed to differ; open participant dashboards follow it live through a group `onSnapshot`), then a row with "Open as participant" and "Reveal all" (asks first, then toggles a list of who buys for whom), then "Delete group" (asks first; deletes members/pins/proofs in one batch, then the group doc). Not the owner → sign-in prompt, or falls back to the participant view.
- Language: `<html lang>` is `en` or `ko`. Every string renders both `<span class="en">` and `<span class="ko">`, and CSS hides the other one, so the toggle (`#lang` in index.html) needs no re-render. The toggle label shows the **currently active** language (English / 한국어), not the one it switches to. `bi(en, ko)` builds the spans, `L(en, ko)` returns a plain string, and `ph()`/`al()` build translatable placeholder and aria-label attributes. The choice is stored in localStorage `secret-santa:lang`; the default comes from `navigator.language`.

## Commands
- Run locally: `python3 -m http.server 8000`, then open http://localhost:8000 (modules don't load over `file://`)
- Deploy rules: Firebase MCP `firebase_deploy` with `only: "firestore"`, or `firebase deploy --only firestore:rules`. The `firebase` CLI is **not** on PATH; use the MCP tools or `npx firebase-tools`.

## Firebase setup status (update as it progresses)
- Account: the user's Google account (signed in through the Firebase MCP on 2026-11-26)
- Project: **`secret-santa-7k3q`** (display name "Secret Santa", number 810883238720). Console: https://console.firebase.google.com/project/secret-santa-7k3q
- Web app: "Secret Santa Web", appId `1:810883238720:web:f841722591377195ba08a5`
- [x] `firebase-config.js` filled in with the real config
- [x] `firebase.json`, `.firebaserc` (default = secret-santa-7k3q) and `firestore.indexes.json` (empty) created
- [x] Firestore `(default)` set up in **nam5** (US multi-region; permanent)
- [x] Rules deployed 2026-11-26 and the live rules match the local file. The first deploy got a 403 while the new project's permissions propagated; the retry worked. Rules took about 40 s to go live. Checks: a public group read returns 404 for a missing doc, and a `pins` read returns 403.
- [x] Google sign-in enabled (`firebase.json` → `auth.providers.googleSignIn`, support email = the user's Gmail, approved by the user) and deployed 2026-11-26
- [x] Authorized domain `josephwyang.github.io` added by the user (2026-11-26)
- [ ] Tested end to end locally (the host's Google sign-in needs a real browser)
- [x] Committed and pushed to `main` (d41edbc, 2026-11-26)
- [x] GitHub Pages is live at https://josephwyang.github.io/secret-santa/

## Git / SSH notes
- `~/.ssh/id_ed25519` has a passphrase and is saved in the macOS Keychain (`ssh-add --apple-use-keychain`). If a push fails with `Permission denied (publickey)`, the agent has lost the key: first run `ssh-add --apple-load-keychain` (no prompt; it worked on 2026-12-07) and push again. Only if that fails must the user rerun `ssh-add --apple-use-keychain` in a real Terminal, because the `!` prompt can't take a passphrase.
- `gh` CLI is not installed.

## Conventions
- **Audience is the user's parents** (Korean speakers, not tech-savvy). Keep UI text as short as possible: titles plus at most one short line, no paragraphs. Say "비밀번호" rather than "PIN" in Korean. No footer; the layout should fit a phone screen.
- **Cache busting:** GitHub Pages and Safari cache assets, and the user once saw new HTML with old CSS/JS. `index.html` loads `style.css?v=N` and `app.js?v=N`; **bump N on every push** that changes CSS or JS.
- Keep it build-free: no bundlers or npm deps; Firebase loads from the CDN.
- All UI strings come in English and Korean pairs. Use `bi`/`instr` for markup, `L` for plain strings (prompt, share text), and `ph`/`al` for attributes. Never hardcode text in one language only.
- The user is the only one using this: commit and push straight to `main` after changes, with no local testing step needed (the user said so on 2026-11-26). Still deploy rules/auth with the Firebase MCP whenever `firestore.rules` or `firebase.json` change.
