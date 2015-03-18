bnsf uses [router-base](https://github.com/apsavin/router-base/) internally. 

## Difference between App routing and API routing

There are two routing files: 
* `desktop.bundles/index/index.routing.yml`
* `desktop.bundles/index/index.api.routing.yml` 

each contains routes in the following format:

```yaml
- id: page-index
  path: /
```

Routes from `index.routing.yml` are available both on the client and on the server, it's the routing of your application.

Routes from `index.api.routing.yml` are available only on the server, it's the routing of your API server(s).

There is a [description](https://github.com/apsavin/router-base#all-possible-routes-parameters) of all possible routes parameters.

## Examples

### How you can use parameters in the routes

```yaml
- id: page-2
  path: /another-page/file.{format}
  method: GET
  defaults: {format: json}
  requirements: {format: json|html}
```

### Placeholders

In order to avoid duplication in routing configuration files, there is possibility to use `%placeholders%`:

```yaml
- id: view
  path: /{projectId}/index.html
  host: %sub_domain%.%host%
  requirements: {projectId: '[\w-]+'}
```

To use them you'll need to create `desktop.bundles/index/index.parameters.dist.yml`:

```yaml
host: example.dev
sub_domain: sub
```

### How to adjust parameters for environment

`index.parameters.dist.yml` should contain parameters, convenient for all developers.

If somebody wants to use another parameters (host, for example, or you need different hosts for different environments, such as development and production), you can create `index.parameters.yml`:

```yaml
host: example.com
sub_domain: sub
```

Note: `index.parameters.yml` must be in your `.gitignore` file.

### Custom URL for API and static servers

There is also possibility to change port of the application (default is `3000`) and host of the static server (default is `localhost:8080`). You should create `desktop.bundles/index/index.config.node.yml` with the following content: 

```yaml
app-kernel: // name of a block you want to configure
  port: %port% // parameters for the block
  staticHost: %static_host%
```

Of course, you'll need to add appropriate lines to the `index.parameters.dist.yml`:

```yaml
port: 3000
static_host: localhost:8080
```

*Note:* after creating `desktop.bundles/index/index.config.node.yml` you'll need to clean the cache of `bem-tools`: `bem make -m clean && bem make` or, if you use `gulpfile`, generated with [generator-bnsf](https://github.com/apsavin/generator-bnsf): `gulp clean && gulp`.