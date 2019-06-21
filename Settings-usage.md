This wiki page is part of the [usage pages](Usage-documentation) of [5GTANGO's SONATA Service and Verification and Validation Platforms](https://github.com/sonata-nfv).

# Platform settings
5GTANGO's Verification and Validation (V&V) Platform supports the setting of different Service Platforms (SPs) where services can be instantiated and tested. These setting are done through the endpoint
 
```sh
$ curl "$VNV_URL/api/v3/settings/platforms"
```

This endpoint maps directly to the [V&V's Platform Adapter component](https://github.com/sonata-nfv/tng-vnv-platform-adapter). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-vnv-platform-adapter/wiki/sps#tng-vnv-platform-adapterservice_platforms).

# VIMs' settings
5GTANGO's Service Platform (SP) supports the definition of multiple VIMs through the following endpoint:
 
```sh
$ curl "$SP_URL/api/v3/settings/vims"
```

This endpoint [maps directly](https://github.com/sonata-nfv/tng-api-gtw/blob/master/tng-router/config/sp_routes.yml#L152) to the [SP's Infrastructure Abstraction component](https://github.com/sonata-nfv/tng-sp-ia). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-sp-ia/wiki/Rest-API-Reference#vims).

# WIMs' settings
5GTANGO's Service Platform (SP) supports the definition of multiple WIMs through the following endpoint:
 
```sh
$ curl "$SP_URL/api/v3/settings/wims"
```

This endpoint [maps directly](https://github.com/sonata-nfv/tng-api-gtw/blob/master/tng-router/config/sp_routes.yml#L157) to the [SP's Infrastructure Abstraction component](https://github.com/sonata-nfv/tng-sp-ia). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-sp-ia/wiki/Rest-API-Reference#wims).