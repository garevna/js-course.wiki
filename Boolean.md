[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png
[ico50]: https://github.com/garevna/js-course/blob/master/ico/a-level-30.png

[hw-20]: https://github.com/garevna/js-course/blob/master/ico/briefcase-20.png
[hw-30]: https://github.com/garevna/js-course/blob/master/ico/briefcase-30.png
[hw-40]: https://github.com/garevna/js-course/blob/master/ico/briefcase-40.png

[cap-20]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-25]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-30]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-40]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png

[warn-25]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-30]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-40]: https://github.com/garevna/js-course/blob/master/ico/warning.png

[link-20]: https://github.com/garevna/js-course/blob/master/ico/link-20.png
[link-25]: https://github.com/garevna/js-course/blob/master/ico/link-25.png

[err-20]: https://github.com/garevna/js-course/blob/master/ico/no_entry-20.png
[err-25]: https://github.com/garevna/js-course/blob/master/ico/no_entry-25.png
[err-30]: https://github.com/garevna/js-course/blob/master/ico/no_entry-30.png

[file-20]: https://github.com/garevna/js-course/blob/master/ico/pencil-20.png
[file-25]: https://github.com/garevna/js-course/blob/master/ico/pencil-25.png
[file-30]: https://github.com/garevna/js-course/blob/master/ico/pencil-30.png

[dir-20]: https://github.com/garevna/js-course/blob/master/ico/folder-20.png
[dir-25]: https://github.com/garevna/js-course/blob/master/ico/folder-25.png
[dir-30]: https://github.com/garevna/js-course/blob/master/ico/folder-30.png
[dir-40]: https://github.com/garevna/js-course/blob/master/ico/folder-40.png

[bash-20]: https://github.com/garevna/js-course/blob/master/ico/bash-20.png
[bash-25]: https://github.com/garevna/js-course/blob/master/ico/bash-25.png
[bash-30]: https://github.com/garevna/js-course/blob/master/ico/bash-30.png
[bash-40]: https://github.com/garevna/js-course/blob/master/ico/bash-40.png

[git-20]: https://github.com/garevna/js-course/blob/master/ico/github-20.png
[git-25]: https://github.com/garevna/js-course/blob/master/ico/github-25.png
[git-30]: https://github.com/garevna/js-course/blob/master/ico/github-30.png

[wink-20]: https://github.com/garevna/js-course/blob/master/ico/wink-20.png
[wink-25]: https://github.com/garevna/js-course/blob/master/ico/wink-25.png
[wink-30]: https://github.com/garevna/js-course/blob/master/ico/wink-30.png

[point-20]: https://github.com/garevna/js-course/blob/master/ico//point_up-20.png
[point-25]: https://github.com/garevna/js-course/blob/master/ico/point_up-25.png
[point-30]: https://github.com/garevna/js-course/blob/master/ico/point_up-30.png

[ok-20]: https://github.com/garevna/js-course/blob/master/ico/ok-20.png
[ok-25]: https://github.com/garevna/js-course/blob/master/ico/ok-25.png
[ok-30]: https://github.com/garevna/js-course/blob/master/ico/ok-30.png

[super-20]: https://github.com/garevna/js-course/blob/master/ico/super-20.png
[super-25]: https://github.com/garevna/js-course/blob/master/ico/super-25.png
[super-30]: https://github.com/garevna/js-course/blob/master/ico/super-30.png

[debagger]: https://github.com/garevna/js-course/blob/master/ico/debag-paused.png "Resume script execution F8 Ctrl+\"
[reload]: https://github.com/garevna/js-course/blob/master/ico/reload.png
[file-20]: https://github.com/garevna/js-course/blob/master/ico/pencil-20.png
[yt-20]: https://github.com/garevna/js-course/blob/master/ico/youtube.png

# ![ico25] Логические выражения

Выражение "_Яблоко красное и круглое_" можно разложить на два выражения:

* "_Яблоко красное_"
* "_Яблоко круглое_"

которые называются **операндами**, а "_и_" является логической операцией

Каждое из этих двух выражений будет либо верно, либо нет

Выражение: "_Яблоко красное и круглое_" будет правдой тогда и только тогда, когда верно то, что яблоко красное, и то, что яблоко круглое

Выражение: "_Завтра будет контрольная или диктант_" будет справедливо в любом из случаев: либо если будет диктант, либо если будет контрольная

Выражение: "_Моя кузина не умеет петь_" будет ложным, если кузина хорошо поет

Поэтому все вышеперечисленное является логическими выражениями

Однако выражения:

* "_Пять и восемь_"
* "_Селедка или семга_"

не являются логическими, поскольку операнды ( "_пять_", "_восемь_", "_селедка_", "_семга_", ) логических операций "_и_" и "_или_" не являются логическими выражениями


## ![ico25] Логические значения

Логических значений всего два:  **`true`** (истина)  и  **`false`**  (ложь)

_________________________________________________________________________

## ![ico25] Операторы сравнения

Сравнивают две переменных ( или два выражения ) и возвращают логическое значение

| Оператор | Описание |
|:-:|:-|
| **`==`** | <sup>нестрогое равенство  ( равенство значений )</sup> |
| **`===`** | <sup>строгое равенство ( равенство значений и типов данных )</sup> |
| **`!=`** | <sup>нестрогое неравенство ( значения не равны )</sup> |
| **`!==`** | <sup>строгое неравенство ( сравниваются не только  значения, но и типы данных )</sup> |
| **`>`** | <sup>больше</sup> |
| **`<`** | <sup>меньше</sup> |
| **`>=`** | <sup>больше или равно</sup> |
| **`<=`** | <sup>меньше или равно</sup> |

#### ![cap-20] 1

```javascript
var x = 5
```
| Выражение | Результат |
|:-:|:-:|
| `x == 8` | <sup>false</sup> |
| `x == 5` | <sup>true</sup> |
| `x == "5"` | <sup>true</sup> |
| `x === 5` | <sup>true</sup> |
| `x === "5"` | <sup>false</sup> |
| `x != 8` | <sup>true</sup> |
| `x !== 5` | <sup>false</sup> |
| `x !== "5"` | <sup>true</sup> |
| `x !== 8` | <sup>true</sup> |
| `x > 8` | <sup>false</sup> |
| `x < 8` | <sup>true</sup> |
| `x >= 8` | <sup>false</sup> |
| `x <= 8` | <sup>true</sup> |
| `x <= 5` | <sup>true</sup> |
| `x >= 5` | <sup>true</sup> |

_________________________________________________________________________

## ![ico25] Логические операции

| <h1>&&</h1> |
|-|

###### логическое "И"

```javascript
true  && true    //    true
true  && false   //    false
false && true    //    false
false && false   //    false
```

#### ![cap-20] 2

```javascript
5 > 8 && 4 < 5   // false  
// explanation:
5 > 8            // false,
4 < 5            // true,
false && true    // false
```

_________________________________________________________________________

#### ![cap-20] 3

```javascript
8 > 5 && 4 < 5   // true
// explanation:
8 > 5            // true,
4 < 5            // true,
true && true     // true
```

_________________________________________________________________________

#### ![cap-20] 4

```javascript
var    x = 4,    y = 10,    z = 8

x > y && z < y   // false
// explanation:
x > y            // false,
z < y            // true,
false && true    // false
```

_________________________________________________________________________

#### ![cap-20] 5

```javascript
x < y && z < y   // true
// explanation:
x < y            // true,
z < y            // true,
true && true     // true
```

_________________________________________________________________________

| <h1>\|\|</h1> |
|-|

###### логическое "_ИЛИ_"

```javascript
true  || true    //    true
true  || false   //    true
false || true    //    true
false || false   //    false
```

#### ![cap-20] 6

```javascript
5 > 8 || 4 < 5   // true
// explanation:
5 > 8            // false,
4 < 5            // true,
false || true    // true
```

_________________________________________________________________________

#### ![cap-20] 7

```javascript
5 > 8 || 4 > 5   // false
// explanation:
5 > 8            // false,
4 > 5            // false,
false || false   // false
```

_________________________________________________________________________

#### ![cap-20] 8

```javascript
var  x = 4,  y = 10,  z = 8

x > y || z < y   // true

// explanation:

x > y            // false,
z < y            // true,
false || true    // true
```

_________________________________________________________________________

#### ![cap-20] 9

```javascript
x > y || z > y   // false

// explanation:

x > y            // false,
z > y            // false,
false || false   // false
```

_________________________________________________________________________

| <h1>!</h1> |
|-|

###### Логическое отрицание

```javascript
!true   // false
!false  // true
```

_________________________________________________________________________

#### ![cap-20] 10

```javascript
!(5 > 8)    // true

// explanation:

5 > 8      // false,
!false     // true
```

_________________________________________________________________________

#### ![cap-20] 11

```javascript
!(5 > 4)   // false

// explanation:

5 > 4      // true,
!true      // false
```

_________________________________________________________________________

![warn-25] для логических значений **x**, а так же значений **`null`**, **`NaN`**, **`undefined`**

```javascript
x || !x    // всегда  true
```

![warn-25] для логических значений **x**

```javascript
x && !x    // всегда  false
```

_________________________________________________________________________

#### ![cap-20] 12

```javascript
var x = undefined
var y = x || !x       // true
var z = x && !x       // undefined
```

_________________________________________________________________________

#### ![cap-20] 13

```javascript
var x = null
var y = x || !x       // true
var z = x && !x       // null
```

_________________________________________________________________________

#### ![cap-20] 14

```javascript
    var x = NaN
    var y = x || !x       // -->  true
    var z = x && !x       // -->  NaN
```

_________________________________________________________________________

#### ![cap-20] 15

```javascript
var x = 5
var y = x || !x       // 5
var z = x && !x       // false
```

_________________________________________________________________________

#### ![cap-20] 16

```javascript
var x = "h"
var y = x || !x       // "h"
var z = x && !x       // false
```

_________________________________________________________________________

#### ![cap-20] 17

```javascript
var x = ""        // ( пустая строка )
var y = x || !x   // true
var z = x && !x   // ""
```

_________________________________________________________________________

#### ![cap-20] 18

```javascript
var  x = 4,  y = 10

!( x > y )   // true

// explanation:

x > y        // false,
!( false )   // true
```

_________________________________________________________________________

## ![ico25] Логические выражения


Логические выражения - это конструкции из переменных и/или констант, связанных между собой операторами сравнения и/или логическими операторами

Логические выражения принимают значения **`true`** или **`false`**

###### ![cap-20] Примеры логических выражений

```javascript
x >= y
z == t
z === t
y != x  // значение y не равно значению x
y !== x // или значение y не равно значению x,
            // или тип данных y не совпадает с типом данных x

y != x
y !== x

x > 8 && y === 5
typeof x === "number" || x === null
!x === y
```

_________________________________________________________________________

### [![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSexcuOpJS2d0KNNU1qTUlD5Exnf0FGI9Wb9d2I5YvViwuSKDA/viewform)

_________________________________________________________________________

[![link-20] w3schools](https://www.w3schools.com/js/js_comparisons.asp)