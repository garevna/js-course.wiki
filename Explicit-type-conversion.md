[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico50]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-50.png

[hw-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-20.png
[hw-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-30.png
[hw-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-40.png

[cap-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png
[cap-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-40.png

[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[warn-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-30.png
[warn-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-40.png

[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[link-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-25.png

[err-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-20.png
[err-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-25.png
[err-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-30.png

[file-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-20.png
[file-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-25.png
[file-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-30.png

[dir-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-20.png
[dir-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-25.png
[dir-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-30.png
[dir-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-40.png

[bash-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-20.png
[bash-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-25.png
[bash-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-30.png
[bash-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-40.png

[git-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-20.png
[git-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-25.png
[git-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-30.png

[wink-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-20.png
[wink-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png
[wink-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-30.png

[point-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-20.png
[point-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-25.png
[point-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-30.png

[ok-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-20.png
[ok-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-25.png
[ok-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-30.png

[super-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-20.png
[super-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-25.png
[super-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-30.png

# ![ico25] [Приведение типов](data-types-conversion)

## ![ico20] Явное приведение типов

| [`string`](#string) | [`number`](#number) | [`boolean`](#boolean) | [`object`](#object) |
|-|-|-|-|

____________________________________________________________________________________________

Самый простой способ явного приведения данных произвольного типа к типу `string`, `number` или `boolean` - 
использование встроенных одноименных функций `String()`,  `Number()`,  `Boolean()`

#### ![cap-25] 1

```javascript
var x = "10"
Number ( x )    // 10
```

вернет число 10

#### ![cap-25] 2

```javascript
Number ( "туман" )
```

вернет специальное значение  **`NaN`** ( _Not  a  Number_ ), 

что означает, что строка "туман" не может быть преобразована к числу

#### ![cap-25] 3

```javascript
String ( 50 )   // "50"
```

вернет строку "50"

#### ![cap-25] 4

```javascript
Boolean ( "50" )  // true
```

вернет логическое значение  `true`

___________________________________________________________________________________________

<a name="number"></a>
### ![ico20] Явное приведение к типу `number`

| [`string`](#string) | [`boolean`](#boolean) | [`object`](#object) |
|-|-|-|

![warn-30] Во всех нижеперечисленных случаях результат будет **0**:

```javascript
Number ( null )    // 0
Number ( false )   // 0
Number ( "" )      // 0
Number ( " " )     // 0
Number ( [] )      // 0
Number ( "\n" )    // 0
Number ( "\t" )    // 0
```

> "пробельные" символы `""`, `"   "`, `"\n"`, `"\t"` всегда приводятся к 0

```javascript 
Number ( String.fromCharCode(9) )   // 0
Number ( String.fromCharCode(10) )  // 0
Number ( String.fromCharCode(11) )  // 0
Number ( String.fromCharCode(12) )  // 0
Number ( String.fromCharCode(13) )  // 0
```

> `String.fromCharCode( cod )` возвращает символ, код которого равен **cod**

![warn-30] `Number ( true )`  вернет 1

![warn-30] В случаях, когда преобразовать выражение к числу невозможно, результат будет  **`NaN`** ( `Not a Number` ):

#### ![cap-25] 1

```javascript
Number ( undefined )
Number ( " 12s " )
Number ( "4+8" )
Number( [ 5, 7, 4 ] )
Number ( NaN )
Number ( {} )
```

![warn-30]  Во всех остальных случаях результат будет  числом

#### ![cap-25] 2

```javascript
Number ( 57 )            // вернет 57
Number ( 4*"8" )         // вернет 32
Number ( [5] )           // вернет 5
Number ( [5]+[8] )       // вернет 58
Number( null - true )    // вернет -1
```

Для приведения к целому числу или к числу с плавающей запятой ( с десятичными знаками ) можно использовать встроенные функции `parseInt` и `parseFloat`

В отличие от конструктора `Number`, эти функции парсят строку, даже если в ней есть "левые" символы после числа - эти символы просто будут проигнорированы:

```javascript
Number ('3.14abc')      // NaN
parseFloat ('3.14abc')  // 3.14
parseInt ('3.14abc')    // 3

Number('3.14/5')        // NaN
parseFloat('3.14/5')    // 3.14
```

Однако если строка начинается с символов, которые не могут быть приведены к числу, эти функции вернут **`NaN`**

_________________________________________________________________________________________________________________

<a name="boolean"></a>
### ![ico20] Явное приведение к типу `boolean`

| [`string`](#string) | [`number`](#number) | [`object`](#object) |
|-|-|-|

![warn-30] Во всех нижеперечисленных случаях результат будет  `false`:

```javascript
Boolean ( "" ) 
Boolean ( 0 )     
Boolean ( -0 )  
Boolean ( NaN ) 
Boolean ( null )
Boolean ( undefined )
Boolean ( false ) 
```

![warn-30] Во всех остальных случаях результат будет  `true`

При приведении строки к булевому типу действует простое правило: 

если длина строки равна 0, то возвращается `false`, в противном случае - `true`

_______________________________________________________________________________________

<a name="string"></a>
### ![ico20] Явное приведение к типу `string`

| [`number`](#number) | [`boolean`](#boolean) | [`object`](#object) |
|-|-|-|

```javascript
var str = String ( 5 + 8 + false )  //  "13"

var x = {}
String ( x )  //  "[object Object]"

var y = [ 5, true, "hello", 11 ]
String ( y )  //  "5,true,hello,11"
```

При приведении числа к типу `string` можно использовать метод `toString()`, который принимает один аргумент - десятичное число 2, 8 или 16 ( система исчисления )

Десятичная система исчисления подразумевается по умолчанию, поэтому аргумент при этом можно опустить

Для того, чтобы получить строчное значение числа в двоичной системе исчисления, нужно передать методу `toString()` аргумент 2, в восьмеричной - 8, в шестнадцатеричной - 16

```javascript
Number(2).toString(2)    // "10"
Number(58).toString(2)   // "111010"
Number(8).toString(8)    // "10"
Number(58).toString(8)   // "72"
Number(16).toString(16)  // "10"
Number(58).toString(16)  // "3a"
```

________________________________________________________________________________________________

<a name="object"></a>
### ![ico20] Явное приведение к типу `object`

| [`string`](#string) | [`number`](#number) | [`boolean`](#boolean) |
|-|-|-|

```javascript
Object ( 5 + 8 + false )
```

```console
▼ Number {13}
  ► __proto__: Number
    [[PrimitiveValue]]: 13
```

```javascript
var x = 10
Object ( x )
```

```console
▼ Number {10}
  ► __proto__: Number
    [[PrimitiveValue]]: 10
```

```javascript
var y = [ 5, true, "hello", 11 ]
Object ( y )
```
Преобразования не будет, поскольку тип данных переменной **y** уже `object`

______________________________________________________________________________________________

| [`string`](#string) | [`number`](#number) | [`boolean`](#boolean) | [`object`](#object) |
|-|-|-|-|

______________________________________________________________________________________________

#### [![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSdFHuyyukF2rmA04BN1AmS5MCNXWgQmR5t7mmxyTpzdBZVGGw/viewform)

___________________________________________________________________________________________________________

| [![link-20] w3schools](https://www.w3schools.com/jsref/jsref_infinity.asp) | [![link-20] Equality in JavaScript](https://dorey.github.io/JavaScript-Equality-Table/unified/) |
|-|-|