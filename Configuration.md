tvhgo can be configured using environment variables or a config file.

* [Config via File](#config-via-file)
* [Config via Environment Variable](#config-via-environment-variables)
* [Options](#options)

> Note: Environment Variables will be overridden by the config file.

# Config via File

The configuration file in in the YAML format and looks like this:

```yaml
server:
  host: 127.0.0.1
  port: 8080

tvheadend:
  scheme: http
  host: <tvheadend_host>
  port: 9981
  username: <tvheadend_username>
  password: <tvheadend_password>

database:
  path: ./tvhgo.db
```

tvhgo will search for a config files at the following path with the following order:

- ./config.yml
- ./config.yaml
- /etc/tvhgo/config.yml
- /etc/tvhgo/config.yaml

# Config via Environment Variable

To configure tvhgo using environment variables, you can use the following syntax:

```bash
TVHGO_<SECTION_NAMES...>_<CONFIG_PROPERTY>=<VALUE>
```

For example, to configure the tvheadend password:

```bash
TVHGO_TVHEADEND_PASSWORD=<YOUR_PASSWORD>
```

# Options

These configuration options are available.

## server

Server specific config.

### host

Bind host of the http server.

- Environment Variable: `TVHGO_SERVER_HOST`
- Type: `string`
- Default: ``

### post

Bind port of the http server. Ports below `1024` may require root rights.

- Environment Variable: `TVHGO_SERVER_PORT`
- Type: `int`
- Default: `8080`

## tvheadend

Tvheadend specific config.

### scheme

Scheme of the tvheadend server url.

- Environment Variable: `TVHGO_TVHEADEND_SCHEME`
- Type: `string`
- Default: `http`

### host

Host (hostname or ip) of the tvheadend server.

- Environment Variable: `TVHGO_TVHEADEND_HOST`
- Type: `string`
- **Required**

### port

Port of the tvheadend server.

- Environment Variable: `TVHGO_TVHEADEND_PORT`
- Type: `int`
- Default: `9981`

### username

Username of the tvheadend server.

- Environment Variable: `TVHGO_TVHEADEND_USERNAME`
- Type: `string`

### password

Password of the tvheadend server.

- Environment Variable: `TVHGO_TVHEADEND_PASSWORD`
- Type: `string`

> **Note:** It is recommended to configure the tvheadend password via a environment variable.
