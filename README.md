# ScaleCraft Media Android App

A lightweight Android WebView app for **https://scalecraftmedia.in/**. It opens the live website inside the app, so website content and server-side features remain managed by the existing website.

## Included

- Opens ScaleCraft Media on launch inside the app
- Keeps normal web links inside the in-app browser
- Android Back navigation
- Pull-to-refresh
- Page loading indicator
- Cookie and DOM storage support for website sessions and interactive features
- File picker support for web forms that ask users to upload a document
- Download support through Android's Download Manager
- `tel:`, `mailto:`, and other app-specific links hand off to the relevant installed app
- SSL certificate errors are not bypassed

## Important

The app requires an internet connection. It does not copy the site's backend into Android; the website's live features, forms, service information, and future page updates are loaded from the website. Features that depend on the website server must remain available on the site.

## Build

The GitHub Actions workflow at `.github/workflows/build-apk.yml` builds a debug APK and uploads it as the `scalecraft-media-apk` workflow artifact. It runs on pushes to `main` and can also be started manually from the Actions tab.

The debug APK is signed with Android's standard debug key and is suitable for personal installation/testing. A Play Store release should use a separately managed release signing key.
