# Tevican — independent games by NetiKOD

Public website for the **Tevican** independent game-development brand. **NetiKOD** is the developer name used to publish games on Google Play. Tevican is a creative brand, not a separately registered company.

- Developer website: https://tevican.github.io/
- Privacy policy index: https://tevican.github.io/policies/
- Vampire Test policy: https://tevican.github.io/policies/vampire-test/
- Bulls and Cows policy: https://tevican.github.io/policies/bulls-and-cows/
- Mood Calendar policy: https://tevican.github.io/policies/mood-calendar/
- Family Meal Planner (Кухонный помощник) policy: https://tevican.github.io/policies/family-meal-planner/
- Purrchase policy: https://tevican.github.io/policies/purrchase/
- Authorized ad sellers: https://tevican.github.io/app-ads.txt
- Contact: tevican.com@gmail.com

## Publishing

GitHub Pages serves the default branch `main` from the repository root. The static site does not require a build tool.

- `index.html` — homepage, with the game portfolio and NetiKOD/Tevican attribution.
- `policies/index.html` — policy links.
- `policies/<app>/index.html` — the published privacy policy of each app on Google Play (Vampire Test, Bulls and Cows, Mood Calendar, Family Meal Planner, Purrchase). Discontinued games are not listed on the site.
- `app-ads.txt` — AdMob sellers authorization for the publisher account; keep in the site root.

## Policy maintenance

This website is the public home of every privacy policy of the apps on Google Play. Since 2026-12-09 the pages of Bulls and Cows, Mood Calendar, Family Meal Planner and Purrchase are built from each app's own policy source in its repository (`docs/privacy.md`, `store/google-play/privacy-policy/`, `docs/privacy-policy.*.md`, `docs/play/privacy-policy.md`); when that source changes, update the page here. Older texts and those of discontinued games remain archived in [tevican/Policies](https://github.com/tevican/Policies).

**When editing the Vampire Test policy in the Policies repository, also update its HTML page here.** Existing data handling statements were preserved during the initial migration and still require review against the installed SDKs, actual application behavior, and Google Play Data safety answers. Avoid adding inaccurate legal or technical guarantees.

## Google Play and AdMob setup

1. Confirm the developer website `https://tevican.github.io/` is set in the Vampire Test Google Play Store listing.
2. Confirm `https://tevican.github.io/app-ads.txt` displays the AdMob seller record as plain text.
3. In Google Play Console, set Vampire Test's Privacy Policy URL to `https://tevican.github.io/policies/vampire-test/` and publish the listing update.
4. Make sure the same policy is accessible in the app where required.
5. Check AdMob's app-ads.txt status after Google Play has published the site URL. Discovery and verification may take time.

Do not present Tevican as a registered legal entity unless that changes in the future.
