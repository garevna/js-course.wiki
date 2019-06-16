# :mortar_board: Статические методы конструктора  Object

____________________________________________________

<sup>• <a href="Object.assign">Object.assign()</a></sup><br/>
<sup>• <a href="Object.create">Object.create()</a></sup><br/>
<sup>• <a href="Object.defineProperty">Object.defineProperty()</a></sup><br/>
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

____________________________________________________

## :mortar_board: Object.keys()

возвращает массив всех **_собственных перечислимых_** свойств экземпляра

> аргумент - ссылка на экземпляр

:coffee:

```javascript
var Human = function () {
    this.name = arguments [ 0 ] || "Тимофей"
    this.age = arguments [ 1 ] || 25
    this.speciality = arguments [ 2 ] || "слесарь"
}

Human.prototype.setSpeciality = function ( spec ) {
    this.speciality = spec
}

var man = new Human ( null )
```
:coffee: Добавим в прототип **Human** новое свойство **_employed_**:
```javascript
Human.prototype.employed = false
console.log ( man.employed )  // false
```    
:coffee: выведем в консоль собственные перечислимые свойства экземпляра  **man**
```javascript
console.log ( Object.keys ( man ) )
```
###### Результат:
```console
(3) [ "name", "age", "speciality" ]
```
:coffee: выведем перечислимые свойства прототипа:
```javascript
console.log ( Object.keys ( Human.prototype ) )
```
###### Результат:
```console
(2) [ "setSpeciality", "employed" ]
```
:coffee: Выполним присваивание:
```javascript
man.employed = true
console.log ( Object.keys ( man ) )
```
###### Результат:
```console
(4) [ "name", "age", "speciality", "employed" ]
```
у экземпляра **man** появилось собственное свойство  **_employed_**, но у прототипа и экземпляра это совершенно различные свойства:
```javascript
console.log ( man.employed )           // true
console.log ( man.__proto__.employed ) // false
```
____________________________________________________________

<sup>• Object.preventExtensions()</sup><br/>
<sup>• Object.seal()</sup><br/>
<sup>• <a href="">Object.setPrototypeOf()</a></sup><br/>
<sup>• <a href="Object.values">Object.values()</a></sup><br/>

________________________________________________________________

[:link: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)