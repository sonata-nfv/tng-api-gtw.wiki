This wiki page summarises the design of the **Readiness/Liveness** probes in the [tng-api-gtw](https://github.com/sonata-nfv/tng-api-gtw) component. For its usage, please check [here](Readiness-Liveliness-probe).

# Context
...
* **Readiness:** probe to check if the component is **ready** to receive requests;
* **Liveliness:** probe to check if the component is **alive** (i.e., can continue to receive requests).

Given the **REST APIs** we're using, the same endpoint can work for both kinds of checks: calls to check 

* readiness will fail until the component is ready to accept the kind of requests it was designed to accept;
* liveliness will succeed, unless the component is not ready to accept the kind of requests it was designed to accept;