# Android Webview App

> ⚠️ 本專案已封存，不再維護 (archived, no longer maintained)。

## 專案時間

最後更新：2022 年 10 月

## 專案簡介

這是一個簡單的 Android WebView App，功能是在 App 內顯示指定網頁，並支援使用手機內建下載器下載網頁中的內容。專案基於開源範本修改而來，用來快速把網站包裝成 Android App。

## 內容概覽

- `app/`：Android 專案主體，含 `MainActivity` 等原生程式碼與 `build.gradle` 設定。
- `build.gradle`、`settings.gradle`、`gradle.properties`：Gradle 專案層級設定檔。
- `gradlew`、`gradlew.bat`：Gradle Wrapper 執行檔。
- `demo.apk`：已建置好的展示用 APK。
- `screenshot_demo.png`：App 展示截圖。

## 備註

- 此專案源自開源 WebView App 範本，經修改網址設定後可包裝任意網站為 Android App。
- 若要更換顯示的網站，需修改 `app/src/main/java/.../MainActivity.java` 中載入的 URL。
- 最低支援 Android API 21+。
- 此為舊專案封存，僅供保存與參考，不再更新相依套件版本。
