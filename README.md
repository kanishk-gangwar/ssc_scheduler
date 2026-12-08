# SSC CGL Class Checklist

A day-by-day tick list of all 553 classes (10 subjects, 30 Nov 2026 – 30 Mar 2027).
Ticks are saved in the browser. When you sign in with Google, they sync across all your devices through Firebase (free plan).

## Files

| File | What it is |
|---|---|
| `index.html` | The page itself |
| `firebase-config.js` | Your Firebase keys. **Fill this in** (step 1) |
| `firestore.rules` | Database rules that let only you read and write your ticks |

## 1. Set up Firebase (free, about 5 minutes)

1. Go to https://console.firebase.google.com and sign in with your **personal** Google account.
2. **Add project.** Name it something like `ssc-scheduler`. You can turn Google Analytics off.
3. **Build → Authentication → Get started.** Under *Sign-in method*, enable **Google** and save.
4. **Build → Firestore Database → Create database.** Choose a location (for example `asia-south1` Mumbai) and **production mode**.
5. In Firestore, open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
6. Click the **⚙ (Project settings)** icon. Under *Your apps*, click the **</>** (Web) icon, give it any nickname, and register it. Don't add Firebase Hosting.
7. Firebase then shows a `firebaseConfig = { ... }` block. Copy those values into `firebase-config.js`, replacing the `PASTE_...` placeholders.

## 2. Host it on GitHub Pages (free)

1. Repository: https://github.com/kanishk-gangwar/ssc_scheduler (public).
2. Click **Add file → Upload files** and upload `index.html` and `firebase-config.js`. `firestore.rules` and this README are optional. Then click **Commit changes**.
3. Go to **Settings → Pages**. Set *Source* to **Deploy from a branch**, *Branch* to **main**, folder **/ (root)**, and save.
4. After a minute or two the site is live at `https://kanishk-gangwar.github.io/ssc_scheduler/`.

## 3. Allow sign-in from your GitHub site

In Firebase, go to **Authentication → Settings → Authorized domains → Add domain** and add `kanishk-gangwar.github.io`.

## 4. Use it

Open the link on your laptop and your phone, tap **Sign in to sync**, and pick the same Google account on both. Ticks now sync between them within a second or two.
On your phone, use *Add to Home Screen* so it opens like an app.

## Notes

- The keys in `firebase-config.js` are meant to be public. The Firestore rules keep your ticks private to your Google account.
- The page (the class list) is publicly visible to anyone who has the link. Your ticks are not.
- If you aren't signed in, ticks stay in that browser only. **Backup code** lets you copy them by hand. Any ticks you made before signing in are added to your account the first time you sign in.
- The free Firebase plan (Spark) is far more than one person needs. There's no billing unless you upgrade.
