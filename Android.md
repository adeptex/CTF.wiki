# Process Memory Dump
```
adb shell am dumpheap PID /tmp/app.dump
adb pull /tmp/app.dump
strings app.dump | grep ...
```

# Android Root Detection Bypass
https://3xpl01tc0d3r.blogspot.com/2018/06/android-root-detection-bypass.html

1. Decompile APK `apktool d -r  android.apk`
2. Modify Smali code as needed
3. Build APK `apktool b folder_name`
4. Sign APK `java -jar sign.jar android.apk` (https://github.com/appium/sign)
5. Install APK `adb install android.apk`