This page explains the usage of the Gatekeeper in making (network service lifecycle changing) requests. Please check the [chosen design](Requests-management-design) for further details.

At the moment of writing, we support the following kinds of requests:

* Network services:
    * **Instantiate a service:** to deploy an instance of a Network Service Descriptor (NSD); 
    * **Scale a service instance:** to scale out or in a deployed instance of an NSD;
    * **Terminate a service instance:** to terminate a deployed instance of an NSD;
* Network slices:
    * **Instantiate a network slice:** to deploy an instance of a Network Slice Template (NST), which implies instantiating all services that are part of the template and interconnecting them;
    * **Terminate a network slice instance:** to terminate a deployed instance of a NST, which implies terminating all service instances that were instantiated when the NST has been instantiated and disconnecting them;
* **Listing requests:** listing requests done.

All of them need an **authenticated user** (see [Users management usage](https://github.com/sonata-nfv/tng-api-gtw/wiki/Users-management-usage#authenticated-user)). In the examples below we are assuming that the login token obtained is stored in an environment variable named `TOKEN`. The URL of the Service Platform is saved in an environment variable named `SP_URL`.

# Instantiating a network service
To instantiate a network service means to deploy an instance of a service described by an NSD. For this, and assuming the NSD UUID is stored in an enviroment variable called `NSD_UUID`, we can request the instantiation with the command

```sh
curl -X POST -H “authorization:bearer $TOKEN” "$SP_URL/api/v3/requests" \
  -d '{"service_uuid":"$NSD_UUID", "request_type":"CREATE_SERVICE"}'
```

The above command is so often used that we made the `request_type` parameter equal to `CREATE_SERVICE` by default, so the above is equivalent to 

```sh
curl -X POST -H “authorization:bearer $TOKEN” "$SP_URL/api/v3/requests" \
  -d '{"service_uuid":"$NSD_UUID"}'
```

For further details on this feature, please check [here](https://github.com/sonata-nfv/tng-gtk-sp/wiki/service-instantiation-or-termination).

# Scaling a network service instance
to scale out or in a deployed instance of an NSD

For further details on this feature, please check [here](https://github.com/sonata-nfv/tng-gtk-sp/wiki/service-instantiation-or-termination).

# Terminating a network service instance
to terminate a deployed instance of an NSD

curl -X POST -H “authorization: bearer <token>” http://<SP url>/api/v3/requests -d '{"instance_uuid":"<NS2 service instance uuid>, “request_type”:”TERMINATE_SERVICE"}'

For further details on this feature, please check [here](https://github.com/sonata-nfv/tng-gtk-sp/wiki/service-instantiation-or-termination).

# Instantiating a network slice
to deploy an instance of a Network Slice Template (NST), which implies instantiating all services that are part of the template and interconnecting them

For further details on this feature, please check [here](https://github.com/sonata-nfv/tng-gtk-sp/wiki/service-instantiation-or-termination).

# Terminating a network slice
to terminate a deployed instance of a NST, which implies terminating all service instances that were instantiated when the NST has been instantiated and disconnecting them;

For further details on this feature, please check [here](https://github.com/sonata-nfv/tng-gtk-sp/wiki/service-instantiation-or-termination).

# Listing existing requests
To list existing requests is to query the API with the command

```sh
curl -H “authorization:bearer $TOKEN” "$SP_URL/api/v3/requests"
```

If a specific request is wanted, and its UUID is stored in an environment variable named `REQUEST_UUID`, then the command

```sh
curl -H “authorization:bearer $TOKEN” "$SP_URL/api/v3/requests/$REQUEST_UUID"
```

will fetch it.