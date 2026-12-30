# The Magic Ornament — website

Public pages for the game **The Magic Ornament** for iPhone, iPad and Android
(`com.nikitapetrovapps.themagicornament` on both), served by GitHub Pages from
the `main` branch, root folder, at `https://nikitapetrovapps.com/the-magic-ornament-game/`
(GitHub Pages serves a project repository under its own name, like
`same-same-game` and `nearcoil-game`).

- `index.html` — landing and support page; this is the support and marketing URL
  given to App Store Connect (`fastlane/metadata/ios/*/support_url.txt`,
  `marketing_url.txt` in the game repository)
- `privacy/index.html` — privacy policy; the URL given to App Store Connect and
  Google Play Console, and the one the game opens from About and Settings:
  `https://nikitapetrovapps.com/the-magic-ornament-game/privacy/`

The source of truth for the policy is `privacy/index.html` here. The game opens
these addresses from `scripts/links.gd`; when the policy changes, edit it here
first and bump "Last updated". Before any change that touches the network, data,
permissions or sharing, check it against the built `.ipa` (Info.plist,
PrivacyInfo.xcprivacy) and the Android manifest.

Links from this site to the illustrator carry
`utm_source=themagicornament&utm_medium=website&utm_campaign=credits&utm_content=<place>`,
as on the Same Same! site; the game's own links use `utm_medium=app`.

## Images

`img/` is made from the game repository: the favicons from `icon.png`, the
hero (`cover_big`) from the cover spread (`assets/book/cover.jpg`), the posters
from the Google Play frames
(`fastlane/metadata/android/en-US/images/tenInchScreenshots`, made by
`tools/android/play.py frame`), each as WebP with a JPEG fallback. Only four
posters are shown, so that the page does not give the whole book away. When a
favicon changes, bump its `?v=` in both pages.

## Shared website styles

`assets/studio.css`, `studio.js`, `product.css` and `documents.css` are copied
from the adjacent `nikkittap.github.io` checkout (`tools/sync-studio.py`). The
game's own colours (night blue and gold) live in each page's `<style>`, so a
sync does not lose them.

This site counts no visits. To add Umami as on the Same Same! site, create the
website in Umami, add its script to both pages and describe it under
"This website" in the policy.
