# United Briefing for Android

An unofficial, independent Manchester United news reader. It collects eligible X post alerts on your phone. No affiliation with the club or X. Android 12 or later.

**[Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22mt.brief.production%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FJulianZammit%2Funited-briefing-releases%22%2C%22author%22%3A%22JulianZammit%22%2C%22name%22%3A%22United%20Briefing%20Production%22%2C%22additionalSettings%22%3A%22%7B%5C%22allowedSigningCertHashes%5C%22%3A%5C%22E6%3A9D%3AED%3ABB%3AB5%3A9A%3A56%3A94%3AC2%3A01%3AFF%3A48%3A7B%3A19%3AAD%3AFF%3AEA%3A65%3A89%3AF8%3A4D%3ABC%3AB0%3A18%3A9D%3A0E%3AFB%3A3D%3AB4%3A73%3A66%3A29%5C%22%7D%22%7D)** · [Latest APK](https://github.com/JulianZammit/united-briefing-releases/releases/latest) · [Get Obtainium](https://obtainium.imranr.dev/)

## Set up updates

1. Install Obtainium from the official site. Open **Add to Obtainium** above in your Android browser and confirm the configuration. Verify the app ID and certificate below before installing.
2. If the link doesn't open, in Obtainium choose **Add app** and paste `https://github.com/JulianZammit/united-briefing-releases` as the source URL. Set the expected signing certificate hash below. No GitHub token is required.
3. Choose **Install** and approve Android's prompt. Leave update checks enabled. Your device may require approval for future installs. The APK contains no updater.

| Production identity | Value |
|---|---|
| Package | `mt.brief.production` |
| Signing certificate SHA-256 | `E6:9D:ED:BB:B5:9A:56:94:C2:01:FF:48:7B:19:AD:FF:EA:65:89:F8:4D:BC:B0:18:9D:0E:FB:3D:B4:73:66:29` |

The certificate identifies the signer. Each release has its own file checksum. Do not disable certificate checks or install an APK with a different signer.

## Privacy and permissions

Android notification access can expose notifications from all apps. United Briefing checks the package first and processes only X alerts. Access is optional. Grant it only if you accept this scope. Filtering is heuristic and can misclassify private alerts. Only enable optional review or trust a title and channel if you understand that titles can be imitated.

The app has no Internet permission. Saved alerts remain in app-private storage until deleted. Use Diagnostics to pause, revoke trust, back up or delete data. Android Settings controls notification access. Reports may contain sensitive content if you opt in. Encrypted backups include source rules and the channel secret. Keep backups and passwords private. External exports survive app deletion.

## Moving from the trial

Production installs separately. Pause the trial, export a fresh encrypted backup and verify it. Keep the trial installed. Open **United Briefing Production**, pause it before granting access, then use **Diagnostics → Local backup & restore → Open backup**. Check counts before replacing the empty database. Verify the feed and trust rules, switch notification access from the trial to production, then resume production. Only run one collector at a time.

This repository contains distribution files and setup information only. GitHub's automatic source archives contain these public files. Use the APK to install.
