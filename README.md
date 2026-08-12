# Simple Dialer (Android)

A basic dialer app: dial pad, call log, and support for being set as your
phone's default dialer app.

## What's included
- Dial pad screen (tap digits, call, delete)
- Call log screen (reads recent calls, tap an entry to call it back)
- "Set as Default" button — registers this app as an eligible default
  dialer via Android's RoleManager
- Minimal `InCallService` (required by Android for any app that wants to
  be the default dialer — the system's own in-call screen still handles
  the actual call UI here)

## How to build the APK (free, using Android Studio)

1. **Install Android Studio** (free): https://developer.android.com/studio
2. **Open this project**: Android Studio → Open → select the `SimpleDialer` folder
3. Let Gradle sync (first time may take a few minutes — it downloads the
   Android SDK components it needs)
4. Build the APK:
   - Menu: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**
   - When it finishes, click the "locate" link in the notification, or find
     it at: `app/build/outputs/apk/debug/app-debug.apk`
5. **Install it on your iQOO Neo 10R**:
   - Easiest: copy the APK to the phone and open it (allow "install unknown apps"
     for your file manager when prompted), OR
   - Via ADB (since you've already got this set up):
     ```
     adb install app/build/outputs/apk/debug/app-debug.apk
     ```

## Making it your default dialer
After installing, open the app and tap **"Set as Default"**. Android will
show a system dialog asking you to confirm — accept it, and this app
becomes your phone's default dialer. You can always switch back from
**Settings → Apps → Default apps → Phone app**.

## Permissions
On first launch the app will ask for: Call Phone, Read Phone State, Read
Call Log, and Read Contacts. All are required for the dial pad and call
log features to work.

## Notes / things you may want to extend later
- Currently the system's own in-call screen appears during calls
  (`MyInCallService` doesn't draw a custom UI yet) — you can build a custom
  answer/reject/mute screen by expanding `MyInCallService.kt`
- No contacts-name lookup yet — call log shows raw numbers only
- No search/filter in the call log yet
