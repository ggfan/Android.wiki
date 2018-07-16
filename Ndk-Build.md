# Usage

# ndk-build parameters

# Knobs in Android.mk

# Knobs in Application.mk

# Gotchas
* In early ndks, libandroid, liblog and libz were automatically added. New ndks removed this features: Add it in App
* default stl-types varies depends on NDK version:
    - system
    - c++_shared
    - Recommendation: explicitly set it to your like.
