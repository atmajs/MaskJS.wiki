Understanding the render flow makes it easier to choose the right component hook. Rendering begins with parsing, then recursively builds the template nodes.

# Parse

Mask and HTML templates are parsed into a Mask AST. Its main node types and properties include:

- `Node`
    - `tagName: String`
    - `attr: Object`
    - `nodes: Array`
    - `parent: Node`

- `TextNode`
    - `content: String|Function`
    - `parent: Node`

- `StatementNode`
    - `tagName: String`
    - `attr: Object`
    - `expression: String`
    - `nodes: Array`
    - `parent: Node`

# Render

The renderer visits each node and selects the appropriate builder. Each builder receives the current model, render context, parent DOM container, and owning controller.

##### Render a component

> :round_pushpin: When a component does not override `render`, two lifecycle hooks surround the rendering of its children:

1. `renderStart`: the component can select its model and change its template nodes.
2. The builder renders the child nodes.
3. `renderEnd`: the component receives its rendered elements.

Application components normally use `onRenderStart` and `onRenderEnd`, which the Component abstraction calls from these lower-level hooks. Created elements are available in the end hook; use the `domInsert` slot for work that requires attachment to the live document.

> In a server-rendered application with client bootstrap, initialization is split between the server and browser. See [Handlers](6-Handlers#3-render-flow) for the lifecycle hooks used in each environment.


# Render flow diagram

![Render Flow](assets/graph-render.png)

----
:checkered_flag:
