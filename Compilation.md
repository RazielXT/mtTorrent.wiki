#### Package distribution
mtTorrent is currently distributed with:
* Visual Studio project files ([Solution file](https://github.com/RazielXT/mtTorrent/blob/master/mtTorrent.sln))
* CMakeFiles


#### Third party libraries
For compilation of mtTorrent library you need:
* Asio for networking ([Home](https://think-async.com/Asio/), [Git](https://github.com/chriskohlhoff/asio))
* optionally for HTTPS support OpenSSL ([Home](https://www.openssl.org), [Precompiled](https://www.npcglib.org/~stathis/blog/precompiled-openssl/))
* ImGui for SdkGuiExample project ([Git](https://github.com/ocornut/imgui))

Asio and ImGui are included as git submodules

#### Compilation targets
Visual Studio:
* Library supports static/dynamic library, MT/MD compilation configurations. Default Visual Studio compilation targets are for dynamic library with /MD (dynamically linked build of the Visual C++ runtime library).

CMake:
* Select library type in [mtTorrent/CMakeLists.txt](https://github.com/RazielXT/mtTorrent/blob/master/mtTorrent/CMakeLists.txt#L106)

#### Compilation projects
Current projects include:
* mtTorrent - main project containing full library
* SdkExample - example usage of mtTorrent API
* SdkGuiExample - similar example but with Gui
* mtTorrentLiteGui - (Windows only) example usage of mtTorrent library in bigger .NET GUI project
* countryIpListParser - utility for creating packed file used for country by ip lookup, optional
