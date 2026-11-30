# PokéPro Legal Center

Static website for GitHub Pages. No build, JS, external fonts or database required.

## Before publishing

1. Edit contact.html: replace operator name, public support email (both address and mailto), public official-server invite link, hosting / regions, retention periods. Remove the visible setup notice. Test the contact method from outside the server.
2. Review terms and privacy language and proposed effective date (1 December 2026). Replace “Proposed effective date” with “Effective date” on both pages after approval; adjust date as needed.
3. Confirm the live V26 deployment, not merely source files: encryption at rest for database and backups, controlled staff access, backup/log expiry, and incident reporting. Discord requires encryption at rest and prompt deletion on valid requests (Developer Terms section 5). No encryption-at-rest or deletion procedure was verified in the live host. Establish and test a manual or automated deletion/correction workflow, including referral and transaction records, caches, logs and backups; do not use unsupported retention exceptions.
4. Confirm operator identification and any additional privacy notice requirements applicable to your jurisdiction and users; obtain legal review if necessary. Review provider contracts and rights to third-party artwork. A disclaimer does not grant IP rights.
5. Make the privacy link accessible directly from the bot (e.g. help/privacy command) and update the Developer Portal. The website does not modify bot code.

## Upload

Upload index.html, terms.html, privacy.html, contact.html, styles.css, mark.svg to the root of the public pokepro-legal repository. README is optional and may be kept locally. Settings → Pages → Deploy from a branch → main → /(root) → Save. Open the published URL from Pages and verify terms.html and privacy.html while signed out.

## Review basis

Reviewed source archive and V24–V26 patches for gameplay, message handling and referral storage. Actual host settings, support contact, operator identity, backup retention, deletion practice and rights to assets require confirmation. References: https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service ; https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy ; https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
