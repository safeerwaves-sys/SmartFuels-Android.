# SMART FUELS Android WebView App

This project wraps the existing SMART FUELS Google Apps Script web app in an Android WebView.

## Configured web app
`https://script.google.com/macros/s/AKfycbxO9hmK5je19A3FuCUu4Z756fAm3x0FY1NBiVmcEafsn0I3-H-gzrbBnEggDUqih_oYow/exec`

## Build the APK with GitHub Actions

1. Create a new GitHub repository named `SmartFuels-Android`.
2. Upload the contents of this ZIP to the repository root (not the ZIP file itself).
3. Make sure the default branch is named `main`.
4. Open the repository's **Actions** tab.
5. Select **Build SMART FUELS APK** and click **Run workflow**. A push to `main` also starts a build.
6. When the run finishes successfully, open that workflow run and download the **SMART-FUELS-APK** artifact.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.

## Important notes

- This is a new Android application ID: `in.smartfuels.app`.
- It will install as a separate app; it cannot update an older installed SMART FUELS APK unless that older app uses the same application ID and signing key.
- The GitHub workflow creates a debug APK for testing. A production/release APK should be signed with a private release key. Never upload a keystore or passwords into a public repository.
- The app loads your deployed Apps Script URL. Updating the web app code in Apps Script does not normally require rebuilding this Android wrapper if the `/exec` URL stays the same.
- The app requires an internet connection.
