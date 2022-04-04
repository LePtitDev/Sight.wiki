Implement extension methods for common classes.

---

## `IEnumerable<>`

### Append&lt;T&gt;()

> Append elements at the end of the collection

*Return*: `IEnumerable<T>`  
*Parameter*:  
◽ **items**: elements to add

### Distinct&lt;TSource, TKey&gt;()

> Enumerate elements with unique provided key

*Return*: `IEnumerable<TSource>`  
*Parameters*:  
◽ **keyFunc**: delegate that provide a key to compare for each element  
◽ **keyComparer** (*optional*): comparer for the provided key

### Except&lt;T&gt;()

> Remove elements from the collection

*Return*: `IEnumerable<T>`  
*Parameter*:  
◽ **items**: elements to remove

### ForEach&lt;T&gt;()

> Invoke delegate for each element in source

*Return*: `IEnumerable<T>`  
*Parameter*:  
◽ **func**: delegate to invoke for each element

### IndexOf&lt;T&gt;()

> Find index of item

*Return*: `int` (`-1` if not found)  
*Parameters*:  
◽ **item**: the item to search  
◽ **comparer** (*optional*): equality comparer

**OR**

*Parameter:*  
◽ **predicate**: provide a test for each element

### IndexOfLast&lt;T&gt;()

> Find index of the last item

*Return*: `int` (`-1` if not found)  
*Parameters*:  
◽ **item**: the item to search  
◽ **comparer** (*optional*): equality comparer

**OR**

*Parameter:*  
◽ **predicate**: provide a test for each element

### Insert&lt;T&gt;()

> Insert elements in the collection

*Return*: `IEnumerable<T>`  
*Parameters*:  
◽ **index**: index where to insert elements  
◽ **items**: items to add

### IsEmpty&lt;T&gt;()

> Indicates if the collection is empty

*Return*: `bool`  
*Parameter*:  
◽ **predicate** (optional): filter elements

### ToEnumerable&lt;T&gt;()

> Convert an element to enumerable of one item

*Return*: `IEnumerable<T>`  
*No parameter*

### TryGet&lt;T&gt;()

> Try to found an element that match the predicate (like with `IDictionary<TKey,TValue>`)

*Return*: `bool` (`true` if the element was found)  
*Parameters*:  
◽ **predicate**: provide a test for each element  
◽ **item** (*output*): The found item if exists

### TryGetLast&lt;T&gt;()

> Try to found the last element that match the predicate (like with `IDictionary<TKey,TValue>`)

*Return*: `bool` (`true` if the element was found)  
*Parameters*:  
◽ **predicate**: provide a test for each element  
◽ **item** (*output*): The found item if exists

### WhereNot&lt;T&gt;()

> Filter elements from a predicate

*Return*: `IEnumerable<T>`  
*Parameter*:  
◽ **predicate**: filter delegate

### WhereNotNull&lt;T&gt;()

> Filter null elements

*Return*: `IEnumerable<T>`  
*No parameter*

---

## `ICollection<>`

### AddRange&lt;T&gt;()

> Add items to collection

*No return*  
*Parameter*:  
◽ **items**: items to add

### InsertRange&lt;T&gt;()

> Insert items to collection at specified index

*No return*  
*Parameters*:  
◽ **index**: index where to insert items  
◽ **items**: items to add

### RemoveAll&lt;T&gt;()

> Remove each duplicated items from collection

*No return*  
*Parameter*:  
◽ **items**: items to remove

**OR**

*Parameter*:  
◽ **predicate**: provide a test for each element

### RemoveAt&lt;T&gt;()

> Remove item at index

*No return*  
*Parameter*:  
◽ **index**: index where to remove item

### RemoveRange&lt;T&gt;()

> Remove items from collection

*No return*  
*Parameter*:  
◽ **items**: items to remove

---

## Reflection

### GetAttribute&lt;T&gt;()

> Get attribute of member

*Return*: `T` (`null` if not found)  
*Parameter*:  
◽ **inherit** (`true` *by default*): indicates if search in inherited types

### GetAttributes&lt;T&gt;()

> Get attributes of member

*Return*: `T[]`  
*Parameter*:  
◽ **inherit** (`true` *by default*): indicates if search in inherited types

### HasAttribute()

> Indicates if member has an attribute

*Return*: `bool`  
*Parameters*:  
◽ **type**: attribute type  
◽ **inherit** (`true` *by default*): indicates if search in inherited types

### HasAttribute&lt;T&gt;()

> Indicates if member has an attribute

*Return*: `bool`  
*Parameter*:  
◽ **inherit** (`true` *by default*): indicates if search in inherited types

### GetTypesOf()

> Get types of assembly that implement base type

*Return*: `IEnumerable<Type>`  
*Parameters*:  
◽ **baseType**: base type that types inherit  
◽ **withAbstract** (`true` *by default*): indicates if abstract types are included  
◽ **withGeneric** (`true` *by default*): indicates if generic types are included

### GetTypesOf&lt;TBase&gt;()

> Get types of assembly that implement base type

*Return*: `IEnumerable<Type>`  
*Parameters*:   
◽ **withAbstract** (`true` *by default*): indicates if abstract types are included  
◽ **withGeneric** (`true` *by default*): indicates if generic types are included