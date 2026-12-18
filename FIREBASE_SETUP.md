# Tide Firebase and local data setup

Tide works fully as a guest, with history kept only on the device. People can
also sign in with **email/password** or **Google** (Firebase Authentication,
project `tide-48aef`). A signed-in account's history syncs to **Cloud
Firestore** so it follows the person across devices. Nothing is uploaded for
guests, and guest history only moves into an account if the person agrees to
the prompt shown after signing in.

## What is stored in Firestore

| Path | Contents |
| --- | --- |
| `users/{uid}` | display name, email, last sign-in time |
| `users/{uid}/sessions/{id}` | title, seconds, before/after rating, completed, createdAt |
| `users/{uid}/checkIns/{id}` | 0–10 rating, context, createdAt |
| `users/{uid}/settings/preferences` | language, comfort settings, favorites, updatedAt, historyClearedAt |

`lib/data/cloud_sync.dart` keeps the device store as what the UI reads, so the
app works offline. Sessions and check-ins are immutable records merged by id;
preferences use the most recent change. It syncs on sign-in, shortly after each
change and whenever the app returns to the foreground. "Clear my history"
deletes cloud records and sets `historyClearedAt` so other devices drop their
copies. "Delete account" removes all of the above and the Auth user.

### Teams (coach / facilitator view)

| Path | Contents | Who can read |
| --- | --- | --- |
| `teams/{teamId}` | name, 6-character code, ownerUid, memberCount | the coach, members |
| `teamCodes/{code}` | teamId, name | any signed-in person (get only) |
| `teams/{t}/members/{uid}` | joinedAt | that member only |
| `teams/{t}/weeks/{yyyy-mm-dd}` | active, sessions, quick, minutes, listens, checkIns | the coach only |
| `teams/{t}/weeks/{w}/seen/{uid}` | that person's own counts for the week | that member only |
| `teams/{t}/logs/{id}` | group-session log: date, happened, attendance, reason | the coach only |

Only usage counts leave a member's phone — never ratings, notes or names. The
rules require each rise in a week's totals to equal the same member's own tally
rise in the same write, and count each person active once per week. The coach
dashboard shows completed weeks only and hides any week with fewer than 5
active people. Suppression is applied in the app; a research pilot should move
it to a server function as the PRD describes.

`firebase/firestore.rules` lets each person read and write only their own
`users/{uid}` tree and validates every record's fields, types and ranges.
Everything else is denied. Deploy rule changes with:

```sh
cd firebase
firebase deploy --only firestore:rules --project tide-48aef
```

Provider setup (already done for `tide-48aef`): Email/Password and Google are
enabled in Authentication. iOS uses `GoogleService-Info.plist` plus the reversed
client ID URL scheme in `Info.plist`. Android Google sign-in needs each signing
key's SHA-1 registered on the Android app (the local debug key is). Add your
release key's SHA-1 before shipping.

## Local storage

- Android/iOS/macOS use `flutter_secure_storage` for a versioned JSON payload
  containing preferences, favorites, check-ins and session history. Android uses
  encrypted preferences; Apple platforms use Keychain with synchronization off.
- The web preview uses ordinary browser local storage through
  `shared_preferences`. **This is not encrypted storage.** Settings discloses this
  limitation. Use sample data on shared machines; browser storage clearing removes
  the saved preview. This web preview is not a study-data collection platform.
- There is no plaintext fallback on native devices. If protected storage cannot
  be read, Tide preserves existing bytes and retains new changes in memory until
  an explicit local reset. The store exposes this state for the UI to explain.
- Failed writes remain in memory with a visible persistence error. Subsequent
  successful writes include the current complete state. Writes are serialized.
- Clearing local history removes ratings, sessions, and favorites from the
  application's current payload while retaining language, motion, sound, and
  onboarding preferences. It is not a promise to erase operating-system backups.
- This small prototype stores a single protected payload. For a reviewed study
  release, replace it with the PRD's encrypted database and transactional outbox,
  explicit migrations, durability tests and retention policy. Do not describe this
  implementation as the research sync engine.

Android packaging requires API 23 or newer for the configured secure-storage
backend. Disable Android app backup for this app to avoid restoring encrypted
values without their keys. Validate Apple Keychain entitlements on a signed
physical-device build. Read the pinned package's setup instructions:
[flutter_secure_storage 9.2.4](https://pub.dev/packages/flutter_secure_storage/versions/9.2.4).

## Emulators

To test rules locally with the Firebase Emulator Suite (needs Java):

```sh
cd firebase
firebase emulators:start --project demo-tide
```

The Flutter app does not point at emulators automatically. Do not put real
participant data in emulators or developer fixtures.

## Work still required for the capstone pilot

Use `resources/PRD.md` and `resources/IMPLEMENTATION_BACKLOG.md` as the research
release specification. Before recruiting anyone, implement and validate the
following as a separate release:

- Reviewed content/protocol, guardian-consent verification and student assent.
- Rate-limited single-use enrollment, custom-token authentication and current
  participant/study authorization. Avoid auto-creating anonymous accounts and
  uploading adolescent wellbeing responses.
- Versioned intervention/control assignment, baseline/endline instruments and
  licensed translations; no arbitrary client-assigned roles or study arms.
- Encrypted local database, explicit session event IDs, durable outbox, idempotent
  trusted ingestion, revocation/withdrawal, deletion and retention workflows.
- Scoped staff operations, audited pseudonymous exports, suppressed aggregate
  reports, App Check, emulator rules/API tests and security review.
- Approved audio and physical-device offline, accessibility, interruption,
  recovery and low-storage validation.

No personal-mode record should silently become a research record when Firebase
is connected. Research collection needs a separate, explicit enrollment flow.
