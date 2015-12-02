# Bower's Style Guide

## Description

Bower's code style stays true to convention, while still allowing for a good amount of
flexibility. When contributing, you should write your code with respect to Bower's style.

We make use of [JSHint](http://jshint.com/) and [JSCS](http://jscs.info/). JSHint takes care
of coding correctness, while JSCS focuses on coding style.

Note: When JSCS finds code that does not adhere to the predefined rules, it will attempt to
correct it automatically.

## Indentation

Four-spaces.
Configure your editor appropriately. We also have an `.editorconfig` file in the root of this repo, which you
can use to set your editor's settings.

## Curly braces

Curly braces belong on the same line as the thing that necessitates them.

Bad:

```javascript
    function ()
    {
```

Good:

```javascript
  function () {
```

If a block needs to wrap to the next line, use a curly brace.  Don't
use it if it doesn't.

Bad:

```javascript
    if (foo) { bar() }
    while (foo)
      bar()
```

Good:

```javascript
    if (foo) bar()
    while (foo) {
      bar()
    }
```

## Comma Last

If there is a list of things separated by commas, and it wraps
across multiple lines, put the comma at the end of the current
line. Also start the first element on a new line, after the first
array bracket. End on the same indentation level as you started.

```javascript
    var magicWords = [
      'abracadabra',
      'gesundheit',
      'ventrilo'
    ]
```

## Quotes
Use single quotes for all strings except to avoid escaping.

Bad:

```javascript
    var notOk = "Just double quotes"
```

Good:

```javascript
    var ok = 'String contains "double" quotes'
    var alsoOk = "String contains 'single' quotes or apostrophe"
```

## Whitespace

Don't leave trailing whitespace at the end of lines.  Don't indent empty
lines.  Don't use more spaces than are helpful.

## Functions

Use named functions.  They make stack traces a lot easier to read.

## Case, naming, etc.

Use `lowerCamelCase` for multiword identifiers when they refer to objects,
functions, methods, properties, or anything not specified in this section.

Use `UpperCamelCase` for class names (things that you'd pass to "new") and
multiword filenames.

Use named functions.  They make stack traces easier to follow.

Use `CAPS_SNAKE_CASE` for constants, things that should never change
and are rarely used.


___

Note: Some sections are referenced from [npm-coding-style](https://github.com/npm/npm/blob/835ae5a2c55164c111ac142ce50ff2dfad88799c/doc/misc/npm-coding-style.md).