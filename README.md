# Cozy Guestbook Community Edition — preview build

## OBS
Open overlay.html in OBS as a browser source, 960 × 600. For live use append `?channel=YOURCHANNEL&obs=1` to its hosted URL. To access the studio in the same OBS storage context, use the URL without `obs=1` temporarily and Interact; export from that context. Normal browser and OBS storage are separate. Design URL generation transfers design only, not data. Use one live collector to avoid conflicting writes. Test Twitch connectivity before streaming. Demo: `overlay.html?channel=guestbook_demo` (no Twitch connection).

## GitHub Pages
Upload index.html, overlay.html and guestbook.json to the root of your repository. Enable Pages from main / root. Your public page is index.html. For Cozy Meggy: https://cozymeggy.github.io/cozy-guestbook/ . After each stream export public guestbook from the live collector and replace guestbook.json in GitHub. Pages may take time to update. Never upload private backups. Public data is visible to anyone and may remain in Git history; obtain permission and avoid sensitive notes.

## Data
Local storage only; backup regularly. Points awarded once per calendar day, new rate applies to future awards. No Twitch Channel Points. Public export is manual. No private server or authentication. Studio is local controls, not a secure online dashboard. No secrets needed. Existing Twitch anonymous chat connection requires live verification.

## Release status
Preview, not yet sale-ready: live Twitch/OBS tests, robust moderation, stream-based streaks, milestones, advanced analytics and daily questions remain pending.
