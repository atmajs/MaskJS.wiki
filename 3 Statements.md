##### &#9776;

- `1` [`if`](#1-if)
- `2` [`for..in`](#2-forin)
- `3` [`for..of`](#3-forof)
- `4` [`each`](#4-each)
- `5` [`switch`](#5-switch)
- `6` [`repeat`](#6-repeat)
- `7` [`visible`](#7-visible)
- `8` [Extensibility](#8-extensibility)
- `9` [Bound statements](#9-bindings)

## `1` `if`

Renders the child nodes when the condition is truthy. Otherwise, evaluation continues to the next `else if` or `else` branch.

```mask
if (CONDITION) {
    /*nodes*/
}
else if (CONDITION) {

}
else {

}
```

## `2` `for..in`

Iterates over an object's keys and values, rendering the child nodes for each entry.

> :exclamation: The statement stores the current key and value in controller scope. Child nodes still receive the surrounding model.

```mask
for (KEY_NAME in OBJECT) {
    /*nodes*/
}
for ((KEY_NAME, VALUE_NAME) in OBJECT) {
    /*nodes*/
}
```

> ```mask
for (keyProp in user) {
    div > 'Property of the user: ~[keyProp]'
}
for ((name, value) in user) {
    if (value != null) {
        'Prop: ~[name]; Stringified value: ~[: value.toString()]'
    }
}
```

## `3` `for..of`

Iterates over array values, exposing each item and, optionally, its index.

> :exclamation: Loop variables are stored in controller scope, so the surrounding model remains available.

```mask
for (ITEM_NAME of ARRAY) {
    /*nodes*/
}
for ((ITEM_NAME, INDEX_NAME) of ARRAY) {
    /*nodes*/
}
```

## `4` `each`

Iterates over an array, using each item as the model for its child nodes.

> :exclamation: Each iteration sets the current model to the corresponding array item.

Use `each` when the child template should work directly with an item as its model. Use `for..of` when it needs a named item variable while retaining the surrounding model. Component scope remains separate from the current model.

```mask
each (ARRAY) {
    /*nodes*/
}
```

> ```mask
each (users) {
    'Username: ~[name]'
}
```

## `5` `switch`

Selects a branch by comparing the expression with each `case` value.

```mask
switch (EXPRESSION) {
    case (expression1) {
        /*nodes*/
    }
    case (expression2) {
        /*nodes*/
    }
    case (expressionN) {
        /*nodes*/
    }
    default {
        /*nodes*/
    }
}
```

## `6` `repeat`

Renders the child nodes for a range of indices. The current `index` is available in controller scope.

```mask
repeat (START_INDEX..END_INDEX) {
    /*nodes*/
}
```

> ```mask
repeat (3..5) > log(index);
// In console:
// 3
// 4
// 5
```

## `7` `visible`

Controls the visibility of its child elements. When the condition is false, the children are still rendered, but their elements receive `display: none`.

```mask
visible (CONDITION) {
    /*nodes*/
}
```

> ```mask
visible(name.indexOf('foo') !== 1) {
    h4 > '~[name]'
}
```

# `8` Extensibility

> :warning: This is a low-level extension point for the parser and builder. Most applications can use the built-in statements.

Register a statement handler to implement custom rendering or control flow:

```javascript
mask.registerStatement(name, function(node, model, ctx, container, ctr){
    // perform smth. with a node and all the subnodes
});
```

Register a custom parser when a node needs its own syntax:

```javascript
mask.registerParser(name, function(string, index, length, parentNode) {
    // perform parsing
    // set the index to the postion, from which
    //    Mask should continue to parse the template
    var node = MyNewNode();
    return [ node,  index ];
});
```

# `9` Bindings

:orange_book: [Read more...**&crarr;**](https://github.com/atmajs/mask-binding)

Use the `+` variants of supported statements when the UI should respond to changes in the model or component scope. Ordinary statements make their decisions during rendering.

```mask
+if (isPanelVisible) {
    div > 'Hello'
}

+for (user of users) {
    li > '~[bind: user.name]'
}

+each (users) {
    li > '~[bind: name]'
}

+switch (state) {
    case ('foo') > i > 'Foo'
    case ('bar') > b > 'Bar'
}
```

Binding the collection and binding an item's properties are separate concerns: `+for`/`+each` update the rendered list, while `~[bind: user.name]` updates a rendered name.

Keep `+if`, `+for`, `+each`, and related supported forms as the authoring convention. Do not replace them with `observe`/`await` inside ordinary statements. For asynchronous data, use an asynchronous component hook or the existing `await (...)` block. See [bound expressions](1-Markup#34-bound-expressions) for interpolation bindings.

----
:checkered_flag: If you have any questions, please [open](https://github.com/atmajs/MaskJS/issues/new) an issue or [mail](mailto:team@atmajs.com) us.

