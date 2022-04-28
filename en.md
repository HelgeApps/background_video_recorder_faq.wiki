# Droid Dashcam FAQ (answers to frequent questions):

### Q: Video Stabilization (EIS, Electronic stabilization) is not available in the app.

**A:** It's not supported by your current selected camera in the app settings (not all cameras support stabilization) or it's restricted by your device manufacture. Manufacturers often restrict its use and it's available only for standard Camera app. You can read more about limitations for other apps here https://stackoverflow.com/a/66234509/7767664


### Q: Multiple cameras / wide lens camera not available in the app.

**A:** Access to all cameras can be restricted by your device manufacture, they may not have exposed all cameras to be used by other apps. In such case it will be available only for standard Camera app. Usually all cameras available for any apps on Samsung devices. Xiaomi always restricts access to all cameras. From Android 10+ wide lens camera can not be activated on Pixel devices - read here https://stackoverflow.com/q/59806590/7767664


### Q: Battery usage is high, battery drains fast, device becomes hot.

**A:** Well.. let's figure it out. First it's not just another social app which usually just needs only Internet from your device, it's a dashcam app which needs quite a lot of modules of your device:
   - GPS module (to get speed and coordinates to draw them all as labels on video frames)
   - Network cellular module (GPS module can use it and app needs it to get current address from GPS coordinates)
   - Camera (video recording)
   - Microphone (audio recording)
   - Android native media recorder module (which uses CPU and GPU of device to encode video and to draw subtitles on each camera frame)

Looks much difficult than a social app, doesn't? :)

So basically it's not issue of the app, all these modules will may drain your battery.

But to save battery you can lower values of some settings or disable them, for example:

   - set lower video resolution at "Settings/Video Settings/Video resolution" (usually it's 1920x1080 by default, set it 1280x720 or lower)
   - set lower values of FPS range at "Settings/Video Settings/Max frames per second"
   - disable address subtitles at "Settings/Subtitles Settings/Subtitles Address Overlay" (because app uses your network data to get it on GPS coordinates updates) or make updates less frequent, you can do it at "Settings/Subtitles Settings/Update Address Frequency"
   - disable audio recording at "Settings/Audio Settings/Audio recording" (uses your device microphone)
   - record videos with screen turned off or lower brightness of you your device screen at system settings

And you have to use a good charger for your device in the car. You should no use the app without charger.


### Q: Recording from two cameras (back and front) at the same time.

**A:** Not all phones support capture from two cameras at the same time (there are seem to be very few devices which support it).
   Only in Android 11+ was added the ability to check if a device supports the use of two cameras at the same time or not.
   The performance will be greatly affected (and battery), because frames need to be processed from two cameras, drawing subtitles on each frame from two cameras and video encoding into two video files.
   So for now low priority, when there will be many devices on Android 11+, more powerfull and which supports the use of two cameras then it such feature may be implemented.

### Q: Problems with the memory card (microSD) - does not delete files / there are no files on the card, but the memory is full

**О:** The only problem here is in the card itself and the application has nothing to do with it... (for app it doesn't matter where to write video files), it should normally record and write to the memory of phone (the logic is the same as with microSD card). Cards do not last long with constant writing to them.
Solutions: try to format it, limit the maximum volume for video recording on the card (Settings/Other settings/Max. volume of all videos), do not allow it to fill all the space of the card, otherwise there will be glitches, buy another card, of a higher quality class, a desirable small volume, record to the phone memory instead of an external microSD card.

### Q: 4K/8K resolutions, 60/120 FPS (frames per second) not available in the app.

**A:** Even if native camera supports 4k/8k resolutions application may not have them cause it can restrict them to certain devices, since in comparison with the native "Camera" app, this app processes each frame from the camera before recording into a video file, it draws subtitles (text) of the address, time, coordinates and speed over the video, respectively, the load on the phone's resources is higher and recording with such resolutions will not be able to process even 24 frames per second on low-power phones, not to mention 30/60/120 frames... 60/120 FPS themselves are usually available only to the native Camera application only and for developers of other applications it's not available, and even if they were available, then again, a similar problem would be that not all frames would have time to be processed in a second.

### Q: The camera or GPS does not work in the background, after a while the camera in the background turns off, error happens.

**A:** It only depends on your phone, because it's a system error and the application cannot control it in any way. Often such problems happen with Huawei and also with little-known Chinese devices. On Samsung and Pixel it will work without problems in the background, and if your model isn't like this, then the conclusion is obvious - the problem is in the device.
Possible solutions: add the app to exclusions for optimization/energy battery saving and other background restrictions (if available on your phone) so that the app can run in the background without interruption. Also read about your phone ad https://dontkillmyapp.com/

### Q: GPS - bad speed values, GPS accuracy

**A:** the app only takes speed values ​​from the GPS module of your device. You need to make sure that a phone has a good signal to satellites, do not test in closed buildings, there are cases that when a phone is connected to the car outlet (charger) the GPS error increases or other interference in the car can cause it.
You can check GPS accuracy (error in meters) using the following application https://play.google.com/store/apps/details?id=com.eclipsim.gpsstatus2 (test it in a car with a charger and just on the street - on foot, without charger, and compare GPS error/accuracy).
There are also two methods for getting location in Android. In Droid Dashcam, you can change the method in Settings/Other settings.
If the speed values ​​are bad, then try the old "Location Manager" method. If the values ​​are zero or are rarely updated, then try the new "Fused Location Provider API" method.

### Q: Start/stop recording from another application (Tasker, Automate)

**A:** You can start/stop recording from another application by starting the background recording service of the Droid Dashcam using the `Intent`:

_Action_ - `com.helge.droiddashcam.START_RECORDING` or `com.helge.droiddashcam.STOP_RECORDING`,

_Package_ - `com.helge.droiddashcam`

An example of starting recording with **Automate**:

![Automate start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Automate_1.png)

An example of starting recording with **Tasker**:

![Tasker start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Tasker%201_1.png)
![Tasker start Droid Dashcam recording service](https://github.com/HelgeApps/droid_dashcam_faq/raw/main/Tasker%202-3_1.png)

p.s. on Android 11 the first start of recording from another application should occur when the screen is unlocked, because in the background you cannot start the service and use the camera right away, you need to make the application visible at least once (new restriction) - if the screen is unlocked, then on the start recording command the application will be opened (it will be visible to you) and recording will start, subsequent commands after that can be executed in the background when device is locked and screen is turned off, if you do not close the service manually. Therefore, it is better that the service constantly available in notifications so that you can execute the start recording command at any time when the screen is locked.