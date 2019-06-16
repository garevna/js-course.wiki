# :mortar_board: Статические методы конструктора  Object

____________________________________________________

<sup>• <a href="Object.assign">Object.assign()</a></sup><br/>
<sup>• <a href="Object.create">Object.create()</a></sup><br/>

_______________________________________

## :mortar_board: Object.defineProperty()

Этот метод позволяет создать объекту свойство с дескриптором

* Первый аргумент метода - ссылка на объект, которому добавляется свойство
* Второй аргумент - имя свойства ( строка )
* Третий аргумент - объект дескриптора свойства

:coffee: :one:

Добавим свойство **_type_** объекту **sample** и сделаем это свойство неперечислимым

```javascript
var sample = {
    name: "figure",
    size: 100,
    color: "red"
}
Object.defineProperty ( sample, 'type', {
    value: "svg",
    enumerable: false
})

Object.keys ( sample )
```

###### Результат:

```console
► (3) ["name", "size", "color"]
```

***

### :mortar_board: геттер и сеттер свойства

###### [Вычисляемые свойства](get-and-set)

:coffee: :two:

Добавим еще одно свойство объекту  **sample**

Свойство   **_operation_**   будет  с геттером и сеттером

:warning: Когда определяются атрибуты _`get()`_  и  _`set()`_ в дескрипторе свойства, нельзя использовать атрибуты  _`writable`_ и _`value`_

```javascript
Object.defineProperty ( sample, "operation", {
    get: () => this.operation ? 
               this.operation.substr ( 0, 1 ) : "?",
    set: newVal => this.operation = newVal + "***"
})
```

###### Результат:

```console
▼ {name: "figure", size: 100, color: "red", type: "svg"}
    color: "red"
    name: "figure"
    size: 100
    operation: (...)
    type: "svg"
  ► get operation: () => {…}
  ► set operation: newVal => this.operation = newVal + "***"
  ► __proto__: Object
```

***

:coffee: :three:

```javascript
var course = 28

var thing = {
    name: "Утюг",
    mark: "Tefal",
    priceUSD: 20
}

Object.defineProperty ( thing, "priceUAH", {
    get: function () {
        return this.priceUSD * course
    },
    set: function ( newPriceUAH ) {
        this.priceUSD = newPriceUAH / course
    }
})

console.log ( thing.priceUAH )
```

###### Результат:

```console
560
```

Теперь выполним присваивание значения вычисляемому свойству ( вызывая под капотом сеттер этого свойства ):

```javascript
thing.priceUAH = 450

console.log ( thing.priceUDS )
```

###### Результат:

```console
8.928571428571429
```

Выведем в консоль дескриптор вычисляемого свойства **`priceUAH`**

```javascript
console.log (
    Object.getOwnPropertyDescriptor ( thing, "priceUAH" )
)
```

###### Результат:

```console
▼ {get: ƒ, set: ƒ, enumerable: true, configurable: true}
    configurable: true
    enumerable: true
  ► get: ƒ priceUAH()
  ► set: ƒ priceUAH( newPriceUAH )
  ► __proto__: Object
```

____________________________________________________________

<sup>• <a href="Object.defineProperties">Object.defineProperties()</a></sup><br/>
<sup>• <a href="Object.entries">Object.entries()</a></sup><br/>
<sup>• <a href="Object.freeze">Object.freeze()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyDescriptor">Object.getOwnPropertyDescriptor()</a></sup><br/>
<sup>• <a href="Object.getOwnPropertyDescriptors">Object.getOwnPropertyDescriptors()</a></sup><br/>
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