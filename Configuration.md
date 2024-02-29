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

tvhgo will search for a config files at the following paths with the following order:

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

You can also find the environment variable name for each options in the [Options Overview](#options).

# Options

These configuration options are available.

## server

Server specific config.

### host

Bind host of the http server.

- Environment Variable: `TVHGO_SERVER_HOST`
- Type: `string`

### post

Bind port of the http server. Ports below `1024` may require root rights.

- Environment Variable: `TVHGO_SERVER_PORT`
- Type: `int`
- Default: `8080`

## log

Logging config.

### level

The log level.

- Environment Variable: `TVHGO_LOG_LEVEL`
- Type: `enum` (`debug`, `info`, `warning`, `error`, `fatal`)
- Default: `info`

### format

The log format.

- Environment Variable: `TVHGO_LOG_FORMAT`
- Type: `enum` (`console`, `json`)
- Default: `console`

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

## database

Database specific config.

### path

Path of the database file.

- Environment Variable: `TVHGO_DATABASE_PATH`
- Type: `string`
- Default: `./tvhgo.db`

> Note: The default for the docker image is `/data/tvhgo.db`.

## auth

Auth specific config.

### session

Session specific config.

### cookie_name

The name of the session cookie.

- Environment Variable: `TVHGO_AUTH_SESSION_COOKIE_NAME`
- Type: `string`
- Default: `tvhgo_session`

### cookie_secure

Sets the `secure` attribute of the session cookie. 
When this is set to `true` the cookie is only sent to a server with when HTTPS is enabled.

- Environment Variable: `TVHGO_AUTH_SESSION_COOKIE_SECURE`
- Type: `boolean`
- Default: `false`

> Note: If you use tvhgo behind a reverse proxy with HTTPS enabled, you should also enable this option.

### maximum_inactive_lifetime

The maximum inactive lifetime of a session. This configures the maximum lifetime of the session after the last login.

- Environment Variable: `TVHGO_AUTH_SESSION_MAXIMUM_INACTIVE_LIFETIME`
- Type: `time.Duration`
- Default: `168h` (7 days)

### maximum_lifetime

The maximum lifetime of a session.

- Environment Variable: `TVHGO_AUTH_SESSION_MAXIMUM_LIFETIME`
- Type: `time.Duration`
- Default: `720h` (30 days)

### token_rotation_interval

The rotation interval of the token.

- Environment Variable: `TVHGO_AUTH_SESSION_TOKEN_ROTATION_INTERVAL`
- Type: `time.Duration`
- Default: `30m`

### cleanup_interval

The interval of the scheduler to cleanup expired sessions. 

- Environment Variable: `TVHGO_AUTH_SESSION_CLEANUP_INTERVAL`
- Type: `time.Duration`
- Default: `12h`

### totp

TOTP ([Time-based one-time password](https://en.wikipedia.org/wiki/Time-based_one-time_password)) auth specific config.

### issuer

The totp issuer.

- Environment Variable: `TVHGO_AUTH_TOTP_ISSUER`
- Type: `string`
- Default: `tvhgo`

## metrics

Metrics config.

### enabled

This enables the metrics endpoint exposing metrics in the prometheus format.

- Environment Variable: `TVHGO_METRICS_ENABLED`
- Type: `boolean`
- Default: `false`

### path

The http path where the metrics are exposed.

- Environment Variable: `TVHGO_METRICS_PATH`
- Type: `string`
- Default: `/metrics`

### port

The http port of the metrics server.

- Environment Variable: `TVHGO_METRICS_PORT`
- Type: `int`
- Default: `8081`

> NOTE: This cannot be the same port as the normal tvhgo http server.

### host

Bind host of the metrics http server

- Environment Variable: `TVHGO_METRICS_HOST`
- Type: `string`

### token

Bearer authentication token of the http metrics endpoint.

- Environment Variable: `TVHGO_METRICS_TOKEN`
- Type: `string`
