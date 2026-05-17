# Fluência — Deploy from your iPhone

This guide takes you from "files in a zip" to "app icon on your home screen" using only your iPhone. Total time: ~15 minutes the first time.

## What you'll do

1. Get an Anthropic API key (~3 min)
2. Upload these files to GitHub from your phone (~5 min)
3. Connect that GitHub repo to Vercel and deploy (~5 min)
4. Open the URL on your iPhone and add to home screen (~1 min)

You don't need a computer for any of this.

---

## Step 1 — Anthropic API key

1. Open Safari, go to **console.anthropic.com**
2. Sign in (or create an account)
3. Add $5 of credits — that's enough for hundreds of practice sessions
4. Go to **API Keys** → **Create Key** → name it "fluencia"
5. **Copy the key.** It starts with `sk-ant-...`. You won't see it again.

Tip: paste it into your Notes app for now. You'll paste it into Vercel in step 3.

---

## Step 2 — Get the files onto GitHub

GitHub stores your code. Vercel reads from GitHub to deploy.

1. In Safari, go to **github.com** and sign up if you don't have an account (free).
2. Tap **+** (top right) → **New repository**
3. Name it `fluencia` → **Public** → **Create repository**
4. On the empty repo screen, tap **uploading an existing file**
5. **You need the files on your phone.** Two options:
   - **Easiest:** Download the `fluencia-pwa.zip` I'll attach below. Open it in iOS Files. iOS will unzip it for you. You'll see a folder with `public/`, `api/`, `vercel.json`, `package.json`.
   - Tap **choose your files** in GitHub, navigate into the unzipped folder, and select all files (you'll need to do it folder by folder — GitHub's mobile uploader can be fiddly).
6. Once everything's uploaded, tap **Commit changes**.

Result: your repo at github.com/yourname/fluencia should show files like `public/index.html`, `api/chat.js`, `vercel.json`.

---

## Step 3 — Deploy on Vercel

Vercel is the host. Free tier handles this easily.

1. Go to **vercel.com** in Safari → **Sign Up** with your GitHub account (one tap auth)
2. After signup, you'll see "Import Project" → tap **Import Git Repository**
3. Find `fluencia` in the list → tap **Import**
4. Before deploying, scroll down to **Environment Variables** and add:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** paste the `sk-ant-...` key from step 1
   - Tap **Add**
5. Tap **Deploy**

Wait ~60 seconds. When it says "Congratulations", tap **Visit** to get your URL. It'll look like `fluencia-abc123.vercel.app`.

---

## Step 4 — Install on iPhone home screen

1. Open the Vercel URL in **Safari** (not Chrome — Chrome on iOS doesn't support PWA install)
2. Tap the **Share** button (square with up-arrow at the bottom)
3. Scroll down → **Add to Home Screen** → **Add**
4. Done. The Fluência icon is now on your home screen.

When you tap it, it opens full-screen, no browser bars, like a native app.

---

## Step 5 — First session

1. Tap the Fluência icon on your home screen
2. Pick a scenario → tap **Begin**
3. **Important first time:** Safari will ask permission to use the microphone. Tap **Allow**.
4. Tap the mic button to talk, tap again to stop.

---

## When you mess up something

- **No sound out:** iOS sometimes mutes auto-play. Make sure your phone isn't on silent mode (the orange switch on the side).
- **Mic doesn't work:** Settings → Safari → Microphone → Allow. Or Settings → Fluência (if listed) → Microphone → On.
- **API errors:** Check that you added the env var in Vercel and that your Anthropic account has credits.
- **Want to update the code:** Edit on GitHub mobile, commit. Vercel auto-redeploys in ~30 seconds.

---

## Cost reality check

- Vercel: **free** for personal use, plenty of headroom
- GitHub: **free**
- Anthropic API: **~$0.01–0.03 per 10-minute session.** $5 in credits = roughly 200+ sessions = 6+ months of daily use. Top up when needed.

Total ongoing cost: **the cost of API calls only**, which for daily personal use will be a few dollars a month at most.

---

## What to change next

Once it's working and you've used it for a week, things you might want:

- **Add custom scenarios** — open `public/index.html` on GitHub, find the `SCENARIOS` array near the top of the script, copy an existing one and tweak the title, setup, aiRole, and opener. Commit. Auto-deploys.
- **Different language pairs** for Olívia or others — duplicate the project, change the `lang` in speech recognition, adjust the system prompt.
- **Track which corrections repeat** — extend the storage to log every repair across sessions, then surface them in a "weak spots" view.

When you want to do any of these, just send me the change and I'll write it.
