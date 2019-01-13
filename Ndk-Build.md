# From Gradle Script
- Inside defaultConfig block
```
andriod {
    defaultConfig.ndkBuild {
        // all of the ndk-build command line parameters are configurable from arguments
        // the parameter names are the same as command line too.
        arguments 'APP_STL=c++_static'
    }
}

```
Refer to [DSL page](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.NdkBuildOptions.html) and [option list](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ExternalNativeNdkBuildOptions.html) for details

- externalNativeBuild Block
1. path
1. buildStagingDirectory
```
android {
    externalNativeBuild.ndkBuild {
        path 'relateive-to-app-build.gradle + filename'
        buildStagingDiretory 'relative-to-app's-build.gradle'
    }
}
```
Refer to [DSL page](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.NdkBuildOptions.html) for list of configurable options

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
