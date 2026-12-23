# CarPlay and other capabilities Apple limits

Read this when an app adds CarPlay, plays audio in the background, runs or downloads code or content, targets kids, handles health or money, offers a VPN, links to outside payments or answers App Review with evidence. Checked on **2026-12-08** against the CarPlay Developer Guide of October 2026, the CarPlay framework docs and the App Review Guidelines last updated October 16, 2026 (see [sources](sources.md#carplay-and-restricted-capabilities)).

## The rule

Some capabilities exist only inside a frame Apple sets: an entitlement, a category, a fixed set of templates or a guideline. The app shows and offers only what that frame allows, and nothing else. A feature that works on iPhone does not earn a place in CarPlay, a downloaded script does not earn a new feature, and a feature the reviewer cannot reach still counts as part of the app. When a feature does not fit the frame, remove it from that surface or ask Apple for the matching entitlement. Never draw around a template, hide a feature from review or ship behavior the review notes do not describe.

## CarPlay app categories

CarPlay apps are not separate apps. CarPlay support is added to the existing iOS app, and iOS draws every screen from templates the app fills with data. Each category has its own entitlement, Apple grants it per category after a request, and one app holds one category, except EV charging and fueling, which can be combined. Using a template the entitlement does not allow raises an exception at run time.

| Category | Entitlement key | Lowest iOS | Templates it may use | Most templates on screen |
| --- | --- | --- | --- | --- |
| Audio | `com.apple.developer.carplay-audio` | 14 | Now playing, list, grid, tab bar, alert, action sheet (iOS 17), voice control and search (iOS 27) | 5 |
| Communication | `com.apple.developer.carplay-communication` | 14 | List, grid, tab bar, contact, information, alert, action sheet, now playing (iOS 17), voice control (iOS 27) | 5 |
| Driving task | `com.apple.developer.carplay-driving-task` | 16 | List, grid, tab bar, information, point of interest, alert, action sheet, voice control (iOS 26.4) | 2, or 3 from iOS 26.4 |
| EV charging | `com.apple.developer.carplay-charging` | 14 | List, grid, tab bar, information, point of interest, alert, action sheet, voice control and search (iOS 27) | 5 |
| Fueling | `com.apple.developer.carplay-fueling` | 16 | Same as EV charging | 3 |
| Navigation | `com.apple.developer.carplay-maps` | 12 | Map, list, grid, tab bar, search, contact, information, voice control, alert, action sheet | 5 |
| Parking | `com.apple.developer.carplay-parking` | 14 | Same as EV charging | 5 |
| Public safety | `com.apple.developer.carplay-public-safety` | 14 | List, grid, tab bar, contact, information, now playing, point of interest, alert, action sheet, voice control and search (iOS 27) | 5 |
| Quick food ordering | `com.apple.developer.carplay-quick-ordering` | 14 | List, grid, tab bar, information, point of interest, alert, action sheet, voice control (iOS 27) | 2, or 3 from iOS 26.4 |
| Video | `com.apple.developer.carplay-video` | 27 | Same as audio | 5 |
| Voice-based conversational | `com.apple.developer.carplay-voice-based-conversation` | 26.4 | Same as driving task | 3 |

The last column is the depth of the template stack, counting the root template. Automaker apps follow their own program and are not covered here. Audio and video apps also run on Apple HomeView without changes. Video apps stay hidden in cars that do not support video, and supported cars play video only while parked.

### Rules for every CarPlay app

- The app is built mainly for the feature of its category. An audio app is mainly about audio, a parking app mainly about parking.
- Every flow works without touching the iPhone, and no message asks the driver to pick up the iPhone. An error such as a needed sign-in can be stated, without asking for the phone.
- Every flow makes sense while driving. Account setup, unrelated settings and maintenance stay on iPhone.
- No games and no social networking.
- Never show the content of messages, texts or emails.
- Each template holds only the kind of data it is made for. A list is for choosing, album art is an album cover, a maneuver image is a maneuver.
- The app works while the iPhone is locked, so it never depends on files or keychain items that are unreadable while locked.
- Notifications appear only for communication, EV charging, parking, public safety and, from iOS 18.4, driving task apps, and only for tasks needed while driving.
- Recording stays off in CarPlay, except voice input of navigation and voice-based conversational apps, and then only with the voice control template.
- Plan for lists that a car cuts to 12 items, a tab bar of at most 4 tabs for audio apps and 5 for the rest, and a keyboard that many cars turn off while driving. Read the limits the system reports instead of hard-coding them.

### What each category must and must not show

| Category | Must | Must not |
| --- | --- | --- |
| Audio | Play audio as its main purpose. Keep the now playing template ready at all times. | Show song lyrics. Offer video unless it also supports AirPlay video streaming. |
| Video | Play video as its main purpose and support AirPlay video streaming. | Offer audio-only content, which belongs to the audio category. |
| Communication | Offer short text messages, VoIP calls or both. Messaging supports `INSendMessageIntent`, `INSearchForMessagesIntent` and `INSetMessageAttributeIntent`. Calling supports CallKit and `INStartCallIntent`. | Offer email, or show message content in a template or a notification. |
| Driving task | Help with the drive itself, using only the templates. | Draw custom maps or real-time video, refresh data more than once every 10 seconds or points of interest more than once every 60 seconds, act as a store finder, or serve use outside the car. |
| EV charging, fueling, parking | Offer a real task for the drive, not only a list of places. | Show any place on the map other than chargers, fuel stations or parking. |
| Quick food ordering | Serve drive-thru or pickup orders of quick service restaurants, with recent orders or favorites of at most 12 items each. | Show a full menu, act as a general retail or supermarket app, or show other places on the map. |
| Public safety | Help firefighters, police or ambulance crews with dispatch, routing and vehicle or location searches. | Serve uses outside public safety work. |
| Voice-based conversational | Start in voice, answer and act by voice, and keep the audio session open only while voice is in use. | Answer with text or images on screen. |
| Navigation | Give turn-by-turn directions with upcoming maneuvers, as the next section describes. | Draw anything but the map in the base view. |

## Navigation apps

Only a navigation app draws its own pixels, and only the map, in the base view, the window CarPlay hands to the scene delegate. Windows, alerts, panels, overlays, buttons and even lane guidance never go in the base view. Every control comes from a template: `CPMapTemplate` holds the navigation bar with up to two leading and two trailing buttons and up to four map buttons. An app that pans the map gives one map button to panning mode, since many cars have no touch drag, and touch gestures only pan, zoom, pitch and rotate the map.

Guidance follows one flow:

1. **Pick a destination** with list, grid, search or voice control templates, at most five levels deep.
2. **Preview** with `showTripPreviews` and up to 12 `CPTrip` objects, each with up to three `CPRouteChoice` routes and travel estimates.
3. **Start** when `startedTrip` arrives. Hide the previews, then call `startNavigationSession(for:)` to get the `CPNavigationSession`, and pause it with the loading reason while the first maneuvers compute.
4. **Guide** by keeping `upcomingManeuvers` filled with `CPManeuver` objects. Each one has a `symbolSet` with light and dark images, `instructionVariants` from longest to shortest, and the maneuver type, junction type, traffic side and state that cars show in the instrument cluster or a head-up display. At least one upcoming maneuver is always present, and a second one is added when two come close together. Lane guidance is a second maneuver with a full-width symbol, no instruction text and the symbol-only display style.
5. **Update estimates** with `updateEstimates(for:)` on the session for each maneuver and on the map template for the trip, only when a significant change happens, such as a new number of remaining minutes.
6. **Alert** with `CPNavigationAlert` through the map template, never with a drawing in the base view.
7. **End** guidance at once when `mapTemplateDidCancelNavigation` arrives, for example because the car's own navigation started, and finish, cancel or pause the session through its own methods.

A navigation app can add a second map for CarPlay Dashboard and the instrument cluster through `CPTemplateApplicationDashboardScene` and `CPTemplateApplicationInstrumentClusterScene`, declared with `CPSupportsDashboardNavigationScene` and `CPSupportsInstrumentClusterNavigationScene`. The cluster map is minimal, shows the route ahead with the heading up, and respects the safe area the car reports. CarPlay itself shows the maneuvers there, so the app never paints guidance into those windows. Voice prompts use the playback category with the voice prompt mode, the options that duck other audio and interrupt spoken audio, an audio session active only while a prompt plays, and the `promptStyle` that tells whether to speak, play a tone or stay silent.

### The proof App Review can ask for

For a navigation app, App Review can ask to see turn-by-turn guidance working: screenshots or a recording of `CPMapTemplate` with the guidance panel filled from `CPManeuver` objects during a real trip. The proof comes from the app's own guidance code, running in CarPlay Simulator or on a car display:

1. Build the release candidate with the CarPlay entitlement and run it on an iPhone connected to CarPlay Simulator, or in a car.
2. Pick a real destination with the app's own search or list, preview it and start the trip.
3. Let the app compute the route and drive it, either on the road by a passenger or with a recorded journey that Xcode replays as the location. Say in the reply which one it was.
4. Capture the maneuver panel with its symbol, instruction and distance, the trip estimates, a lane guidance maneuver if the app offers one and, where it applies, the instrument cluster view and the maneuvers that CarPlay Simulator shows in its Navigation pane.

[Apple App Testing](https://github.com/paulocoutinhox/skills/blob/main/skills/apple-app-testing/SKILL.md) owns how to run CarPlay Simulator and capture its window. This skill owns what goes to App Review. Never stage the panel with fixed test data, edit a capture, place a mockup in a car frame or send images of another app. If the app cannot yet show real guidance, it is not ready for the navigation entitlement, and the honest answer says so.

## Audio apps

Music, podcasts, audiobooks, radio and live sports use the audio category. A typical root is a `CPTabBarTemplate` of `CPListTemplate` and `CPGridTemplate` screens, five templates deep at most. Selecting an item starts playback and shows `CPNowPlayingTemplate.shared`, configured as soon as the scene connects, because the CarPlay home screen and the navigation bar can open it at any time. Only a list, such as the queue behind its Playing Next button, may be pushed on top of it. From iOS 27 a mini player shows the controls on top of other templates unless `allowsMiniPlayer` is false. A grid holds up to eight items.

- **Now playing and remote commands:** Publish what plays and its controls through one owner. On iOS 27 and later the Now Playing framework does it with a `MediaSession` and a `MediaSessionRepresentable` model. Otherwise fill `MPNowPlayingInfoCenter.default().nowPlayingInfo` with as many fields as you can, including elapsed time and rate, and handle the `MPRemoteCommandCenter.shared()` commands the app supports. Never mix the two for local playback, since Apple calls that undefined behavior.
- **Audio session:** Set the playback category, and activate the session only when audio is about to play, because activation stops the car's radio. Resume after a temporary interruption only if audio was playing, and leave the final volume to the person.
- **Background mode:** Turn on Background Modes with Audio, AirPlay, and Picture in Picture, which writes `audio` into `UIBackgroundModes`. Guideline 2.5.4 lets background audio serve only real playback, so never keep a silent sound running to stay alive.
- **Content:** No lyrics, no games, no video without AirPlay video streaming, no text screens beyond the labels and artwork the templates hold, and no message or social feeds.

## Request the entitlement and set up the project

1. Read the CarPlay Developer Guide and pick the one category whose main purpose matches the app. If none fits, the app gets no CarPlay screen.
2. Request it at `https://developer.apple.com/carplay`, signed in with the team. The request asks for the organization, the app and the category, and it requires accepting the CarPlay Entitlement Addendum. Apple reviews it against its own criteria and adds the entitlement to the account when it fits. Ask early, since running the app in CarPlay waits for it. Accepting the addendum is a legal step for the owner, so an agent prepares the answers and hands the submission to the owner.
3. In Certificates, Identifiers & Profiles, turn on the granted CarPlay capability for the App ID, then create a new provisioning profile for that App ID. CarPlay apps sign with that manual profile, not with automatic signing.
4. Add the capability in Xcode, which writes the key, such as `com.apple.developer.carplay-audio` set to `true`, into the entitlements file. The key and the profile must name the same category, or the build fails to sign.
5. Declare the CarPlay scene in the `Info.plist` under `UIApplicationSceneManifest`, with `CPTemplateApplicationSceneSessionRoleApplication`, the scene class `CPTemplateApplicationScene` and a delegate that conforms to `CPTemplateApplicationSceneDelegate`. A navigation app adds the dashboard and instrument cluster roles. The delegate sets a root template in `didConnect`, and the app also launches when only the CarPlay screen starts it.

Once the entitlement is in a released build, every person sees the app in CarPlay. Nobody can show it to some people only, so release CarPlay support only when it is finished. Publishing then follows the normal App Store flow.

### Why a request or a build is rejected

- The app's main purpose does not match the category, or it asks for two categories that cannot be combined.
- CarPlay shows features unrelated to the drive, a game, a social feed, message content, lyrics, a full food menu or places outside the category.
- The navigation base view draws buttons, alerts or panels, guidance is missing or not built from `CPManeuver`, panning has no button, or guidance keeps going after the system cancels it.
- A screen asks the driver to use the iPhone, or a flow fails while the iPhone is locked.
- The audio session starts at launch and silences the radio, or the background audio mode keeps the app alive without real playback.
- Templates carry data they are not for, or data refreshes faster than the category allows.
- The review notes do not explain how to reach the CarPlay features, or the reviewer cannot sign in.

### Answer App Review with evidence

Fix the cause in code first. Then reply in App Store Connect through Resolve and Reply to App Review, with a role that may reply. Write the reply and the review notes as plain text without Markdown, in short sentences that name the guideline, what changed, the build number and how to reach the feature. Attach screenshots or a short recording that show only the real behavior of that build. For an app that requires hardware, Apple's help asks for a video, not a screen recording, of the app on a physical device as it pairs with and uses the hardware. Never send a staged or edited image.

An example reply:

```text
Thank you for the review. CarPlay navigation guidelines: build 214 now shows turn-by-turn guidance from CPManeuver in CPMapTemplate. The attached recording shows a trip from the app's search to arrival, captured in CarPlay Simulator with a recorded drive replayed through Xcode. To try it, sign in with the demo account in the review notes, open the app in CarPlay, search for a city center and tap Start.
```

## Other cases where Apple sets the frame

| Case | Short rule | Source |
| --- | --- | --- |
| Downloaded code | The app may not download or run code that adds or changes features. Interpreted code may only keep the app's main advertised purpose, keep the signing and sandbox in place and never form a store of apps. Code that teaches programming is the one exception, with its source fully visible and editable. | 2.5.2, Developer Program License Agreement 3.3.1(B) |
| Mini apps, mini games, plug-ins, chatbots, streaming games, emulators | The app answers for every item it offers: privacy, filtering and reporting, payments through 3.1, no native API exposed without Apple's permission, consent for each item's data, an index with universal links and an age gate for items above the app's rating. | 4.7 to 4.7.5 |
| A runner or preview of one's own projects | No guideline names this case, so the general rules decide. The projects it loads keep the app's advertised purpose, the signing and sandbox stay in place, the app opens no catalog or store of other people's apps, and any mini app or game it offers follows 4.7. The review notes say plainly what it runs and where the code comes from. | 2.5.2, 4.7, Developer Program License Agreement 3.3.1(B) |
| Minimum functionality | The app is more than a website, a song, a template copy or one of many near-duplicates. | 4.2, 4.2.6, 4.3 |
| Kids | No links out, purchases or distractions outside a parental gate, no third-party ads or analytics except the narrow cases the rule names, and the duties stay after the Kids category is removed. | 1.3, 5.1.4 |
| Health and medical | Accuracy claims need disclosed data and methods, health data never goes to ads or data mining, and diagnosis or treatment claims need regulatory clearance in the review attachments. | 1.4.1, 5.1.3 |
| Finance, gambling, crypto and other regulated fields | The legal entity that provides the service submits the app and attaches its licenses or partnership documents. | 3.2.1, 5.1.1(ix), 5.3 |
| VPN | Use `NEVPNManager`, enroll as an organization, declare the data use on a screen before purchase or use, never sell or share the data, and give the license in the review notes where a country requires one. | 5.4 |
| Purchases and outside payment links | Digital features use in-app purchase. A link to another way to pay needs the external purchase link or music streaming entitlement in its storefronts, or the reader app link entitlement for account links, except in the United States storefront, where links are allowed. | 3.1.1, 3.1.1(a), 3.1.3(a) |
| Account deletion | An app that creates accounts lets people start deleting the whole account inside the app. A web page may finish the process when the app links straight to it. | 5.1.1(v) |
| Demo access and review notes | Give working sign-in details or a full demo mode, turn the backend on, explain every new or hidden feature specifically in the notes, and attach the documents a regulated feature needs. | 2.1, 2.3.1(a), 2.5.19 |
| Background modes | Each mode serves only its purpose: audio, location, VoIP and the others. | 2.5.4 |

## Evidence practice for review

- Screenshots and recordings show only the app or the CarPlay window, never the whole screen.
- No personal home screen, notifications, messages, contacts, location history or account data appear. Use a demo account and invented data.
- Every capture comes from the build under review and shows what it really does. Never fabricate a screenshot or present a mockup as real behavior.
- Review notes and replies are plain text, short and accurate. They describe every feature, including what only appears in CarPlay, behind a sign-in or after a purchase, and never hide what the app does.
- Keep the captures and the build number in the release evidence, so the next reply can point to the same proof.
