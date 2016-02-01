The `os` variable command returns information about which operating system UECIDE is running on.  It takes one of a pre-defined set of keys and returns the value associated with that key:

* name

The short name of the operating system: windows, linux, macos, etc

* arch

The architecture of the computer: i386, amd64, armhf, etc

* version

Where possible get the version of the operating system

* flavor / flavour

Where possible get the flavour of the operating system (such as "debian" or "ubuntu")

E.g:

    ${os:name}
