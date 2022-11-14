# Web Server Port
`keyoverlay` uses [actix](https://actix.rs/) to serve content from `localhost` / `127.0.0.1`.

The port defined in the [configuration file](https://github.com/TheRacc2/keyoverlay/wiki/Configuration) under the key `web_port` will be used by [actix](https://actix.rs/).

See [this page](https://github.com/TheRacc2/keyoverlay/wiki/Ports#web-server-port) for more information.

# Socket Port
`keyoverlay` uses [simple-websockets](https://crates.io/crates/simple-websockets) for websocket connections as [actix](https://actix.rs/) is very complicated and I'm not experienced enough with rust to use it properly.

The port defined in the [configuration file](https://github.com/TheRacc2/keyoverlay/wiki/Configuration) under the key `socket_port` will be used by [simple-websockets](https://crates.io/crates/simple-websockets).

See [this page](https://github.com/TheRacc2/keyoverlay/wiki/Ports#socket-port) for more information.