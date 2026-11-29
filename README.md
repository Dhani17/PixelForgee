# PixelForge Android build
1. Create a new GitHub repo, upload everything in this folder (keep .github).
2. Open the Actions tab, run "Build APK" (it also runs on every push).
3. When it is green, download the artifact PixelForge-debug-apk, unzip it, install app-debug.apk on your phone (allow install from unknown sources).
Local alternative: install Node 20, JDK 17, Android Studio, then: npm install && npx cap add android && npx cap sync android && npx cap open android
This is a debug APK. A Play Store release needs a signing key.
