## Gatekeeper
This sub-section presents the relevant details of the design, implementation and configuration of the **Gatekeeper**.

### API Gateway
The API Gateway comprises the **Security Gateway** and the **Router**.

The `nginx`configuration is very simple, like is shown in @Fig:nginx_conf.

```shell
        location /api/ {
                resolver 127.0.0.11;
                set $api http://tng-api-gtw:5000$uri$is_args$query_string;
                proxy_pass $api;
                proxy_set_header Host $host;
                proxy_pass_request_headers on;
                proxy_pass_request_body on;
                proxy_hide_header Public-key-pins;
        }
```

### Router 

The Router component is configured with the routes shown in @Fig:routes.

```yaml
base_path: /api/v3
paths:
  /packages(/?|/*):
    site: http://tng-common:5200/packages
    verbs: [ post ]
    auth: true  
  /slices(/?|/*):
    site: http://tng-slices
    verbs: [ get, post, put, delete ]
  /policies(/?|/*):
    site: http://tng-policies
    verbs: [ get, post, put, delete ]
  /slas(/?|/*):
    site: http://tng-slas
    verbs: [ get, post, put, delete ]
```

With this configuration, `POST` requests to `/api/v3/packages` will be passed (e.g.) to the component deployed at `http://tng-common:5200/packages`, requiring authentication.

This is a very flexible, powerfull and simple approach for defining our needed routes. For example, one can require bearer authentication only for the `delete` HTTP verb:

```yaml
...
    verbs: [ get, post, put, delete: {auth: bearer} ]
...
```

For this component we have adopted a layered design, instigated by the `rack` framework \cite(rack). This framework is an interface to the application server in `ruby` and is very simple: any `ruby` object can be a `rack` application, as long as it implements the `call` method, receiving a `hash` with the enviroment (calling URL, parameters, etc.). Well known examples of its usage are the `sinatra` and `ruby-on-rails` frameworks, which both sit on top of it. @Fig:rack_app shows a generic diagram of such application.

![rack_app](/uploads/70bf1b32ad363285232fb490a52c9d22/rack_app.png)

#Fig:rack_app

Each `rack` application can do some processing (e.g., calling an external component, like it is exemplified in the request of @Fig:rack_app) before calling the next application in the rack or just forward the call (e.g., like it is exemplified in the response of @Fig:rack_app).

These applications can be layered, to provide more complex features (see @Fig:rack_of_apps).

![rack_apps_stack](/uploads/1e6befd4fd6098f0acb73d4237fdfe4b/rack_apps_stack.png)

#Fig:rack_of_apps

In the case of the Router, the following `rack` applications are used:

1. `TangoLogger`: logs requests into the `$stderr`;
1. `Instrumentation`: instruments every request, regitering the time each one takes (unless the environment variable `NO_KPIS` is set);
1. `Auth`: authenticates every request (unless the environment variable `NO_AUTH` is set);
1. `UpstreamFinder`: finds which upstream to address, based on the URL of the request;
1. `Getter`: processes `GET` requests, by far the most common ones;
1. `EmbodiedMethod`: processes `POST`, `PUT` and `PATCH` requests (those potentially having a body);
1. `OtherMethods`: processes remaining `HTTP` methods (for this version, `DELETE`, `HEAD` and `OPTIONS`);
1. `Dispatcher`: the deepest level `rack` application.
