### Table of Contents


-   [Controller][4]
        -   [Parameters][5]
    -   [setView][6]
        -   [Parameters][7]
    -   [showAll][8]
    -   [showActive][9]
    -   [showCompleted][10]
    -   [addItem][11]
        -   [Parameters][12]
    -   [removeItem][13]
        -   [Parameters][14]
    -   [removeCompletedItems][15]
    -   [toggleComplete][16]
        -   [Parameters][17]
    -   [toggleAll][18]
        -   [Parameters][19]
    -   [\_updateCount][20]
    -   [\_filter][21]
        -   [Parameters][22]
    -   [\_updateFilterState][23]
        -   [Parameters][24]
    -   [\_updateCount][25]
    -   [activeRoute][26]
        -   [Examples][27]
    -   [\_activeRoute][3]
    -   [window][1]
        -   [app][2]



## Controller

Takes a model and view and acts as the controller between them

### Parameters

-   `model` **[Object][28]** The model instance
-   `view` **[Object][28]** The view instance

### setView

Loads and initialises the view

#### Parameters

-   `locationHash` **[string][29]** '' | 'active' | 'completed'

### showAll

An event to fire on load. Will get all items and display them in the
todo-list

### showActive

Renders all active tasks

### showCompleted

Renders all completed tasks

### addItem

An event to fire whenever you want to add an item. Simply pass in the event
object and it'll handle the DOM insertion and saving of the new item.

#### Parameters

-   `title`

### removeItem

By giving it an ID it'll find the DOM element matching that ID,
remove it from the DOM and also remove it from storage.

#### Parameters

-   `id` **[number][30]** The ID of the item to remove from the DOM and
    storage

### removeCompletedItems

Will remove all completed items from the DOM and storage.

### toggleComplete

Give it an ID of a model and a checkbox and it will update the item
in storage based on the checkbox's state.

#### Parameters

-   `id` **[number][30]** The ID of the element to complete or uncomplete
-   `completed` **[Object][28]** => reference to the checkbox. The checkbox to check the state of complete
                             or not
-   `silent` **([boolean][31] \| [undefined][32])** Prevent re-filtering the todo items

### toggleAll

Will toggle ALL checkboxes' on/off state and completeness of models.
Just pass in the event object.

#### Parameters

-   `completed`

### \_updateCount

Updates the pieces of the page which change depending on the remaining
number of todos.

### \_filter

Re-filters the todo items, based on the active route.

#### Parameters

-   `force` **([boolean][31] \| [undefined][32])** forces a re-painting of todo items.

### \_updateFilterState

Simply updates the filter nav's selected states

#### Parameters

-   `currentPage`

### \_updateCount

Update the elements on the page, which change with each completed todo

### activeRoute

If the last active route isn't "All", or we're switching routes, we
 re-create the todo item elements, calling:

### \_activeRoute

Store a reference to the active route, allowing us to re-filter todo
items as they are marked complete or incomplete.

### Examples

```javascript
this.show[All|Active|Completed]();
```
### window

### app

Export to window

[1]: #window

[2]: #app

[3]: #_activeroute

[4]: #controller

[5]: #parameters

[6]: #setview

[7]: #parameters-1

[8]: #showall

[9]: #showactive

[10]: #showcompleted

[11]: #additem

[12]: #parameters-2

[13]: #removeitem

[14]: #parameters-3

[15]: #removecompleteditems

[16]: #togglecomplete

[17]: #parameters-4

[18]: #toggleall

[19]: #parameters-5

[20]: #_updatecount

[21]: #_filter

[22]: #parameters-6

[23]: #_updatefilterstate

[24]: #parameters-7

[25]: #_updatecount-1

[26]: #activeroute

[27]: #examples

[28]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[29]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[30]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number

[31]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Boolean

[32]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/undefined