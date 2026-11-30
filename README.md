# Bloom – meal plan for her iPhone (no Xcode, no App Store)

Bloom is a web app she installs on her home screen. It opens full-screen like a normal app,
works offline, and stores everything only on her iPhone.

## 1. Put it online for free (GitHub Pages, ~5 minutes, once)

1. Open **GitHub Desktop** → *File* → *Add Local Repository…* → choose this `bloom` folder.
2. It says the folder isn't a repository yet → click **create a repository** → **Create Repository**.
3. Click **Publish repository**. **Untick “Keep this code private”** (free GitHub Pages needs a public repo;
   only the app's code is public, never her data) → **Publish**.
4. In your browser open the repo on github.com → **Settings** → **Pages** →
   *Source*: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → **Save**.
5. After 1–2 minutes the app is live at: `https://YOUR-GITHUB-NAME.github.io/bloom/`

## 2. Install on her iPhone

1. Open that link in **Safari** (must be Safari).
2. Tap **Share** (square with arrow) → **Add to Home Screen** → **Add**.
3. Open Bloom from the home screen. In **Setup** add her name, your note and food preferences.

## 3. Turn on meal reminders (once)

In Bloom → **Setup** → **Add reminders to Calendar** → tap **Add All**.
She gets six reminders a day in the iPhone Calendar (07:00, 10:00, 12:30, 15:30, 18:30, 21:00).
Different times? Change them in Setup and tap **use my times**, or simply move the events in the Calendar app.

Tip: if reminders don't pop up, check iPhone Settings → Calendar → *Default Alert Times* / Notifications → Calendar.

## Updating the app later

When you get a new version from Claude, replace the files in this folder, then in GitHub Desktop:
**Commit to main** → **Push origin**. Her phone picks up the update next time she opens Bloom (with internet).
Her data is kept.

## Backup

Data lives only on her phone. In Setup → **Copy backup** now and then and paste it into Notes.
If she gets a new phone: install Bloom again, Setup → **Restore from backup**, paste.

---
General nutrition information, not medical advice.
