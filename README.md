name: Build APK

on:
  workflow_dispatch:
  push:
    branches: [main, master]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Prepare web files
        run: |
          mkdir -p www tmp_unzip
          find . -maxdepth 1 -name "*.zip" -exec unzip -o {} -d tmp_unzip \;
          HTML=$(find . -name "store_dashboard.html" -not -path "./www/*" | head -n 1)
          echo "Found: $HTML"
          cp "$HTML" www/index.html

      - name: Create Capacitor project
        run: |
          npm init -y
          npm i @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
          npx cap init "محلات المصباحي" com.almisbahi.store --web-dir www
          npx cap add android
          npx cap sync android

      - name: Build debug APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: almisbahi-store-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
