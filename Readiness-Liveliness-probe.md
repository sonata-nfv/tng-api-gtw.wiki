This page summarises the usage of the **Readiness/Liveliness** probe in the 5GTANGO V&V and Service platforms.

For further details please check the [design documentation](readiness-liveliness-probe-design).

# Endpoints

## /api/v3/pings

### GET

#### Example

```sh
$ curl <platform address>/api/v3/pings
{"alive_since":"2019-02-22 16:12:17 UTC"}
```
