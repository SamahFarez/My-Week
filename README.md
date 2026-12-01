# سعي (Sa'y)

A simple weekly to-do notebook (Capacitor Android app).

## Build the APK
1. Upload these files to the root of a GitHub repository.
2. Add `.github/workflows/build.yml` (given separately).
3. Open **Actions**, wait for the green check, then download **MyWeek-apk** from **Artifacts**.

The app icon is in `assets/` (icon-only.png, icon-foreground.png, icon-background.png). Replace them to change the icon.

To update the app, replace `www/index.html` and commit. The build runs again automatically.
