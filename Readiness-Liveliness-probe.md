This page summarises the usage of the **Readiness/Liveliness** probe in the 5GTANGO V&V and Service platforms.

# Context
...
* **Readiness:** probe to check if the component is **ready** to receive requests;
* **Liveliness:** probe to check if the component is **alive** (i.e., can continue to receive requests).

Given the **REST APIs** we're using, the same endpoint can work for both kinds of checks: calls to check 

* readiness will fail until the component is ready to accept the kind of requests it was designed to accept;
* liveliness will succeed, unless the component is not ready to accept the kind of requests it was designed to accept;

For further details please check the [design documentation](readiness-liveliness-probe-design).

# Endpoints

## /api/v3/pings

### GET

#### Example

```sh
$ curl <platform address>/api/v3/pings
{"alive_since":"2019-02-22 16:12:17 UTC"}
```
