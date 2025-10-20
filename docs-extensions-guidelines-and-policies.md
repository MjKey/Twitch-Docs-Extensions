<!-- source: https://dev.twitch.tv/docs/extensions/guidelines-and-policies/ -->
<!-- downloaded_with: twitch-md-exporter -->

# Extensions Guidelines and Policies

# Extensions Guidelines and Policies

> Reviews for chatbot verification continue to be temporarily paused while we revise our processes. Reviews for Extensions, developer organizations, and game ownership have resumed. Thank you for your patience and understanding.

> As of July 9th 2024, there is no longer a requirement to have an Apple Developer account, or fill out the "iOS Allowlist Request" form, to allow an Extension to work on the iOS version of the Twitch app. All mobile Extensions, existing and new, are available on iOS and Android without additional requirements in the submission process.

## Introduction

Extension developers must abide by the rules below and the TwitchÂ [Developer Services Agreement](https://www.twitch.tv/p/legal/developer-agreement), [Terms of Service](https://www.twitch.tv/p/legal/terms-of-service), and [Community Guidelines](https://www.twitch.tv/p/legal/community-guidelines/). Extensions that are not in compliance will not be approved. Twitch reserves the right to remove any Extension, for any reason, at any time.

## 1 Functional

1.1Â  All submitted review channels must be live during the time of review.

1.2Â  Extensions must load when activated on a review channel.

1.3Â  Extension functionality must be intuitive to use if sufficient testing instructions are not included.

1.4Â  Extensions that require a third-party environment or game to be active during review must have that environment or game set up on the review channel.

1.5Â  Extensions must be able to be configured within the review channel dashboard without error.

## 2 Technical

2.1Â  Extensions may not use Flash.

2.2Â  Extensions may not use iframes.

2.3Â  Extensions may not use keyboard shortcuts to power functionality.

2.4Â  Extensions can include audio only if they include controls which allow viewers to adjust the volume, and by default, these controls are set to off/muted.

2.5Â  JavaScript files submitted for review must be human-readable. If you submit JavaScript files that are not human-readable, you will be contacted with further instructions on how to submit human-readable code for the team to review.

2.6Â  For Extensions that rely on libraries that are not human-readable or that use `eval()`, you must not combine those libraries into any minified or obfuscated JavaScript files submitted for review. Instead, you must source these libraries separately so that reviewers may know the source of any obfuscation or `eval()` statements.

2.7Â  You must not inject directly into the DOM any data obtained dynamically over AJAX without first validating and processing that data.

2.8Â  All front-end HTML, CSS, and Javascript files used by your Extension must be included in the zip file for your assets. You should not include extraneous files or code not used by your extension.

2.9Â  The Twitch Extension Helper must be included as the first script in all front-end HTML files.

2.10 Extensions with component displays may not duplicate any of the functionality that is provided by the component frame UI (e.g., minimize/close window, title bar display, etc).

2.11 Extensions must utilize the entire size of the request iframe for component displays.

2.12 You must provide all URLs that are fetched by the Extension front end on each version submission, this includes but is not limited to images, video, audio, and fetch/XHR requests.

2.13 Public hosted domains should have a unique identifier or the url must be on a private domain.

## 3 Mobile

These policies apply to Extensions that are mobile enabled:

3.1Â  Mobile Extensions must support iOS 10+ and/or Android 4.1+ (Level 16).

3.2Â  Mobile Extension initial page load from the Twitch CDN should not exceed 1MB.

3.3Â  Mobile Extensions should load in less than 3 seconds at ~500 Kb/s.

3.4Â  Mobile Extensions must display all elements within the stream chat viewport in both portrait and landscape views.

3.5Â  Mobile Extensions must be compliant with section 4.7 of the [Apple Review Guidelines](https://developer.apple.com/app-store/review/guidelines/#third-party-software).

## 4 Content Policy

4.1Â  Extensions must have an icon and at least one screenshot that accurately represent the Extension front end.

4.2Â  Extension descriptions must accurately and completely describe the Extensionâs functionality. If the Extension has chat capabilities enabled, the description must include how the Extension interacts with the chat.

4.3Â  Extensions may not use the Twitch name, Twitch branding, the Twitch logo, Twitch global emotes, or the Twitch Glitch in their Extension content.

4.4Â  Extensions may not display any advertising or sponsorship content (static or dynamic).

4.5Â  Encouraging or rewarding users for taking specific actions outside Twitch/Amazon properties must not be a principal use case of the Extension.

4.6Â  Off-site linking:

Â  Â  Â  4.6.1Â  Off-site links may not refer users to sites that deliver functionality effectively similar to that available on Twitch.tv.

Â  Â  Â  4.6.2Â  Off-site linking elements must have a visible indicator to signify that it will take the user off-site, such as link text, or a button.

**Â  Â** Â 4.6.3 Off-site links may not refer users to sites where the main purpose is to buy products or services, unless the link is to Twitch or Amazon properties (except as allowed in 4.9).

4.7Â  Extensions may require broadcasters to download third-party software in order to function.

4.8Â  Extensions may not require viewers to download third-party software in order to function.

4.9Â  Extensions may not include product branding unless (a) the Extension is allowlisted to a specific broadcaster and the brand shown is owned by the allowlisted broadcaster or (b) the branding merely identifies the Extension developer or the underlying technology enabling the Extension (i.e., âpowered by Xâ with a corresponding link-off is allowed, but âpowered by X and brought to you by Yâ is not allowed).

4.10Â  Global Overlay Extensions:

Â  Â  Â  4.10.1Â  Global Overlay Extensions must display information related to or relevant to what is happening on the stream.

Â  Â  Â  4.10.2Â  Global Overlay Extensions must be interactive. For example, they must change/enhance the outcome of what is happening on the stream.

4.11Â  Extensions may not display, implement, include, or interact with any non-fungible token (NFT). Examples: Extensions may not include off-site links or referral codes to NFT sites and may not facilitate the creation, listing, trading, or redemption of NFTs.

## 5 Commerce

5.1Â  Extensions may provide differentiated experiences or functionality to broadcasters, in exchange for compensation from broadcasters. Examples: tiered access to features or purchasable plugins to add functionality.

5.2Â  Extensions may not allow items to be exchanged for money or other commerce instruments. Items may be exchanged for loyalty-based points or Bits (in compliance with the Bits Acceptable Use Policy and the Bits-in-Extensions Policies).

5.3Â  Awarding loot boxes that include an element of randomness is permitted so long as contents of the loot box do not have a monetary value (i.e., the loot box may not be purchased as a standalone item and the items are not sold elsewhere).

5.4 Extensions may not utilize commerce instruments for donations to charities.

## 6 Bits in Extensions

Use of Bits on Twitch is governed by the [Bits Acceptable Use Policy](https://www.twitch.tv/p/legal/bits-acceptable-use/) and the following policies:

6.1Â  Bits may be used within your Extension:

Â  Â  Â  6.1.1Â  To activate an experience for the broadcaster and/or the community. For example, the community feeding a virtual pet with Bits that continues to grow; a digital popcorn machine teeters on the verge of exploding when the community uses Bits.

Â  Â  Â  6.1.2Â  To unlock a digital consumable experience on Twitch. For example, Bits are exchanged for a special avatar within an Extension game.

Â  Â  Â  6.1.3Â  To enrich or enhance gameplay in a free-to-play game. For example, Bits may be used to unlock otherwise unavailable levels of gameplay (i.e., unavailable due to timers, energy systems, or other throttling mechanics), gameplay lives, gameplay avatars or character attributes, gameplay speeds, and social features for interacting with others in the Twitch community.

Â  Â  Â  6.1.4Â  For voting activities in your Extension, such as allowing viewers to use Bits to show support for a desired outcome made available through a poll or voting mechanic.

6.2 Â Bits may not be used within your Extension:

Â  Â  Â 6.2.1Â  To obtain access to a pay-to-play game.

Â  Â  Â 6.2.2Â  To allow an end user to use Bits to play a specific musical track or audio-visual work. (e.g., jukebox-like functionality).

Â  Â  Â 6.2.3Â  If your Extension contains gambling activities that provide a reward with a monetary value (e.g., a slot-machine game that allows winners to obtain a downloadable code to redeem a game).

Â  Â  Â 6.2.4Â  Where Bits can be exchanged for loot boxes with unknown items that are determined randomly or by chance.

Â  Â  Â 6.2.5Â  To provide the end user with an entry into a sweepstakes or contest, whether through a token or otherwise. For example, do not design a scenario in which a viewer can use Bits to obtain a gem that will allow the user to participate in a sweepstakes to win a free flight to the DOTA championships.

Â  Â  Â 6.2.6Â  For engaging in âwageringâ or âbetting,â on gameplay events, contests of chance, or other outcomes beyond the end userâs control, to win additional Items or rewards. For example, do not suggest that if a viewer spends Bits on the outcome of a Fortnite match, and the streamer prevails, any viewer that presented Bits will obtain game codes.

Â  Â  Â 6.2.7 If your Extension provides VOIP-related functionality.

Â  Â  Â 6.2.8 Where Bits can be exchanged for items or experiences specified by broadcasters or end users, rather than specified by the Extension itself (e.g., utilizing a blank free-form text field, rather than a pre-populated drop-down menu).

6.3Â  You may establish the amount of Bits necessary for the exchange of permitted items or experiences in your Extension. Twitch reserves the right to require adjustments.

6.4Â  You may not describe the use of Bits in Extensions as âcheering,â which is a different Twitch feature.

6.5Â  You may not describe the use of Bits in Extensions as a âdonationâ or âsupportâ in the financial sense for the broadcaster, âmoney transmission,â âpurchase,â âspend,â âbuy,â âinsertâ (such as likening Bits to quarters), or other similar description.

6.6Â  Twitch may request changes to marketing, UX, and press releases about your extensions if they do not describe Bits in a manner consistent with our policies and T&Cs.

## **7 Moderation**

The following policies apply to Extensions that allow âuser contentâ, meaning any content that can be submitted or published to an Extension by an end user, including text, images, musical tracks and audio-visual works. âSubmitâ means the user content sent through the Extension has not been reviewed by the broadcaster. âPublishâ means the user content sent through the Extension was approved and is immediately viewable on the channel. Extensions may utilize Twitchâs [Moderation API](https://dev.twitch.tv/docs/api/reference/#get-moderator-events) to comply with these policies.

7.1 Extensions may not allow end users to submit or publish user content unless the end user has granted the Extension access to their Twitch ID.

7.2 Extensions must provide broadcasters with the ability to review, and reject or approve any image or other audio-visual user content that has been submitted through an Extension on their channel.Â

7.3 Extensions must clearly display the Twitch username of the user who submitted or published the user content.

7.4 Extensions must provide broadcasters with the ability to remove any user content published through an Extension on their channel.