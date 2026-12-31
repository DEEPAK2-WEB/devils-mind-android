# DEVIL'S MIND (Android)
Created by Deepak Vishwakarma. App ID: com.deepakvishwakarma.devilsmind

## What you need
Node.js 22+, and the latest Android Studio (it includes the Android SDK and a JDK).

## Build and test
1. Unzip, open a terminal in the folder.
2. `npm install`
3. `npx cap sync android`
4. `npx cap open android` (wait for Gradle sync to finish; needs internet the first time)
5. Connect a phone with USB debugging on and press Run.

## Signed release APK
1. In the `android` folder create your key (once):
   `keytool -genkeypair -v -keystore devilsmind.jks -alias devilsmind -keyalg RSA -keysize 2048 -validity 10000`
   (`keytool` is in Android Studio's `jbr/bin` folder.)
2. Copy `keystore.properties.example` to `keystore.properties` and enter your passwords.
3. In `android`: Windows `gradlew.bat assembleRelease`, Mac/Linux `./gradlew assembleRelease`
4. APK: `android/app/build/outputs/apk/release/app-release.apk`

BACK UP devilsmind.jks and the passwords. Updates must be signed with the same key,
otherwise players must uninstall first and lose their progress.
For Google Play, run `./gradlew bundleRelease` and upload the .aab file.

## No computer setup: build on GitHub
Upload this folder (including `.github`) to a GitHub repository. Open Actions > Build APK,
then download `devils-mind-debug`. This is a test APK, not a release-signed one.

## Updating
Edit `www/`, run `npx cap sync android`, and raise versionCode in `android/app/build.gradle`.

## Test on your phone
Touch drag, hold and swipe puzzles; sound and music; back button (game > menu > press twice to exit);
full screen on a notched phone; keyboard on typing levels; Dare sharing; progress after closing the app.
