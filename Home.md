# Android Naked App
## Build
1. With CMake
```
    add_executable(your-exe-name, your-file-lists)
```
2. NdkBuild
```
   Android.mk:  include $(BUILD_EXECUTABLE) 
```
Gotchas: enable [fPIE](https://developer.android.com/ndk/guides/application_mk) for Android 5.0+. I just built for new Android, it will be enabled automatically

## Execution
* adb push your-exe-name /data/local/tmp/
* adb shell; cd /data/local/tmp ; ./your-exe-name
you might have to add executable flags ( chmod 777...)



