#### Package distribution
mtTorrent is currently distributed with:
* Visual Studio project files ([Solution file](https://github.com/RazielXT/mtTorrent/blob/master/mtTorrent.sln))
* CMakeFiles


#### Third party libraries
For compilation of mtTorrent library you need:
* Asio for networking ([Home](https://think-async.com/Asio/), [Git](https://github.com/chriskohlhoff/asio))
* optionally for HTTPS support OpenSSL ([Home](https://www.openssl.org))
* Qt for Gui example client (version 6.2+)

Asio and is included as git submodule

#### Compilation targets
Visual Studio:
* Library supports static/dynamic library, MT/MD compilation configurations. Default Visual Studio compilation targets are for static library.

CMake:
* Select library type in [mtTorrent/CMakeLists.txt](https://github.com/RazielXT/mtTorrent/blob/master/mtTorrent/CMakeLists.txt#L110)

#### Compilation projects
Current projects include:
* mtTorrent - main project containing full library
* SdkExample - example usage of mtTorrent API in console application
* mtTorrentGui - example usage of mtTorrent library in Gui application, using Qt
* countryIpListParser - utility for creating packed file used for country by ip lookup, optional
