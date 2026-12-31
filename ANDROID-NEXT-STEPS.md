# Android app next steps

Paper Pilot is currently a mobile-friendly web game (PWA). First publish it on HTTPS with GitHub Pages and test installation on an Android device.

To create a Play Store-ready Android package later:
1. Enable GitHub Pages in repository settings.
2. Confirm the live site works at the repository Pages URL.
3. Install Node.js and Java on a computer.
4. Use Bubblewrap to initialise a Trusted Web Activity (TWA) using the live site URL.
5. Create and securely store the Android signing key.
6. Publish the Digital Asset Links file at /.well-known/assetlinks.json.
7. Build and test the signed Android App Bundle (AAB).

An APK/AAB is not included. A signed Android release requires a verified HTTPS domain and signing credentials.