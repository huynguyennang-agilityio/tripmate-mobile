# tripmate-mobile -- EPIC-01 Tasks: Authentication and User Profiles

**Document type:** Task file\
**Epic:** EPIC-01, Phase 1\
**Repository:** `tripmate-mobile`\
**Machine:** Mac 2\
**Spec:** [EPIC-01 spec](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/specs/epic-01/spec.md)\
**Status:** Proposed\
**Version:** 1.0

The tasks of EPIC-01 in this repository, in the order they start. Each task holds everything its Trello card will say ([development-flow.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/development-flow.md), section 1). The behaviour, the design, the order of the cards across repositories, and the checkpoints are in the spec, sections 2, 4, and 6.

Each screen has two cards. The mock card (`a`) builds the screen against the mock API generated from the draft contract C0. The integration card (`b`) switches the screen to the released contract C1 and the real backend, which for Mobile is dev (spec, sections 5.1 and 6).

Test case levels are the letters of [test-strategy.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/test-strategy.md), section 2. A case of level M has no automated test; it is shown once by hand and listed under Manual checks.

The test cases are those of the spec, section 7.4, which groups them per screen. M1 to M6 take the cases of the Web screens W1 to W6 (section 7.3), M7 takes W7-1 and W7-2, and M8 takes W8-3 to W8-5, so these cases keep their Web IDs. Each case sits on the card the spec's Card column names: the `a` cases on the mock card, the `b` cases on the integration card. As section 7.4 says, the `a` cases keep the level of their W case: widget tests at level S, or unit tests at level U. The `b` cases are run by hand with the `dev` flavor against dev, level M, because end-to-end runs are automated on Web only (spec, 5.1): "the local stack" in a W case means dev on Mobile, and the refresh token goes in the body instead of the cookie. W3-7 and W6-5 take their Mobile wording from section 7.4. W3-6 does not apply on Mobile; M3-1 replaces it. Every `a` case that shows text is checked in Vietnamese and in English.

| Task | Title | Size | Risk | Depends on | Wave |
|------|-------|------|------|------------|------|
| [M1a](#m1a) | AUTH-01 Welcome and Register (Mobile, mock) | S | Low | C0 | 3 |
| [M2a](#m2a) | AUTH-01 Sign in (Mobile, mock) | S | Low | M1a | 4 |
| [M3a](#m3a) | AUTH-02 Token refresh and sign out (Mobile, mock) | S | High | M2a | 5 |
| [M4a](#m4a) | AUTH-03 Profile setup (Mobile, mock) | S | Low | M2a | 5 |
| [M7a](#m7a) | AUTH-06 Forgot password (Mobile, mock) | S | Low | M2a | 5 |
| [M5a](#m5a) | AUTH-03 Profile and display name (Mobile, mock) | S | Low | M4a | 6 |
| [M6a](#m6a) | AUTH-02 Devices on Profile (Mobile, mock) | S | Low | M3a, M5a | 7 |
| [M8a](#m8a) | AUTH-07 Email verification on Profile (Mobile, mock) | S | Low | M5a | 7 |
| [M1b](#m1b) | AUTH-01 Welcome and Register (Mobile, integration) | XS | Low | C1, M1a | 9 |
| [M2b](#m2b) | AUTH-01 Sign in (Mobile, integration) | S | Low | C1, M2a | 9 |
| [M3b](#m3b) | AUTH-02 Token refresh and sign out (Mobile, integration) | S | High | C1, M3a | 9 |
| [M4b](#m4b) | AUTH-03 Profile setup (Mobile, integration) | XS | Low | C1, M4a | 9 |
| [M5b](#m5b) | AUTH-03 Profile and display name (Mobile, integration) | XS | Low | C1, M5a | 9 |
| [M6b](#m6b) | AUTH-02 Devices on Profile (Mobile, integration) | XS | Low | C1, M6a | 9 |
| [M7b](#m7b) | AUTH-06 Forgot password (Mobile, integration) | XS | Low | C1, M7a | 9 |
| [M8b](#m8b) | AUTH-07 Email verification on Profile (Mobile, integration) | XS | Low | C1, M8a | 9 |

## M1a

**M1a AUTH-01 Welcome and Register (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | C0 |
| Requirements | AUTH-01 |
| Spec sections | 2.1, 2.5, 4.2, 4.4, 5.1, 6.4, 7.3 (W1), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 3 |

**Scope**

- Welcome, with the ways to Register and to Sign in.
- Register with email, password, and display name: `POST /v1/auth/register` with an `Idempotency-Key`, the same key for a retry of one action, and the client kind `mobile` in the body.
- On `201` the user is signed in at once, with the tokens of the response, and sees Profile setup.
- `400 request.invalid`: each field code of 2.5 (`auth.email_invalid`, `auth.password_too_short`, `auth.password_too_long`, `auth.password_too_common`, `profile.display_name_invalid`) shows its message at its field; what was typed stays.
- `409 auth.email_taken`: the message for a taken email, with a way to Sign in.
- `429 rate.limited`: the rate limit message, with the wait from `Retry-After`.
- The button pressed twice sends one request.
- `500` or no network: a general error; what was typed stays.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: the display name is asked at registration and is P0; Register says when an email is taken; Register names the client kind in the body; email verification never blocks the user, so registering signs the user in at once.

**Leaves out**

- Sign in: M2a.
- Keeping the refresh token and refreshing: M3a.
- Profile setup itself: M4a.
- "Not verified" and Send again: M8a.
- Social sign-in (AUTH-05) and the avatar (AUTH-04), both P1.
- The real backend: M1b.

**Done when**

As W1a, with widget tests: Register shows each field error of 2.5 in both languages and signs the user in

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W1-1 | Main | A valid email, password, and display name | The user is signed in and sees Profile setup | S |
| W1-2 | Error | `400 request.invalid` with each field code of 2.5 | Each message shows at its field; what was typed stays | S |
| W1-3 | Error | `409 auth.email_taken` | The message for a taken email, with a way to Sign in | S |
| W1-4 | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |
| W1-5 | Edge | The button is pressed twice | One request; a retry carries the same `Idempotency-Key` | S |
| W1-6 | Edge | The request fails with `500`, or there is no network | A general error; what was typed stays | S |

**Manual checks**

None.

## M2a

**M2a AUTH-01 Sign in (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M1a |
| Requirements | AUTH-01 |
| Spec sections | 2.2, 2.5, 4.2, 4.4, 5.1, 6.4, 7.3 (W2), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 4 |

**Scope**

- Sign in with email and password, reached from Welcome: `POST /v1/auth/login` with the client kind `mobile` in the body and no `Idempotency-Key`.
- The right email and password: My trips.
- `401 auth.invalid_credentials`: one message that does not say which of the two was wrong.
- `429 rate.limited`: the rate limit message, with the wait from `Retry-After`.
- An empty email or password sends no request.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: sign-in takes no `Idempotency-Key`; sign-in names the client kind in the body.

**Leaves out**

- Keeping the refresh token and refreshing: M3a.
- Forgot password: M7a.
- Social sign-in (AUTH-05), P1.
- The real backend: M2b.

**Done when**

As W2a, with widget tests: Sign in, with the one wrong-credentials message and the rate limit message

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W2-1 | Main | The right email and password | My trips | S |
| W2-2 | Error | `401 auth.invalid_credentials` | One message that does not say which of the two was wrong | S |
| W2-3 | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |
| W2-4 | Edge | An empty email or password | No request is sent | S |

**Manual checks**

None.

## M3a

**M3a AUTH-02 Token refresh and sign out (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | High: it keeps the refresh token on the phone, refreshes the tokens, and ends the session |
| Depends on | M2a |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 4.2, 4.4, 5.1, 6.4, 7.3 (W3), 7.4; [security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 5 |

**Scope**

- The access token is kept in memory only.
- The refresh token is kept only where security.md, section 2.1, says: on iOS a file in the app's Application Support folder, with Data Protection `complete` and excluded from backup, never the Keychain; on Android `flutter_secure_storage`, encrypted with a key in the Android Keystore, its file excluded from Auto Backup. Deleting the app deletes the token.
- Refresh: `POST /v1/auth/refresh` with the refresh token in the body and no `Idempotency-Key`. On `401 auth.token_expired` the app refreshes once, then sends the request once more. Requests that fail at the same moment share exactly one refresh, and all are sent again.
- A request that fails with `401` again after the refresh gets no second refresh; the user lands on Welcome.
- A refresh answered `401 auth.session_ended`: the user lands on Welcome, the access token is gone from memory, and the refresh token is deleted.
- App start with a stored refresh token: it refreshes and opens My trips; if the refresh is answered `401 auth.session_ended`, the token is deleted and the user lands on Welcome.
- Sign out: `POST /v1/auth/logout` is sent, the access token is gone from memory, the refresh token is deleted, and the user lands on Welcome.
- Unit tests for the storage and the refresh, widget tests for the screens.
- Decisions of 5.1 that bind it: on Mobile deleting the app deletes the refresh token, so iOS keeps it in a sandbox file, not the Keychain; refresh takes no `Idempotency-Key`; the client keeps one refresh in flight, since the 30-second retry window is only for a lost response; refresh answers `401 auth.session_ended` for a token that was never issued.

**Leaves out**

- W3-6 (no token in `localStorage`): it does not apply on Mobile; M3-1 replaces it.
- The devices list and ending other devices: M6a.
- The 30-second retry window and the session lifetimes: the backend (B4).
- The real backend: M3b.

**Done when**

Refresh token kept only where security.md, section 2.1, says: a sandbox file on iOS with Data Protection `complete` and excluded from backup, `flutter_secure_storage` on Android excluded from Auto Backup; refresh and sign out as W3a: one refresh on `401 auth.token_expired`, then one retry, and a failed refresh or Sign out lands on Welcome; tests for storage and refresh

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W3-1 | Main | A request answered `401 auth.token_expired` | One refresh, then the request once more; the user sees no error | U |
| W3-2 | Error | The refresh is answered `401 auth.session_ended` | Welcome; the access token is gone from memory | U, S |
| W3-3 | Edge | Three requests answered `401 auth.token_expired` at the same moment | Exactly one refresh; all three are sent again | U |
| W3-4 | Edge | The request fails with `401` again after the refresh | No second refresh; Welcome | U |
| W3-5 | Main | Sign out | The sign-out request is sent, the access token is gone from memory, and the user is on Welcome | S |
| M3-1 | Main | After signing in | On iOS the refresh token is in the token file and nowhere else: not in the Keychain, not in shared preferences. On Android it is in `flutter_secure_storage` and nowhere else. | U |
| M3-2 | Main | The app starts with a refresh token in secure storage | It refreshes and opens My trips | S |
| M3-3 | Main | Sign out | The refresh token is deleted from where M3-1 found it | U |
| M3-4 | Edge | The app starts with a refresh token that is answered `401 auth.session_ended` | The token is deleted; Welcome | S |
| M3-5 | Main | The iOS token file | Its Data Protection is `complete` and it is excluded from backup; the Android token file is excluded from Auto Backup | U |

**Manual checks**

None.

## M4a

**M4a AUTH-03 Profile setup (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M2a |
| Requirements | AUTH-03 |
| Spec sections | 2.1, 2.4, 2.5, 4.2, 5.1, 6.4, 7.3 (W4), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 5 |

**Scope**

- Profile setup is shown once, after registering, then My trips.
- A user who signs in on a later day does not see Profile setup.
- The display name is saved with `PATCH /v1/me`, display name only, following the rules of 2.1.
- `400` with `profile.display_name_invalid`: the message at the field; what was typed stays.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: the display name is asked at registration and is P0; `PATCH /v1/me` takes the display name only; the Invitation preview after Profile setup is built in the EPIC-02 spec.

**Leaves out**

- The avatar (AUTH-04), P1.
- Going on to the Invitation preview when the user came from an Invitation link: built in the EPIC-02 spec, when Invitations exist.
- The Profile screen: M5a.
- The real backend: M4b.

**Done when**

As W4a, with widget tests: shown once after registering, then My trips

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W4-1 | Main | The user has just registered | Profile setup, then My trips | S |
| W4-2 | Edge | The user signs in on a later day | Profile setup is not shown | S |
| W4-4 | Error | `400` with `profile.display_name_invalid` | The message at the field; what was typed stays | S |

**Manual checks**

None.

## M7a

**M7a AUTH-06 Forgot password (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M2a |
| Requirements | AUTH-06 |
| Spec sections | 2.6, 4.2, 4.4, 5.1, 6.4, 7.3 (W7), 7.4 |
| Design | Not in the prototype yet: added to the Mobile prototype before the card starts |
| Wave | 5 |

**Scope**

- "Forgot password?" on Sign in opens Forgot password, which asks for the email.
- `POST /v1/auth/password-reset` with an `Idempotency-Key`. With any email the screen shows one message: if an account exists, a link was sent.
- `429 rate.limited`: the rate limit message, with the wait from `Retry-After`.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: password reset by email is in the MVP; the links in emails open the Web on every platform, so Mobile needs no link handling; setting a new password signs nobody in and ends every session.

**Leaves out**

- The Web page Set a new password, which the link opens on every platform: W7a.
- Handling the link in the app.
- Accounts with Google or Apple (AUTH-05), P1.
- The real backend: M7b.

**Done when**

The request screen as in W7a, with widget tests: Forgot password shows one message for any email

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W7-1 | Main | Forgot password with any email | One message: if an account exists, a link was sent | S |
| W7-2 | Error | `429 rate.limited` | The rate limit message, with the wait from `Retry-After` | S |

**Manual checks**

- [ ] Design: the Forgot password screen is added to the Mobile prototype before the card starts

## M5a

**M5a AUTH-03 Profile and display name (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M4a |
| Requirements | AUTH-03 |
| Spec sections | 2.1, 2.4, 2.5, 4.2, 5.1, 6.4, 7.3 (W5), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 6 |

**Scope**

- Profile, read with `GET /v1/me`: the display name, the email with no way to edit it, the devices, and Sign out.
- Editing the display name with `PATCH /v1/me`, display name only and no `If-Match`, following the rules of 2.1; a valid new name is saved and shown.
- `400` with `profile.display_name_invalid`: the message at the field; the old name is still the saved one.
- `500` or no network on save: a general error; what was typed stays.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: `PATCH /v1/me` with an email returns `400 request.invalid`, so the app sends the display name only; a changed display name in every trip is built and tested with the EPIC-02 spec; the number of trips on Profile is built in the EPIC-02 spec.

**Leaves out**

- Ending devices from the list: M6a.
- "Not verified" and Send again: M8a.
- The number of trips by group on Profile: built in the EPIC-02 spec, when trips exist.
- The display name shown in trips: EPIC-02.
- Changing the email, deleting the account, and the avatar (AUTH-04).
- The real backend: M5b.

**Done when**

As W5a, with widget tests: Profile shows the fields of 2.4; editing the display name follows the rules of 2.1

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W5-1 | Main | The Profile screen | The display name, the email with no way to edit it, the devices, and Sign out | S |
| W5-2 | Main | A valid new display name | Saved and shown | S |
| W5-3 | Error | `400` with `profile.display_name_invalid` | The message at the field; the old name is still the saved one | S |
| W5-4 | Edge | The save fails with `500`, or there is no network | A general error; what was typed stays | S |

**Manual checks**

None.

## M6a

**M6a AUTH-02 Devices on Profile (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M3a, M5a |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 2.5, 4.2, 5.1, 6.4, 7.3 (W6), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 7 |

**Scope**

- The devices on Profile, from `GET /v1/auth/sessions`: each with its name and last use; the current one is marked and cannot be ended.
- Ending one device with `DELETE /v1/auth/sessions/{id}`: it leaves the list.
- Sign out other devices with `POST /v1/auth/sessions/end-others`: only the current device stays in the list.
- Ending a device answered `404 auth.session_not_found`: the list is loaded again without it; no error stays on screen.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: one session per user and device, so the list shows one row per device; ending a device returns `422 auth.session_is_current` for the current session and `404 auth.session_not_found` for another user's session and an unknown ID alike.

**Leaves out**

- Sign out of this device: M3a.
- The number of trips on Profile: built in the EPIC-02 spec.
- The real backend: M6b.

**Done when**

As W6a, with widget tests: list with the current device marked; end one device; sign out other devices

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W6-1 | Main | Three devices | Each with its name and last use; the current one is marked and cannot be ended | S |
| W6-2 | Main | One device is ended | It leaves the list | S |
| W6-3 | Main | Sign out other devices | Only the current device stays in the list | S |
| W6-4 | Error | Ending a device is answered `404 auth.session_not_found` | The list is loaded again without it; no error stays on screen | S |

**Manual checks**

None.

## M8a

**M8a AUTH-07 Email verification on Profile (Mobile, mock)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: one screen against the mock API; it changes no token storage, session, table, or contract |
| Depends on | M5a |
| Requirements | AUTH-07 |
| Spec sections | 2.4, 2.7, 4.2, 4.4, 5.1, 6.4, 7.3 (W8), 7.4 |
| Design | Not in the prototype yet: added to the Mobile prototype before the card starts |
| Wave | 7 |

**Scope**

- Profile with `email_verified: false` from `GET /v1/me`: "Not verified" and Send again.
- Send again: `POST /v1/me/email-verification/resend` with an `Idempotency-Key`; a message that the email was sent.
- `429 rate.limited` on Send again: the rate limit message, with the wait from `Retry-After`.
- Every message in Vietnamese and in English; widget tests for every case.
- Decisions of 5.1 that bind it: email verification never blocks the user and changes only what Profile shows; the links in emails open the Web on every platform, so Mobile needs no link handling.

**Leaves out**

- The Web page Email verified, which the link opens on every platform: W8a.
- Handling the link in the app.
- The real backend: M8b.

**Done when**

"Not verified" and Send again on Profile, with widget tests

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W8-3 | Main | Profile with `email_verified: false` | "Not verified" and Send again | S |
| W8-4 | Main | Send again | A message that the email was sent | S |
| W8-5 | Error | `429 rate.limited` on Send again | The rate limit message, with the wait from `Retry-After` | S |

**Manual checks**

- [ ] Design: "Not verified" and Send again on Profile are added to the Mobile prototype before the card starts

## M1b

**M1b AUTH-01 Welcome and Register (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M1a |
| Requirements | AUTH-01 |
| Spec sections | 2.1, 2.5, 6.4, 7.3 (W1), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- The contracts version pinned to the release C1, and the client and ARB files generated from it.
- Register runs against dev with the `dev` flavor, by hand; "the local stack" in the cases means dev on Mobile (spec, 5.1).

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.

**Done when**

As W1b, against dev: the account is created on dev; a taken email shows `auth.email_taken`

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W1-7 | Main | A new email on the local stack | The account exists: the user can sign out and sign in | M |
| W1-8 | Error | A taken email on the local stack | The message of W1-3 | M |

**Manual checks**

- [ ] W1-7: A new email on the local stack → The account exists: the user can sign out and sign in
- [ ] W1-8: A taken email on the local stack → The message of W1-3

## M2b

**M2b AUTH-01 Sign in (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M2a |
| Requirements | AUTH-01 |
| Spec sections | 2.2, 6.4, 7.3 (W2), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- Sign in runs against dev with the `dev` flavor, by hand, on the released contract; "the local stack" in the case means dev on Mobile (spec, 5.1).

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.
- An automated end-to-end run: end-to-end runs are automated on Web only.

**Done when**

As W2b, against dev: sign in works on dev; the start of journey J2 ([test-strategy.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/test-strategy.md), section 6) passes, checked by hand

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W2-5 | Main | An account on the local stack | Sign-in works; the start of journey J2 passes | M |

**Manual checks**

- [ ] W2-5: An account on the local stack → Sign-in works; the start of journey J2 passes

## M3b

**M3b AUTH-02 Token refresh and sign out (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | S |
| Risk | High: it proves the refresh token kept on the phone, the refresh, and the end of a session against the real backend |
| Depends on | C1, M3a |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 4.2, 4.4, 5.1, 6.4, 7.3 (W3), 7.4; [security.md](https://github.com/huynguyennang-agilityio/tripmate-docs/blob/main/docs/security.md), section 2.1 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- Refresh and sign out run against dev with the `dev` flavor, by hand; "the local stack" in the cases means dev on Mobile (spec, 5.1). The refresh token is sent in the body instead of the cookie (4.2).
- The user stays signed in when the app is closed and opened again.
- An ended session sends the user to Welcome at the next request.
- Deleting and installing the app again, on iOS and on Android, leaves the user signed out.

**Leaves out**

- Any change to the storage or the refresh beyond what the released contract changes from the draft.

**Done when**

The refresh works against dev, with the refresh token in the body. That a reused token ends the session is proven by B4-2 and W3-9, not on Mobile

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W3-7 | Main | The app is closed and opened again, against dev | The user stays signed in | M |
| W3-8 | Error | The session is ended on the local stack, then a request is made | Welcome | M |
| M3-6 | Edge | Signed in on the `dev` flavor, then the app is deleted and installed again, on iOS and on Android | Welcome: the user must sign in | M |

**Manual checks**

- [ ] W3-7: The app is closed and opened again, against dev → The user stays signed in
- [ ] W3-8: The session is ended on the local stack, then a request is made → Welcome
- [ ] M3-6: Signed in on the `dev` flavor, then the app is deleted and installed again, on iOS and on Android → Welcome: the user must sign in

## M4b

**M4b AUTH-03 Profile setup (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M4a |
| Requirements | AUTH-03 |
| Spec sections | 2.4, 6.4, 7.3 (W4), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- Profile setup saves the display name on dev with the `dev` flavor, by hand; "the local stack" in the case means dev on Mobile (spec, 5.1).

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.

**Done when**

As W4b, against dev: the display name is saved on dev

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W4-5 | Main | A display name saved on the local stack | It is still there after a reload | M |

**Manual checks**

- [ ] W4-5: A display name saved on the local stack → It is still there after a reload

## M5b

**M5b AUTH-03 Profile and display name (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M5a |
| Requirements | AUTH-03 |
| Spec sections | 2.4, 6.4, 7.3 (W5), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- Profile reads and edits the display name on dev with the `dev` flavor, by hand; "the local stack" in the case means dev on Mobile (spec, 5.1).

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.

**Done when**

As W5b: the edited name is read back from `GET /v1/me`

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W5-5 | Main | An edited name on the local stack | `GET /v1/me` returns it after a reload | M |

**Manual checks**

- [ ] W5-5: An edited name on the local stack → `GET /v1/me` returns it after a reload

## M6b

**M6b AUTH-02 Devices on Profile (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M6a |
| Requirements | AUTH-02 |
| Spec sections | 2.3, 6.4, 7.3 (W6), 7.4 |
| Design | [Mobile prototype](https://claude.ai/artifact/MS8Hfa77SzLyhwFwnfFAen) |
| Wave | 9 |

**Scope**

- The devices list, ending a device, and signing out other devices run against dev with the `dev` flavor, by hand (spec, 5.1).

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.

**Done when**

As W6b, against dev: ending a device signs that device out

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| W6-5 | Main | A phone and a browser signed in; the browser ends the phone | The phone lands on Welcome at its next request | M |

**Manual checks**

- [ ] W6-5: A phone and a browser signed in; the browser ends the phone → The phone lands on Welcome at its next request

## M7b

**M7b AUTH-06 Forgot password (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M7a |
| Requirements | AUTH-06 |
| Spec sections | 2.6, 4.3, 5.1, 6.4, 7.4 |
| Design | Not in the prototype yet: added to the Mobile prototype before M7a starts |
| Wave | 9 |

**Scope**

- Forgot password runs against dev with the `dev` flavor, with the product owner's account, since Mac 2 runs no backend.
- The link from the product owner's inbox opens the Web page Set a new password in the phone's browser; the user then signs in with the new password in the app.
- Decision of 5.1 that binds it: until the beta, dev sends from Resend's test address, which reaches only the product owner's email.

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.
- Handling the link in the app: the link opens the Web.

**Done when**

Case M7-1

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| M7-1 | Main | Forgot password in the app, against dev with the product owner's account; the link from the product owner's inbox opened in the phone's browser | The new password is set on the Web page, and the user signs in with it in the app | M |

**Manual checks**

- [ ] M7-1: Forgot password in the app, against dev with the product owner's account; the link from the product owner's inbox opened in the phone's browser → The new password is set on the Web page, and the user signs in with it in the app

## M8b

**M8b AUTH-07 Email verification on Profile (Mobile, integration)**

**Facts**

| Fact | Value |
|------|-------|
| Epic | EPIC-01 |
| Repository | `tripmate-mobile` |
| Machine | Mac 2 |
| Size | XS |
| Risk | Low: it switches a screen to the released contract; it changes no token storage, session, table, or contract |
| Depends on | C1, M8a |
| Requirements | AUTH-07 |
| Spec sections | 2.7, 4.3, 5.1, 6.4, 7.4 |
| Design | Not in the prototype yet: added to the Mobile prototype before M8a starts |
| Wave | 9 |

**Scope**

- Register in the app against dev with the `dev` flavor, with the product owner's email, since Mac 2 runs no backend.
- The link from that inbox opens the Web page Email verified in the phone's browser; Profile shows the email as verified when it is opened again.
- Decision of 5.1 that binds it: until the beta, dev sends from Resend's test address, which reaches only the product owner's email.

**Leaves out**

- Any change to the screen beyond what the released contract changes from the draft.
- Handling the link in the app: the link opens the Web.

**Done when**

Case M8-1

**Test cases**

| Case | Kind | Given | Expected | Level |
|------|------|-------|----------|-------|
| M8-1 | Main | Register in the app against dev with the product owner's email; open the link from that inbox in the phone's browser | Profile shows the email as verified when it is opened again | M |

**Manual checks**

- [ ] M8-1: Register in the app against dev with the product owner's email; open the link from that inbox in the phone's browser → Profile shows the email as verified when it is opened again

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-01 | First version: the 16 tasks of EPIC-01 in this repository, from the EPIC-01 spec, sections 6 and 7, with scope, what each leaves out, the reason for its risk level, and its manual checks. |
