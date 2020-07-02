Repository includes [SdkExample](https://github.com/RazielXT/mtTorrent/tree/master/SdkExample) project showing usage of mtTorrent C++ API. Shortest downloading code can look like this:

```cpp
#include "Api\Core.h"
#include <thread>         // std::this_thread::sleep_for
#include <chrono>
#include <iostream>

int main()
{
	auto core = mttApi::Core::create();

	auto[status, torrent] = core->addFile("path/to/torrent/file.torrent");

	if (torrent)
	{
		torrent->start();

		while (!torrent->finished())
		{
			std::cout << torrent->name() << " progress: " << torrent->currentProgress() * 100 << "%%\n";
			std::this_thread::sleep_for(std::chrono::seconds(1));
		}
	}
	else
		std::cout << "Adding torrent failed with error " << (int)status;
}
```

***

### Initialization

All API classes are availabled [here](https://github.com/RazielXT/mtTorrent/tree/master/mtTorrent/Api). As first step, you need to initialize library internals by creating core object. Core object provides interface for accessing torrents and registering event alerts. Library is deinitialized with returned core object destructor. Library automatically saves and loads current torrents state during these steps.
```cpp
auto core = mttApi::Core::create();
```

### Torrent instances

You can add new instance of torrent by either `Core::addFile` or `Core::addMagnet` calls to Core. Calls return pair of Status and if possible Torrent object instance. In case of torrent file, instance is ready for start. In case of magnet, metadata download is automatically started.
```cpp
auto[status, torrent] = core->addFile("path/to/torrent/file.torrent");
auto[status2, torrent2] = core->addMagnet("magnetlink");
```

Full list of existing torrents can be received with call `Core::getTorrents`.
```cpp
auto torrents = core->getTorrents();
for (auto t : torrents)
	std::cout << torrent->name() << std::endl;
```
You can remove torrent, and optionally downloaded files, by calling `Core::removeTorrent` with torrent specific hash.
```cpp
core->removeTorrent(torrent->getFileInfo().info.hash, true);
```
### Torrent object

Using torrent object, you can access a control its current state. To start downloading torrent call `Torrent::start`, to stop downloading or any other active task leading to downloading (as metadata download or file checks) call `Torrent::stop`. To find out if torrent was started you can call `Torrent::getActiveState`. To get information about currently running state use `Torrent::getState`.

```cpp
auto state = torrent->getState();

switch (state)
{
case mttApi::Torrent::State::CheckingFiles:
	break;
case mttApi::Torrent::State::DownloadingMetadata:
	break;
case mttApi::Torrent::State::Downloading:
	break;
case mttApi::Torrent::State::Seeding:
	break;
case mttApi::Torrent::State::Interrupted:
	break;
case mttApi::Torrent::State::Inactive:
default:
	break;
}
```

`Torrent::State::Interrupted` is set in case torrent failed in its task and had to be automatically stopped. To check happened error see `Torrent::getLastError`.