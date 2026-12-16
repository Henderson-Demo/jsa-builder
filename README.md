# Henderson Demolition JSA Builder — installable web app

This folder is a complete, self-contained "installable" web app (a PWA —
Progressive Web App). It's the same JSA Builder, just with the three extra
files a browser needs to treat it like a real app: `manifest.json` (name,
icon, colours), `service-worker.js` (keeps it working with no signal on
site), and the two `icon-*.png` files.

There's no server-side code and nothing to build — it's five plain files.
Put them on any normal web host and it works.

## Step 1 — host it somewhere with HTTPS

Any of these work; pick whichever is easiest for you:

- **Firebase Hosting** (recommended if you're already in the Google
  Workspace/Google Cloud world): free, and `firebase deploy` from this
  folder gives you a `https://*.web.app` URL in under a minute.
- **GitHub Pages**: free, needs a GitHub account. Create a repo, upload
  these 6 files, turn on Pages in the repo's Settings, done.
- **Netlify Drop** (https://app.netlify.com/drop): no account needed at
  all — drag this folder onto the page and it gives you a live URL
  immediately.

Whichever you pick, you need the real `https://...` URL it gives you for
the next steps.

## Step 2 — get it onto the crew's phones

Three options, roughly easiest-for-you to most work:

**A. They just visit the link in Chrome.** After a visit or two, Android
Chrome offers "Add to Home Screen" on its own — or they can tap it manually
from Chrome's ⋮ menu. One tap, and it behaves like an installed app: its
own icon, opens full-screen with no address bar, works offline.

**B. Push it automatically through Google Workspace** (since you're
already on Workspace). If the crew's Android phones are enrolled in
endpoint management (Admin console → Devices → Mobile & endpoints — check
whether their phones are listed there as managed devices), you can add
this as a **Web app** under Admin console → Apps → Web and mobile apps →
Add app → Web app, paste the hosted URL, and assign it to the relevant
group. Enrolled phones get the icon pushed to their home screen with zero
action from each person. If their phones aren't enrolled in endpoint
management yet, that's a separate IT setup step — option A still works
for everyone in the meantime regardless.

**C. A literal installable .apk file**, if you specifically want one to
hand out: go to **pwabuilder.com**, paste the hosted URL in, and it
packages and signs a real Android APK for you on its own servers — no
coding, no Android Studio, a few clicks. Download the APK and share it
however you'd share any file; people install it by opening it (Android
will ask them to allow installs from that source once).

## Notes

- `index.html` is the whole app (self-contained, same one you've been
  using) — don't rename it, `manifest.json` points at it by name.
- Bump the `CACHE_NAME` constant at the top of `service-worker.js` any
  time you update `index.html` and re-host it, so phones that already
  have it installed pick up the new version instead of an old cached copy.
- Nothing here talks to Claude, a Claude account, or any connector —
  it's plain HTML/CSS/JS, the same as any ordinary website.
