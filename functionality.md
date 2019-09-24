## :mortar_board: Элементы функционального программирования в JS

:mortar_board: **Чистая функция** - это функция, которая:
* при одних и тех же значениях аргументов возвращает один и тот же результат ( предсказуемое поведение )
* не влияет на внешнее окружение, т.е. не изменяет значения внешних переменных ( не создает "побочных эффектов" )
* не зависит от состояния окружения, потому что не использует внешние переменные в своих вычислениях

__________________________________________

:mortar_board: **Ссылочная прозрачность** ( **_`referential transparency`_** ) - это возможность заменить вызов функции с заданным набором аргументов результатом ее вызова

~~~js
let func = ( x, y, z ) => x + y - z
~~~

<sup>Вызов функции `func ( 3, 4, 2 )` всегда возвращает 5,
поэтому можно заменить `func ( 3, 4, 2 )` значением 5</sup>

<sup>А вот такая функция не будет обладать свойством **_`referential transparency`_**,
поскольку результат ее работы будет случайным числом:</sup>

~~~js
let func = ( x, y, z ) => x + y - z * Math.random()
~~~

<sup>В следующем примере функция **counter** также не будет ссылочно-прозрачной, поскольку каждый вызов этой функции будет возвращать новый результат:</sup>

~~~js
let makeCounter = () => {
    let counter = 0
    return () => counter++
}

let counter = makeCounter ()
~~~

___________________________________________________________

:mortar_board: **Иммутабельность** ( **_`immutability`_** ) - это устойчивость к изменениям

Иммутабельные данные - это данные, которые не меняются с течением времени

<sup>В следующем примере переменные **`number`** и **`sum`** трижды меняют свое значение в процессе выполнения цикла:</sup>

~~~js
let numbers = [ 10, 5, 7 ]
let sum = 0

for ( let number of array ) {
    sum += number
}
~~~

<sup>А если использовать функцию **`summation`**:</sup>

~~~js
let summation = array => {
    let index = 0, sum = 0
    
    return ( function recurse () {
        sum += array [ index++ ]
        return index < array.length ? recurse () : sum
    })()
} 
~~~

<sup>то после вызова</sup>

~~~js
let numbers = [ 10, 5, 7 ]
let sum = 0

summation( numbers )  // 22
~~~

<sup>массив **numbers** и переменная **sum** не изменятся, т.е. функция **summation** не производит внешних эффектов</sup>

_______________________________________________________

:mortar_board: **Функция высшего порядка** — это функция, принимающая в качестве аргументов другие функции или возвращающая другую функцию в качестве результата

Поскольку функции в JS являются объектами, действовать с ними можно абсолютно так же, как с любым объектом: 

* собирать в структуры ( массивы, объекты )
* передавать в качестве аргумента
* возвращать в качестве результата ( что, собственно, и делает конструктор **`Function`** )

Одним словом, все, что мы можем делать с объектами, можно делать с функциями, поскольку функции - это всего лишь объекты класса **`Function`**

###### :coffee: Функция-аргумент

~~~js
function frog () {
    console.log ( "frog" )
}
function elefant () {
    console.log ( "elefant" )
}

function animal ( func ) {
    func ()
}
~~~

В этом примере функция **animal** получает в качестве аргумента ссылку на функцию, которую и вызывает

Мы можем передавать функции **animal** различные функции 

Вызовем функцию **animal**:

~~~js
animal ( frog )
animal ( elefant )
~~~

и в консоли мы увидим:

~~~console
frog
elefant
~~~

Однако если аргумент функции **animal** окажется не функцией, то при попытке его вызова ( с круглыми скобками ) будет сгенерировано исключение ( **`TypeError`** )

![](https://lh3.googleusercontent.com/3GB6A4pHq6LgFdRGD31bjB5sEUMgWCTYJHf9JmNjOX-r-6PMN54s6-vRTL5d73Nw7lKkAntT_2d0Ea4kcEpenX-gTm8nuNXGXvgJ0DKxw82A36E8hZbr-Zmggh9N7ZJbK4G5TkfTDDY5DHw)

Во избежание этого немного изменим код функции animal, 
добавив проверку типа аргумента:

~~~js
function animal ( func ) {
    typeof func === 'function' ? func () : null
}
~~~

Создадим элемент `div`  и  добавим его в  `document.body`

Установим свойство  _`id`_  этого элемента  равным "_sample_"

Изменим код функций **frog()** и **elefant()**:

~~~js
function frog () {
    return "frog"
}
function elefant () {
    return "elefant"
}
~~~

Теперь объявим функцию  **newFunc()**, которая будет создавать новый элемент `p`, вставлять его в контейнер с идентификатором  _elemId_ и устанавливать его содержимое ( `innerHTML` ) с помощью функции, переданной аргументом:

~~~js
function newFunc ( func, elemId ) {
    var elem = document.getElementById ( elemId )
    if ( !elem || !elem.nodeType || elem.nodeType !== 1 ) return
    function makeElem () {
        var x = document.createElement ( "p" )
        elem.appendChild ( x )
        x.innerHTML = func ()
        console.log ( x )
    }
    if ( typeof func === 'function' )
        makeElem ( func, elem )
}
~~~

Вызовем  функцию **newFunc**, передав ей функцию **frog** в качестве первого аргумента, а вторым аргументом передадим ей  `id` созданного нами элемента ( "_sample_" ):

~~~js
newFunc ( frog, "sample" )
~~~

В результате на странице появится новый элемент с текстом, который возвращает функция **frog()**

Теперь вызовем  функцию **newFunc()**, передав ей функцию **elefant()**:

~~~js
newFunc ( elefant, "sample" )
~~~

В результате на странице появится новый элемент с текстом, который возвращает функция  **elefant()**

__________________________________________________

###### :coffee: Функция-возвращаемое значение

Теперь объявим функцию  **createFunction()**,  которая будет возвращать функцию:

~~~js
function createFunction ( param ) {
    return function () {
        console.log ( 'function ', param )
    }
}
~~~

и создадим с ее помощью две новые функции: **firstFunc()**  и  **secondFunc()**:

~~~js
var firstFunc = createFunction ( "First" )
var secondFunc = createFunction ( "Second" )
~~~

Вызовем каждую из этих функций:

~~~js
firstFunc ()
secondFunc ()
~~~

В консоли мы увидим:

~~~console
function  First
function  Second
~~~
