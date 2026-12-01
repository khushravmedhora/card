# Khushrav Medhora — Free NFC Digital Business Card

A zero-subscription, high-contrast digital business card built for NTAG215 NFC cards. Works natively on both **iOS** and **Android** with one-tap **Save Contact** (`.vcf`) and a built-in **QR Code** fallback.

## Files

- `index.html` — The complete mobile-first business card page.
- `khushrav-medhora.vcf` — Standard vCard 3.0 contact file downloaded when someone taps **Save Contact**.

---

## How to Host It 100% Free (GitHub Pages — Recommended)

GitHub Pages gives you a permanent free HTTPS URL and lets you update your card anytime from your browser or phone without rewriting your NFC cards.

1. Create a free account at [github.com](https://github.com) (if you don't have one).
2. Click **New Repository**, name it `card` (or `nfc`), keep it **Public**, and click **Create repository**.
3. Click **uploading an existing file** and drag-and-drop both `index.html` and `khushrav-medhora.vcf`, then click **Commit changes**.
4. Go to **Settings → Pages**:
   - Under **Source**, choose **Deploy from a branch**.
   - Select branch `main` and folder `/ (root)`, then click **Save**.
5. After ~1 minute, your card will be live at:
   `https://<your-github-username>.github.io/card/`

*(Alternative: Drag and drop this whole folder into [app.netlify.com/drop](https://app.netlify.com/drop) for an instant free URL.)*

---

## Program Your NTAG215 Cards

1. Download **NFC Tools** (free on iOS & Android).
2. Open **NFC Tools → Write → Add a record → URL / URI**.
3. Paste your live URL (e.g., `https://<username>.github.io/card/`).
4. Tap **Write** and hold your NTAG215 card against your phone's NFC antenna until you see the checkmark.
5. *(Optional)* Under **Other → Set password**, add a password so nobody else can overwrite your card while still allowing you to edit it later.

---

## Adding Your Portfolio (or Email) Later

1. Open `index.html` and find the `PROFILE` block near the bottom:
   ```js
   const PROFILE = {
     name: "Khushrav Medhora",
     role: "Engineering Student",
     phoneDisplay: "07513 856256",
     phoneHref: "+447513856256",
     email: "",          // Add your email here to show an Email row
     portfolioUrl: "",   // Add "https://yourportfolio.com" to activate the Portfolio button
     portfolioSubtitle: "Engineering Projects & Work"
   };
   ```
2. Open `khushrav-medhora.vcf` and add your portfolio (or email) so saved contacts include it too:
   ```text
   item3.URL:https://yourportfolio.com
   item3.X-ABLabel:Portfolio
   ```
   *(And optionally `EMAIL;TYPE=INTERNET:you@example.com`)*
3. Commit the changes—every NFC card you've already programmed updates automatically!
