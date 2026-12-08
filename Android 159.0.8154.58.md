# Android 159.0.8154.58

**Actor silence notifications after first working**

Silences all Actor task notifications except for the first working notification for experimental-triggering tasks on Android.

`chrome://flags/#actor-silence-notifications-after-first-working`

---

**Android Adaptive UI Transitions**

Enables AdaptiveUiEntry transitions between bottom sheets and dialogs on Android desktop.

`chrome://flags/#android-adaptive-ui-transitions`

---

**Android Bookmark Bar UI Controller**

Opens bookmarks clicked on the bookmark bar through the shared C++ bookmark bar UI controller.

`chrome://flags/#android-bookmark-bar-ui-controller`

---

**Android Multi-Profile for Startup Data**

Enable multi-profile support in Android profile startup.

`chrome://flags/#android-multiprofile-startup-data`

---

**Android Unified Keyboard Shortcuts**

Enables unified C++ keyboard shortcut handling on Android.

`chrome://flags/#android-unified-keyboard-shortcuts`

---

**Autofill AI SPII Verification**

Enables in-context source verification when filling sensitive personal context entities.

`chrome://flags/#autofill-ai-spii-verification`

---

**Enable AI-based checkout amount extraction on Chrome**

When enabled, Chrome will extract the checkout amount from the checkout page using server-side AI.

`chrome://flags/#autofill-enable-ai-based-amount-extraction`

---

**Enable checkout amount extraction.**

When enabled, Chrome will extract the checkout amount from the checkout page of the allowlisted merchant websites.

`chrome://flags/#autofill-enable-amount-extraction`

---

**Enable amount extraction testing**

Enables testing of the result of checkout amount extraction. This flag will allow amount extraction to run on any website when a CC form is clicked.

`chrome://flags/#autofill-enable-amount-extraction-testing`

---

**Enable buy now pay later on Autofill**

When enabled, users will have the option to pay with buy now pay later on specific merchant webpages.

`chrome://flags/#autofill-enable-buy-now-pay-later`

---

**Enable buy now pay later for externally linked BNPL issuer**

When enabled, users will have the option to pay with buy now pay later with externally linked issuer on specific merchant webpages.

`chrome://flags/#autofill-enable-buy-now-pay-later-for-externally-linked`

---

**Enable buy now pay later on Autofill for Klarna**

When enabled, users will have the option to pay with buy now pay later with Klarna on specific merchant webpages.

`chrome://flags/#autofill-enable-buy-now-pay-later-for-klarna`

---

**Bind cookies to their setting origin's port**

If enabled, cookies will only be accessible by origins with the same port as the one that originally set the cookie.

`chrome://flags/#bind-cookies-to-port`

---

**Bind cookies to their setting origin's scheme**

If enabled, cookies will only be accessible by origins with the same scheme as the one that originally set the cookie

`chrome://flags/#bind-cookies-to-scheme`

---

**Cache Google-signed package verification results**

Persists the result of verifying whether another installed package (e.g. the Google app) is Google-signed, instead of asking Google Play services every time. Disable this if first-party integrations are unexpectedly unavailable, e.g. in a work profile. This is a cached flag: changing it requires restarting Chrome twice to take effect.

`chrome://flags/#cache-is-google-signed`

---

**Change Password Tool**

Enables the actor change password tool for filling and submitting change password forms.

`chrome://flags/#change-password-tool`

---

**Clank Omnibox Minimization**

Enables Omnibox minimization experiments: suppressing expansion during same-origin navigations when scrolled down (Experiment A) or using a compact mini-Omnibox toolbar (Experiment B).

`chrome://flags/#clank-omnibox-minimization`

---

**Contextual Tasks Entry Points on Desktop Android**

Enables Contextual Search (Ask Google) entry points in the page context menu, app menu, image context menu, toolbar button, and omnibox on Desktop Android.

`chrome://flags/#contextual-tasks-entry-points`

---

**Critical Actions in History**

Surfaces critical actions, such as password fills and file downloads, performed during user-initiated AI agent browsing sessions alongside page visits on the Chrome History page for transparency and auditing.

`chrome://flags/#critical-action-history`

---

**Device Trust Connector on desktop form factors**

Allows the Device Trust Connector to run on desktop form factors. Also requires the Device Trust Connector on Android flag. Has no effect on other form factors.

`chrome://flags/#device-trust-connector-desktop-form-factors`

---

**FRE String Changes**

Enables new title and content strings for the FRE flow on Android.

`chrome://flags/#fre-string-changes`

---

**Fullscreen Signin Mediator State Machine**

Enables the state-machine implementation of FullscreenSigninMediator.

`chrome://flags/#fullscreen-signin-mediator-state-machine`

---

**Glic force FCM experimental trigger failure**

Test only. Drops incoming Glic experimental triggering task requests without a reply, as if the FCM message never arrived. Use it to test the 'Preparing to start your task' timeout.

`chrome://flags/#glic-force-fcm-experimental-trigger-failure`

---

**Glic Share Image**

Enables the Create Image with Gemini context menu item

`chrome://flags/#glic-share-image`

---

**Omnibox AI Mode Open In New Tab**

Opens AI Mode queries submitted from the Omnibox in a new tab when on a non-NTP page, instead of navigating away from the current page.

`chrome://flags/#omnibox-aim-open-in-new-tab`

---

**Omnibox Early Inflation**

When enabled, the omnibox suggestions container starts inflating on a background thread as soon as the omnibox is created, and is never inflated synchronously as a fallback.

`chrome://flags/#omnibox-early-inflation`

---

**Omnibox Native Vector Icons**

Sources Omnibox suggestion icons from the native vector icon definitions shared with desktop, rasterized on demand, instead of Android XML drawables

`chrome://flags/#omnibox-native-vector-icons`

---

**Omnibox post-frame autocomplete start**

Starts the Omnibox autocomplete request right after the next frame is drawn following a keystroke, instead of after a fixed 30ms delay.

`chrome://flags/#omnibox-post-frame-autocomplete-start`

---

**Omnibox UrlBar AI Mode Natural Text IME**

Switches the UrlBar IME configuration between URL entry for conventional requests and natural text composition for AI Mode requests.

`chrome://flags/#omnibox-url-bar-aim-natural-text-ime`

---

**Omnibox Voice Plate Intent**

Delegates voice search from the Omnibox, New Tab Page and toolbar mic to the Google app Voice Plate for voice capture and transcription, then navigates directly to the results

`chrome://flags/#omnibox-voice-plate-intent`

---

**Preserve Last-Modified timestamp on downloaded files**

When enabled, sets the modification timestamp of downloaded files to match the HTTP Last-Modified response header provided by the server.

`chrome://flags/#preserve-download-last-modified`

---

**Sync Encrypted Tab Context**

Enables syncing of Encrypted Tab Context across devices.

`chrome://flags/#sync-encrypted-tab-context`

---

**Tab UI Data Virtualization**

Enables data providers that drive the Tab UI lists on Android from tab and tab group items instead of observing the tab model directly.

`chrome://flags/#tab-ui-data-virtualization`

---

**Tabbed CCT if allowed by Embedder**

Enable Tabbed CCT for Chrome-driven experiments.

`chrome://flags/#tabbed-cct-if-allowed-by-embedder`

---

**Tabbed CCT if enabled by Embedder**

Enable Tabbed CCT for embedder-driven experiments.

`chrome://flags/#tabbed-cct-if-enabled-by-embedder`

---

**Temporarily unexpire M158 flags.**

Temporarily unexpire flags that expired as of M158. These flags will be removed soon.

`chrome://flags/#temporary-unexpire-flags-m158`

---

**TTC Live Recipe**

Selects the live streaming model recipe for TTC.

`chrome://flags/#ttc-live-recipe`
