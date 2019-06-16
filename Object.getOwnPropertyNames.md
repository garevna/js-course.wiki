# :mortar_board: Статические методы конструктора  Object

___________________________________________________

<sup>• <a href="Object.assign">Object.assign()</a></sup><br/>
<sup>• <a href="Object.create">Object.create()</a></sup><br/>
<sup>• <a href="Object.defineProperty">Object.defineProperty()</a></sup><br/>
<sup>• <a href="Object.defineProperties">Object.defineProperties()</a></sup><br/>
<sup>• <a href="Object.entries">Object.entries()</a></sup><br/>
<sup>• <a href="Object.freeze">Object.freeze()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyDescriptor">Object.getOwnPropertyDescriptor()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyDescriptors">Object.getOwnPropertyDescriptors()</a></sup><br/>
_______________________________________________

## :mortar_board: Object.getOwnPropertyNames()

Возвращает имена собственных свойств объекта

Свойства объекта могут быть функциями ( методы )

```javascript
var funcObject = {
    getName() {},
    setName() {}
}
var newObject = Object.assign (
    {},
    { name: "Егор", age: 25 },
    {  write: true, read: true  },
    funcObject
)
Object.getOwnPropertyNames ( newObject )
```
###### Результат:
```console
(6) ["name", "age", "write", "read", "getName", "setName"]
```
____________________________________________________________

<sup>• <a href="Object.getOwnPropertyNames">Object.getOwnPropertyNames()</a></sup><br/>
<sup>• Object.getOwnPropertySymbols()</sup><br/>
<sup>• <a href="">Object.getPrototypeOf()</a></sup><br/>
<sup>• Object.is()</sup><br/>
<sup>• Object.isExtensible()</sup><br/>
<sup>• Object.isFrozen()</sup><br/>
<sup>• Object.isSealed()</sup><br/>
<sup>• <a href="Object.keys">Object.keys()</a></sup><br/>
<sup>• Object.preventExtensions()</sup><br/>
<sup>• Object.seal()</sup><br/>
<sup>• <a href="">Object.setPrototypeOf()</a></sup><br/>
<sup>• <a href="Object.values">Object.values()</a></sup><br/>

________________________________________________________________

[:link: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
