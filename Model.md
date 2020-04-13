### Table of Contents

-   [Model][1]
    -   [Parameters][2]
    -   [create][3]
        -   [Parameters][4]
    -   [read][5]
        -   [Parameters][6]
        -   [Examples][7]
    -   [update][8]
        -   [Parameters][9]
    -   [remove][10]
        -   [Parameters][11]
    -   [removeAll][12]
        -   [Parameters][13]
    -   [getCount][14]
        -   [Parameters][15]

## Model

Creates a new Model instance and hooks up the storage.

### Parameters

-   `storage` **[Object][16]** A reference to the client side storage class

### create

Creates a new todo model

#### Parameters

-   `title` **[string][17]?** The title of the task
-   `callback` **[function][18]?** The callback to fire after the model is created

### read

Finds and returns a model in storage. If no query is given it'll simply
return everything. If you pass in a string or number it'll look that up as
the ID of the model to find. Lastly, you can pass it an object to match
against.

#### Parameters

-   `query` **([string][17] \| [number][19] \| [object][16])?** A query to match models against
-   `callback` **[function][18]?** The callback to fire after the model is found

#### Examples

```javascript
model.read(1, func); // Will find the model with an ID of 1
model.read('1'); // Same as above
//Below will find a model with foo equalling bar and hello equalling world.
model.read({ foo: 'bar', hello: 'world' });
```

### update

Updates a model by giving it an ID, data to update, and a callback to fire when
the update is complete.

#### Parameters

-   `id` **[number][19]** The id of the model to update
-   `data` **[Object][16]** The properties to update and their new value
-   `callback` **[function][18]** The callback to fire when the update is complete.

### remove

Removes a model from storage

#### Parameters

-   `id` **[number][19]** The ID of the model to remove
-   `callback` **[function][18]** The callback to fire when the removal is complete.

### removeAll

WARNING: Will remove ALL data from storage.

#### Parameters

-   `callback` **[function][18]** The callback to fire when the storage is wiped.

### getCount

Returns a count of all todos

#### Parameters

-   `callback`

[1]: #model

[2]: #parameters

[3]: #create

[4]: #parameters-1

[5]: #read

[6]: #parameters-2

[7]: #examples

[8]: #update

[9]: #parameters-3

[10]: #remove

[11]: #parameters-4

[12]: #removeall

[13]: #parameters-5

[14]: #getcount

[15]: #parameters-6

[16]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object

[17]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/String

[18]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/function

[19]: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Number