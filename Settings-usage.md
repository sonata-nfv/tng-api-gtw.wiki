This wiki page is part of the [usage pages](Usage-documentation) of [5GTANGO's SONATA Service and Verification and Validation Platforms](https://github.com/sonata-nfv).

# Platform settings
5GTANGO's Verification and Validation Platform (V&V) supports the setting of different Service Platforms (SPs) where services can be instantiated and tested. These setting are done through the endpoint
 
```sh
/api/v3/settings/platforms
```

This endpoint maps directly to the [V&V's Platform Adapter component](https://github.com/sonata-nfv/tng-vnv-platform-adapter). Further details can be checked in [that component's wiki pages](https://github.com/sonata-nfv/tng-vnv-platform-adapter/wiki/sps#tng-vnv-platform-adapterservice_platforms).

# VIMs' settings

`/api/v3/settings/vims`|Manages VIM's settings

# WIMs' settings
`/api/v3/settings/wims`|Manages WIM's settings