# Container Images

This repository contains images used in various contexts in LecPac Consulting or for its clients.

This provided is maintained by [LecPac Consulting](https://lecpac-consulting.com), a Managed Services Provider (MSP) based in France.
Images are automatically rebuilt every week.

Licensed under the [Apache-2.0](LICENSE) license.

## Available images

- `ghcr.io/lecpac-consulting/container-images/base:stable`: Ubuntu 24.04 based image that contains various tools useful in containerized environments, such as git, jq, bash, curl, python3 and pip.
- `ghcr.io/lecpac-consulting/container-images/toolkit-fs:stable`: Ubuntu 24.04 based image that contains all tools from `base` plus additional tools useful in filesystem operations: cryptsetup, mdadm, xfsprogs, fio.
- `ghcr.io/lecpac-consulting/container-images/mongosync:stable`: The image contains all tools from `base` plus [Mongosync](https://www.mongodb.com/docs/mongosync/current/).
- `ghcr.io/lecpac-consulting/container-images/toolkit-sync:stable`: The image contains tools useful in synchronization operations: curl and age.

`base` and `toolkit-fs` are also available on Ubuntu 26.04 using the `-ubn26` tag suffix (e.g. `base:stable-ubn26`, `toolkit-fs:stable-ubn26`).
