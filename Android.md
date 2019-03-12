# Process Memory Dump
```
adb shell am dumpheap PID /tmp/app.dump
adb pull /tmp/app.dump
strings app.dump | grep ...
```
