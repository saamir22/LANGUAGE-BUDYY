# Language Buddy 🦉

A friendly, offline-first language learning app. Learn the starter words of **28 languages**
(including Sanskrit, Hindi and English), practise with flashcards and quizzes, and chat with
**LearnMore**, your built-in language tutor.

No installation, no build step, no account server. Everything runs from static files and saves
your progress in this browser.

## Run it

Double-click `index.html` (or open it in any modern browser).

That's it. The app works from a `file://` path: no Node.js, npm or web server required.
Chrome, Edge, Firefox and Safari are supported.

## Accounts

Accounts are **local profiles on this device**, not cloud accounts:

- Create a profile with a display name, username and password.
- Guest mode lets you try everything; creating an account from guest mode keeps your progress.
- Switch between profiles on the Profile page. Each profile has separate progress, XP and streaks.
- Passwords are salted and hashed with WebCrypto SHA-256 (with a fallback for older browsers).
  They never leave the device — but they are only as safe as the browser profile, so
  **don't reuse a real password**.
- Export/import a progress file from the Profile page to move or back up your data.

Data is stored under the `language-buddy.v2` key in `localStorage`. Older `language-buddy.v1`
data is migrated automatically into a Guest profile.

## LearnMore — the tutor

LearnMore works **fully offline** from the built-in language packs:

- Translate words and short phrases, including across several languages at once
- Explain meanings, pronunciation and scripts
- Facts about languages, regions and writing systems
- Guided conversation practice, quick quizzes, study coaching and progress summaries
- Typo tolerance (“watter” → water) and word-of-the-day

### Optional: connect real AI

Want open-ended answers, grammar explanations and free-form conversation? Add your own API key:

1. Open **Profile → LearnMore AI** (or the ⚙️ button in the LearnMore drawer).
2. Pick a provider:
   - **OpenAI** — `gpt-4o-mini`
   - **Google Gemini** — `gemini-2.0-flash` (AI Studio has a free tier)
   - **OpenRouter** — `openrouter/auto` (one key, some free models)
   - **Custom endpoint** — any OpenAI-compatible chat API
3. Paste the key and press **Save AI settings** (or **Test connection**).
4. Flip **Use online AI in LearnMore** on.

Your key is stored only in this browser and sent directly to the provider you choose — never to
any Language Buddy server (there isn't one). Anyone using the same browser profile could read it,
so use a limited key and remove it when you're done.

If the key is rejected or the network fails, LearnMore automatically falls back to its built-in
answers and turns online mode off.

### Shared demo key (for a class project)

`config.js` can include a **shared** key so every visitor can chat without any setup. It is **empty by default**; paste a fresh free-model key to enable the class demo:

```js
window.LB_DEMO_AI = {
  provider: "openrouter",
  key: "sk-or-v1-...",
  model: "openrouter/free"
};
```

The app seeds this into a new visitor's settings automatically and shows a “Class demo mode”
banner in Profile → LearnMore AI. Visitors can still paste their own key or remove it.

**This file is public once hosted** — anyone can read the key from the page source. Use a key
limited to free models, and revoke/rotate it after the demo. Free OpenRouter models allow roughly
50 requests a day on accounts without credits, so if the shared key runs out, LearnMore falls back
to the offline tutor (and pauses online mode after three failures to keep replies fast). For a
long-lived site, put the key behind a small serverless proxy instead of in `config.js`.

## Learning features

- 28 language packs with 20 starter words each: greetings, polite words, water, food, family,
  numbers and first phrases
- Native script, romanisation and text-to-speech pronunciation
- Word lists with search, regions and categories; mark words as learned for +5 XP
- 3D flashcards with keyboard shortcuts (`Space` flip, `1` again, `2` got it, `S` sound)
- 10-question quizzes with streaks, accuracy, results and missed-word review
- XP, levels, daily streaks, achievements and a weekly activity chart
- Light/dark theme, saved per device

## Project layout

```
index.html      page shell and LearnMore drawer
config.js       optional shared demo AI key (public if hosted)
styles.css      design system, light/dark themes, responsive layout
data.js         28 language packs, categories, regions, facts
js/core.js      storage, accounts, hashing, XP/streaks, achievements, toasts
js/ai.js        optional online AI providers and request handling
js/learn.js     LearnMore tutor (offline answers + online bridge)
js/views.js     home and language pages
js/study.js     flashcards, quizzes, results, profile, router
js/app.js       event wiring, forms, keyboard shortcuts, boot
```

All scripts are classic `<script>` tags in dependency order — no modules, no bundler.

## Host it

The app is pure static files, so any static host works. Easiest: **Netlify Drop**.

1. Go to <https://app.netlify.com/drop> and sign in (free).
2. Drag `language-buddy-site.zip` (or the `language-buddy` folder) onto the page.
3. Netlify gives you a live URL like `https://your-name.netlify.app` — done.
   Rename it under **Site configuration → Change site name**.
4. To update later, open the site's **Deploys** tab and drag a new zip/folder.

**Do not put a private key in the files before uploading.** The optional demo key in `config.js`
is public by design (see above); any key you want to keep private belongs in a serverless proxy,
never in the static files. Accounts and progress stay per-visitor in their browser.
