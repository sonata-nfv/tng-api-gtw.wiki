This page is part of the [usage pages](Usage-documentation) of [5GTANGO's SONATA Service Platform](https://github.com/sonata-nfv).

# Placement policies
5GTANGO's Service Platform (SP) supports the definition of multiple placement policies for the NSs stored in the Catalogue, through the following endpoint:
 
```sh
$ curl "$SP_URL/api/v3/policies/placement"
```

This endpoint [maps directly](https://github.com/sonata-nfv/tng-api-gtw/blob/master/tng-router/config/sp_routes.yml#L108) to the [SP's Policies Manager component](https://github.com/sonata-nfv/tng-policy-mngr). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-policy-mngr/wiki).

# Run-time policies
5GTANGO's Service Platform (SP) supports the definition of multiple run-time policies for the NSs stored in the Catalogue, through the following endpoint:
 
```sh
$ curl "$SP_URL/api/v3/policies"
```

This endpoint [maps directly](https://github.com/sonata-nfv/tng-api-gtw/blob/master/tng-router/config/sp_routes.yml#L108) to the [SP's Policies Manager component](https://github.com/sonata-nfv/tng-policy-mngr). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-policy-mngr/wiki).