# Supported Platforms
Bug reports will only be accepted for platforms where all components are listed as supported below.

## ZFS versions
| Platform          | Version     | Supported?         | Notes                                  |
|-------------------|-------------|--------------------|----------------------------------------|
| zfsonlinux        | >= 0.8.2    | :white_check_mark: | Only supported with tagged releases    |
| zfsonlinux        | < 0.8.2     | :x:                | n/a                                    |
| OpenZFS           | >= 2.0      | :white_check_mark: | Pending until officially released      |

## Linux version
| Platform                   | Version  | Officially supported?  | Notes                                |
|----------------------------|----------|------------------------|--------------------------------------|
| Debian (or any derivative) | >= 9.0   | :white_check_mark:     | n/a                                  |
| FreeBSD                    | any      | :x:                    | See below                            |

FreeBSD is not currently supported as none of the current maintainers are fluent in FreeBSD setup or administration. If anyone is knowledgeable in this and is interested in assisting with this, please open an issue!

# Installation
## From pre-compiled packages
This is the only stable version of Lifeguard. TODO.

## Compiling from source
Warning: Code in this branch may be broken at any point, it is the active development branch!

1. Clone the master branch and ``cd`` into it
2. Run ``npm install`` to install webpack and vue.
3. Run ``make`` to run all unit tests, compile the server and web UI.
4. Rename ``example_config.ini`` to ``config.ini``.
5. Run ``./lifeguard``. On the first run, it will prompt you for an administrator password **without displaying what you type**. After the initial startup logs, you should see a message similar to the following:
```
2020/06/19 14:43:42 server.go:63: Listening on port :5120, all interfaces
```