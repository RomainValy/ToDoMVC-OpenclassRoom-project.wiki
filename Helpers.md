#Helpers.js

Tools what we need!

### Table of Contents

-   [qs][1]
    -   [Parameters][2]
-   [$on][3]
    -   [Parameters][4]
-   [$delegate][5]
    -   [Parameters][6]
-   [$parent][7]
    -   [Parameters][8]
    -   [Examples][9]
-   [useCapture][10]
-   [forEach][11]
    -   [Examples][12]

## qs

Get element(s) by CSS selector:

### Parameters

-   `selector`
-   `scope`

## $on

addEventListener wrapper:

### Parameters

-   `target`
-   `type`
-   `callback`
-   `useCapture`

## $delegate

Attach a handler to event for all elements that match the selector,
now or in the future, based on a root element

### Parameters

-   `target`
-   `selector`
-   `type`
-   `handler`

## $parent

Find the element's parent with the given tag name:

### Parameters

-   `element`
-   `tagName`

### Examples

```javascript
$parent(qs('a'), 'div');
```

## useCapture

[https://developer.mozilla.org/en-US/docs/Web/Events/blur][13]

## forEach

Allow for looping on nodes by chaining:

### Examples

```javascript
qsa('.foo').forEach(function () {})
```

[1]: #qs

[2]: #parameters

[3]: #on

[4]: #parameters-1

[5]: #delegate

[6]: #parameters-2

[7]: #parent

[8]: #parameters-3

[9]: #examples

[10]: #usecapture

[11]: #foreach

[12]: #examples-1

[13]: https://developer.mozilla.org/en-US/docs/Web/Events/blur