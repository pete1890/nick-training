# Nick's Training Tracker — Setup

The app is the **`nick-training` folder** (an `index.html` plus an icon, manifest, and
offline service worker). It works on its own and saves to whatever device opens it.
**No code to write or paste anywhere.** Recommended order: **A** (try it) → **C** (put it
on a web link) → **B** (turn on sync, once per phone).

---

## A. Use the app right now (no setup)

Open `index.html` in a browser on your computer to try it.

- Toggle **Nick / Peter** top-right.
- Pick the **week** and **day**.
- Tap an exercise to open it, type **reps** and **weight** for each set, tap the green
  **✓** when the set's done — the **rest timer** starts automatically and buzzes when time's up.
- **History** tab = sessions, sets, total volume, and **Export CSV** (open that in Excel/Sheets anytime).
- **Plan** tab = week layout, how to add weight, the 11-week calendar, and the sync box.

Everything saves on that device. To share across phones, do Part B.

---

## B. Turn on multi-device sync — ~5 minutes, once, no code

You only need to create a free Firebase database and copy **one URL** into the app.
(Firebase is Google's free app database. No credit card.)

1. Go to **https://console.firebase.google.com** and sign in with your Google account.
2. Click **Create a project** (or "Add project").
   - Name it anything, e.g. `nick-training`. Click **Continue**.
   - If it asks about Google Analytics, toggle it **off** → **Continue** → **Create project**.
   - Wait ~30 sec, then **Continue**.
3. In the left sidebar click **Build → Realtime Database**.
4. Click **Create Database**.
   - Location: pick the closest one (e.g. United States) → **Next**.
   - Choose **Start in test mode** → **Enable**.
5. You'll now see a box with a URL at the top that looks like:
   `https://nick-training-default-rtdb.firebaseio.com/`  ← **copy that whole URL.**
6. Open the app → **Plan** tab → paste the URL into the sync box → tap **Connect**.
   The dot at the top should turn green (**● synced**).
7. On Nick's and Peter's phones: open the app, Plan tab, paste the **same URL**, Connect. Done —
   all three now share one database, updating within ~15 seconds of each other.

### One more 20-second step so it doesn't stop working after 30 days
Test mode auto-expires in 30 days. To make it permanent:
1. In Realtime Database, click the **Rules** tab.
2. Select everything in the box and replace it with exactly this, then click **Publish**:

   ```
   { "rules": { ".read": true, ".write": true } }
   ```

That's the only "code" anywhere, and it's two lines you paste into a web box — no files.

---

## C. Put it on the phones (install as a real app) — GitHub Pages, ~5 minutes

Free, permanent link, no password gates. All done in the browser by dragging files — no
command line, no code editing.

1. **Account:** go to **https://github.com/signup** and make a free account (skip if you
   have one). Verify your email.
2. **New repository:** go to **https://github.com/new**.
   - Repository name: **`nick-training`**
   - Set it to **Public**.
   - Leave everything else unchecked. Click **Create repository**.
3. **Upload the app files:** on the new repo page, click the **"uploading an existing file"**
   link (or **Add file → Upload files**). Then, on your computer, open the `nick-training`
   folder, select **the files inside it** (index.html, manifest.webmanifest, sw.js,
   icon-192.png, icon-512.png, apple-touch-icon.png) and drag them onto the page.
   ⚠️ Drag the **files**, not the folder, so they land at the top level.
   - Click **Commit changes**.
4. **Turn on Pages:** in the repo, click **Settings** (top right) → **Pages** (left sidebar).
   - Under **Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.
5. Wait ~1–2 minutes, then refresh that Pages screen. It'll show:
   **"Your site is live at `https://<your-username>.github.io/nick-training/`"** — copy that link.
6. Text the link to yourself, Nick, and Peter.
7. On each phone, open the link in **Safari (iPhone)** or **Chrome (Android)**, then:
   - iPhone: **Share → Add to Home Screen**.
   - Android: **⋮ menu → Install app / Add to Home screen**.
   It gets the green dumbbell icon and opens full-screen like any app.
8. On each phone, do **Part B step 6** once (paste your Firebase URL, Connect). After that,
   all three are logging into the same shared data.

> **Updating later:** when I change the app, you replace the files in the repo
> (**Add file → Upload files**, drag the new versions, Commit). GitHub redeploys in a minute
> and every phone picks up the new version. I'll tell you exactly which files changed.

### Good to know
- **Privacy:** with the open rule above, anyone who had your exact database URL could read
  the data. It's just workout logs and the URL isn't public, so we're intentionally leaving
  it open for simplicity — no password needed.
- The app keeps working with no signal at the gym; it pushes whatever's pending once it
  reconnects. Conflicts resolve by **most-recent edit wins**, per individual set.
- **Install icon:** the green dumbbell + "NICK" icon shows up once you've hosted it (Part C)
  and added it to the home screen — not when opening the raw file.
