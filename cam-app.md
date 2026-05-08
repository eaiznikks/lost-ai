You are a senior Android + networking engineer.

Build a COMPLETE working Android application in Kotlin using Android Studio.

GOAL:
The Android phone should capture a HIGH RESOLUTION photo and instantly display it on a Samsung Tizen TV browser over the same WiFi network.

IMPORTANT:
DO NOT create a Tizen native app.
Use the Samsung TV browser only.

The TV will open:
http://PHONE_IP:8080

The Android app should host a local HTTP server and serve the latest captured image.

==================================================
TECH STACK
==================================================

- Kotlin
- Jetpack Compose
- CameraX
- NanoHTTPD
- Coroutines
- Min SDK 26
- Target latest stable Android SDK

==================================================
APP FLOW
==================================================

1. Open app
2. Show live camera preview
3. Show Capture button
4. Capture highest quality image possible
5. Resize image to maximum 3840x2160 while maintaining aspect ratio
6. Compress image as JPEG quality 95
7. Save image as latest.jpg
8. Local HTTP server instantly serves latest.jpg
9. TV browser auto-refreshes and shows latest image fullscreen

==================================================
VERY IMPORTANT REQUIREMENTS
==================================================

- DO NOT use WebRTC
- DO NOT use WebSockets
- DO NOT use Firebase
- DO NOT use cloud APIs
- DO NOT use Base64 image transfer
- DO NOT use MJPEG streaming
- Everything must work locally over WiFi

==================================================
NETWORKING
==================================================

Use NanoHTTPD.

Create local HTTP server on port 8080.

Routes:

GET /
Return fullscreen HTML viewer page

GET /latest.jpg
Return latest captured image

==================================================
TV VIEWER PAGE
==================================================

The HTML page served at "/" should:

- Have black background
- Show image fullscreen
- Auto refresh image every 500ms
- Preserve image aspect ratio
- Work on Samsung TV browser

Use simple HTML/CSS/JS only.

Viewer requirements:

- Fullscreen image
- object-fit: contain
- No scrollbars
- Smooth refresh

==================================================
CAMERA REQUIREMENTS
==================================================

Use CameraX.

Requirements:

- Back camera
- Live preview
- Capture button
- CAPTURE_MODE_MAXIMIZE_QUALITY
- Use highest supported resolution
- Save image internally

==================================================
IMAGE PROCESSING
==================================================

After capture:

1. Decode bitmap safely
2. Resize to maximum 3840x2160
3. Maintain aspect ratio
4. Compress JPEG quality 95
5. Overwrite latest.jpg

Optimize memory usage.

Avoid OutOfMemory crashes.

==================================================
UI REQUIREMENTS
==================================================

Jetpack Compose UI.

Screen should show:

- Camera preview fullscreen
- Capture button bottom center
- Current phone IP address
- Text:
  Open on TV:
  http://PHONE_IP:8080

Modern clean UI.

==================================================
PERMISSIONS
==================================================

Handle runtime permissions properly:

- CAMERA
- INTERNET
- ACCESS_WIFI_STATE

==================================================
IMPORTANT IMPLEMENTATION DETAILS
==================================================

Create proper project structure.

Separate:

- Camera logic
- HTTP server
- Image processing
- UI

Use coroutines for background processing.

Do NOT block UI thread.

==================================================
OUTPUT REQUIREMENTS
==================================================

Generate COMPLETE WORKING CODE.

Include:

- Full Gradle dependencies
- AndroidManifest.xml
- MainActivity.kt
- NanoHTTPD server implementation
- CameraX setup
- Compose UI
- HTML viewer page
- Utility classes
- IP address helper

The code should compile directly in Android Studio.

==================================================
EXPECTED FINAL BEHAVIOR
==================================================

Phone and Samsung TV are on same WiFi.

User opens app.

App shows:

http://192.168.x.x:8080

User enters this URL in Samsung TV browser.

TV shows fullscreen viewer.

User taps capture button on phone.

Within 1 second the captured high resolution image appears on TV fullscreen.

==================================================
FOCUS ON:
==================================================

- Stability
- Simplicity
- Low latency
- High image quality
- Minimal dependencies
- Production-like structure