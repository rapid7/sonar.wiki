Although Project Sonar relies on ZMap as its primary workhorse, there are a number of tools available that can perform large-scale scanning.

* [Nscan](https://github.com/OffensivePython/Nscan): Nscan is a fast Network scanner optimized for internet-wide scanning purposes and inspired by Masscan and Zmap

* [Masscan](https://github.com/robertdavidgraham/masscan): MASSCAN supports insane scanning speeds and can handle probe generation and response decoding that has to be done out-of-process in ZMap.

* [Nmap](http://www.nmap.org/): This standby can handle fairly large networks without blinking, but does require some tuning. Support for Lua scripts (NSEs) make it possible grab interesting data across large networks. An example NSE for banner grabbing can be found [here](https://github.com/hdm/scan-tools/blob/master/nse/banner-plus.nse)

* [udpblast](https://github.com/hdm/scan-tools/blob/master/src/udpblast.c). This utility was the original UDP scanner for Sonar prior to ZMap being released. It isn't the fastest scanner, but it did a decent job of internet-wide scanning. The main limitation is that IP addresses need to fed into the tool's standard input.
