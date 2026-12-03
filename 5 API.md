## Objects

<dl>
<dt><a href="#mask">mask</a> : <code>object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#AttributeHandler">AttributeHandler</a> : <code>function</code></dt>
<dd><p>Called when the builder encounters a node with the registered attribute.</p>
</dd>
<dt><a href="#StatementHandler">StatementHandler</a> : <code>function</code></dt>
<dd><p>Called when the builder encounters a node with the registered tag name.</p>
</dd>
<dt><a href="#IMaskNode">IMaskNode</a> : <code>class</code></dt>
<dd></dd>
<dt><a href="#Configuration">Configuration</a> : <code>object</code></dt>
<dd><p>Configuration options</p>
</dd>
<dt><a href="#IUtilHandler">IUtilHandler</a> : <code>object</code></dt>
<dd><p>Handles a matching interpolation. Define either a <code>process</code> function or a set of <code>node*</code> and <code>attr*</code> functions.
The paired <code>*RenderStart</code> and rendering methods support server rendering with client bootstrap: initialization runs on the server, and the corresponding rendering method runs on the client.</p>
</dd>
<dt><a href="#UtilHandler">UtilHandler</a> : <code>function</code></dt>
<dd><p>Called when the renderer evaluates a matching interpolation.</p>
</dd>
</dl>
<a name="mask"></a>

## mask : <code>object</code>

**Kind**: global namespace\

* [mask](#mask) : <code>object</code>
  * [.TreeWalker](#mask.TreeWalker)
    * [.walk(root, visitor)](#mask.TreeWalker.walk)
    * [.walkAsync(root, visitor, done)](#mask.TreeWalker.walkAsync)
  * [.Dom](#mask.Dom) : <code>object</code>
    * [.MaskNode](#mask.Dom.MaskNode) : <code>class</code>
    * [.TextNode](#mask.Dom.TextNode) : <code>class</code>
  * [.render(template, [model], [ctx], [container], [controller])](#mask.render) ⇒ <code>IAppendChild</code> &#124; <code>Node</code> &#124; <code>DocumentFragment</code>
  * [.renderAsync()](#mask.renderAsync) ⇒ <code>Promise</code>
  * [.parse(template)](#mask.parse) ⇒ <code>MaskNode</code>
  * [.parseHtml(template)](#mask.parseHtml) ⇒ <code>MaskNode</code>
  * [.build(node, model, ctx, container, controller, children)](#mask.build) ⇒ <code>IAppendChild</code>
  * [.stringify(node, [opts])](#mask.stringify) ⇒ <code>string</code>
  * [.run()](#mask.run) ⇒ <code>object</code>
  * [.merge(a, b, [owner], [opts])](#mask.merge) ⇒ <code>MaskNode</code>
  * [.getHandler(name, [component])](#mask.getHandler) ⇒ <code>IComponent</code>
  * [.getHandlers([component])](#mask.getHandlers) ⇒ <code>object</code>
  * [.registerHandler(name, component)](#mask.registerHandler) ⇒ <code>void</code>
  * [.registerFromTemplate(template, [component], [path])](#mask.registerFromTemplate) ⇒ <code>Promise</code>
  * [.registerScoped(scopedComponent, name, component)](#mask.registerScoped) ⇒ <code>void</code>
  * [.define()](#mask.define) ⇒ <code>void</code> &#124; <code>Promise</code>
  * [.registerAttrHandler(name, [mode], handler)](#mask.registerAttrHandler) ⇒ <code>void</code>
  * [.getAttrHandler(name)](#mask.getAttrHandler) ⇒ <code>[AttributeHandler](#AttributeHandler)</code>
  * [.registerStatement(name, StatementHandler)](#mask.registerStatement)
  * [.getStatement(name)](#mask.getStatement) ⇒ <code>[StatementHandler](#StatementHandler)</code>
  * [.config()](#mask.config)
  * _Mask Util_
    * [._](#mask._)
    * [.getUtil(name)](#mask.getUtil)
    * [.registerUtil(name, handler)](#mask.registerUtil)

<a name="mask.TreeWalker"></a>

### mask.TreeWalker

Utilities for traversing the Mask AST.

**Kind**: static property of <code>[mask](#mask)</code>\

* [.TreeWalker](#mask.TreeWalker)
  * [.walk(root, visitor)](#mask.TreeWalker.walk)
  * [.walkAsync(root, visitor, done)](#mask.TreeWalker.walkAsync)

<a name="mask.TreeWalker.walk"></a>

#### TreeWalker.walk(root, visitor)

Visits each node in the Mask AST.

**Kind**: static method of <code>[TreeWalker](#mask.TreeWalker)</code>\

| Param | Type |
| --- | --- |
| root | <code>MaskNode</code> |
| visitor | <code>TreeWalker~SyncVisitior</code> |

<a name="mask.TreeWalker.walkAsync"></a>

#### TreeWalker.walkAsync(root, visitor, done)

Visits each node in the Mask AST asynchronously.

**Kind**: static method of <code>[TreeWalker](#mask.TreeWalker)</code>\

| Param | Type |
| --- | --- |
| root | <code>MaskNode</code> |
| visitor | <code>TreeWalker~AsyncVisitior</code> |
| done | <code>function</code> |

<a name="mask.Dom"></a>

### mask.Dom : <code>object</code>

Constructors for Mask AST nodes.

**Kind**: static property of <code>[mask](#mask)</code>\

* [.Dom](#mask.Dom) : <code>object</code>
  * [.MaskNode](#mask.Dom.MaskNode) : <code>class</code>
  * [.TextNode](#mask.Dom.TextNode) : <code>class</code>

<a name="mask.Dom.MaskNode"></a>

#### Dom.MaskNode : <code>class</code>

**Kind**: static property of <code>[Dom](#mask.Dom)</code>\
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| type | <code>type</code> | <code>1</code> |
| attr | <code>object</code> |  |
| tagName | <code>string</code> |  |
| nodes | <code>[Array.&lt;IMaskNode&gt;](#IMaskNode)</code> |  |
| parent | <code>[IMaskNode](#IMaskNode)</code> |  |
| expression | <code>string</code> |  |
| appendChild | <code>function</code> |  |

<a name="mask.Dom.TextNode"></a>

#### Dom.TextNode : <code>class</code>

**Kind**: static property of <code>[Dom](#mask.Dom)</code>\
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| type | <code>type</code> | <code>2</code> |
| content | <code>string</code> &#124; <code>function</code> |  |
| parent | <code>[IMaskNode](#IMaskNode)</code> |  |

<a name="mask.render"></a>

### mask.render(template, [model], [ctx], [container], [controller]) ⇒ <code>IAppendChild</code> &#124; <code>Node</code> &#124; <code>DocumentFragment</code>

Renders a Mask template into the supplied container, or returns a DOM node or document fragment when no container is provided.

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>IAppendChild</code> &#124; <code>Node</code> &#124; <code>DocumentFragment</code> - container\

| Param | Type | Description |
| --- | --- | --- |
| template | <code>string</code> &#124; <code>MaskDom</code> | A template string or Mask AST to render. |
| [model] | <code>\*</code> | The model used to render the template. |
| [ctx] | <code>Object</code> | Render context containing information that custom handlers may need. |
| [container] | <code>IAppendChild</code> | DOM container to which the rendered output is appended. |
| [controller] | <code>Object</code> | Component that owns the rendered template. |

<a name="mask.renderAsync"></a>

### mask.renderAsync() ⇒ <code>Promise</code>

Uses the same arguments as `mask.render` and returns a Promise-like result. It resolves when asynchronous component rendering completes, or is already resolved when all components render synchronously. See [render](#mask.render) for the parameters.

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>Promise</code> - Resolves with the rendered container, node, or document fragment.\
<a name="mask.parse"></a>

### mask.parse(template) ⇒ <code>MaskNode</code>

Parses a **Mask** template into an abstract syntax tree (AST).

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| template | <code>string</code> | Mask template |

<a name="mask.parseHtml"></a>

### mask.parseHtml(template) ⇒ <code>MaskNode</code>

Parses an **HTML** template into an abstract syntax tree (AST).

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| template | <code>string</code> | HTML template |

<a name="mask.build"></a>

### mask.build(node, model, ctx, container, controller, children) ⇒ <code>IAppendChild</code>

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>IAppendChild</code> - container\

| Param | Type | Description |
| --- | --- | --- |
| node | <code>MaskNode</code> |  |
| model | <code>\*</code> |  |
| ctx | <code>object</code> |  |
| container | <code>IAppendChild</code> |  |
| controller | <code>object</code> |  |
| children | <code>Array</code> | @out |

<a name="mask.stringify"></a>

### mask.stringify(node, [opts]) ⇒ <code>string</code>

Serializes a Mask AST into a template string, similar to `JSON.stringify` for JSON data.

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| node | <code>MaskNode</code> |  | MaskNode |
| [opts] | <code>object</code> &#124; <code>number</code> |  | Indentation width, or an options object. |
| [opts.indent] | <code>number</code> | <code>0</code> | Indentation width; use `0` for compact output. |
| [opts.minify] | <code>bool</code> | <code>true</code> |  |
| [opts.minimizeAttributes] | <code>bool</code> | <code>true</code> | Omit attribute quotes when possible. |

<a name="mask.run"></a>

### mask.run() ⇒ <code>object</code>

Finds `<script type="text/mask" data-run='true'>` blocks and renders each template into its parent container.

Blocks marked `data-run='auto'` are rendered automatically on `DOMContentLoaded`. Load MaskJS before that event to use automatic startup.

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>object</code> - Root component\
<a name="mask.merge"></a>

### mask.merge(a, b, [owner], [opts]) ⇒ <code>MaskNode</code>

Merges two Mask templates or Mask ASTs.

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>MaskNode</code> - The merged Mask AST.\

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| a | <code>string</code> &#124; <code>MaskNode</code> |  | first template |
| b | <code>string</code> &#124; <code>MaskNode</code> |  | second template |
| [owner] | <code>MaskNode</code> &#124; <code>Component</code> |  |  |
| [opts] | <code>object</code> |  |  |
| [opts.extending] | <code>bool</code> | <code>false</code> | Remove unused placeholders from the merged tree. |

<a name="mask.getHandler"></a>

### mask.getHandler(name, [component]) ⇒ <code>IComponent</code>

Gets a component constructor from the global registry or the supplied component scope.

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| [component] | <code>object</code> | Component whose scope should be searched. |

<a name="mask.getHandlers"></a>

### mask.getHandlers([component]) ⇒ <code>object</code>

Gets component constructors from the global registry and, when provided, the component scope.

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>object</code> - Component constructors indexed by name: `{name: Ctor}`.\

| Param | Type | Description |
| --- | --- | --- |
| [component] | <code>object</code> | Component whose scope should also be searched. |

<a name="mask.registerHandler"></a>

### mask.registerHandler(name, component) ⇒ <code>void</code>

Register a component

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> |  |
| component | <code>object</code> &#124; <code>IComponent</code> | Static component definition or component constructor. |

<a name="mask.registerFromTemplate"></a>

### mask.registerFromTemplate(template, [component], [path]) ⇒ <code>Promise</code>

Register components from a template

**Kind**: static method of <code>[mask](#mask)</code>\
**Returns**: <code>Promise</code> - Resolves when all submodules have loaded and the components have been registered.\

| Param | Type | Description |
| --- | --- | --- |
| template | <code>string</code> | Mask template |
| [component] | <code>object</code> &#124; <code>IComponent</code> | Register definitions in this component's scope. |
| [path] | <code>string</code> | Optional template path used to resolve resources. |

<a name="mask.registerScoped"></a>

### mask.registerScoped(scopedComponent, name, component) ⇒ <code>void</code>

Register a component

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| scopedComponent | <code>object</code> &#124; <code>IComponent</code> | Component whose scope receives the registration. |
| name | <code>string</code> | Name of the component |
| component | <code>object</code> &#124; <code>IComponent</code> | Component definition. |

<a name="mask.define"></a>

### mask.define() ⇒ <code>void</code> &#124; <code>Promise</code>

Defines components from constructors or templates, with optional component scoping. Supported argument forms:
- `(template)`
- `(scopedCompoName, template)`
- `(scopedCtr, template)`
- `(name, Ctor)`
- `(scopedCtr, name, Ctor)`
- `(scopedCompoName, name, Ctor)`

**Kind**: static method of <code>[mask](#mask)</code>\
<a name="mask.registerAttrHandler"></a>

### mask.registerAttrHandler(name, [mode], handler) ⇒ <code>void</code>

Registers an attribute handler, which can modify:
- maskNode's template
- current element value
- controller
- model
The handled attribute is not automatically copied to the DOM element.

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Attribute name to handle |
| [mode] | <code>string</code> | Render mode `client|server|both` |
| handler | <code>[AttributeHandler](#AttributeHandler)</code> |  |

<a name="mask.getAttrHandler"></a>

### mask.getAttrHandler(name) ⇒ <code>[AttributeHandler](#AttributeHandler)</code>

Gets the handler registered for an attribute.

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type |
| --- | --- |
| name | <code>string</code> |

<a name="mask.registerStatement"></a>

### mask.registerStatement(name, StatementHandler)

Register a statement handler

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Tag name to handle |
| StatementHandler |  | handler |

<a name="mask.getStatement"></a>

### mask.getStatement(name) ⇒ <code>[StatementHandler](#StatementHandler)</code>

Gets the handler registered for a statement.

**Kind**: static method of <code>[mask](#mask)</code>\

| Param | Type |
| --- | --- |
| name | <code>string</code> |

<a name="mask.config"></a>

### mask.config()

Reads or updates configuration settings:
- `(name)`: read a setting.
- `(name, value)`: update one setting.
- `(object)`: update several settings.

**Kind**: static method of <code>[mask](#mask)</code>\
**See**: [Configuration](#Configuration) for configuration options\
<a name="mask._"></a>

### mask._

Registered expression utilities

**Kind**: static property of <code>[mask](#mask)</code>\
**Category**: Mask Util\

| Param | Type |
| --- | --- |
| name | <code>string</code> |
| handler | <code>[IUtilHandler](#IUtilHandler)</code> &#124; <code>[UtilHandler](#UtilHandler)</code> |

<a name="mask.getUtil"></a>

### mask.getUtil(name)

Gets a registered interpolation utility by name.

**Kind**: static method of <code>[mask](#mask)</code>
**Category**: Mask Util

| Param | Type |
| --- | --- |
| name | <code>string</code> |

<a name="mask.registerUtil"></a>

### mask.registerUtil(name, handler)

Registers an interpolation utility, used in templates as `~[myUtil: value]`.

**Kind**: static method of <code>[mask](#mask)</code>
**Category**: Mask Util

| Param | Type |
| --- | --- |
| name | <code>string</code> |
| handler | <code>[IUtilHandler](#IUtilHandler)</code> &#124; <code>[UtilHandler](#UtilHandler)</code> |

<a name="AttributeHandler"></a>

## AttributeHandler : <code>function</code>

Called when the builder encounters a node with the registered attribute.

**Kind**: global typedef\

| Param | Type |
| --- | --- |
| node | <code>MaskNode</code> |
| attrValue | <code>string</code> |
| model | <code>object</code> |
| ctx | <code>object</code> |
| element | <code>DomNode</code> |
| parentComponent | <code>object</code> |

<a name="StatementHandler"></a>

## StatementHandler : <code>function</code>

Called when the builder encounters a node with the registered tag name.

**Kind**: global typedef\

| Param | Type | Description |
| --- | --- | --- |
| node | <code>MaskNode</code> |  |
| model | <code>object</code> |  |
| ctx | <code>object</code> |  |
| container | <code>DomNode</code> |  |
| parentComponent | <code>object</code> |  |
| children | <code>Array</code> | Output array populated with rendered elements. |

<a name="IMaskNode"></a>

## IMaskNode : <code>class</code>

**Kind**: global typedef\
**Properties**

| Name | Type |
| --- | --- |
| type | <code>number</code> |

<a name="Configuration"></a>

## Configuration : <code>object</code>

Configuration options

**Kind**: global typedef\

* [Configuration](#Configuration) : <code>object</code>
  * [.preprocessor](#Configuration.preprocessor) : <code>object</code>
  * [.style](#Configuration.style) ⇒ <code>string</code>
  * [.script](#Configuration.script) ⇒ <code>string</code>
  * [.base](#Configuration.base)
  * [.getFile](#Configuration.getFile) ⇒ <code>Promise</code>
  * [.getScript](#Configuration.getScript) ⇒ <code>Promise</code>
  * [.buildStyle](#Configuration.buildStyle) ⇒ <code>Promise</code>
  * [.buildScript](#Configuration.buildScript) ⇒ <code>Promise</code>

<a name="Configuration.preprocessor"></a>

### Configuration.preprocessor : <code>object</code>

Style and script preprocessors.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\
<a name="Configuration.style"></a>

### Configuration.style ⇒ <code>string</code>

Transforms stylesheet content before it is used in a `style` node.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\

| Param | Type |
| --- | --- |
| style | <code>string</code> |

<a name="Configuration.script"></a>

### Configuration.script ⇒ <code>string</code>

Transforms JavaScript source before it is used in `function`, `script`, `event`, or `slot` nodes.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\

| Param | Type |
| --- | --- |
| source | <code>string</code> |

<a name="Configuration.base"></a>

### Configuration.base

Base path used to resolve modules.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\
**Default**: <code>null</code>\
<a name="Configuration.getFile"></a>

### Configuration.getFile ⇒ <code>Promise</code>

Defines a custom function that loads file contents from a path.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\

| Param | Type |
| --- | --- |
| path | <code>string</code> |

<a name="Configuration.getScript"></a>

### Configuration.getScript ⇒ <code>Promise</code>

Defines a custom function that loads a script module.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\
**Returns**: <code>Promise</code> - Resolves with the module exports.\

| Param | Type |
| --- | --- |
| path | <code>string</code> |

<a name="Configuration.buildStyle"></a>

### Configuration.buildStyle ⇒ <code>Promise</code>

Defines a custom function that builds or combines stylesheets.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\
**Returns**: <code>Promise</code> - Resolves with the generated content as a string.\

| Param | Type |
| --- | --- |
| path | <code>string</code> |
| options | <code>object</code> |

<a name="Configuration.buildScript"></a>

### Configuration.buildScript ⇒ <code>Promise</code>

Defines a custom function that builds or combines scripts.

**Kind**: static property of <code>[Configuration](#Configuration)</code>\
**Returns**: <code>Promise</code> - Resolves with the generated content as a string.\

| Param | Type |
| --- | --- |
| path | <code>string</code> |
| options | <code>object</code> |

<a name="IUtilHandler"></a>

## *IUtilHandler : <code>object</code>*

Called when the renderer evaluates a matching interpolation.
Define either a `process` function or a set of `node*` and `attr*` functions. The paired `*RenderStart` and rendering methods support server rendering with client bootstrap: initialization runs on the server, and the corresponding rendering method runs on the client.

**Kind**: global abstract typedef\
**Category**: Mask Util\
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| arguments | <code>bool</code> | <code>false</code> | Whether to parse the interpolation string into arguments; otherwise, pass the raw string. |
| process | <code>[UtilHandler](#UtilHandler)</code> |  |  |
| nodeRenderStart | <code>function</code> |  | `expr, model, ctx, element, controller, attrName` |
| node | <code>function</code> |  | `expr, model, ctx, element, controller` |
| attr | <code>function</code> |  | `expr, model, ctx, element, controller, attrName` |
| attrRenderStart | <code>function</code> |  | `expr, model, ctx, element, controller, attrName` |

<a name="UtilHandler"></a>

## *UtilHandler : <code>function</code>*

Called when the renderer evaluates a matching interpolation.

**Kind**: global abstract typedef\
**Category**: Mask Util\

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | string after the utility name |
| model | <code>object</code> |  |
| type | <code>&quot;attr&quot;</code> &#124; <code>&quot;node&quot;</code> | Current location: text node or attribute |
| element | <code>HTMLNode</code> |  |
| name | <code>string</code> | For an attribute interpolation, contains the attribute name. |

