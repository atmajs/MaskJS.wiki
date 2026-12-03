MaskJS supports both `HTML` and `Mask` syntax. Both are parsed into a Mask abstract syntax tree (AST). Choose either syntax, or combine them within one template.


#### Why do we support two markups?


`Mask` emphasizes the hierarchy of elements and components, making it well suited to describing application structure. `HTML` is convenient for text-heavy content. Both syntaxes can describe the same UI.


- `1` **&rsaquo;** :link: [HTML](1.1-Html)
- `2` **&rsaquo;** :link: [Mask](1.2-Mask)
- `3` [Interpolations](#3-interpolations)
    - `3.1` [Accessor](#31-property-accessor)
    - `3.2` [Expression](#32-expression)
    - `3.3` [Helper](#33-helper)
    - `3.4` [Bound expressions](#34-bound-expressions)

- `4` [Compound statements](#4-compound-statements)
- `5` [Template merging](#5-template-merging)


# `3` Interpolations

Interpolations insert values from the **model** or **component scope** into text nodes and attribute values. Use `~[EXPRESSION]` for the full syntax, or a tilde followed directly by a property accessor, such as `~user.name`, for the shorthand syntax.

### `3.1` Property accessor

```mask
~[ACCESSOR]
~ACCESSOR
```

For simple property paths, the brackets are optional:

```mask
h4 title='~user.name' > 'Hello, ~user.name!'
span > '~this.attr.label'
```

The shorthand reads a contiguous property path containing letters, digits, underscores, dollar signs, and dots. Use brackets for expressions, function calls, helpers, and bindings, such as `~[user.name || "Guest"]`, `~[format(user.name)]`, and `~[bind: user.name]`. Brackets also separate an accessor from adjacent text: `'Hello, ~[user.name].'` keeps the final period outside the accessor. To interpolate the current model itself, use `~[.]`.

- Resolvers
    - Lookup: `MODEL → CONTROLLER SCOPE → PARENT CONTROLLER SCOPE → ...`

        ```mask
        '~[PATH]'
        ```

    - Access the current component's attributes:

        ```mask
        '~[this.attr.PATH]'
        ```

    - Lookup: `CONTROLLER → PARENT CONTROLLER → ...`

        ```mask
        '~[this.PATH]'
        ```

        Use `this` to access component properties. If the first property is not defined on the current component, lookup continues through its parent components. The older `$c` and `$` aliases are deprecated; `$a` is also deprecated in favor of `this.attr`.

    - Use a single dot (`.`) to refer to the current model value.

        ```mask
        var letters = ['A', 'B', 'C'];
        each (letters) {
            // `each` statement creates new model scope
            // so here, in the block, model is a string item (A, B, C)
            '~[.]'
        }
        ```

```mask
h4 name='~[foo.name]' > 'Lorem ipsum: ~[foo.bar.qux]'
```

### `3.2` Expression

```mask
~[EXPRESSION]
```

The expression engine parses and evaluates expressions.

```mask
h4 > '~[user.name == null ? "unknown" : user.name]'
h4 > '~[user.name || "unknown"]'
h4 > 'Fn call example: ~[foo(bar, "quux", 1)]'
```

### `3.3` Helper

Custom helpers can preprocess expressions or strings.

```mask
'~[HELPER_NAME: EXPRESSION]'
```

### `3.4` Bound expressions

Use the `bind:` utility when text or attributes should update as their expression dependencies change. Without `bind:`, interpolation evaluates the expression during rendering.

```mask
p > 'Initial name: ~[user.name]'
p > 'Current name: ~[bind: user.name]'
p > '~[bind: 1 + calcAge(user.age)]'
input title='~[bind: user.name]' > dualbind value='user.name';
```

Use supported `+` statements, such as `+if` and `+for`, for reactive control flow. `dualbind` provides two-way synchronization between a model value and an input or another component that emits changes.

For asynchronous UI, use a component's asynchronous `onRenderStart` hook or the existing `await (...)` block with `@progress`, `@done`, and `@fail`. This block is separate from expression keywords. See [Statements](3-Statements#9-bindings) for reactive statement examples.

# `4` Compound statements

Statements control which nodes are rendered, using expressions similar to JavaScript:

```mask
if (EXPRESSION) {
    // nodes
}
```

:orange_book: [Read more...**&crarr;**](3-Statements)


# `5` Template merging

Template merging combines two or more templates using named placeholders that begin with `@`. It runs before rendering and operates on template structure rather than model data or controller instances. Use it to share a layout while allowing individual components to supply its content. The examples below merge template `B` into template `A`.

- Merge nodes

    ```mask
    // A
    .container > @body;
    // B
    @body {
        'Lorem nodes here'
    }
    // A+B
    .container {
        'Lorem nodes here'
    }
    ```

- Merge attributes

    ```mask
    // A
    @icon > i.fa.fa-@[attr.name] data-id='@attr.id';
    // B
    @icon name='plus' id='foo';
    // A+B
    i.fa.fa-plus data-id='foo';
    ```

- Wrap merged content. Use `@placeholder` to insert the supplied content.

    ```mask
    // A
    @header > h4 > @placeholder;
    @content > article > @placeholder;

    // B
    @content { 'Lorem nodes here' }
    // A + B
    article  { 'Lorem nodes here' }
    ```

    Because template `B` does not supply an `@header` section, the resulting template does not include `h4`.

- `@if`: merge conditionally, using values supplied by template `B`.

    ```mask
    // A
    @if (condition) {
        'Lorem nodes here'
    }
    ```

- `@each`: repeat a template for matching placeholders supplied by template `B`.

    ```mask
    // A
    @each (panel) {
        .panel name='@attr.name' > .panel-container {
            h4  > @header;
            div > @body;
        }
    }
    // B
    @panel name = foo {
        @header > 'Foo panel'
        @body > 'Foo content'
    }
    @panel name = baz {
        @header > 'Baz panel'
        @body > 'Baz content'
    }

    // A + B
    .panel name='foo' > .panel-container {
        h4  > 'Foo panel'
        div > 'Foo content'
    }
    .panel name='baz' > .panel-container {
        h4  > 'Baz panel'
        div > 'Baz content'
    }
    ```

### A practical example

A reusable component can reduce repeated markup for Bootstrap buttons:

```mask
button.btn.btn-success x-tap='fooSignal' {
    span.glyphicon.glyphicon-plus;
    'Foo Text'
}
```

Extract the button markup into a component:

```mask
define ActionBtn {
    button.btn.btn-@[attr.type || 'success'] x-tap='@attr.signal' {
        span.glyphicon.glyphicon-@[attr.icon];
        @placeholder;
    }
}
```

Then use the component throughout the project:

```mask
ActionBtn
    type   = warn
    signal = editFooBar
    icon   = pencil >  'Edit the FooBar'
```

The component makes each button declaration easier to read. It also lets you change the shared `ActionBtn` implementation in one place, for example to show a loading indicator after a click.

----
:checkered_flag:
