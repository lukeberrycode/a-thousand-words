# Plan: close sign-ups for now, behind a feature flag

Status: draft, 16 December 2026. To be carried out on `plan/gate-sign-ups`, once this plan is on `main`.

## Why

Anyone with a GitHub account can sign in today. A new account can't upload or annotate until the owner approves it, but the first sign-in already stores the person's GitHub name, email, avatar and sign-in tokens. The site isn't ready for that:

- The human code review (milestone 9) hasn't been done (risk R11).
- There's no privacy note, and no way to delete an account on request (risk R10).

The site's URL is being shared, so this closes sign-ups until both are done. Visitors can still browse everything.

## What changes

A server-side flag, `SIGN_UPS_OPEN`. Sign-ups are open only when it's exactly `true`. Unset, empty or anything else means closed, so a missing setting can't open them by accident.

| | Open (`true`) | Closed (the default) |
| --- | --- | --- |
| Sign-in buttons: header, image page, `/upload` | As today | Hidden |
| `/upload`, signed out | "You need an account to upload images." and the button | "Sign-ups are closed for now. You can still browse every image and annotation." |
| GitHub sign-in with a new account | Creates a pending account | Refused, and nothing is stored |
| GitHub sign-in with an existing account | Works | Works |
| People already signed in | As today | As today |

**Hiding the buttons isn't enough.** Auth.js serves its own sign-in page at `/api/auth/signin`, whatever our pages show. So the server has to refuse new accounts, and hiding the buttons only keeps the site tidy.

**The owner signs in at `/api/auth/signin`** while the buttons are hidden. GitHub sign-in has no separate sign-up step, so a visible button would offer sign-up to everyone.

## Steps

### 1. The flag

`src/lib/sign-ups.ts`, with two pure functions and unit tests next to it:

- `signUpsOpen(env)`: true only if `env.SIGN_UPS_OPEN` is `"true"`.
- `maySignIn({ open, hasAccount })`: true if sign-ups are open or the GitHub account is already linked to a user.

Read the flag on the server only. Don't give it a `NEXT_PUBLIC_` name, which would fix its value in the browser code at build time.

### 2. Refuse new accounts

In `src/auth.ts`, keep the adapter in a constant and add a `signIn` callback:

- If sign-ups are open, return true.
- Otherwise look the account up with the adapter's `getUserByAccount({ provider, providerAccountId })`, and return `maySignIn(...)`.

Auth.js runs this callback before it creates the user, account or session (`node_modules/@auth/core/lib/actions/callback/index.js`), so a refused sign-in writes no rows. If the lookup fails, the error also refuses the sign-in.

Look the account up, rather than working it out from the callback's `user`: for a new account, Auth.js passes the GitHub profile there instead. Going through the adapter also means this code survives the Prisma 8 upgrade, which replaces the adapter.

A refused visitor sees Auth.js's built-in "Access Denied" page. That's enough, because only someone who went looking for the sign-in page can reach it.

### 3. Hide the buttons

- `SignInButton` in `src/app/user-menu.tsx` returns null when sign-ups are closed. That covers the header, the image page and `/upload`.
- `src/app/(site)/upload/page.tsx` shows the closed message from the table instead of "You need an account to upload images."
- Check that the header and the image page's panel leave no odd gap where the button was.

### 4. Settings

- `.env.example`: add `SIGN_UPS_OPEN`, saying what it does and that unset means closed.
- README, "Deploying": add it to the Vercel variables. Say that a change takes effect only after a redeploy, and that the owner signs in at `/api/auth/signin`.

### 5. Tests

- **Unit tests:** both functions, including the flag unset, empty, `false`, `TRUE` and `1`, which all mean closed.
- **Existing system tests** expect the buttons (AUTH-01, AUTH-04, SEC-01, SEC-02, ANN-02 and ANN-05), so `playwright.config.ts` sets `SIGN_UPS_OPEN=true` for its own app server. `E2E_REAL_R2=1` runs may use a dev server that's already running, so those need it in `.env`.
- **New entries in `docs/system-tests.md`**, both manual:
  - **AUTH-06: Sign-ups closed.** With the flag unset, no sign-in button shows in the header, on an image page or on `/upload`. Signing in at `/api/auth/signin` with a new GitHub account is refused, and Studio shows no new `User`, `Account` or `Session` row.
  - **AUTH-07: An existing account can still sign in when sign-ups are closed.**
- They're manual because the refusal needs a real GitHub account, and the hidden buttons would need a second app server started with the flag off. If the flag stays for long, add that server and automate the buttons.
- Update PROD-02: while sign-ups are closed, it starts from `/api/auth/signin`.

### 6. Docs

- A short ADR that amends ADR 0007, with the next free number. Pull request #31 also adds an ADR, so check its number first.
- `docs/architecture.md`, "Sign-in": the flag, and what it refuses.
- Risks R10 and R11: sign-ups are closed until each is dealt with. Both stay open.
- README status line, which says signed-in users can upload and annotate any image.

## Rollout

The owner does these. There's no migration.

1. **Before merging:** check you can sign in to production with the GitHub account that's already there. Once this is live, an account that isn't in the database can't get in.
2. **Merge.** Production needs no new setting: unset means closed.
3. **After the deploy:** run AUTH-06 and AUTH-07 on the live site.
4. **Look at who has already signed up:** `npm run prod:users` lists the pending accounts. The flag doesn't remove their data (see the first question below).

**To undo it:** set `SIGN_UPS_OPEN=true` in Vercel and redeploy.

## Opening sign-ups again

Only when milestone 9 is done and R10 is dealt with. Set the flag to `true` and redeploy. Once sign-ups have stayed open without trouble, remove the flag, the callback and the closed message in one small pull request. The flag is temporary.

## Questions for the owner

1. **What should happen to pending accounts that already exist?** Recommended: delete them, if there are any, because nothing tells those people what's stored. They could sign up again later. This plan doesn't delete anything.
2. **Should visitors see why there's no sign-in button?** Recommended: only on `/upload`, as above. A line in the header would draw attention to something they can't use.

## Out of scope

- The privacy note, deleting accounts, and whether to store the email at all (R10).
- Changes to the approval step, which stays as a second check.

## Done when

- With the flag unset, a new GitHub account can't sign in and leaves no rows in the database, and an existing one can sign in.
- With the flag set to `true`, the site behaves as it does today, and every existing system test passes.
- AUTH-06 and AUTH-07 pass on production.
