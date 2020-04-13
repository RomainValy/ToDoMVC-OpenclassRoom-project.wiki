### Table of Contents

-   [Store][1]
    -   [Parameters][2]
    -   [find][3]
        -   [Parameters][4]
        -   [Examples][5]
    -   [findAll][6]
        -   [Parameters][7]
    -   [save][8]
        -   [Parameters][9]
    -   [getRandomId][14]
    -   [remove][10]
        -   [Parameters][11]
    -   [drop][12]
        -   [Parameters][13]
    -   [app][15]

## Store

Creates a new client side storage object and will create an empty
collection if no collection already exists.

### Parameters

-   `name` **[string][16]** The name of our DB we want to use
-   `callback` **[function][17]** Our fake DB uses callbacks because in
    real life you probably would be making AJAX calls

### find

Finds items based on a query given as a JS object

#### Parameters

-   `query` **[Object][18]** The query to match against (i.e. {foo: 'bar'})
-   `callback` **[function][17]** The callback to fire when the query has
    completed running

#### Examples

```javascript
db.find({foo: 'bar', hello: 'world'}, function (data) {
 // data will return any items that have foo: bar and
 // hello: world in their properties
});
```

### findAll

Will retrieve all data from the collection

#### Parameters

-   `callback` **[function][17]** The callback to fire upon retrieving data

### save

Will save the given data to the DB. If no item exists it will create a new
item, otherwise it'll simply update an existing item's properties

### getRandomId
    
Generate an ID
-   **See: [https://developer.mozilla.org/fr/docs/Web/API/RandomSource/getRandomValues][20]
    **

Returns **[String][16]** a complete random number

#### Parameters

-   `updateData` **[Object][18]** The data to save back into the DB
-   `callback` **[function][17]** The callback to fire after saving
-   `id` **[number][19]** An optional param to enter an ID of an item to update

### remove

Will remove an item from the Store based on its ID

#### Parameters

-   `id` **[number][19]** The ID of the item you want to remove
-   `callback` **[function][17]** The callback to fire after saving

### drop

Will drop all storage and start fresh

#### Parameters

-   `callback` **[function][17]** The callback to fire after dropping the data

### app

Export to window

[1]: #store

[2]: #parameters

[3]: #find

[4]: #parameters-1

[5]: #examples

[6]: #findall

[7]: #parameters-2

[8]: #save

[9]: #parameters-3

[10]: #remove

[11]: #parameters-4

[12]: #drop

[13]: #parameters-5

[14]: #getrandomid

[15]: #app

[16]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[17]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function

[18]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[19]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number

[20]: https://developer.mozilla.org/fr/docs/Web/API/RandomSource/getRandomValues