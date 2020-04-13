### Table of Contents

-   [Template][3]
    -   [defaultTemplate][4]
        -   [Parameters][5]
    -   [escapeHtmlChar][1]
        -   [Parameters][2]
    -   [show][6]
        -   [Parameters][7]
        -   [Examples][8]
    -   [itemCounter][9]
        -   [Parameters][10]
    -   [clearCompletedButton][11]
        -   [Parameters][12]
-   [app][13]

## Template

Sets up defaults for all the Template methods such as a default template

### escapeHtmlChar

#### Parameters

-   `chr` **[Array][14]** get the escape Html character

### defaultTemplate

#### Parameters

-   `defaultTemplate` **[string][15]** push a default template of a TODO on the DOM

### show

Creates an <li> HTML string and returns it for placement in your app.

NOTE: In real life you should be using a templating engine such as Mustache
or Handlebars, however, this is a vanilla JS example.

#### Parameters

-   `data` **[Object][16]** The object containing keys you want to find in the
                         template to replace.

#### Examples

```javascript
view.show({
id: 1,
title: "Hello World",
completed: 0,
});
```

Returns **[string][15]** HTML String of an <li> element

### itemCounter

Displays a counter of how many to dos are left to complete

#### Parameters

-   `activeTodos` **[number][17]** The number of active todos.

Returns **[string][15]** String containing the count

### clearCompletedButton

Updates the text within the "Clear completed" button

#### Parameters

-   `completedTodos` **[Number][17]** The number of completed todos.

Returns **[string][15]** String containing the count

## app

Export to window

[1]: #escapehtmlchar

[2]: #parameters

[3]: #template

[4]: #defaulttemplate

[5]: #parameters-1

[6]: #show

[7]: #parameters-2

[8]: #examples

[9]: #itemcounter

[10]: #parameters-3

[11]: #clearcompletedbutton

[12]: #parameters-4

[13]: #app

[14]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array

[15]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[16]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[17]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number