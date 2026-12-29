PROJECT OMEGA — ANDROID WEBVIEW PROJECT
=======================================

What is included
- Three.js first-person survival prototype.
- The four visual references supplied by the user are bundled in app/src/main/assets/images:
  battlefield.jpg, fps_view.jpg, industrial_site.jpg, operator_portrait.jpg.
- Cinematic battlefield title screen, operator portrait, and a distant industrial landmark.
- Touch joystick, drag-to-aim, fire/reload/jump/swap controls, and optional device-tilt aiming.

Build in Android Studio
1. Install Android Studio and its Android SDK.
2. Open this folder as an existing Gradle project.
3. Use JDK 17 and allow Gradle sync to finish.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).

Important
- This folder is an Android Studio project, not a prebuilt APK.
- The game imports Three.js from jsDelivr, so the first launch requires internet.
- Device motion support depends on Android/WebView permissions and device/browser support.
- This is an evolving browser-game prototype, not a AAA Call of Duty equivalent.
- For a true high-end asset pipeline, replace procedural meshes with optimized GLB/GLTF models,
  PBR materials, baked lighting, and animation; keep mobile LODs and texture sizes conservative.
