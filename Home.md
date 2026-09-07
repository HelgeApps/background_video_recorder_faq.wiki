# Background Video Recorder FAQ (answers to frequently asked questions)

### Q: Video Stabilization (EIS, Electronic stabilization) is not available in the app.

**A:** Video stabilization is not supported by the currently selected camera in the app settings (not all cameras support stabilization), or it is restricted by your device manufacturer (which is very common). Manufacturers often limit its use to their own Camera app and do not allow it for third-party apps from Google Play. You can read more about these limitations here: https://stackoverflow.com/a/66234509/7767664

It is known that the Samsung S23 Ultra supports stabilization for all apps. Many newer phones now allow it as well. On most older phones, however, it will not be available.

### Q: Multiple cameras / Ultra Wide Lens camera not available in the app.

**A:** Access to all cameras can be restricted by your device manufacturer. They may not expose every camera to third-party apps. In such cases, additional cameras (like the ultra-wide lens) will only be available in the manufacturer's native Camera app.

Usually, all cameras are available to third-party apps on Samsung and Pixel devices.  
- On Pixel phones, zoom out on the main screen to switch to the ultra-wide camera.  
- On Samsung phones, you can also change the camera in the app settings.

Most other manufacturers (especially Chinese brands) hide the ultra-wide camera from third-party apps. The app tries to access non-exposed cameras, but if it fails, you will see a camera error. In that case, you can only use the default back or front cameras.

### Q: Battery usage is high, battery drains fast, device becomes hot (overheating).

**A:** To reduce battery usage and heat, try the following:

- Close other apps if possible.
- Lower the video resolution in **App → Settings → Video Settings → Video resolution**.  
  Higher resolution dramatically increases processing load because the app has to capture, process, and encode **far more pixels** every frame.  
  For example:  
  - 1080p (1920×1080) ≈ 2 million pixels per frame
  - 4K (3840×2160) ≈ 8 million pixels per frame → **4× more pixels** (2× width × 2× height)
  This roughly **quadruples** the GPU/CPU work for encoding, leading to much higher battery drain and heat.
- Reduce the maximum FPS in **App → Settings → Video Settings → Max frames per second** (e.g., set to 30 or 24 instead of 60).
- Disable audio recording (if you don't need it) in **App → Settings → Audio Settings → Audio recording**.

### Q: The app, camera does not work in the background. The app turns off after a while or stops recording in the background.

**A:** This is usually caused by system-level restrictions that the app cannot fully control.

Samsung (S series) and Pixel devices generally handle background operation well by default.  
However, many other devices (especially Chinese brands) may aggressively kill background apps or restrict camera and GPS usage when the screen is off.

Most of these devices offer options to allow background activity and auto-launch, but they are usually **disabled by default** for newly installed apps.

**Solutions:**
- Exclude the app from battery optimization and set it to **Unrestricted** (or "Don't optimize" on some devices).
- For Motorola, Oppo, realme, Honor and OnePlus devices, open **App → Settings → Allowing background and off-screen work** — the app shows specific instructions there.
- Go to **App info** (long-press the app icon → App info, or via **System Settings → Apps** → select the app) → **Battery usage** section and enable **Allow background activity** (or **Allow background usage**) option.
- In **System Settings → Battery** (check "Battery Saver", "More settings" subscreens if available), look for "Manage background apps", "Limit background activity" or "App battery management" and allow background activity, add the app to the exemption list. Disable options like "Use Manage background apps" and "Improve battery while inactive" if available.
- Allow **Background autostart** (may also be called "Autolaunch" or "App launch") for the app in System Settings (often available on Xiaomi, Huawei, and Honor devices).
  At **System Settings → Apps → Background autostart** or **System Settings → Battery → App launch**.
- The app also has an option **"Automatically resume video recording after unexpected app process restart"** in **App → Settings → Recording Settings** (disabled by default). It can automatically detect when the system restarts the app and will suggest enabling this option.
- Disable "Manage app if unused" in **App info** (this prevents the system from putting the app into deep sleep mode).
  This is recommended if you don’t use the app for long periods but want it to start instantly when needed (for example, to begin recording right away with all previously granted permissions). Leaving this option enabled can put the app into deep sleep mode, causing delays or failures when you need it.
- Read detailed instructions for your specific device: [https://dontkillmyapp.com/](https://dontkillmyapp.com/)

![Disable battery optimization](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/battery_optimization.jpg)

Allow background activity (Motorola, Oppo, realme, OnePlus) at **App info → Battery usage**:
![Allow background activity](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/app_info_battery_usage_coloros.webp)

Allow Background autostart (Xiaomi / Poco example) at **System Settings → Apps → Background autostart**:
![Background Autostart](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/background_autostart.png)

### Q: Problems with the memory card (microSD) — does not delete files / no files visible but memory is full.

**A:** Some memory cards or smartphones do not handle continuous loop recording and frequent file deletion well. 

Solutions:
- Try formatting the SD card (back up important files first).
- Limit the maximum memory used for videos in **App → Settings → Recording Settings → Max memory of all videos**. Do not let the app fill the entire card.
- Try a different, higher-quality SD card (better speed class or different brand).
- Record to the phone's internal storage instead of the microSD card.
- Some users have fixed corrupted cards by connecting them to a PC and deleting the latest problematic recordings (without full formatting).

### Q: 4K/8K resolutions, 60 FPS not available in the app.

**A:** Many phone manufacturers restrict high resolutions (4K/8K) and high frame rates (60 FPS) for third-party apps. These features are often available only in the manufacturer's native Camera app. We do not impose these limits — they are set by the manufacturer.

For example, 4K and 60 FPS are available in any app on modern devices such as the Samsung S24 Ultra.

### Q: Backup / Restore a deleted video file

**A:** All recordings are stored locally on your device. The app does not have built-in cloud backup. We recommend using a cloud service such as Google Photos, Google Drive, or OneDrive. Simply select your recordings folder for automatic backup and sync.

Google Photo folder sync:

![Backup your records in Google Photo](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/photos_backup.png)

### Q: Can't play video, broken video file, how to restore

**A:** Try playing the video on a PC. You can also use video repair tools available for Android, Windows, macOS, or Linux. These tools may require a second unbroken video of similar quality from the same recording folder to help repair the corrupted file.

You can also try the online tool https://fix.video/, but local repair apps are usually more reliable.

### Q: Start/stop recording from another application (Tasker, Automate) — works on Android 14+ as well

**A:** You can control recording from other automation apps by starting an **Activity** of the app using the **Intent**:

**Package:** `com.helgeapps.backgroundvideorecorder`  
**Activity class:** `com.helgeapps.backgroundvideorecorder.ui.ActivityStartRecording`

**Actions:**
- `com.helgeapps.backgroundvideorecorder.START_RECORDING` — start recording
- `com.helgeapps.backgroundvideorecorder.STOP_RECORDING` — stop recording
- (empty) — toggle recording
- `com.helgeapps.backgroundvideorecorder.START_RECORDING_SERVICE` — start the AutoStart recording service

You can also add the extra parameter `CAMERA_ID` (String) to use a specific camera.
You can find the Camera IDs in the app's camera selection popup.

**Examples:**

**Automate:** (add **App start** action block)

![Automate - start recording](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_0.png)
![Automate - start recording](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_1.png)
![Automate - App Start settings](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_2.png)

CAMERA_ID example:

`{"CAMERA_ID": "0"}`

![Automate - CAMERA_ID](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_CAMERA_ID.webp)

**Tasker:** (add **Sent Intent** action)

![Tasker - add Send Intent action](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_0.png)
![Tasker - Action Edit part 1](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_1.png)
![Tasker - Action Edit part 2](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_2.png)

CAMERA_ID example:

`CAMERA_ID:(String) 0`

![Tasker - CAMERA_ID](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_CAMERA_ID.webp)

Both this app and your automation app must be granted the **"Appear on top"** (overlay) permission.

![Appear On Top permission](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_3.jpg)
![Appear On Top permission](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Appear_On_Top.jpg)

### Q: Night recording

**A:** To improve low-light recording, choose an FPS range where the first (minimum) value is low, for example: 8-30, 8-24, 5-24, or 10-24. Lower minimum FPS usually helps in dark conditions.

### Q: Phone calls — audio recording does not work during a call (some devices may also disable the camera)

**A:** During a phone call, most devices in many countries do not allow other apps to use the microphone. This is a system limitation. In some countries (e.g. India) call recording may be allowed, but it still depends on the specific phone model.

### Q: Restore purchases / Ads are still displayed after purchase

**A:** If you made a purchase but still see ads (e.g., this can happen during updates on Google Play if you have multiple Google accounts on your device), do the following:

1. Clear the data and cache of the Google Play Store app.
2. Uninstall the app.
3. Open Google Play Store and make sure you are signed in with the **correct Google account** used for the purchase.
4. Reinstall the app.

![Clear data and cache of Google Play](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/how_to_clear_cache.png)

### Q: Reversed / mirrored video (common on some Xiaomi devices)

**A:** Enable **"Reversed video (mirroring)"** in **App → Settings → Video Settings** to fix this in recordings.

### Q: Hide videos from media scanner so they do not appear in other gallery apps

**A:** 
- Choose a private folder (not DCIM or Movies) for recordings in **App → Settings → Recording Settings**.
- Or create an empty file named `.nomedia` (with dot prefix) inside your recordings folder. This prevents other media apps from scanning and displaying the videos.