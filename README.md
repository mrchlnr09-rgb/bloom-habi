# Bloom Habit 2.0

Static PWA prototype for GitHub Pages.

## Deploy
Upload the contents of this folder to the repository root (not the ZIP and not a nested folder). In Settings > Pages choose Deploy from a branch, `main`, `/(root)`.

## Included
- Welcome/onboarding and local profile screen
- Habits CRUD, emoji, category, colors, repeat weekdays, goals and completion history
- Calendar, progress summary, notes and journal
- Three themes, language preference, backup export/import
- PWA manifest and service worker

## Important limitations
This is a local prototype. Google sign-in and phone OTP are UI placeholders and are NOT active authentication. Phone OTP requires an SMS provider and may incur fees. Data is stored in browser localStorage on this device, not in a private cloud account. Clearing Safari website data can erase it. Export backups regularly. No real cloud sync or account isolation is implemented yet.
