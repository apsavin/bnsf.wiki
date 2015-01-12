There is an yeoman [generator](https://github.com/apsavin/generator-bnsf) for that.

But under the hood:

1.
    Create a page block directory. Block name must be prefixed with `page-`:

    ```bash
    $ mkdir desktop.blocks/page-hello-world
    ```

2.
    Create `page-hello-world.deps.js` file.

    ```bash
    $ touch desktop.blocks/page-hello-world/page-hello-world.deps.js
    ```

    You'll need to add a dependency from `i-page` at least.

    ```javascript
    ({
        mustDeps: ['i-page'],
        shouldDeps: [{elem: 'title'}]
    })
    ```

3.
    Create `page-hello-world.bemtree` file - [data-template](http://en.bem.info/technology/bemtree/v2/bemtree/) of your page.

    ```javascript
    block('page-hello-world').content()('Hello, world!');
    ```

4.
    Create `page-hello-world__title.bemtree` file

    ```javascript
    block('page-hello-world'.elem('title').content()('hello-world page');
    ```

5.
    Add your page's route to `desktop.bundles/index/index.routing.yml`.

    ```yml
    - id: page-hello-world
    path: /hello-world
    ```

6.
    Add your page's block to `desktop.bundles/index/index.bemdecl.js`.