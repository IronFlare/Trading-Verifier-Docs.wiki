## Added
* Requests are now cached. Multiple requests about the same profile made in quick succession will use saved data instead of repeatedly pestering the server. Saved data is cleared every 15 minutes for clean profiles, and every few hours for suspicious and convicted profiles.
* Internationalization (or _i18n_) is now supported. If you'd like to help translate the extension into your native language, please message me on Discord at **@IronFlare#7665**.
* As part of the rollout of i18n, the extension has a shiny new French translation! If your browser's language is set to French, the extension will switch over automatically.  
<sub><sup>Thanks to Mash for proofreading my translations!</sup></sub>
* People in your friend invites list are now automatically checked on the invites page. An icon next to their name indicates the result.
* The status of the profile is now displayed as an icon in the toolbar, replacing the logo that usually appears.
* The SteamID64 for the profile now displays in the bottom righthand corner of the embed.
* Updates to the extension will now display a notification in the bottom right corner of the screen which links to the most recent changelog within this repository.
* This repository will be the new home for Q&A, documentation, bug reports, and feature requests. The Support tab in the Chrome Web Store now directs to here.

## Changed
* The extension has been fully rewritten to streamline code and eliminate dependencies.
* Redundant embed structures have been replaced with custom HTML elements, which are easier to both read and write.
* Embeds now use CSS grid to display content instead of relative positioning, which was prone to bugs.
* Improved gateway server efficiency which should reduce gateway errors.

## Removed
* The jQuery library has been removed. The rewrite _runs_ on vanilla, ES6 Javascript. 🏃💨
* Removed Trade Central and RLTracker icons from the embed header, as they were unnecessary and no one clicked on them.
* Removed request for permission to modify site data on RLTracker.pro, as contacting the database is done server-side.

## Comments
If you like this extension, please [rate it in the Chrome Web Store](https://chrome.google.com/webstore/detail/trading-verifier/nbfjdkcannmjnimkhbncagpbbojjhlhf/reviews) and share it with other traders.  
Thank you so much for your support, and trade safely!