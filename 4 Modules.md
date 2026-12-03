- Templates can import several resource types:
    - **Mask**       — import components or nodes from other `*.mask` files.
    - **JavaScript** — The default loader uses CommonJS-style exports. Configure a custom script loader to use another module system.
    - **JSON**       — load data from files or APIs for use in templates.
    - **HTML**       — load HTML and parse it into a Mask AST for use as template nodes.
    - **Style**      — load CSS stylesheets.
- A template can export components or nodes.
- Imports normally load in parallel; the configured transport may impose its own execution order.

> :package: Use [Mask Optimizer](https://github.com/atmajs/mask-optimizer) to combine source files into **style**, **markup**, and **script** bundles.

----

##### &#9776;

- `1` [Export](#1-export)
- `2` [Import](#2-import)
    - `2.1` [Path](#21-path-handling)
    - `2.2` [Asynchronous import](#22-asynchronous-import)
        - `2.2.1` [Async Mask](#221-async-mask)
        - `2.2.2` [Async JavaScript/JSON](#222-async-javascriptjson)
        - `2.2.3` [Async Styles](#223-async-styles)
        - `2.2.4` [Progress](#224-progress)
    - `2.3` [Mask module](#23-mask-module)
        - `2.3.1` [Embed](#231-embed)
        - `2.3.2` [Import nodes](#232-import-nodes)
        - `2.3.3` [Import components](#233-import-components)
    - `2.4` [JavaScript module](#24-javascript-module)
    - `2.5` [Data module](#25-data-module)
    - `2.6` [Style module](#26-style-module)
    - `2.7` [HTML module](#27-html-module)

- `3` [Loaders](#3-loaders)
    - `3.1` [Mask, HTML, JSON](#31-mask-html-json)
    - `3.2` [JavaScript](#32-javascript)
    - `3.3` [Style](#33-style)

# `1` Export

Mask templates do not need an explicit export keyword and can also be rendered as root templates. When loaded as a module, a template exports:
- Components declared with `define`.
- Its ordinary template nodes.


Examples:

- **Export generic nodes**

    ```mask
    // baz.mask
    h4 #baz > 'Baz'
    ```

- **Create and export components**

    ```mask
    // foo.mask
    define foo {
        /* definition */
    }
    ```

- **Create and export components and nodes**

    ```mask
    // foo.mask
    define foo {
        /* definition */
    }
    define baz {
        /* definition */
    }
    h4 #qux  > 'Lorem ~[name]'
    h4 #quux > 'Ipsum'
    ```


# `2` Import

```mask
// mask examples
import from 'foo';
import foo from 'foo.mask';
import foo as baz from './foo';
import foo as xxx, baz as yyy from 'foo';
import * as Titles from 'foo.mask';
import * as Titles, foo, baz from 'foo.mask';
import h4#qux as Title from './baz';

import async Baz as Title, Foo from './baz';

// javascript example
import User from '/models/User.js';
```

The file extension determines the module type; the default is `mask`.
Use the `is` keyword to specify a type explicitly:

```mask
import * as Data from '/api/v1/application/data' is json;
log(Data);
```


> [**&uarr;** Up](#)

## `2.1` Path Handling

The file extension identifies the module type. If the path has no extension, `.mask` is added automatically.

- **Mask**: `mask` or empty file extension
- **JavaScript**: `js`, `es6`, `coffee`
- **Style**: `css`, `sass`, `less`
- **HTML**: `html`
- **Data**: `json`

##### Root path

The default root is `process.cwd()` in Node.js and the document's `baseURI` in the browser. You can configure a different root:

- _via JavaScript_:

    ```javascript
    mask.Module.cfg('base', EXPRESSION);
    mask.Module.cfg('base', 'foo/'); // e.g
    ```

- _via Mask_

    ```mask
    import:base (EXPRESSION);
    import:base ('foo/'); // e.g
    ```



##### Absolute path

`/path` is resolved against the configured root path.

##### Relative path

Paths such as `path` and `./path` are relative to the containing module or component. For a root template, the resolver checks the render context for `filename` or `dirname`. If neither is set, it uses the root path.

Set the current template's location through the render context:

```javascript
mask.render(template, module, {
    dirname: '/foo/baz/'
})
```

> [**&uarr;** Up](#)

## `2.2` Asynchronous import

Use `import async` to let the importing template continue without waiting for that dependency. Wrap its use in an `await` block when it may not yet be ready.

#### `2.2.1` Async Mask

```mask
import async Foo from 'Foo';

h4 > 'Header Sample'
await Foo;
```

#### `2.2.2` Async JavaScript/JSON

```mask
import async Users from '/api/users' is json;

h4 > 'Header'
// Waits until the json is loaded, and then renders children
await (Users) {
    each (Users) > 'Username: ~[userName]'
}
```

#### `2.2.3` Async Styles

Stylesheets load asynchronously by default.

#### `2.2.4` Progress

Place temporary loading content in the `@progress` block inside `await`.

```mask
import async Users from '/api/users' is json;
await Foo {
    @progress {
        'Loading'
        // Any nodes or components, which are removed
        // after the load process is ended,
        // and before actual `Foo` render
    }
}
```


## `2.3` Mask module


#### `2.3.1` Embed

To include a module's ordinary template nodes at the import location, use an import without a name or alias:

```mask
import from 'foo';
```

#### `2.3.2` Import Nodes

- **Import all nodes under an alias**

    ```mask
    import * as XXX from 'foo';

    // now `XXX` can be used as normal tag name within the template
    XXX;

    //e.g: use `XXX` nodes to render each item in `foos` array in the model
    ul > each (foos) > li > XXX;
    ```

- **Use a CSS selector to import specific nodes**

    Selection uses `filter`, not `find`: the selector matches root nodes in the exported set, rather than searching their descendants.

    ```mask
    import h4#qux as lorem from 'foo';

    lorem;
    ```

#### `2.3.3` Import Components

- By defined name

    ```mask
    import foo from 'foo';

    ul > each (foos) > li > foo;
    ```

- By defined name with alias

    ```mask
    import foo as FOO from 'foo';

    ul > each (foos) > li > FOO;
    ```

> [**&uarr; Up**](#)

## `2.4` JavaScript module

Imported values are added to the current controller's scope. They can be used in interpolations and as bases in `define ... extends` declarations.

- Scope access examples

    ```mask
    import * as App from '/configs/application.js';

    h4 > '~[App.name]'
    ```

    ```mask
    import name from '/configs/application.js';

    h4 > '~[name]'
    ```

- Component definition

    ```mask
    import * as Utils from '/helpers/baseutils.js';

    define foo extends Utils {
        /* definition */
    }
    ```

> [**&uarr;** Up](#)

## `2.5` Data module

_Similar to JavaScript_

```json
{
    "application": "Foo App"
}
```

```mask
import * as Config from 'config.json';
h4 > '~[Config.application]'
```

> [**&uarr;** Up](#)

## `2.6` Style module

A component can declare its stylesheet dependencies with `import`:

```css
#foo { background: red; }
```

```mask
import from 'foo.css';
section #foo > 'Lorem ipsum' // has then red background color
```

> [**&uarr;** Up](#)

## `2.7` HTML module

Like a `.mask` file, an HTML module is loaded and parsed into a Mask AST.

```html
Lorem <i>ipsum</i>
```

```mask
import * as MyTemplate from 'lorem.html';
section #foo {
    MyTemplate;
}
```

# `3` Loaders

> [**&uarr;** Up](#)

## `3.1` Mask, HTML, JSON

#### Node.js

The `fs` module loads template files.

#### Browser

The default browser transport loads files with `XMLHttpRequest`.

#### Custom loader

```javascript
mask.cfg('getFile', function (path) {
    // should return Promise or Deferred
    // and when ready resolve with the string, or reject with an `Error`.
})
```

> :grey_exclamation: `JSON.parse` converts JSON file contents into data objects.


> [**&uarr;** Up](#)

## `3.2` JavaScript

#### Node.js

`require` loads JavaScript modules.

#### Browser

The default browser transport loads modules through `<script src="...">` elements. MaskJS supplies a global `module` object to capture CommonJS-style `module.exports`.

#### Custom loader

```javascript
mask.cfg('getScript', function (path) {
    // should return Promise or Deferred
    // and when ready resolve with `exported` object, or reject with an `Error`.
})
```

> [**&uarr;** Up](#)

## `3.3` Style

#### Node.js

Stylesheets are not loaded in Node.js.

#### Browser

A `<link rel="stylesheet" href="...">` element loads the stylesheet.

#### Custom loader

```javascript
mask.cfg('getStyle', function(path) {
    // should return Promise or Deferred
    // and when ready just resolve it
})
```

----
:checkered_flag: If you have any questions, please [open](https://github.com/atmajs/MaskJS/issues/new) an issue or [mail](mailto:team@atmajs.com) us.
