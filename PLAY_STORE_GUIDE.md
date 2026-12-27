# Google Play Console Upload Guide — NEETCrack AI

1. **Create Play Console Account:** Go to https://play.google.com/console ($25 one-time fee + ID verification).
2. **Create App:** Click **Create app** -> Name: `NEETCrack AI`, App type: `App`, Free/Paid: `Free`.
3. **Complete Policy & Store Listing:**
   - **Privacy Policy URL:** `https://mohammad-7600.github.io/NEETCRACK-AI/privacy-policy.html`
   - **App Icon:** Upload `icon-512.png`
   - **Screenshots:** Upload 2-4 mobile screenshots of your live app
4. **Upload `.well-known/assetlinks.json`:** From your PWABuilder Google Play package zip, copy `assetlinks.json` into `.well-known/assetlinks.json` in your GitHub repo so the app opens full-screen without a Chrome URL bar.
5. **Closed Testing (14 Days / 12 Testers):** Go to **Testing -> Closed testing -> Create new release**, upload the `.aab` file from your PWABuilder package, add at least 12 testers' emails, and keep them opted-in for 14 continuous days before applying for Production access.
