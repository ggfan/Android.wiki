# Usage

# ndk-build parameters

# Knobs in Android.mk

# Knobs in Application.mk

# Gotchas
* In early ndks, libandroid, liblog and libz were automatically added. New ndks removed this features
    - Recommendation: Add it in Android.mk with [LOCAL_LDLIBS](https://developer.android.com/ndk/guides/android_mk)
* default stl-types varies depends on NDK version:
    - [system](https://developer.android.com/ndk/guides/cpp-support#c_runtime_libraries)
    - c++_shared
    - Recommendation: explicitly set it to your like.
