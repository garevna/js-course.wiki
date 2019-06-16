# :mortar_board: Статические методы конструктора  Object
* <a href="Object.assign">`Object.assign()`</a>
* <a href="Object.defineProperty">`Object.defineProperty()`</a>
* <a href="Object.defineProperties">`Object.defineProperties()`</a>
* <a href="Object.entries">`Object.entries()`</a>

________________________________________________

## :mortar_board: Object.freeze

Объекты и массивы JS по природе своей **_иммутабельны_** ( изменяемы )

:coffee: **1**

~~~js
var food = [ "milk", "apple", "soup" ]

food.push ( "meat" )

console.log ( food ) // [ "milk", "apple", "soup", "meat" ]
~~~

Мы легко добавляем новые свойства объекту:

:coffee: **2**

~~~js
var provider = { name: "Google" }

provider.addProp = function ( propName, propVal ) {
    this[ propName ] = propVal
}

provider.addProp ( "browser", "Chrome" )

console.log ( provider ) // { name: "Google", browser: "Chrome" }
~~~

Метод ~Object.freeze~ делает объект неиммутабельным, т.е. предотвращает:

<sup>• добавление новых свойств к объекту<sup><br/>
<sup>• удаление старых свойств из объекта<sup><br/>
<sup>• изменение существующих свойств объекта<sup><br/>
<sup>• изменение дескрипторов свойств объекта ( значений **enumerable**, **configurable** и **writable** )<sup>

и возвращает замороженный объект
________________________________________________

* <a href="Object.getOwnPropertyDescriptor">`Object.getOwnPropertyDescriptor()`</a>
* <a href="Object.getOwnPropertyDescriptors">`Object.getOwnPropertyDescriptors()`</a>
* <a href="Object.getOwnPropertyNames">`Object.getOwnPropertyNames()`</a>
* `Object.getOwnPropertySymbols()`
* `Object.getPrototypeOf()`
* `Object.is()`
* `Object.isExtensible()`
* `Object.isFrozen()`
* `Object.isSealed()`
* <a href="Object.keys">`Object.keys()`</a>
* `Object.preventExtensions()`
* `Object.seal()`
* `Object.setPrototypeOf()`
* <a href="Object.values">`Object.values()`</a>

___________________________________________________
