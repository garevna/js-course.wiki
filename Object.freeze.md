# :mortar_board: Статические методы конструктора  Object

<sup>• <a href="Object.assign">Object.assign()</a></sup><br/>
<sup>• <a href="Object.create">Object.create()</a></sup><br/>
<sup>• <a href="Object.defineProperty">Object.defineProperty()</a></sup><br/>
<sup>• <a href="Object.defineProperties">Object.defineProperties()</a></sup><br/>
<sup>• <a href="Object.entries">Object.entries()</a></sup>

________________________________________________

## :mortar_board: Object.freeze

Числа, строки и булевы значения в JS **_неиммутабельны_**, т.е. их значения не меняются при операциях с ними, но каждый раз возвращается новое значение

:coffee: **1**

~~~js
var string = "Welcome to JS!"

string.split ( " " ) // [ "Welcome", "to", "JS!" ]

console.log ( string ) // "Welcome to JS!"
~~~

Объекты и массивы JS по природе своей **_иммутабельны_** ( изменяемы )

:coffee: **2**

~~~js
var food = [ "milk", "apple", "soup" ]

food.push ( "meat" )

console.log ( food ) // [ "milk", "apple", "soup", "meat" ]
~~~

Мы легко добавляем новые свойства объекту:

:coffee: **3**

~~~js
var provider = { name: "Google" }

provider.addProp = function ( propName, propVal ) {
    this[ propName ] = propVal
}

provider.addProp ( "browser", "Chrome" )

console.log ( provider ) // { name: "Google", browser: "Chrome" }
~~~

____________________________________________________

**Метод `Object.freeze` делает объект неиммутабельным, т.е. предотвращает:**

:pushpin: добавление новых свойств к объекту

:coffee: **4**

~~~js
var provider = { name: "Google" }

Object.freeze ( provider )

provider.addProp = function ( propName, propVal ) {
    this[ propName ] = propVal
}

console.log ( provider ) // { name: "Google" }
~~~

:pushpin: удаление свойств объекта

:coffee: **5**

~~~js
var provider = { name: "Google", service: "API" }

Object.freeze ( provider )

delete provider.service  // false

console.log ( provider ) // { name: "Google", service: "API" }
~~~

:pushpin:  изменение существующих свойств объекта

:coffee: **6**

~~~js
var provider = { name: "Google", service: "API" }

Object.freeze ( provider )

provider.name = "Mozilla"

console.log ( provider.name ) // Google
~~~

:pushpin:  изменение дескрипторов свойств объекта ( значений **enumerable**, **configurable** и **writable** )

:coffee: **7**

Изменим дескриптор свойства объекта до "заморозки":

~~~js
var provider = { name: "Google", service: "API" }

Object.defineProperty ( provider, "name", {
    enumerable: false,
    writable: false
} )

for ( var prop in provider )
    console.log ( `${prop}: ${provider [ prop ]}` )

// service: API
~~~

Как видите, свойство **name** стало неперечислимым

Проверим, изменяемо ли оно:

~~~js
provider.name = "Mozilla"

console.log ( provider.name ) // "Google"
~~~

Теперь опять изменим дескриптор свойства **name** и изменим его значение:

~~~js
Object.defineProperty ( provider, "name", {
    enumerable: true,
    writable: true
} )

provider.name = "Mozilla"
~~~

Выведем все перечислимые свойства объекта:

~~~js
for ( var prop in provider )
    console.log ( `${prop}: ${provider [ prop ]}` )

// name: Mozilla
// service: API
~~~

Т.е. мы опять сделали свойство **name** перечислимым

А теперь "заморозим" объект и попробуем переконфигурировать свойство **service**

~~~js
Object.freeze ( provider )

Object.defineProperty ( provider, "service", {
    enumerable: false,
    writable: false
} )
~~~

:no_entry: Будет сгенерировано исключение:

~~~console
Uncaught TypeError: Cannot redefine property: service
~~~

Однако изменить значение свойства **service** мы не сможем, хотя нам и не удалось изменить дескриптор этого свойства

Почему? Заглянем теперь в дескриптор:

~~~js
Object.getOwnPropertyDescriptor ( provider, "service" )

// { value: "API", writable: false, enumerable: true, configurable: false }
~~~

Т.е. в результате "заморозки" объекта дескрипторы его свойств были автоматически изменены: свойства стали неизменяемы и не конфигурируемы

Единственное, что "не зацепила" заморозка объекта - это атрибут **_enumerable_**

Если мы сами не установим его значение в `false` перед заморозкой, то свойства будут перечислимыми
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
