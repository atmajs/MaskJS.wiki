- `1` [Register](#1-register)
- `2` [Define _(JavaScript)_](#2-definition)
- `3` [Render flow](#3-render-flow)

# `1` Register

```javascript
mask.registerHandler(TAG_NAME, Function | Object)
```

Registers a component handler for a tag name.

# `2` Definition

> :exclamation: This is the low-level handler API. Use [Compo](https://github.com/atmajs/mask-compo) for application components to get lifecycle hooks, events, slots, and other features without implementing them yourself.

### `Function`

A function handler is a component constructor. The following methods and properties are **optional**.

- **`tagName: String`** <a name='tagname'>#</a>

    When set, the builder wraps the child nodes in an element with this tag name.


- **`attr: Object`** <a name='attr'>#</a>

    When `tagName` is set, these attributes are applied to the wrapper element.

- **`renderStart(model, ctx, container):Promise|Void`** <a name='tagname'>#</a>

    The builder calls this method before rendering the child nodes. The component can use it to change its model or nodes.

    :star: **Async**

    With the Component abstraction, return a Promise from `onRenderStart` to pause child rendering until initialization completes. A raw handler must implement the corresponding pause/resume behavior; returning a Promise from a raw `renderStart` method alone is not sufficient.

- **`renderStartClient(model, ctx, container)`** <a name='renderStartClient'>#</a>

    Runs during client bootstrap for a component rendered on the server. Its initial `renderStart` call has already run on the server.

- **`render(model, ctx, container)`** <a name='render'>#</a>

    Overrides the default rendering process. The component is responsible for producing its output; the builder does not automatically render its child nodes.

- **`renderEnd(elements, model, ctx, container)`** <a name='renderEnd'>#</a>

    Called after the child nodes have been rendered, with the created elements.

- **`renderEndServer(elements, model, ctx, container)`** <a name='renderEndServer'>#</a>

    Provides the server-side end hook in a server-rendered application. The browser runs `renderEnd` during client initialization.

- **your properties and methods**

    Add any application-specific properties and methods the component needs.

### `Object`

An object handler provides the component definition used to create its constructor and prototype. It supports the methods and properties listed above.

# `3` Render flow

When the component does not override `render`, the lifecycle depends on the rendering environment:

- Browser only

    - `renderStart`
    - `renderEnd`

- Node.js only

    - `renderStart`

- Server rendering with client bootstrap

    - Server
        - `renderStart`
        - `renderEndServer`
    - Browser
        - `renderStartClient`
        - `renderEnd`


----
:checkered_flag:
