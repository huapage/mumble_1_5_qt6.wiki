https://github.com/mumble-voip/mumble/blob/master/docs/dev/build-instructions/build_static.md


https://github.com/mumble-voip/mumble/issues/6626

[on Nov 10, 2024](https://github.com/mumble-voip/mumble/issues/6626#issuecomment-2466566549)

We're looking for a minimum Qt version of 6.2 since https://github.com/mumble-voip/mumble/commit/ab7285fbe3748f251cca8d0a769292561e0782a2.


https://github.com/mumble-voip/vcpkg

commit 78b752fea5157c6bade3d26c3c0cbbd32712b459 (HEAD -> master, origin/master, origin/HEAD)

Author: Robert Adam <dev@robert-adam.de>

Date:   Sat Mar 22 17:26:36 2025 +0100

    Add SQLite QtSql dependency back as client still depends on it



brew install autoconf

brew install automake

brew install libtool

brew install autoconf-archive

In macOS m2 chip

make "-DVCPKG_TARGET_TRIPLET=arm64-osx" "-Dstatic=ON" "-DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake" "-DIce_HOME=~/vcpkg/installed/arm64-osx" "-DCMAKE_BUILD_TYPE=Release" ..

https://stackoverflow.com/questions/69803659/what-is-the-proper-way-to-build-for-macos-x86-64-using-cmake-on-apple-m1-arm

for x64 build, update CMakeLists.txt

set(CMAKE_OSX_ARCHITECTURES "x86_64")

or

set(CMAKE_OSX_ARCHITECTURES "x86_64" CACHE INTERNAL "" FORCE)

make "-DVCPKG_TARGET_TRIPLET=x64-osx" "-Dstatic=ON" "-DCMAKE_TOOLCHAIN_FILE=~/vcpkg/scripts/buildsystems/vcpkg.cmake" "-DIce_HOME=~/vcpkg/installed/x64-osx" "-DCMAKE_BUILD_TYPE=Release" ..




