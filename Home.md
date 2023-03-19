# Introduction
Welcome to the mtTorrent wiki!

* [[Compilation]]
* [[Example of usage]]

mtTorrent is bittorrent library for C++. It includes implementation of Distributed Hash Table (DHT) system for distribution of peers without the need for trackers. Library has dependency only for Asio library (networking) and optional openssl for HTTPS trackers. Basic architecture of internal library:

![mttGeneral](https://user-images.githubusercontent.com/378856/81855285-72e0fa80-955f-11ea-8417-6246b894c438.png)