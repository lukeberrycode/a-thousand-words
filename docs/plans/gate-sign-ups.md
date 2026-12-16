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
4. **Delete the accounts that already exist,** as described in the next section.

**To undo it:** set `SIGN_UPS_OPEN=true` in Vercel and redeploy.

## Accounts that already exist

Any user who has signed up by the time sign-ups close will have their account deleted, whether or not it was approved. The owner doesn't expect there to be any. Two accounts are kept: the owner's own, and the site's content account (`seed-user`, "A Thousand Words"), which owns the seeded paintings.

The owner does this by hand, after the deploy, so nobody can sign up between the check and the deletion:

1. **List every account.** `npm run prod:users` isn't enough, because it lists only accounts waiting for approval. Run this in the Neon console's SQL Editor, on the production branch:

   ```sql
   SELECT u.id, u.name, u.email, u."createdAt", u."approvedAt", a."providerAccountId"
   FROM "User" u
   LEFT JOIN "Account" a ON a."userId" = u.id
   ORDER BY u."createdAt";
   ```

   If it returns only the owner's account and `seed-user`, there's nothing more to do.
2. **Contact each person** before deleting anything. The owner writes to them personally, at the email address in the list. If there isn't one, `https://api.github.com/user/<providerAccountId>` gives their GitHub profile.
3. **Delete each account by its id,** one at a time, once its owner has been contacted:

   ```sql
   DELETE FROM "User" WHERE id = '<id>';
   ```

   This also deletes the person's sessions, GitHub link, images, regions and annotations, and any annotations other people added to those images or regions. **Never run it on `seed-user`:** that would delete all the seeded paintings. The daily clean-up job removes the image files from R2.
4. **Run the list again** to check that only the two kept accounts remain.

## Opening sign-ups again

Only when milestone 9 is done and R10 is dealt with. Set the flag to `true` and redeploy. Once sign-ups have stayed open without trouble, remove the flag, the callback and the closed message in one small pull request. The flag is temporary.

## Decisions

Made by the owner on 16 December 2026:

- **Existing accounts are deleted,** after the owner has contacted each person.
- **Only `/upload` says that sign-ups are closed.** The header and the image page just leave the button out, because a line there would draw attention to something visitors can't use.

## Out of scope

- The privacy note, a way for people to ask for their account to be deleted, and whether to store the email at all (R10).
- Changes to the approval step, which stays as a second check.

## Done when

- With the flag unset, a new GitHub account can't sign in and leaves no rows in the database, and an existing one can sign in.
- With the flag set to `true`, the site behaves as it does today, and every existing system test passes.
- AUTH-06 and AUTH-07 pass on production.
- Production holds only the owner's account and `seed-user`.
