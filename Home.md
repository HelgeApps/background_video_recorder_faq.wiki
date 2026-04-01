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

- Lower the video resolution in **App → Settings → Video Settings → Video resolution** (default is usually 1920x1080).
- Reduce the maximum FPS in **App → Settings → Video Settings → Max frames per second** (e.g., set to 30 or 24 instead of 60).
- Disable audio recording (if you don't need it) in **App → Settings → Audio Settings → Audio recording**.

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

### Q: The app or camera does not work in the background. The camera/app turns off after a while and an error occurs.

**A:** This is usually a system-level restriction that the app cannot fully control. Some devices (especially Huawei and other Chinese brands) aggressively kill background apps or restrict camera/GPS usage.

Samsung (S series) and Pixel devices generally handle background operation well.

**Solutions:**
- Exclude the app from battery optimization and set it to **Unrestricted**.
- Disable other background restrictions if available on your phone.
- Read more about your specific device at https://dontkillmyapp.com/

![Disable battery optimization](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/battery_optimization.jpg)

Allow Autostart:

![Background Autostart](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/background_autostart.png)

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

**Examples:**

**Automate:** (add **App start** action block)

![Automate - start recording](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_0.png)
![Automate - start recording](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_1.png)
![Automate - App Start settings](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Automate_2.png)

**Tasker:** (add **Sent Intent** action)

![Tasker - add Send Intent action](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_0.png)
![Tasker - Action Edit part 1](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_1.png)
![Tasker - Action Edit part 2](https://github.com/HelgeApps/background_video_recorder_faq/raw/main/Tasker_2.png)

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