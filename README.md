# Portfolio sites on GitHub Pages — setup now, migrate later

Plan (decided Dec 13, 2026): start both sites under Sunny's GitHub account
`parksoy`, then transfer each repository to Allison's / Karen's own account
when they are old enough (GitHub requires 13+).

- Allison: repo `parksoy/allison-knight` → https://parksoy.github.io/allison-knight/
- Karen: repo `parksoy/karen-knight` → https://parksoy.github.io/karen-knight/

## Setup now (Sunny's account)

1. On github.com/parksoy, create two **public** repositories named exactly
   `allison-knight` and `karen-knight`. (Free-plan GitHub Pages needs public
   repos, so never commit private notes, school names, birthdates, or contact
   details — everything in the repo is visible.)
2. Put each site's files in its repo (`index.html` at the top level).
   Use relative links inside the site (e.g. `performances.html`, not
   `/performances.html`) so the site keeps working after the transfer.
3. In each repo: Settings → Pages → Source: "Deploy from a branch",
   branch `main`, folder `/ (root)`. Save.
4. After a minute or two the sites are live at the two URLs above.
5. Optional, any time: buy `allisonknightmusic.com` /
   `karenknightmusic.com` (both were available Dec 13, 2026) and set each as
   the custom domain in that repo's Settings → Pages, with the DNS records
   GitHub shows. Hosting and HTTPS stay free.

## Migrate later (each girl, at 13+ or whenever ready)

1. She creates her own GitHub account with her own email and turns on
   two-factor authentication. Pick a username she'll keep — it becomes part
   of her site address.
2. Make sure her account has no repository with the same name
   (`allison-knight` / `karen-knight`).
3. Sunny opens the repo → Settings → scroll to Danger Zone → **Transfer**.
   Type the new owner's username and the repository name to confirm.
4. She gets a confirmation email and must **accept within one day**, or the
   invitation expires (just re-send the transfer if it does).
5. After acceptance she owns the repo: files, history, and settings move
   with it. Sunny is automatically added as a collaborator and can stay on
   as a helper or be removed.
6. In the transferred repo, check Settings → Pages and confirm the site is
   publishing from branch `main`. The new address is
   `https://<her-username>.github.io/allison-knight/` (or `karen-knight`).
7. If a custom domain is attached: re-enter it in the new repo's
   Settings → Pages and verify DNS. The public address
   (allisonknightmusic.com) then never changes, even though the github.io
   address behind it did.
8. Update any local copies: `git remote set-url origin <new repo URL>`.

## Caveats

- GitHub redirects the old **repository** links after a transfer, but does
  **not** redirect the old GitHub Pages address. So
  `parksoy.github.io/allison-knight` stops working once transferred —
  another reason to put the custom domain on before application season and
  share only the domain address.
- Don't create a new repo with the old name under `parksoy` after
  transferring; that permanently deletes the redirects.
- Keep master videos backed up separately (unlisted YouTube embeds on the
  site, originals in family storage). The repo holds only the site files.
