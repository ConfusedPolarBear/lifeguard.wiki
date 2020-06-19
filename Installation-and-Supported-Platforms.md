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
3. Run ``go build && npm run dev`` to compile the server and web UI.
4. Rename ``example_config.ini`` to ``config.ini`` and replace the values with ``REPLACEME`` in them. **This will be automatic in a future release.**
    - session_key is a 32 byte secure secret.
    - admin is a bcrypt hash for the admin password.
5. Run ``./lifeguard`` and, after some startup logs, should log a message similar to the following:
```
2020/06/19 14:43:42 server.go:63: Listening on port :5120, all interfaces
```