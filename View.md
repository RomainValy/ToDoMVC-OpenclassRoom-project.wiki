### Table of Contents

-   [window][1]
-   [View][2]
    -   [Parameters][3]
    -   [template][4]
        -   [Parameters][5]
    -   [\_removeItem][6]
        -   [Parameters][7]
    -   [\_clearCompletedButton][8]
        -   [Parameters][9]
    -   [\_setFilter][10]
        -   [Parameters][11]
    -   [\_elementComplete][12]
        -   [Parameters][13]
    -   [\_editItem][14]
        -   [Parameters][15]
    -   [\_editItemDone][16]
        -   [Parameters][17]
    -   [render][18]
        -   [Parameters][19]
    -   [bind][20]
        -   [Parameters][21]
-   [checked][22]
-   [self][23]
-   [blur][24]

## window

global qs, qsa, $on, $parent, $delegate

## View

**Extends Template**

View that abstracts away the browser's DOM completely.
It has two simple entry points:

-   bind(eventName, handler)
    Takes a todo application event and registers the handler
-   render(command, parameterObject)
    Renders the given command with the options

### Parameters

-   `template` **[Object][25]** herited of Template.defaultTemplate
     => "       <li data-id="{{id}}" class="{{completed}}">             <div class="view">
                                <input class="toggle" type="checkbox" {{checked}}>
                                <label>{{title}}</label>
                                <button class="destroy"></button>
                        </div>
                </li>"

### template

#### Parameters

-   `ENTER_KEY` **[number][26]** keyboard for validate new TODO
-   `ESCAPE_KEY` **[number][26]** keyboard for escape
-   `$todoList` **[Array][27]** select all the items with the "todo-list" class
-   `$todoList` **[Array][27]** select all the items with the "todo-list" class
-   `$todoList` **[Array][27]** select all the items with the "todo-list" class
-   `$todoItemCounter` **[Array][27]** select all the items with the "todo-count" class
-   `$clearCompleted` **[Array][27]** select all the items with the "clear-completed" class
-   `$main` **[Array][27]** select all the items with the "main" class
-   `$footer` **[Array][27]** select all the items with the "footer" class
-   `$toggleAll` **[Array][27]** select all the items with the "toggle-all" class
-   `$newTodo` **[Array][27]** select all the items with the "new-todo" class

### \_removeItem

select a TODO with his id and remove it from the DOM

#### Parameters

-   `id` **[string][28]** id off the element targeted withe this remove event

### \_clearCompletedButton

#### Parameters

-   `completedCount` **[number][26]** number of items how are completed
-   `visible` **[boolean][29]** apply display style "visible" or "block"

### \_setFilter

#### Parameters

-   `currentPage` **[string][28]** 'all' | 'active' | 'completed'

### \_elementComplete

#### Parameters

-   `id` **[string][28]** the id of TODO item targeted
-   `completed` **[boolean][29]**

### \_editItem

Can change a value of a todo in the list

#### Parameters

-   `id` **[string][28]**
-   `title` **[string][28]** text in the TODO

### \_editItemDone

Validate the itm modify with View.prototype.\_editItem

#### Parameters

-   `id` **[string][28]**
-   `title` **[string][28]** text in the TODO

### render

centralise all the method of the View class

#### Parameters

-   `viewCmd` **[Function][30]** parameter for apply the select method
-   `parameter`

### bind

manage the context (bind() methode)

#### Parameters

-   `event`
-   `handler`

## checked

In case it was toggled from an event and not by clicking the checkbox

## self

## blur

Remove the cursor from the input when you hit enter just like if it
were a real form

[1]: #window

[2]: #view

[3]: #parameters

[4]: #template

[5]: #parameters-1

[6]: #_removeitem

[7]: #parameters-2

[8]: #_clearcompletedbutton

[9]: #parameters-3

[10]: #_setfilter

[11]: #parameters-4

[12]: #_elementcomplete

[13]: #parameters-5

[14]: #_edititem

[15]: #parameters-6

[16]: #_edititemdone

[17]: #parameters-7

[18]: #render

[19]: #parameters-8

[20]: #bind

[21]: #parameters-9

[22]: #checked

[23]: #self

[24]: #blur

[25]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[26]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number

[27]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array

[28]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[29]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean

[30]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function