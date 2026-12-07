# UFE Academic Planner – website files

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `config.js` | Your Supabase details (accounts, sync, Moodle) |
| `manifest.webmanifest`, `sw.js`, `icon.svg`, PNG icons | Home-screen install, offline use, notifications, the app icon |
| `supabase/setup.sql` | Creates the planner table (run once in Supabase) |
| `supabase/leaderboard.sql` | Creates the leaderboard table (run once in Supabase) |
| `supabase/moodle-calendar/index.ts` | Small server function that reads Moodle calendars |

Without `config.js` filled in, the app still works, but everything is saved on the device only.

---

## Turn on accounts, sync and Moodle (one-time, about 15 minutes, free)

### 1. Create a Supabase project
1. Go to **supabase.com** → **Start your project** → sign in with your GitHub account.
2. Click **New project**. Name: `ufe-planner`. Set a database password and save it somewhere.
   Region: **Northeast Asia (Seoul)** or **(Tokyo)**. Click **Create new project** and wait 1–2 minutes.

### 2. Create the database table
1. Left menu → **SQL Editor** → **New query**.
2. Open `supabase/setup.sql`, copy everything, paste it in, click **Run**. You should see "Success".

### 2b. Create the leaderboard table
1. **SQL Editor** → **New query**.
2. Open `supabase/leaderboard.sql`, copy everything, paste it in, click **Run**. You should see "Success".

### 3. Sign-in settings
1. Left menu → **Authentication** → **Sign In / Providers** (may be called **Providers**) → **Email**.
   Make sure Email is **enabled**, switch **Confirm email** **off**, and click **Save**.
   (Supabase's free email sending is limited to a few emails per hour, so confirmation emails would block sign-ups.)
2. **Authentication → URL Configuration**: set **Site URL** to `https://ipfli.github.io/ufe-planner/`
   and add the same address under **Redirect URLs**. Save. (Needed for "Forgot password?" emails.)

### 4. Add the Moodle function
1. Left menu → **Edge Functions** → **Deploy a new function** → **Via Editor**.
2. Name it exactly `moodle-calendar`.
3. Delete the example code, paste everything from `supabase/moodle-calendar/index.ts`, click **Deploy**.
   Leave **Verify JWT** switched on.

### 5. Connect the app to Supabase
1. In Supabase: **Project Settings → Data API** → copy the **Project URL**.
2. **Project Settings → API Keys** → copy the **anon public** key (it starts with `eyJ…`; if your project only
   shows new keys, open the **Legacy API Keys** tab, or use the **publishable** key).
3. On GitHub, open `config.js` → click the ✏️ pencil → paste the two values between the quotes → **Commit changes**.

```js
window.UFE_CONFIG = {
  supabaseUrl: 'https://abcdefgh.supabase.co',
  supabaseAnonKey: 'eyJhbGciOi...'
};
```

These two values are meant to be public. The database rules from step 2 only let each student read and change their own planner.

### 6. Test
Open `https://ipfli.github.io/ufe-planner/` in a private/incognito window → the welcome screen now has an
account step → create an account → connect Moodle → open the same link on your phone and sign in.

---

## Publish / update on GitHub Pages
Upload all files (keep the `supabase` folder too) → **Commit changes**. GitHub rebuilds the site in about a minute.
When you upload a new version, also change the `CACHE` line in `sw.js` to a new name (`ufe-planner-v7` → `ufe-planner-v8`).

## Points, streaks and the character
- **Points:** finishing a task +10 (+5 more if it's done before the deadline), each step +2, each focus round +5, every 7 days in a row +20.
  At most 200 points count per day. Un-ticking a task takes its points back.
- **Levels:** level 2 at 30 points, level 3 at 90, level 5 at 300, level 12 at 1,980, level 20 at 5,700. Each level unlocks new hair, outfits,
  colours, glasses, extras or backgrounds for the character. Skin tones and basic styles are always free.
- **Streak:** any day you finish something counts. Every 7-day streak earns a shield (you can hold 2); a shield covers one missed day.
- **Leaderboard:** only students who press **Join leaderboard** appear. Others see their display name, character, program, year, level,
  streak and points, never their tasks or courses. Only signed-in users can see the list. Weekly points reset every Monday.
- Points are counted in the app, so a student who knows how could fake theirs. The database caps weekly points at 1,600, which is
  fine for a class project; a real launch would move the points calculation onto the server.

## Good to know
- **Passwords:** students create a new password for the planner. The app never asks for Moodle, Infosys or Microsoft passwords.
- **Moodle:** each student pastes their own private Moodle calendar link once. Deadlines refresh when the app opens
  (at most every 30 minutes) or with **Settings → Update now**. The link is stored only in that student's account.
- **Sync:** whichever device changed the planner last wins. If two devices are edited offline at the same time,
  the later one replaces the earlier one.
- **Free limits:** Supabase's free plan is plenty for a class project. Free projects pause after a week with no
  activity; open the Supabase dashboard and click **Restore** if that happens.
