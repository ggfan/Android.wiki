# CMake Readings
- [Modern CMake](https://cliutils.gitlab.io/modern-cmake/)

# Top level hooks inside Gradle
- [android.ndkDirectory](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.BaseExtension.html#com.android.build.gradle.BaseExtension:ndkDirectory)
- [android.defaultConfig.ndk](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.DefaultConfig.html#com.android.build.gradle.internal.dsl.DefaultConfig:ndk)
- android.defaultConfig.externalNativeBuild
- android.externalNativeBuild

# Gradle externalNativeBuild
- [Android Plugin DSL](https://google.github.io/android-gradle-dsl/current/index.html)
- [CMakeOptions inside defaultConfig block](https://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ExternalNativeCmakeOptions.html)
- looks and feel [CMakeOptions](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ExternalNativeBuildOptions.html)
- [CMake Configuration Block](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.CmakeOptions.html)

# Tips
- add_subdirectory(srcDir, binDir)
```
    1. In the top leve CMakeLists.txt, binDir is mandatory
    2. $ANDROID_ABI needs to be embedded inside the binDir (either explicitly or implicitly).
       This is because that android builds multiple ABIs, different abi's object files would overwrite each other
       if not separate them -- when that happens, every build is fresh from start,
       even when there is no source code change.
    3. CMAKE_BINARY_DIR for android has ABI embedded, it could be used directly ( so are others )
```

# Gradle Invoke Format
```
/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/cmake
arguments : 
-H${Your-Project}/MyApplication/app
-B${YourProject}/app/.externalNativeBuild/cmake/debug/armeabi-v7a
-DANDROID_ABI=armeabi-v7a
-DANDROID_PLATFORM=android-15
-DCMAKE_LIBRARY_OUTPUT_DIRECTORY=${YOUR-PROJECT}/app/build/intermediates/cmake/debug/obj/armeabi-v7a
-DCMAKE_BUILD_TYPE=Debug
-DANDROID_NDK=${your-sdk}/ndk-bundle
-DCMAKE_CXX_FLAGS=
-DCMAKE_TOOLCHAIN_FILE=${your-sdk}/ndk-bundle/build/cmake/android.toolchain.cmake
-DCMAKE_MAKE_PROGRAM=${your-sdk}/cmake/3.6.4111459/bin/ninja
-GAndroid Gradle - Ninja

```
source: project json file under . ${project}/app/.externalNativeBuild/...

# CMake Enabled Variablesget_cmake_property(_variableNames VARIABLES)
CMake saves it in [VARIABLES](https://stackoverflow.com/questions/9298278/cmake-print-out-all-accessible-variables-in-a-script) property.    

| Name | Debug | Release  |
|------|:------:|:-------:|
|ANDROID |  Y   |   Y     |
|ANDROID_ABI | Y | Y |
|ANDROID_AR| Y | Y |
${yourNdk}/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ar
ANDROID_ARCH_NAME=arm64
ANDROID_ARM_MODE=thumb
ANDROID_ASM_COMPILER=${yourSdk}/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang
ANDROID_COMPILER_FLAGS=-isystem ${yourNDK}/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security
ANDROID_COMPILER_FLAGS_CXX=-std=c++11
ANDROID_COMPILER_FLAGS_DEBUG=-O0 -fno-limit-debug-info
ANDROID_COMPILER_FLAGS_RELEASE=-O2 -DNDEBUG
ANDROID_COMPILER_IS_CLANG=TRUE
ANDROID_CXX_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang++
ANDROID_CXX_STANDARD_LIBRARIES="/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++_static.a" "/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++abi.a"
ANDROID_C_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang
ANDROID_FUNCTION_LEVEL_LINKING=TRUE
ANDROID_GOLD_LINKER=TRUE
ANDROID_HEADER_TRIPLE=aarch64-linux-android
ANDROID_HOST_PREBUILTS=/Users/gfan/Library/Android/sdk/ndk-bundle/prebuilt/darwin-x86_64
ANDROID_HOST_TAG=darwin-x86_64
ANDROID_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now
ANDROID_LINKER_FLAGS_EXE=-Wl,--gc-sections -Wl,-z,nocopyreloc -pie -fpie
ANDROID_LLVM_TOOLCHAIN_PREFIX=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/
ANDROID_LLVM_TRIPLE=aarch64-none-linux-android
ANDROID_NATIVE_API_LEVEL=21
ANDROID_NDK=/Users/gfan/Library/Android/sdk/ndk-bundle
ANDROID_NDK=/Users/gfan/Library/Android/sdk/ndk-bundle
ANDROID_NDK_ABI_NAME=arm64-v8a
ANDROID_NDK_BETA=0
ANDROID_NDK_BUILD=4828580
ANDROID_NDK_HOST_SYSTEM_NAME=darwin-x86_64
ANDROID_NDK_HOST_X64=TRUE
ANDROID_NDK_LAYOUT=RELEASE
ANDROID_NDK_MAJOR=17
ANDROID_NDK_MINOR=1
ANDROID_NDK_RELEASE=r17.1.4828580
ANDROID_NDK_REVISION=17.1.4828580
ANDROID_NDK_REVISION_REGEX=^Pkg\.Desc = Android NDK
Pkg\.Revision = ([0-9]+)\.([0-9]+)\.([0-9]+)(-beta([0-9]+))?
ANDROID_NDK_SOURCE_PROPERTIES=Pkg.Desc = Android NDK
Pkg.Revision = 17.1.4828580

ANDROID_NDK_TOOLCHAIN_INCLUDED=true
ANDROID_NOEXECSTACK=TRUE
ANDROID_NO_UNDEFINED=TRUE
ANDROID_PIE=TRUE
ANDROID_PIE_FLAGS=-pie;-fpie
ANDROID_PLATFORM=android-21
ANDROID_PLATFORM_LEVEL=21
ANDROID_RANLIB=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ranlib
ANDROID_RELRO=TRUE
ANDROID_STL=c++_static
ANDROID_STL_PREFIX=llvm-libc++
ANDROID_STL_STATIC_LIBRARIES=c++_static;c++abi
ANDROID_SYSROOT=/Users/gfan/Library/Android/sdk/ndk-bundle/sysroot
ANDROID_SYSROOT_ABI=arm64
ANDROID_SYSTEM_LIBRARY_PATH=/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64
ANDROID_TOOLCHAIN=clang
ANDROID_TOOLCHAIN_NAME=aarch64-linux-android-clang
ANDROID_TOOLCHAIN_PREFIX=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-
ANDROID_TOOLCHAIN_ROOT=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64
ARM64_V8A=TRUE
CMAKE_ANDROID_ARCH_ABI=arm64-v8a
CMAKE_AR=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ar
CMAKE_AR=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ar
CMAKE_ASM_COMPILER_EXTERNAL_TOOLCHAIN=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64
CMAKE_ASM_COMPILER_TARGET=aarch64-none-linux-android
CMAKE_ASM_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security 
CMAKE_ASM_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security 
CMAKE_ASM_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_ASM_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_ASM_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_ASM_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_BASE_NAME=clang++
CMAKE_BINARY_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/.externalNativeBuild/cmake/debug/arm64-v8a
CMAKE_BUILD_TOOL=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/ninja
CMAKE_BUILD_TYPE=Debug
CMAKE_C11_COMPILE_FEATURES=c_static_assert
CMAKE_C11_EXTENSION_COMPILE_OPTION=-std=gnu11
CMAKE_C11_STANDARD_COMPILE_OPTION=-std=c11
CMAKE_C90_COMPILE_FEATURES=c_function_prototypes
CMAKE_C90_EXTENSION_COMPILE_OPTION=-std=gnu90
CMAKE_C90_STANDARD_COMPILE_OPTION=-std=c90
CMAKE_C99_COMPILE_FEATURES=c_restrict;c_variadic_macros
CMAKE_C99_EXTENSION_COMPILE_OPTION=-std=gnu99
CMAKE_C99_STANDARD_COMPILE_OPTION=-std=c99
CMAKE_CFG_INTDIR=.
CMAKE_COMMAND=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/cmake
CMAKE_CPACK_COMMAND=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/cpack
CMAKE_CROSSCOMPILING=TRUE
CMAKE_CTEST_COMMAND=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/ctest
CMAKE_CURRENT_BINARY_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/.externalNativeBuild/cmake/debug/arm64-v8a
CMAKE_CURRENT_LIST_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
CMAKE_CURRENT_LIST_FILE=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/CMakeLists.txt
CMAKE_CURRENT_SOURCE_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
CMAKE_CXX11_COMPILE_FEATURES=cxx_alias_templates;cxx_alignas;cxx_alignof;cxx_attributes;cxx_auto_type;cxx_constexpr;cxx_decltype;cxx_decltype_incomplete_return_types;cxx_default_function_template_args;cxx_defaulted_functions;cxx_defaulted_move_initializers;cxx_delegating_constructors;cxx_deleted_functions;cxx_enum_forward_declarations;cxx_explicit_conversions;cxx_extended_friend_declarations;cxx_extern_templates;cxx_final;cxx_func_identifier;cxx_generalized_initializers;cxx_inheriting_constructors;cxx_inline_namespaces;cxx_lambdas;cxx_local_type_template_args;cxx_long_long_type;cxx_noexcept;cxx_nonstatic_member_init;cxx_nullptr;cxx_override;cxx_range_for;cxx_raw_string_literals;cxx_reference_qualified_functions;cxx_right_angle_brackets;cxx_rvalue_references;cxx_sizeof_member;cxx_static_assert;cxx_strong_enums;cxx_thread_local;cxx_trailing_return_types;cxx_unicode_literals;cxx_uniform_initialization;cxx_unrestricted_unions;cxx_user_literals;cxx_variadic_macros;cxx_variadic_templates
CMAKE_CXX11_EXTENSION_COMPILE_OPTION=-std=gnu++11
CMAKE_CXX11_STANDARD_COMPILE_OPTION=-std=c++11
CMAKE_CXX14_COMPILE_FEATURES=cxx_aggregate_default_initializers;cxx_attribute_deprecated;cxx_binary_literals;cxx_contextual_conversions;cxx_decltype_auto;cxx_digit_separators;cxx_generic_lambdas;cxx_lambda_init_captures;cxx_relaxed_constexpr;cxx_return_type_deduction;cxx_variable_templates
CMAKE_CXX14_EXTENSION_COMPILE_OPTION=-std=gnu++14
CMAKE_CXX14_STANDARD_COMPILE_OPTION=-std=c++14
CMAKE_CXX98_COMPILE_FEATURES=cxx_template_template_parameters
CMAKE_CXX98_EXTENSION_COMPILE_OPTION=-std=gnu++98
CMAKE_CXX98_STANDARD_COMPILE_OPTION=-std=c++98
CMAKE_CXX_ABI_COMPILED=TRUE
CMAKE_CXX_ARCHIVE_APPEND=<CMAKE_AR> q  <TARGET> <LINK_FLAGS> <OBJECTS>
CMAKE_CXX_ARCHIVE_CREATE=<CMAKE_AR> qc <TARGET> <LINK_FLAGS> <OBJECTS>
CMAKE_CXX_ARCHIVE_FINISH=<CMAKE_RANLIB> <TARGET>
CMAKE_CXX_CL_SHOWINCLUDES_PREFIX=
CMAKE_CXX_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang++
CMAKE_CXX_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang++
CMAKE_CXX_COMPILER_ABI=ELF
CMAKE_CXX_COMPILER_ARG1=
CMAKE_CXX_COMPILER_ENV_VAR=CXX
CMAKE_CXX_COMPILER_EXTERNAL_TOOLCHAIN=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64
CMAKE_CXX_COMPILER_ID=Clang
CMAKE_CXX_COMPILER_ID_RUN=1
CMAKE_CXX_COMPILER_ID_TEST_FLAGS=-c
CMAKE_CXX_COMPILER_LOADED=1
CMAKE_CXX_COMPILER_NAMES=CC
CMAKE_CXX_COMPILER_TARGET=aarch64-none-linux-android
CMAKE_CXX_COMPILER_VERSION=3.8
CMAKE_CXX_COMPILER_WORKS=TRUE
CMAKE_CXX_COMPILER_WRAPPER=
CMAKE_CXX_COMPILE_FEATURES=cxx_template_template_parameters;cxx_alias_templates;cxx_alignas;cxx_alignof;cxx_attributes;cxx_auto_type;cxx_constexpr;cxx_decltype;cxx_decltype_incomplete_return_types;cxx_default_function_template_args;cxx_defaulted_functions;cxx_defaulted_move_initializers;cxx_delegating_constructors;cxx_deleted_functions;cxx_enum_forward_declarations;cxx_explicit_conversions;cxx_extended_friend_declarations;cxx_extern_templates;cxx_final;cxx_func_identifier;cxx_generalized_initializers;cxx_inheriting_constructors;cxx_inline_namespaces;cxx_lambdas;cxx_local_type_template_args;cxx_long_long_type;cxx_noexcept;cxx_nonstatic_member_init;cxx_nullptr;cxx_override;cxx_range_for;cxx_raw_string_literals;cxx_reference_qualified_functions;cxx_right_angle_brackets;cxx_rvalue_references;cxx_sizeof_member;cxx_static_assert;cxx_strong_enums;cxx_thread_local;cxx_trailing_return_types;cxx_unicode_literals;cxx_uniform_initialization;cxx_unrestricted_unions;cxx_user_literals;cxx_variadic_macros;cxx_variadic_templates;cxx_aggregate_default_initializers;cxx_attribute_deprecated;cxx_binary_literals;cxx_contextual_conversions;cxx_decltype_auto;cxx_digit_separators;cxx_generic_lambdas;cxx_lambda_init_captures;cxx_relaxed_constexpr;cxx_return_type_deduction;cxx_variable_templates
CMAKE_CXX_COMPILE_OBJECT=<CMAKE_CXX_COMPILER>  <DEFINES> <INCLUDES> <FLAGS> -o <OBJECT> -c <SOURCE>
CMAKE_CXX_COMPILE_OPTIONS_EXTERNAL_TOOLCHAIN=--gcc-toolchain=
CMAKE_CXX_COMPILE_OPTIONS_PIC=-fPIC
CMAKE_CXX_COMPILE_OPTIONS_PIE=-fPIE
CMAKE_CXX_COMPILE_OPTIONS_SYSROOT=--sysroot=
CMAKE_CXX_COMPILE_OPTIONS_TARGET=--target=
CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY=-fvisibility=
CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY_INLINES_HIDDEN=-fvisibility-inlines-hidden
CMAKE_CXX_CREATE_ASSEMBLY_SOURCE=<CMAKE_CXX_COMPILER> <DEFINES> <INCLUDES> <FLAGS> -S <SOURCE> -o <ASSEMBLY_SOURCE>
CMAKE_CXX_CREATE_PREPROCESSED_SOURCE=<CMAKE_CXX_COMPILER> <DEFINES> <INCLUDES> <FLAGS> -E <SOURCE> > <PREPROCESSED_SOURCE>
CMAKE_CXX_CREATE_SHARED_LIBRARY=<CMAKE_CXX_COMPILER> <CMAKE_SHARED_LIBRARY_CXX_FLAGS> <LANGUAGE_COMPILE_FLAGS> <LINK_FLAGS> <CMAKE_SHARED_LIBRARY_CREATE_CXX_FLAGS> <SONAME_FLAG><TARGET_SONAME> -o <TARGET> <OBJECTS> <LINK_LIBRARIES>
CMAKE_CXX_CREATE_SHARED_MODULE=<CMAKE_CXX_COMPILER> <CMAKE_SHARED_LIBRARY_CXX_FLAGS> <LANGUAGE_COMPILE_FLAGS> <LINK_FLAGS> <CMAKE_SHARED_LIBRARY_CREATE_CXX_FLAGS> <SONAME_FLAG><TARGET_SONAME> -o <TARGET> <OBJECTS> <LINK_LIBRARIES>
CMAKE_CXX_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security -std=c++11 
CMAKE_CXX_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security -std=c++11 
CMAKE_CXX_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_CXX_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_CXX_FLAGS_DEBUG_INIT=-g
CMAKE_CXX_FLAGS_MINSIZEREL=-Os -DNDEBUG
CMAKE_CXX_FLAGS_MINSIZEREL_INIT=-Os -DNDEBUG
CMAKE_CXX_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_CXX_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_CXX_FLAGS_RELEASE_INIT=-O3 -DNDEBUG
CMAKE_CXX_FLAGS_RELWITHDEBINFO=-O2 -g -DNDEBUG
CMAKE_CXX_FLAGS_RELWITHDEBINFO_INIT=-O2 -g -DNDEBUG
CMAKE_CXX_IGNORE_EXTENSIONS=inl;h;hpp;HPP;H;o;O;obj;OBJ;def;DEF;rc;RC
CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES=/usr/include
CMAKE_CXX_IMPLICIT_LINK_DIRECTORIES=/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/lib64/clang/6.0.2/lib/linux/aarch64;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/lib/gcc/aarch64-linux-android/4.9.x;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/aarch64-linux-android/lib64;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/aarch64-linux-android/lib;/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64/usr/lib
CMAKE_CXX_IMPLICIT_LINK_FRAMEWORK_DIRECTORIES=
CMAKE_CXX_IMPLICIT_LINK_LIBRARIES=m;dl;c;dl
CMAKE_CXX_INFORMATION_LOADED=1
CMAKE_CXX_LIBRARY_ARCHITECTURE=
CMAKE_CXX_LINKER_PREFERENCE=30
CMAKE_CXX_LINKER_PREFERENCE_PROPAGATES=1
CMAKE_CXX_LINK_EXECUTABLE=<CMAKE_CXX_COMPILER>  <FLAGS> <CMAKE_CXX_LINK_FLAGS> <LINK_FLAGS> <OBJECTS>  -o <TARGET> <LINK_LIBRARIES>
CMAKE_CXX_OUTPUT_EXTENSION=.o
CMAKE_CXX_PLATFORM_ID=
CMAKE_CXX_SIMULATE_ID=
CMAKE_CXX_SIMULATE_VERSION=
CMAKE_CXX_SIZEOF_DATA_PTR=8
CMAKE_CXX_SOURCE_FILE_EXTENSIONS=C;M;c++;cc;cpp;cxx;mm;CPP
CMAKE_CXX_STANDARD_COMPUTED_DEFAULT=98
CMAKE_CXX_STANDARD_DEFAULT=98
CMAKE_CXX_STANDARD_INCLUDE_DIRECTORIES=/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/include;/Users/gfan/Library/Android/sdk/ndk-bundle/sources/android/support/include;/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++abi/include
CMAKE_CXX_STANDARD_LIBRARIES=-latomic -lm "/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++_static.a" "/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++abi.a"
CMAKE_CXX_STANDARD_LIBRARIES_INIT=-latomic -lm "/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++_static.a" "/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++abi.a"
CMAKE_CXX_VERBOSE_FLAG=-v
CMAKE_C_ABI_COMPILED=TRUE
CMAKE_C_ARCHIVE_APPEND=<CMAKE_AR> q  <TARGET> <LINK_FLAGS> <OBJECTS>
CMAKE_C_ARCHIVE_CREATE=<CMAKE_AR> qc <TARGET> <LINK_FLAGS> <OBJECTS>
CMAKE_C_ARCHIVE_FINISH=<CMAKE_RANLIB> <TARGET>
CMAKE_C_CL_SHOWINCLUDES_PREFIX=
CMAKE_C_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang
CMAKE_C_COMPILER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin/clang
CMAKE_C_COMPILER_ABI=ELF
CMAKE_C_COMPILER_ARG1=
CMAKE_C_COMPILER_ENV_VAR=CC
CMAKE_C_COMPILER_EXTERNAL_TOOLCHAIN=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64
CMAKE_C_COMPILER_ID=Clang
CMAKE_C_COMPILER_ID_RUN=1
CMAKE_C_COMPILER_ID_TEST_FLAGS=-c;-Aa;-D__CLASSIC_C__
CMAKE_C_COMPILER_LOADED=1
CMAKE_C_COMPILER_NAMES=cc
CMAKE_C_COMPILER_TARGET=aarch64-none-linux-android
CMAKE_C_COMPILER_VERSION=3.8
CMAKE_C_COMPILER_WORKS=TRUE
CMAKE_C_COMPILER_WRAPPER=
CMAKE_C_COMPILE_FEATURES=c_function_prototypes;c_restrict;c_variadic_macros;c_static_assert
CMAKE_C_COMPILE_OBJECT=<CMAKE_C_COMPILER> <DEFINES> <INCLUDES> <FLAGS> -o <OBJECT>   -c <SOURCE>
CMAKE_C_COMPILE_OPTIONS_EXTERNAL_TOOLCHAIN=--gcc-toolchain=
CMAKE_C_COMPILE_OPTIONS_PIC=-fPIC
CMAKE_C_COMPILE_OPTIONS_PIE=-fPIE
CMAKE_C_COMPILE_OPTIONS_SYSROOT=--sysroot=
CMAKE_C_COMPILE_OPTIONS_TARGET=--target=
CMAKE_C_COMPILE_OPTIONS_VISIBILITY=-fvisibility=
CMAKE_C_CREATE_ASSEMBLY_SOURCE=<CMAKE_C_COMPILER> <DEFINES> <INCLUDES> <FLAGS> -S <SOURCE> -o <ASSEMBLY_SOURCE>
CMAKE_C_CREATE_PREPROCESSED_SOURCE=<CMAKE_C_COMPILER> <DEFINES> <INCLUDES> <FLAGS> -E <SOURCE> > <PREPROCESSED_SOURCE>
CMAKE_C_CREATE_SHARED_LIBRARY=<CMAKE_C_COMPILER> <CMAKE_SHARED_LIBRARY_C_FLAGS> <LANGUAGE_COMPILE_FLAGS> <LINK_FLAGS> <CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS> <SONAME_FLAG><TARGET_SONAME> -o <TARGET> <OBJECTS> <LINK_LIBRARIES>
CMAKE_C_CREATE_SHARED_MODULE=<CMAKE_C_COMPILER> <CMAKE_SHARED_LIBRARY_C_FLAGS> <LANGUAGE_COMPILE_FLAGS> <LINK_FLAGS> <CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS> <SONAME_FLAG><TARGET_SONAME> -o <TARGET> <OBJECTS> <LINK_LIBRARIES>
CMAKE_C_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security 
CMAKE_C_FLAGS=-isystem /Users/gfan/Library/Android/sdk/ndk-bundle/sysroot/usr/include/aarch64-linux-android -D__ANDROID_API__=21 -g -DANDROID -ffunction-sections -funwind-tables -fstack-protector-strong -no-canonical-prefixes -Wa,--noexecstack -Wformat -Werror=format-security 
CMAKE_C_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_C_FLAGS_DEBUG=-O0 -fno-limit-debug-info 
CMAKE_C_FLAGS_DEBUG_INIT=-g
CMAKE_C_FLAGS_MINSIZEREL=-Os -DNDEBUG
CMAKE_C_FLAGS_MINSIZEREL_INIT=-Os -DNDEBUG
CMAKE_C_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_C_FLAGS_RELEASE=-O2 -DNDEBUG 
CMAKE_C_FLAGS_RELEASE_INIT=-O3 -DNDEBUG
CMAKE_C_FLAGS_RELWITHDEBINFO=-O2 -g -DNDEBUG
CMAKE_C_FLAGS_RELWITHDEBINFO_INIT=-O2 -g -DNDEBUG
CMAKE_C_IGNORE_EXTENSIONS=h;H;o;O;obj;OBJ;def;DEF;rc;RC
CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES=/usr/include
CMAKE_C_IMPLICIT_LINK_DIRECTORIES=/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/lib64/clang/6.0.2/lib/linux/aarch64;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/lib/gcc/aarch64-linux-android/4.9.x;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/aarch64-linux-android/lib64;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/aarch64-linux-android/lib;/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64/usr/lib
CMAKE_C_IMPLICIT_LINK_FRAMEWORK_DIRECTORIES=
CMAKE_C_IMPLICIT_LINK_LIBRARIES=dl;c;dl
CMAKE_C_INFORMATION_LOADED=1
CMAKE_C_LIBRARY_ARCHITECTURE=
CMAKE_C_LINKER_PREFERENCE=10
CMAKE_C_LINK_EXECUTABLE=<CMAKE_C_COMPILER> <FLAGS> <CMAKE_C_LINK_FLAGS> <LINK_FLAGS> <OBJECTS>  -o <TARGET> <LINK_LIBRARIES>
CMAKE_C_OUTPUT_EXTENSION=.o
CMAKE_C_PLATFORM_ID=
CMAKE_C_SIMULATE_ID=
CMAKE_C_SIMULATE_VERSION=
CMAKE_C_SIZEOF_DATA_PTR=8
CMAKE_C_SOURCE_FILE_EXTENSIONS=c;m
CMAKE_C_STANDARD_COMPUTED_DEFAULT=11
CMAKE_C_STANDARD_DEFAULT=11
CMAKE_C_STANDARD_LIBRARIES=-latomic -lm
CMAKE_C_STANDARD_LIBRARIES_INIT=-latomic -lm
CMAKE_C_VERBOSE_FLAG=-v
CMAKE_DEPFILE_FLAGS_C=-MD -MT <OBJECT> -MF <DEPFILE>
CMAKE_DEPFILE_FLAGS_CXX=-MD -MT <OBJECT> -MF <DEPFILE>
CMAKE_DL_LIBS=dl
CMAKE_EXECUTABLE_RPATH_LINK_CXX_FLAG=-Wl,-rpath-link,
CMAKE_EXECUTABLE_RPATH_LINK_C_FLAG=-Wl,-rpath-link,
CMAKE_EXECUTABLE_RUNTIME_CXX_FLAG_SEP=:
CMAKE_EXECUTABLE_RUNTIME_C_FLAG_SEP=:
CMAKE_EXECUTABLE_SUFFIX=
CMAKE_EXE_EXPORTS_CXX_FLAG=-Wl,--export-dynamic
CMAKE_EXE_EXPORTS_C_FLAG=-Wl,--export-dynamic
CMAKE_EXE_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now -Wl,--gc-sections -Wl,-z,nocopyreloc -pie -fpie 
CMAKE_EXE_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now -Wl,--gc-sections -Wl,-z,nocopyreloc -pie -fpie 
CMAKE_EXE_LINKER_FLAGS_DEBUG=
CMAKE_EXE_LINKER_FLAGS_MINSIZEREL=
CMAKE_EXE_LINKER_FLAGS_RELEASE=
CMAKE_EXE_LINKER_FLAGS_RELWITHDEBINFO=
CMAKE_EXE_LINK_DYNAMIC_CXX_FLAGS=-Wl,-Bdynamic
CMAKE_EXE_LINK_DYNAMIC_C_FLAGS=-Wl,-Bdynamic
CMAKE_EXE_LINK_STATIC_CXX_FLAGS=-Wl,-Bstatic
CMAKE_EXE_LINK_STATIC_C_FLAGS=-Wl,-Bstatic
CMAKE_EXPORT_COMPILE_COMMANDS=OFF
CMAKE_EXTRA_GENERATOR=Android Gradle
CMAKE_FILES_DIRECTORY=/CMakeFiles
CMAKE_FIND_LIBRARY_PREFIXES=lib
CMAKE_FIND_LIBRARY_SUFFIXES=.so;.a
CMAKE_FIND_ROOT_PATH=/Users/gfan/Library/Android/sdk/ndk-bundle
CMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY
CMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY
CMAKE_FIND_ROOT_PATH_MODE_PACKAGE=ONLY
CMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER
CMAKE_GENERATOR=Ninja
CMAKE_GENERATOR_PLATFORM=
CMAKE_GENERATOR_TOOLSET=
CMAKE_HOME_DIRECTORY=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
CMAKE_HOST_APPLE=1
CMAKE_HOST_SYSTEM=Darwin-17.7.0
CMAKE_HOST_SYSTEM_NAME=Darwin
CMAKE_HOST_SYSTEM_PROCESSOR=x86_64
CMAKE_HOST_SYSTEM_VERSION=17.7.0
CMAKE_HOST_UNIX=1
CMAKE_INCLUDE_FLAG_C=-I
CMAKE_INCLUDE_FLAG_CXX=-I
CMAKE_INCLUDE_FLAG_C_SEP=
CMAKE_INCLUDE_SYSTEM_FLAG_C=-isystem 
CMAKE_INCLUDE_SYSTEM_FLAG_CXX=-isystem 
CMAKE_INSTALL_DEFAULT_COMPONENT_NAME=Unspecified
CMAKE_INSTALL_PREFIX=/usr/local
CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT=1
CMAKE_INSTALL_SO_NO_EXE=0
CMAKE_INTERNAL_PLATFORM_ABI=ELF
CMAKE_LIBRARY_ARCHITECTURE_REGEX=[a-z0-9_]+(-[a-z0-9_]+)?-linux-gnu[a-z0-9_]*
CMAKE_LIBRARY_OUTPUT_DIRECTORY=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/build/intermediates/cmake/debug/obj/arm64-v8a
CMAKE_LIBRARY_PATH_FLAG=-L
CMAKE_LIBRARY_PATH_TERMINATOR=
CMAKE_LINKER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ld
CMAKE_LINKER=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ld
CMAKE_LINK_LIBRARY_FLAG=-l
CMAKE_LINK_LIBRARY_SUFFIX=
CMAKE_MAJOR_VERSION=3
CMAKE_MAKE_PROGRAM=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/bin/ninja
CMAKE_MATCH_0=Ninja
CMAKE_MATCH_1=
CMAKE_MATCH_2=
CMAKE_MATCH_3=
CMAKE_MATCH_COUNT=0
CMAKE_MINIMUM_REQUIRED_VERSION=3.4.1
CMAKE_MINOR_VERSION=6
CMAKE_MODULE_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now 
CMAKE_MODULE_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now 
CMAKE_MODULE_LINKER_FLAGS_DEBUG=
CMAKE_MODULE_LINKER_FLAGS_MINSIZEREL=
CMAKE_MODULE_LINKER_FLAGS_RELEASE=
CMAKE_MODULE_LINKER_FLAGS_RELWITHDEBINFO=
CMAKE_NM=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-nm
CMAKE_OBJCOPY=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-objcopy
CMAKE_OBJDUMP=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-objdump
CMAKE_PARENT_LIST_FILE=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/CMakeLists.txt
CMAKE_PATCH_VERSION=0
CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES=/lib;/lib32;/lib64;/usr/lib;/usr/lib32;/usr/lib64
CMAKE_PLATFORM_INFO_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/.externalNativeBuild/cmake/debug/arm64-v8a/CMakeFiles/3.6.0-rc2
CMAKE_PLATFORM_NO_VERSIONED_SONAME=1
CMAKE_PLATFORM_USES_PATH_WHEN_NO_SONAME=1
CMAKE_POSITION_INDEPENDENT_CODE=TRUE
CMAKE_PROJECT_NAME=Project
CMAKE_RANLIB=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ranlib
CMAKE_RANLIB=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-ranlib
CMAKE_ROOT=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/share/cmake-3.6
CMAKE_SHARED_LIBRARY_CREATE_CXX_FLAGS=-shared
CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS=-shared
CMAKE_SHARED_LIBRARY_CXX_FLAGS=-fPIC
CMAKE_SHARED_LIBRARY_C_FLAGS=-fPIC
CMAKE_SHARED_LIBRARY_LINK_C_FLAGS=
CMAKE_SHARED_LIBRARY_LINK_DYNAMIC_CXX_FLAGS=-Wl,-Bdynamic
CMAKE_SHARED_LIBRARY_LINK_DYNAMIC_C_FLAGS=-Wl,-Bdynamic
CMAKE_SHARED_LIBRARY_LINK_STATIC_CXX_FLAGS=-Wl,-Bstatic
CMAKE_SHARED_LIBRARY_LINK_STATIC_C_FLAGS=-Wl,-Bstatic
CMAKE_SHARED_LIBRARY_PREFIX=lib
CMAKE_SHARED_LIBRARY_RPATH_LINK_CXX_FLAG=-Wl,-rpath-link,
CMAKE_SHARED_LIBRARY_RPATH_LINK_C_FLAG=-Wl,-rpath-link,
CMAKE_SHARED_LIBRARY_RUNTIME_CXX_FLAG_SEP=:
CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG=
CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG_SEP=:
CMAKE_SHARED_LIBRARY_SONAME_CXX_FLAG=-Wl,-soname,
CMAKE_SHARED_LIBRARY_SONAME_C_FLAG=-Wl,-soname,
CMAKE_SHARED_LIBRARY_SUFFIX=.so
CMAKE_SHARED_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now 
CMAKE_SHARED_LINKER_FLAGS=-Wl,--exclude-libs,libgcc.a -Wl,--exclude-libs,libatomic.a -nostdlib++ --sysroot /Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64 -Wl,--build-id -Wl,--warn-shared-textrel -Wl,--fatal-warnings -L/Users/gfan/Library/Android/sdk/ndk-bundle/sources/cxx-stl/llvm-libc++/libs/arm64-v8a -Wl,--no-undefined -Wl,-z,noexecstack -Qunused-arguments -Wl,-z,relro -Wl,-z,now 
CMAKE_SHARED_LINKER_FLAGS_DEBUG=
CMAKE_SHARED_LINKER_FLAGS_MINSIZEREL=
CMAKE_SHARED_LINKER_FLAGS_RELEASE=
CMAKE_SHARED_LINKER_FLAGS_RELWITHDEBINFO=
CMAKE_SHARED_MODULE_CREATE_CXX_FLAGS=-shared
CMAKE_SHARED_MODULE_CREATE_C_FLAGS=-shared
CMAKE_SHARED_MODULE_CXX_FLAGS=-fPIC
CMAKE_SHARED_MODULE_C_FLAGS=-fPIC
CMAKE_SHARED_MODULE_LINK_DYNAMIC_CXX_FLAGS=-Wl,-Bdynamic
CMAKE_SHARED_MODULE_LINK_DYNAMIC_C_FLAGS=-Wl,-Bdynamic
CMAKE_SHARED_MODULE_LINK_STATIC_CXX_FLAGS=-Wl,-Bstatic
CMAKE_SHARED_MODULE_LINK_STATIC_C_FLAGS=-Wl,-Bstatic
CMAKE_SHARED_MODULE_PREFIX=lib
CMAKE_SHARED_MODULE_SUFFIX=.so
CMAKE_SIZEOF_VOID_P=8
CMAKE_SKIP_INSTALL_RPATH=NO
CMAKE_SKIP_RPATH=NO
CMAKE_SOURCE_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
CMAKE_STATIC_LIBRARY_PREFIX=lib
CMAKE_STATIC_LIBRARY_SUFFIX=.a
CMAKE_STATIC_LINKER_FLAGS=
CMAKE_STATIC_LINKER_FLAGS_DEBUG=
CMAKE_STATIC_LINKER_FLAGS_MINSIZEREL=
CMAKE_STATIC_LINKER_FLAGS_RELEASE=
CMAKE_STATIC_LINKER_FLAGS_RELWITHDEBINFO=
CMAKE_STRIP=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-strip
CMAKE_SYSROOT=/Users/gfan/Library/Android/sdk/ndk-bundle/sysroot
CMAKE_SYSROOT_COMPILE=/Users/gfan/Library/Android/sdk/ndk-bundle/sysroot
CMAKE_SYSTEM=Android-1
CMAKE_SYSTEM_INCLUDE_PATH=/usr/include/w32api;/usr/X11R6/include;/usr/include/X11;/usr/pkg/include;/opt/csw/include;/opt/include;/usr/openwin/include
CMAKE_SYSTEM_INFO_FILE=Platform/Android
CMAKE_SYSTEM_LIBRARY_PATH=/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64/usr/lib;/usr/lib/w32api;/usr/X11R6/lib;/usr/lib/X11;/usr/pkg/lib;/opt/csw/lib;/opt/lib;/usr/openwin/lib
CMAKE_SYSTEM_LOADED=1
CMAKE_SYSTEM_NAME=Android
CMAKE_SYSTEM_PREFIX_PATH=/usr/local;/usr;/;/Users/gfan/Library/Android/sdk/cmake/3.6.4111459;/usr/local
CMAKE_SYSTEM_PROCESSOR=aarch64
CMAKE_SYSTEM_PROGRAM_PATH=/usr/pkg/bin
CMAKE_SYSTEM_SPECIFIC_INFORMATION_LOADED=1
CMAKE_SYSTEM_SPECIFIC_INITIALIZE_LOADED=1
CMAKE_SYSTEM_VERSION=1
CMAKE_TOOLCHAIN_FILE=/Users/gfan/Library/Android/sdk/ndk-bundle/build/cmake/android.toolchain.cmake
CMAKE_TRY_COMPILE_PLATFORM_VARIABLES=ANDROID_TOOLCHAIN;ANDROID_ABI;ANDROID_PLATFORM;ANDROID_STL;ANDROID_PIE;ANDROID_CPP_FEATURES;ANDROID_ALLOW_UNDEFINED_SYMBOLS;ANDROID_ARM_MODE;ANDROID_ARM_NEON;ANDROID_DISABLE_NO_EXECUTE;ANDROID_DISABLE_RELRO;ANDROID_DISABLE_FORMAT_STRING_CHECKS;ANDROID_CCACHE
CMAKE_TWEAK_VERSION=0
CMAKE_UNAME=/usr/bin/uname
CMAKE_VERBOSE_MAKEFILE=FALSE
CMAKE_VERSION=3.6.0-rc2
CXX_TEST_WAS_RUN=1
C_TEST_WAS_RUN=1
INCLUDE_CMAKE_TOOLCHAIN_FILE_IF_REQUIRED=include("/Users/gfan/Library/Android/sdk/ndk-bundle/build/cmake/android.toolchain.cmake")
PRESET_CMAKE_SYSTEM_NAME=TRUE
PROJECT_BINARY_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/.externalNativeBuild/cmake/debug/arm64-v8a
PROJECT_NAME=Project
PROJECT_SOURCE_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
Project_BINARY_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app/.externalNativeBuild/cmake/debug/arm64-v8a
Project_SOURCE_DIR=/Users/gfan/tmp/AndroidStudioProjects/MyApplication/app
RUN_CONFIGURE=ON
UNIX=1
USE_NOSTDLIBXX=TRUE
_CMAKE_EXTRA_GENERATOR_NO_SPACES=AndroidGradle
_CMAKE_INSTALL_DIR=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459
_CMAKE_TOOLCHAIN_LOCATION=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin;/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin
_CMAKE_TOOLCHAIN_PREFIX=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-
_CMAKE_USER_CXX_COMPILER_PATH=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin
_CMAKE_USER_C_COMPILER_PATH=/Users/gfan/Library/Android/sdk/ndk-bundle/toolchains/llvm/prebuilt/darwin-x86_64/bin
_INCLUDED_FILE=NOTFOUND
_INCLUDED_SYSTEM_INFO_FILE=/Users/gfan/Library/Android/sdk/cmake/3.6.4111459/share/cmake-3.6/Modules/Platform/Android.cmake
_INCLUDED_TOOLCHAIN_FILE=/Users/gfan/Library/Android/sdk/ndk-bundle/build/cmake/android.toolchain.cmake
_IN_TC=0
__COMPILER_CLANG=1
__COMPILER_GNU=1
__UNIX_PATHS_INCLUDED=1
appleClangPolicy=NEW
f=
library=
log-lib=/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64/usr/lib/liblog.so
native-lib_LIB_DEPENDS=general;/Users/gfan/Library/Android/sdk/ndk-bundle/platforms/android-21/arch-arm64/usr/lib/liblog.so;
type=
val=0
