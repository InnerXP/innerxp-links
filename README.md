# innerxp-links

App/Universal Link association files for **app.innerxp.ai**, the result page behind the auth
links, the Resonance Link's fallback page, the Sign in with Apple return hop Android needs, and the
public pages the stores link to — the terms, the privacy policy and the account-deletion page.
Netlify deploys this repository on push to `main`; the site serves nothing else.

The host exists so that a Firebase auth action link —
`https://app.innerxp.ai/auth/action?mode=…&oobCode=…` — opens the InnerXP app instead of a
browser. Both platforms resolve the association file on the **host of the link itself**, which is
why these files and the action URL cannot live on different hosts, and why they are here rather
than on the apex `innerxp.ai` (the landing page).

| File | Platform | Keys on |
|---|---|---|
| `.well-known/apple-app-site-association` | iOS | Apple Team ID + App ID |
| `.well-known/assetlinks.json` | Android | `applicationId` + SHA-256 signing fingerprints |

## Two things that must not break

**No file extension on `apple-app-site-association`, and both files must be served as
`application/json`.** That is what [`netlify.toml`](netlify.toml) is for. A wrong Content-Type is
the usual reason Universal Links fail with no error anywhere.

**No redirects on either path.** Android follows none when checking `assetlinks.json`.

The same goes for `/auth/action`, which is why the page is `auth/action.html` and **not**
`auth/action/index.html`: a directory would make Netlify answer the link's own URL with a `301` to
the trailing-slash form. It works — the query string survives and both platforms match the
association against the original URL — but it puts a redirect on the one path a mail link lands
on, for nothing.

## Current state

The identifiers listed are the **final** ones (`ai.innerxp.lumo` / `ai.innerxp.lumo.dev` under
Apple Team `Y95T9S7BHF`). The app is being renamed onto them from the previous
`com.olearis.innerxp*` namespace; until that rename ships, an installed build presents a different
identifier and the links will still open the browser. Nothing here has to change when it does.

The Android fingerprints are the **debug** keystore (dev flavor, local builds) and the **upload**
keystore. Once the app is enrolled in Play App Signing, the *app signing* SHA-256 from Play
Console → App integrity must be **added** here: an app distributed through Play presents Google's
certificate, not ours, so that entry is listed alongside rather than replacing these.

`/auth/action` is served by [`auth/action.html`](auth/action.html) — see below.

## The result page — `/auth/action`

The web half of the auth action links, and only ever the **fallback**: on a device with the app
installed and the association above live, the OS opens the app and this page never loads. It runs
on a desktop, or on a phone without the app.

One static file, no framework and no build step. It calls Google's Identity Toolkit REST API
directly rather than loading the Firebase JS SDK — two endpoints are all it needs, and a static
page keeps this repository free of anything that could shadow `/.well-known/*`.

| `mode` | What it does |
|---|---|
| `verifyEmail` | `accounts:update` with the `oobCode`, then reports the outcome |
| `resetPassword` | verifies the code **first**, then shows the password form, then `accounts:resetPassword` |
| none, and no code | *All set* — the page was opened as the **continue** URL (below) |
| anything else, or a `mode` with no code | generic failure |

Five outcomes, each in DE and EN: verified · link expired or already used · password set · all set
· generic failure. An invalid, expired and already-spent code are one outcome on purpose — Firebase
tells them apart and the reader cannot, and all three mean the same thing: ask for a new link.

**On a desktop the page is reached with no code at all, and that is a success** (KAN-199). The
mailed link is `https://<linkDomain>/__/auth/links?link=…`, and in a desktop browser Firebase sends
it on to **its own** handler, `<project>.firebaseapp.com/__/auth/action`. That handler spends the
code itself and, only once the action has succeeded, offers *Continue* to the continue URL — this
page, bare: no `mode`, no `oobCode`. Until 2026-12-14 the page read a missing code as a failure and
told a reader whose e-mail had just been verified that something went wrong. The bare address says
nothing about which action finished, so the copy fits both: *"All set. Open Jumy and sign in to
continue."* The `verifyEmail` and `resetPassword` rows above still run when a link reaches this
page with its code — a hand-built link, or a backend-composed one.

**The reset code is verified before the form is drawn.** A dead link should say so rather than let
someone choose and confirm a password and only then be told it was never going to work.

**Language** comes from the `lang` parameter Firebase appends, falls back to the browser's, and can
be switched by hand in the footer. The copy is taken verbatim from the app's own `.arb` files, so
the page and screens 4.3 / 4.6 / 4.7 say the same thing in the same voice; the design tokens mirror
`docs/DESIGN_SYSTEM.md`. Keep both in agreement — when the app's copy changes, this changes too.

**The API key** normally comes from the `apiKey` parameter Firebase puts on the handler URL, so the
page uses whichever project sent the mail and needs no key of its own. The hardcoded fallback
exists only so the page can be opened by hand for testing, and points at the dev project — refresh
or drop it once the apps are re-registered under `ai.innerxp.lumo*`.

**The fonts are self-hosted**, like every other page here: until 2026-12-01 this page loaded them
from Google Fonts, which hands each visitor's IP address to Google and would have had to be named
in the privacy policy. It sets three faces — Hanken Grotesk 400, Space Grotesk 400 and 700 — and
declares only those. `fonts/SpaceGrotesk-Regular.woff2` came with it, cut the way the Bold file was
(see *Deleting an account*): the `wght` 400 instance of the app's variable font, subset to
`SpaceGrotesk-Medium.woff2`'s character set.

## The Resonance Link — `/r/<code>`

An invitation (spec 3.8 *Referral*, KAN-84): `https://app.innerxp.ai/r/<code>`. Where the app is
installed the OS opens it and this page never loads — the AASA claims `/r/*` and the Android app's
manifest claims `pathPrefix="/r/"`. Everywhere else, [`netlify.toml`](netlify.toml) answers
`app.innerxp.ai/r/<code>` with a **302** to `get.innerxp.ai/r/<code>`, the landing subdomain, and
there rewrites the path to [`referral.html`](referral.html) with a **200**, so the browser keeps
`/r/<code>` and the page reads the code off its own path. `get.innerxp.ai` is a domain alias of
this Netlify site — a `CNAME` to `innerxp-links.netlify.app` in the `innerxp.ai` zone — and has
served since 2026-10-07. The full plan is
[`docs/REFERRAL_FLOW_PLAN.md`](https://github.com/Olearis-InnerXP/innerxp-mobile/blob/develop/docs/REFERRAL_FLOW_PLAN.md)
in the mobile repo.

**The AASA entry is live since 2026-10-07, so the app must handle `/r/`.** An installed build
without the `/r/:code` route opens a tapped link on "Page Not Found". The route landed in the
mobile repo on 2026-10-05 (F3); a tester on a build older than that should update. Apple's CDN
picks the entry up on its own schedule, so for a while an installed app may still leave the link
in Safari.

What the page does with the code, and nothing else:

- **The Play button carries it** as the store's referrer —
  `…/details?id=<package>&referrer=code%3D<code>` — and the app reads it on its first launch
  through Google's Install Referrer API (F6).
- **The *Open* button carries it back to the app** after an iOS install (F7). It is drawn **only
  on a host other than `app.innerxp.ai`**: iOS will not open an app from a link to the domain the
  reader is already on, so on this host the button would do nothing. That is the whole reason for
  the 302 — it puts the reader on `get.innerxp.ai`, where the button points back at
  `app.innerxp.ai/r/<code>` and is a real universal link.
- **Apple's Smart App Banner carries it too**, once the App Store is on (below):
  `<meta name="apple-itunes-app" content="app-id=6799005967, app-argument=https://app.innerxp.ai/r/<code>">`.
  Its *Open* is a second way back into the app after an iOS install. Safari reads the banner as
  the page is parsed, so the page writes it into `<head>` from an inline script rather than adding
  it later.
- **It is never rendered.** The page says nothing about who sent the link, and the code goes only
  into the three URLs above, encoded and checked against the shape the server mints
  (`[a-z0-9-]{3,40}`). Anything else is dropped.

**Which app it installs.** Dev and prod share the link's host, so the path cannot say which
backend minted the code. The page installs the **prod** app (`ai.innerxp.lumo`), and
**`?app=dev` installs the dev app** (`ai.innerxp.lumo.dev`) — the only one whose backend can
redeem a dev code. **The dev backend adds the query itself**: its `REFERRAL_LINK_BASE_URL`
defaults from `APP_ENV`, so a dev link reads `https://app.innerxp.ai/r/<code>?app=dev` and a prod
link `https://app.innerxp.ai/r/<code>`. Netlify carries the query through the 302, and the app
reads only the path, so nothing changes where the app is installed. Any other value is the default.
A dev link shared before the backend began adding the query has none, and its fallback installs
the prod app — open the share screen again for a marked link.

**Each store's button shows where it can install something**: Google Play everywhere but an iPhone
or iPad, the App Store everywhere but Android. The *Open* button and the hint are unaffected.

What is still to switch on, all of it in the `REFERRAL` block at the top of
[`referral.html`](referral.html):

1. **The App Store, at release.** `APP_STORE_LIVE` is `false` until version 1.0 of the prod app
   (`6799005967`) is on sale: before that its listing answers 404, so the App Store button and the
   banner stay off. Setting it to `true` turns both on. Until then an iPhone visitor without the
   app sees only the sentence and *Open Jumy* — beta testers install through TestFlight.
2. **The Play listing is not public yet** (internal testing), so the Play button installs for
   signed-in testers only and answers *not found* to everyone else. Nothing here changes when it
   goes public.
3. **Plain buttons stand in for the official store badges**, and the copy is dev copy: no frame
   draws this page.

The fonts are self-hosted from [`fonts/`](fonts/), as on the other pages, never Google Fonts.

## Deleting an account — `/delete-account`

The public page Google Play requires of an app that lets people create an account
([KAN-188](https://innerxp.atlassian.net/browse/KAN-188)): how to delete the account in the app,
how to ask for it without the app, what is deleted and what is not. The prod app's Data safety
form links `https://app.innerxp.ai/delete-account`. Spec Part 7 names `innerxp.ai/delete-account`,
which is the landing page's host, not this one — a redirect there is the landing page's to add.

Served by [`delete-account.html`](delete-account.html). Netlify answers `/delete-account` with the
file itself — a 200, no redirect — as it does `/terms` and `/privacy`.

- **It is drawn in the app's look**, like `auth/action.html` and `referral.html`: the tokens mirror
  `docs/DESIGN_SYSTEM.md` in the mobile repo, the top of the page is the app's Delete Account
  screen, and the steps show the two header glyphs and the labels the reader will actually tap.
  No frame draws it.
- **Every label in a chip is the app's own string** — `settingsPrivacy`, `dataPrivacyDeleteTitle`,
  `deleteAccountConfirmWord`, `deleteAccountCta`, `dataPrivacyExportTitle` in `app_de.arb` /
  `app_en.arb`. When the app renames one, this page changes with it.
- **What it says is deleted is what `DELETE /v1/me/data` deletes**: the account row and every table
  that cascades from it, the stored replies, the billing events, then the Firebase identity — in
  the one call the app makes when the user confirms, which is why the page says *right away*. The
  one month for an e-mail request is the GDPR's outer limit (Art. 12(3)). The backup and log line is
  general on purpose: the periods are legal's to state.
- **One language at a time.** A script in `<head>` picks it before the first paint — `#de` / `#en`,
  then `?lang=`, then the browser's languages, then English — and the switch in the header changes
  it in place. Without JavaScript both languages stand one under the other and the switch is two
  anchors.
- **The fonts are self-hosted**, never Google Fonts. `fonts/SpaceGrotesk-Bold.woff2` is the
  `wght` 700 instance of the app's own variable font (`assets/fonts/SpaceGrotesk-Variable.ttf`,
  version 2.000 like the Medium file), cut with fontTools to the character set
  `SpaceGrotesk-Medium.woff2` carries.

## Sign in with Apple on Android — `/auth/apple/callback`

Served by [`netlify/functions/apple-callback.mjs`](netlify/functions/apple-callback.mjs), the one
piece of this site that is not a static file.

Android has no native Apple sheet. The app opens Apple's web OAuth flow in a Chrome Custom Tab and
Apple **POSTs** the result (`response_mode=form_post`) to the Return URL on the Services ID
`ai.innerxp.lumo.signin.dev`. A form POST cannot re-enter an Android app, so this endpoint
answers `307` to

```
intent://callback?<the same body>#Intent;package=<applicationId>;scheme=signinwithapple;end
```

which resolves to `SignInWithAppleCallback` in the app's manifest.

**It verifies nothing, and must not start.** The `id_token` it forwards is verified by the API's
`/v1/auth/provider-precheck`, which re-derives the address and the nonce from the signature. A
second opinion here could only ever disagree with a verified one.

**`state` names the package, and is allowlisted.** Dev and prod are separate installs under
separate ids, and one endpoint serves both — so the app sends its own applicationId out in `state`
and Apple echoes it back. Since it arrives from a browser it is a request, not an instruction: the
function accepts only `ai.innerxp.lumo` and `ai.innerxp.lumo.dev`. **Add a flavor here** if one is
ever added to the app, or its sign-in returns `400`.

**One string in three places, compared literally by Apple:** the Return URL on the Services ID,
`APPLE_REDIRECT_URI` in the app's `env/*.json`, and `config.path` at the bottom of the function.

**One Services ID per environment, sharing this one endpoint.** A Services ID is grouped under
exactly one *primary App ID*, and Apple derives the user's `sub` from that grouping — so a prod
build authorizing through a Services ID grouped under the **dev** App ID would give the same
person a different `sub` on Android than on iOS. Dev is `ai.innerxp.lumo.signin.dev` under
`ai.innerxp.lumo.dev`; `ai.innerxp.lumo.signin` is reserved for prod under `ai.innerxp.lumo`.
Both register **this same Return URL**, which costs nothing here: the function routes on `state`,
never on which Services ID the request came from.

### Setting it up per environment

**Dev is done and green as of 2026-08-10** — an Android debug build of the `dev` flavor signed in with Apple end to end through this endpoint. The list below is what prod will need (BE-3), and the record of what dev took.

1. **Register the domain and the Return URL** on the environment's Services ID — for dev,
   `ai.innerxp.lumo.signin.dev` (Apple Developer → Identifiers → Services IDs → *Sign in with
   Apple* → Configure): domain `app.innerxp.ai`, Return URL
   `https://app.innerxp.ai/auth/apple/callback`. The Return URL field wants the **full https
   URL**, not the Services ID — Apple rejects anything else with *"There is a problem with the
   request entity"*.
2. ~~Host Apple's domain-verification file.~~ **Not needed — established by running it,
   2026-08-10.** The sources disagree: Apple's own help says *"You don't need to upload a file on
   your server to complete the registration process for domains and subdomains"*, while
   third-party guides as recent as May 2026 present
   `/.well-known/apple-developer-domain-association.txt` as mandatory for any web flow. With the
   configuration saved, an Android debug build signed in end to end while that path answered
   **404**. It is deliberately not hosted: a verification file nothing reads is a claim about the
   setup that nothing checks. If a future domain, or a re-created Services ID, starts refusing the
   redirect, that is when it earns its place — and note that re-creating a Services ID regenerates
   the file's contents, so an old one would not have helped anyway.
3. ~~Add the Services ID to the API's `APPLE_OAUTH_AUDIENCES`.~~ **Done 2026-08-10** — the dev
   API carries `ai.innerxp.lumo.dev,ai.innerxp.lumo.signin.dev`. The web flow mints its token against
   the **Services ID**, not the bundle id, so `aud` differs by platform for the same user, and
   until this landed every Android sign-in would have failed the precheck with a perfectly valid
   token. `prod` needs the same when that project is stood up.

## Checking it

```bash
curl -sI https://app.innerxp.ai/.well-known/assetlinks.json               # 200, application/json, no redirect
curl -sI https://app.innerxp.ai/.well-known/apple-app-site-association    # same, and lists /r/*
curl -sI https://app.innerxp.ai/r/aurora-42 | grep -iE '^(HTTP|location)'  # 302 → https://get.innerxp.ai/r/aurora-42
curl -s -o /dev/null -w '%{http_code}\n' https://get.innerxp.ai/r/aurora-42   # 200, the fallback page
curl -s -o /dev/null -w '%{http_code}\n' https://app.innerxp.ai/delete-account   # 200, the deletion page

# The Apple callback: a valid state redirects, an unknown one refuses
curl -si -X POST https://app.innerxp.ai/auth/apple/callback \
  -d 'state=ai.innerxp.lumo.dev&code=test&id_token=test' | head -5   # 307 → intent://…
curl -so /dev/null -w '%{http_code}\n' -X POST https://app.innerxp.ai/auth/apple/callback \
  -d 'state=com.example.other&code=test'                             # 400

# Google's validator reads the statements the way Android does
open 'https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://app.innerxp.ai&relation=delegate_permission/common.handle_all_urls'
```

Apple's CDN caches the AASA aggressively; deleting and reinstalling the app is the way to force a
fresh fetch.

Deploy released by InnerXP, 2026-10-07 (repo public)
