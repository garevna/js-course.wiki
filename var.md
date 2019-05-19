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


# ![ico25] Переменные. Типы данных

## ![ico20] var

Переменные - это контейнеры для хранения данных

Для объявления переменной используется ключевое слово `var`

При объявлении переменной ей можно сразу присвоить начальное значение:

```javascript
     var x = 5
```

![warn-25] Если мы объявим переменные, но не присвоим им начальные значения:

```javascript
     var x, y, z
```

то их значением будет   `undefined`


![warn-25] Если мы не объявим переменную, но попытаемся обратиться к ней:

```javascript
console.log ( sigma )
```

![err-20] то в консоли появится сообщение об ошибке:

```
Uncaught ReferenceError: sigma is not defined
```

Можно объявить сразу несколько переменных в одной строке, разделяя их запятой:

```javascript
var person = "Сергей",  hobby = 'football',  age = 30
```

или так:

```javascript
var person = "Сергей",  
    hobby = 'football',  
    age = 30
```

______________________________________________________________

## ![ico25] Правила построения имен переменных

![warn-25] Имена переменных могут содержать буквы, цифры, символы подчеркивания и знаки доллара

![warn-25] Имена переменных могут начинаться с буквы, сиволов `$` и `_`

![warn-25] Имена переменных чувствительны к регистру ( `y` и `Y` - разные переменные )

![warn-25] [Зарезервированные слова](https://www.w3schools.com/js/js_reserved.asp) не могут использоваться как имена переменных

______________________________________________________________

## ![ico25] Типы данных

[Оператор `typeof`](typeof.md "Переход на другую страницу")

______________________________________________________________

### ![ico20] строка

###### тип данных: "string"

заключается в двойные ( "Доброе утро" ) или одинарные ( 'My name is ...' ) кавычки

Внутри строки можно использовать кавычки, если они не совпадают с кавычками самой строки:

<table><tr><td><br/>

'Посмотри слово "Бегемот" в словаре'
"Посмотри слово 'Бегемот' в словаре"

</td></tr></table>

______________________________________________________________

### ![ico20] число

###### тип данных: "number"

записывается без кавычек

состоит из цифр

для отделения десятичных разрядов используется точка

```javascript
var x = 53.25
```

______________________________________________________________

### ![ico20] логическая переменная

###### тип данных: "boolean"

принимает только два возможных значения:  **`true`**  или  **`false`**

( без кавычек, "_true_" - это уже строка )


______________________________________________________________

### ![ico20] `undefined`

###### тип данных: "undefined"

Переменные часто объявляются без присваивания им начального значения

Если переменная объявлена без значения, ее значение будет **`undefined`**

( без кавычек, "_undefined_" - это уже строка )

______________________________________________________________

## ![ico25] Динамическая типизация

В  JavaScript используется динамическая типизация данных

Это означает, что тип данных переменной определяется при присваивании ей значения

```javascript
var x = 0
console.log (x)             // в консоли будет    0
console.log ( typeof x)     // в консоли будет    "number"

x = "lol"
console.log (x)            // в консоли будет   "lol"
console.log ( typeof x)    // в консоли будет    "string"
```

______________________________________________________________

## ![ico25] Спецификация ECMAScript

На сегодняшний день спека определяет семь типов данных:

* Boolean
* Null
* Undefined
* Number
* String
* Symbol ( ES6 )
* Object

______________________________________________________________

[![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSd0-twHJZfk-bKNkk-mg7ELLH49d3GYjcahThqGJC7A7sAJZw/viewform)