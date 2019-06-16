# :mortar_board: Статические методы конструктора  Object

<sup>• <a href="Object.assign">Object.assign()</a></sup><br/>
<sup>• <a href="Object.create">Object.create()</a></sup><br/>
<sup>• <a href="Object.defineProperty">Object.defineProperty()</a></sup><br/>
<sup>• <a href="Object.defineProperties">Object.defineProperties()</a></sup><br/>
<sup>• <a href="Object.entries">Object.entries()</a></sup>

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

<sup>• добавление новых свойств к объекту</sup><br/>
<sup>• удаление старых свойств из объекта</sup><br/>
<sup>• изменение существующих свойств объекта</sup><br/>
<sup>• изменение дескрипторов свойств объекта ( значений **enumerable**, **configurable** и **writable** )</sup>

и возвращает замороженный объект
________________________________________________

<sup>• <a href="Object.getOwnPropertyDescriptor">Object.getOwnPropertyDescriptor()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyDescriptors">Object.getOwnPropertyDescriptors()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyNames">Object.getOwnPropertyNames()</a></sup><br/>
<sup>• Object.getOwnPropertySymbols()</sup><br/>
<sup>• Object.getPrototypeOf()</sup><br/>
<sup>• Object.is()</sup><br/>
<sup>• Object.isExtensible()</sup><br/>
<sup>• Object.isFrozen()</sup><br/>
<sup>• Object.isSealed()</sup><br/>
<sup>• <a href="Object.keys">Object.keys()</a></sup><br/>
<sup>• Object.preventExtensions()</sup><br/>
<sup>• Object.seal()</sup><br/>
<sup>• Object.setPrototypeOf()</sup><br/>
<sup>• <a href="Object.values">Object.values()</a></sup>

___________________________________________________
