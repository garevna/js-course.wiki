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
# ![ico25] Операторы присваивания

В результате операции присваивания устанавливается тип данных переменной

Это и есть **динамическая типизация**

_________________________________________________________

## ![ico20] Оператор `=`

С помощью **`=`** переменным присваиваются значения

<sup>![warn-25] не путайте оператор присваивания с оператором сравнения</sup>

#### ![cap-20] 1

```javascript
var start = "Hello"
var end = "bye"

end = start
```

Теперь в переменной  **`end`**  будет  значение  "Hello"

_________________________________________________________________

#### ![cap-20] 2

```javascript
var  x = 5
var  y = x + 4
```

Значением переменной **`y`** будет 9

_________________________________________________________________

## ![ico20] Оператор `+=`

Добавляет значение к переменной

#### ![cap-20] 3

```javascript
var x = 0
x += 5
console.log (x)   // 5
```

#### ![cap-20] 4

```javascript
var y = 10
x += y
console.log (x)   // 15
```

_________________________________________________________

## ![ico20] Оператор `-=`

Вычитает значение из переменной

#### ![cap-20] 5

```javascript
var x = 20
x -= 5
console.log (x)   // 15

var y = 10
x -= y
console.log (x)   // 5
```

_________________________________________________________

## ![ico20] Оператор `*=`

Умножает переменную на значение

#### ![cap-20] 6

```javascript
var x = 5
x *= 5
console.log (x)   // 25

var y = 10
x *= y
console.log (x)   // 250
```

_________________________________________________________

## ![ico20] Оператор `/=`

Делит переменную на значение

#### ![cap-20] 7

```javascript
var x = 30
x /= 5
console.log (x)   // 6

var y = 3
x /= y
console.log (x)   // 2
```

_________________________________________________________________

## ![ico20] Оператор `%=`

Присваивает переменной остаток от деления

#### ![cap-20] 8

```javascript
var x = 17
x %= 5
console.log (x)         // 2

var x = 16,  y = 3
x %= y
console.log (x)         // 1

var x = 20,  y = 3
console.log ( x %= y )  // 2

var x = 25,  y = 6
console.log ( x %= y )  // 2
```

_________________________________________________________________

### [![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSd0-twHJZfk-bKNkk-mg7ELLH49d3GYjcahThqGJC7A7sAJZw/viewform)