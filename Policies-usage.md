This page is part of the [usage pages](Usage-documentation) of [5GTANGO's SONATA Service Platform](https://github.com/sonata-nfv).

# Placement policies
5GTANGO's Service Platform (SP) supports the definition of multiple VIMs through the following endpoint:
 
```sh
$ curl "$SP_URL/api/v3/policies/placement"
```

This endpoint [maps directly](https://github.com/sonata-nfv/tng-api-gtw/blob/master/tng-router/config/sp_routes.yml#L152) to the [SP's Infrastructure Abstraction component](https://github.com/sonata-nfv/tng-sp-ia). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-sp-ia/wiki/Rest-API-Reference#vims).
# Run-time policies