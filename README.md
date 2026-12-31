PadBrowser

PadBrowser is a private iPhone browser designed for XR glasses and external displays, with game controller navigation.

Connect compatible USB-C XR glasses or an external display, pick up a game controller, and browse without needing to interact with your iPhone screen.

When an external display is connected, PadBrowser moves the browser to that display and blacks out the iPhone screen. When used without an external display, it behaves like a regular iPhone browser with a private, nonpersistent browsing session.

PadBrowser is designed to work with compatible external displays rather than relying on a specific glasses manufacturer.

Optimized for iPhone Duo.

Features

XR and External Display Support

* Automatically detects compatible external displays.
* Moves the browser interface to the external display.
* Automatically blacks out the iPhone screen when the external display takes over.
* Controller-operated screen blackout toggle.
* Supports compatible XR glasses, monitors, and other external displays recognized by iOS.
* Attempts to select 1920 × 1080 when supported by the display.
* Designed to work independently of display manufacturer.

Game Controller Navigation

* Navigate webpages using an on-screen cursor.
* Move the cursor using the left analog stick.
* Scroll webpages using the right analog stick.
* Click links and interact with websites.
* Switch and close browser tabs.
* Access the address bar.
* Use a custom controller-operated keyboard.
* Control fullscreen video playback and seeking.

Automatic Video Fullscreen

* Automatically detects supported playing videos.
* Expands videos to fill the available display.
* Supports embedded video frames.
* Custom playback progress indicator.
* 15-second forward and backward seeking.
* Native fullscreen video playback in regular iPhone mode.

Private Browsing

* Uses Apple’s nonpersistent WKWebView data store.
* Website cookies and session data are not persistently stored.
* Browsing session data is not intentionally retained between app launches.
* Favorites are saved locally.
* Hidden website elements are saved locally.

Hide Website Elements

* Press and hold website elements in touchscreen mode.
* Hide distracting elements.
* Remember hidden elements for individual websites.
* Restore hidden elements when desired.

Regular iPhone Browser

When no external display is connected, PadBrowser works as a conventional touchscreen browser.

* Touchscreen navigation.
* Apple’s native keyboard.
* Multiple browser tabs.
* Favorites.
* Private browsing session.
* Pull-to-refresh.

Controller Controls

Controller behavior changes depending on whether you’re browsing, using the custom keyboard, or watching fullscreen video.

Browsing

* Left Stick — Move cursor
* Right Stick — Scroll webpage
* A — Click / Select
* B — Go back
* X — Open address bar
* Y / Menu — Open new tab
* LB / RB — Switch tabs
* LT / RT — Back / Forward
* L3 — Close current tab
* R3 — Forward
* D-pad Up / Down — Scroll webpage
* View / Options — Toggle iPhone screen blackout

Fullscreen Video

* LT — Rewind 15 seconds
* RT — Forward 15 seconds
* D-pad Left — Rewind 15 seconds
* D-pad Right — Forward 15 seconds
* X — Exit fullscreen video

Custom Keyboard

* Left Stick / D-pad — Navigate keyboard
* A — Type selected character
* B — Close keyboard
* X — Delete character
* Y — Insert space
* Menu — Enter
* LT — Toggle Shift
* RT — Toggle Symbols
* Right Stick — Scroll

The View / Options button toggles the iPhone screen blackout regardless of the current controller mode.

Installation

PadBrowser is distributed as an unsigned IPA for users who prefer to sign and install their own applications.

Download the latest version from the GitHub Releases page.

Compatible installation methods include:

* SideStore
* AltStore
* LiveContainer (compatibility dependent)
* Other compatible sideloading tools

Users are responsible for signing the application with their own signing credentials.

Building from Source

Requirements

* macOS
* Xcode
* XcodeGen
* iOS 17.0 or later deployment target

Install XcodeGen:

brew install xcodegen

Generate the Xcode project:

xcodegen

Open PadBrowser.xcodeproj in Xcode and build for your device.

The bundle identifier can be changed in project.yml if needed.

Technology

* Swift
* UIKit
* WebKit
* GameController
* JavaScript injection
* External display and scene management
* XcodeGen
* GitHub Actions

Privacy

PadBrowser uses WKWebsiteDataStore.nonPersistent() for browsing sessions.

Cookies and website session data are stored in memory rather than persistent WebKit storage.

Favorites and hidden website elements are saved locally using UserDefaults.

Private browsing does not guarantee complete anonymity. Websites and network providers may still observe browsing activity.

Project Philosophy

Your iPhone does the computing. Your XR glasses or external display become the screen. Your game controller becomes the interface.

No dedicated computer. No manufacturer-specific browser. Just your iPhone and a display.
