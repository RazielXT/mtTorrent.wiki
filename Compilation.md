#### Current distribution 
mtTorrent is currently only distributed with Visual Studio project files ([Solution file](https://github.com/RazielXT/mtTorrent/blob/master/mtTorrent.sln)), but the code is written with cross-platform in mind and besides OS specific functionality does not restrict its possible usage.


#### Third party libraries
For compilation of mtTorrent library you need:
* Asio for networking ([Home](https://think-async.com/Asio/), [Git](https://github.com/chriskohlhoff/asio))
* optionally for HTTPS support OpenSSL ([Home](https://www.openssl.org), [Precompiled](https://www.npcglib.org/~stathis/blog/precompiled-openssl/))

Default configurations expect libraries in same directory as mtTorrent repository folder.


#### Compilation targets
Library supports static/dynamic library, MT/MD compilation configurations. Default Visual Studio compilation targets are for dynamic library with /MD (dynamically linked build of the Visual C++ runtime library).

#### Compilation projects
Current projects include:
* mtTorrent - main project containing full library
* SdkExample - example usage of mtTorrent API
* mtTorrentLiteGui - example usage of mtTorrent library in bigger .NET GUI project
* countryIpListParser - utility for creating packed file used for country by ip lookup, optional
