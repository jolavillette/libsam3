# libsam3

A small C library to connect a program to [I2P](https://geti2p.net), through the
[SAM v3](https://geti2p.net/en/docs/api/samv3) interface of the I2P router.
RetroShare uses it for its hidden nodes on I2P.

This repository is a fork of [i2p/libsam3](https://github.com/i2p/libsam3). Its
branch `bleeding-edge` holds the fixes of
[RetroShare Bleeding Edge](https://github.com/jolavillette/RetroShare), whose build
downloads the library by itself: you only need this repository to work on it.

## Branches

| Branch | Content |
|---|---|
| `bleeding-edge` | the official code with our fixes merged |
| `combo-ncs` | the commit of `bleeding-edge` that Bleeding Edge compiles |
| `fix/...` | one branch per fix |
| `master` | the official code |

## Use it

Copy the two files of one of these folders into your program:

- `src/libsam3`: each call waits for its answer.
- `src/libsam3a`: the calls return at once, your program is told of the answers.
  Not available on Windows.

The I2P router must run with its SAM interface enabled. [examples](examples)
shows the main uses: look up a name, send and receive a stream or datagrams.

## Build

You need git, make and a C compiler:

    git clone -b bleeding-edge https://github.com/jolavillette/libsam3.git
    cd libsam3
    make build
    make check

`make build` makes `libsam3.a`, `make check` runs the tests. On Windows, link your
program with `-lws2_32 -lwsock32`.

## Licence

A permissive licence, at the top of each source file.
