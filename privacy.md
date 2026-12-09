# Allotrack Privacy Policy

**Effective date:** 9 December 2026 *(update this on every change)*
**Developer / contact:** Dony George, developer.dony@gmail.com

Allotrack is a portfolio tracker for iOS and Android. This policy explains what the app does with your information.
The short version: **your holdings stay on your device, there is no account, and there are no ads, analytics or
trackers.**

## 1. Data the app handles and where it is stored

| Data | Where it lives | Leaves your device? |
|---|---|---|
| Portfolios and holdings (names, asset symbols, quantities, optional cost per unit) | One encrypted file on your device (`allotrack.enc`, AES-256-GCM) | No |
| Encryption key for that file | iOS Keychain / Android Keystore, bound to this device | No |
| Settings (theme, currencies, auto-lock delay, privacy options) | Inside the same encrypted file | No |
| App-lock PIN | Stored only as a salted PBKDF2-HMAC-SHA256 hash inside the encrypted file | No |
| Cached prices, exchange rates and value history snapshots | Inside the same encrypted file | No |

We (the developer) do not operate a server for this app and never receive any of this data. There is no account,
sign-in, email address or phone number.

## 2. Network use

The app connects to the internet only to fetch **public market prices and exchange rates**. For this it sends the
ticker symbols (for example `TSLA`, `BTC`, `XAU`) and currency codes it needs, and, when you search for an asset, the
text you typed into the search box. It sends to these third-party public data sources:

- Google Finance (`google.com/finance`)
- Yahoo Finance (`query1.finance.yahoo.com`)
- CoinGecko (`api.coingecko.com`)
- gold-api.com (precious-metal prices)
- open.er-api.com (exchange rates)

Your quantities, costs, portfolio names, totals and PIN are **never** sent. Like any internet request, these services
can see your device's IP address and the request itself; their handling of that is governed by their own privacy
policies. The app does not send any user identifier, advertising ID or device information, and it uses encrypted
(HTTPS) connections only. Prices come from these public sources and can be delayed or unavailable.

## 3. Permissions

**Android** (`AndroidManifest.xml`)

- `INTERNET`: to fetch prices as described above.
- `USE_BIOMETRIC` (and `USE_FINGERPRINT`, added by the biometric library): to let you unlock the app with your
  fingerprint or face if you turn on the app lock. The operating system performs the check and only tells the app
  whether it succeeded. The app never receives or stores biometric data.

**iOS** (`Info.plist`)

- Face ID (`NSFaceIDUsageDescription`): for the optional app lock. The same rule applies: iOS tells the app
  pass/fail only.

The app does not request access to your contacts, location, camera, microphone, photos or files. Motion sensor
(accelerometer) readings are used on-device only while you have **Shake to hide** switched on, to detect a shake; they
are not recorded or transmitted.

## 4. Analytics, advertising and tracking

Allotrack contains **no advertising, no analytics, no crash-reporting SDK and no tracking** of any kind. It does not
build profiles, does not sell or share data, and does not use data for advertising.

## 5. Backups and exports

- **Encrypted backup** (Settings → Backup & export): creates an `.albk` file that is encrypted with a password you
  choose (PBKDF2-HMAC-SHA256 key derivation and AES-256-GCM). You pick where the file is saved with the system file
  picker (for example Files, Google Drive or iCloud Drive). The app itself uploads nothing. **We do not store or know
  your backup password and cannot recover it.** If you forget it, the backup cannot be opened. The app-lock PIN is
  not included in backups.
- **CSV / PDF export**: creates a report of your holdings. **These files are not encrypted.** The app warns you
  before saving; protect them yourself and delete them when no longer needed.
- If you save a file to a cloud folder, that provider's own privacy policy applies to the copy.
- The app's own data is excluded from device cloud backups (Android `allowBackup` is off; on iOS the data file is not
  backed up and the key is stored as "this device only"), so it does not follow you to a new phone automatically. Use
  the encrypted backup to move your data.

## 6. Screen privacy

Android blocks screenshots and hides the app in the recent-apps preview; iOS covers the screen in the app switcher.
Privacy mode can mask amounts on screen.

## 7. Children

Allotrack is a finance tool intended for adults (18+) and is not directed to children. We do not knowingly collect
any personal information from anyone, including children.

## 8. Retention and deletion

Your data exists only on your device. To delete it, use any of:

- swipe a holding to delete it, or open a portfolio's menu and choose **Delete portfolio**;
- the lock screen's **Forgot PIN?** option, which erases all app data on the device;
- clearing the app's storage (Android: Settings → Apps → Allotrack → Storage → Clear data) or uninstalling the app.

Backup and export files you created are outside the app; delete them from where you saved them. Because we hold no
copy of your data, we have nothing to delete on our side.

## 9. Your rights

Because we do not collect or hold personal data, there is nothing for us to access, correct or erase. For questions or
requests, contact developer.dony@gmail.com.

## 10. Changes to this policy

If the app's data practices change, for example if a feature that sends new data is added, we will update this page and
the effective date above before the change ships. Continued use after an update means you accept the revised policy.

## 11. Contact

Dony George — developer.dony@gmail.com

---

## Publishing this policy for free with GitHub Pages

The App Store and Google Play require a **public web URL** for the privacy policy. It must open in a normal browser
without sign-in, and must be a web page (not a PDF or a link to a repository file).

1. Create a **new public** repository on GitHub, for example `allotrack-privacy` (separate from this private-ish
   app repo, so only the policy is public).
2. Add the policy as `index.md` at the repo root (copy the sections above this heading) and commit it. GitHub Pages
   renders Markdown with the default Jekyll theme. Optionally add `_config.yml` with `title: Allotrack Privacy Policy`.
3. In the repo go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch
   `main`, folder `/ (root)`, and **Save**.
4. After a minute the site is live at `https://<your-github-username>.github.io/allotrack-privacy/`. Open it in a
   private window to confirm that it loads without logging in.
5. Paste that URL into:
   - Play Console → Policy and programs → App content → **Privacy policy**;
   - App Store Connect → App Information → **Privacy Policy URL** (you can reuse it as the Support URL, or add a
     mailto page).
6. Whenever you change the policy, edit `index.md` in that repo and update the effective date. The page updates
automatically.

Tip: for a cleaner address you can use a user-site repo named `<username>.github.io` and publish at
`https://<username>.github.io/allotrack-privacy/`.
