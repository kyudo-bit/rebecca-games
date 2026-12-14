# Rebecca Games website

The public pages for Rebecca Games' Android games, served with GitHub Pages.

- `index.html`: the Rebecca Games home page
- `gaon-to-glory/index.html`: the Gaon to Glory page
- `gaon-to-glory/privacy.html`: the Gaon to Glory privacy policy (English and Hindi)

Support: rebeccagames.help@gmail.com

## Publishing (GitHub Pages)

1. On github.com, create a new **public** repository named `rebecca-games` (no README, no licence).
2. Push this folder to it:

       git remote add origin https://github.com/<github-name>/rebecca-games.git
       git push -u origin main

3. In the repository: **Settings > Pages > Build and deployment**: Source "Deploy from a branch",
   branch `main`, folder `/ (root)`, Save. After a minute or two the site is live.
4. Privacy policy link for Play Console (App content > Privacy policy, and the store listing's
   website):

       https://<github-name>.github.io/rebecca-games/gaon-to-glory/privacy.html

## app-ads.txt (later, with the real AdMob account)

AdMob looks for `app-ads.txt` at the root of the developer website's domain. A project site like
this one lives under `/rebecca-games/`, so the file must go into a separate repository named
`<github-name>.github.io` (its root), with the line from AdMob:
`google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`, and the Play listing's website must
then be `https://<github-name>.github.io`.
