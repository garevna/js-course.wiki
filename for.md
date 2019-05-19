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

# ![ico25] Оператор `for`

## ![ico20] Цикл

Цикл - это повторение одних и тех же действий несколько раз

Каждое повторение цикла называется **итерацией цикла**

```javascript
var res = 0

for ( var i = 0; i < 10; i++ ) {
       res += i * 2
}
```

Переменная **_i_**  называется **переменной цикла** ( *счетчик* )

Имя переменной можно выбрать любое ( a, x, t... )

###### Расшифровка выражения в круглых скобках:

```javascript
( var i = 0; i < 10; i++ )
```

| | |
|-|-|
| `var i = 0` | <sup>инициализируем переменную цикла, т.е. объявляем ее и присваиваем ей начальное значение 0</sup> |
|`i++` | <sup>способ изменения переменной цикла на каждой итерации<br>в данном случае после каждой итерации значение переменной цикла будет увеличиваться на единицу</sup> |
| `i < 10` | <sup>устанавливаем ограничение на число итераций цикла<br>( значение переменной цикла будет увеличиваться до тех пор, пока оно меньше 10 )</sup> |

* В данном примере к значению переменной `res` 10 раз будет добавлено значение вычисляемого выражения  `i * 2`</sup>
* На первой итерации цикла значением переменной цикла **i** будет 0, поэтому значение переменной `res` не изменится</sup>
* После первой итерации значение переменной цикла **i** будет увеличено на единицу, и станет равно 1</sup>
* На второй итерации цикла значение выражения  `i * 2` уже будет равно 2, это значение будет добавлено к значению переменной `res`, которое станет равно 2</sup>
* После итерации значение переменной цикла **i** опять увеличится на 1 и станет равно 2</sup>
* На третьей итерации выражение  ```i * 2``` примет значение 4</sup>
* Это значение будет добавлено к значению переменной ```res```, которое станет равно `2 + 4 = 6`</sup>

И так далее...

### ![cap-30] Массив

```javascript
var res = 0
var arr = [ 2, 1, 5, 3 ]
var i
for ( i = 0;    i < arr.length;   i++ ) {
       res += arr [ i ]
}
```
<sup>У массивов, так же, как у текстовых строк, есть свойство `length`</sup>

<sup>Это свойство содержит число элементов массива ( или число символов в строке )</sup>

В качестве ограничения на число итераций цикла мы используем длину массива `arr.length`:

```javascript
i < arr.length
```

т.е. пока переменная цикла меньше длины массива, цикл будет повторяться

В результате выполнения цикла в переменной `res` будет сумма элементов массива `arr`

![warn-25] Можно изменять значение переменной цикла на каждой итерации на число, отличное от единицы

Следующий код выведет в консоль все нечетные числа от 1 до 20:

```javascript
for ( var i = 1;  i < 20;  i += 2 ) {
    console.log ( i )
}
```

_____________________________________________________________________

## ![ico25] Директива continue

Прерывает выполнение текущей итерации цикла

Например, если нужно вывести в консоль только четные числа до 10, то можно сделать так:

```javascript
for ( var i = 1;  i < 10;  i++ ) {
    if ( i % 2 === 0 ) console.log ( i )
}
```

А можно и так:

```javascript
for ( var i = 1;  i < 10;  i++ ) {
    if ( i % 2 !== 0 )  continue
    console.log ( i )
}
```

<sup>Поскольку в теле условного оператора  `if`  всего одна операция, фигурные скобки мы опустили</sup>

<sup>`%` - это операция взятия остатка от деления ( `4 % 2` будет 0, `5 % 2` будет 1 )</sup>

<sup>`x !== y`  значение или тип данных переменной **x** не совпадает со значением или типом данных переменной **y**</sup>

_________________________________________________________________________________________________

## ![ico25] Директива **break**

Прерывает выполнение цикла

Например, если нужно вывести в консоль  числа до 10, то можно сделать так:

```javascript
for ( var i = 1;  ;  i++ ) {
    if ( i > 10 ) break
    console.log ( i )
}
```

Здесь условие на переменную цикла пропущено, что привело бы к бесконечному циклу, если бы мы не поставили прерывание цикла `break` внутри его тела

________________________________________________________________________________________________________

[![link-20] MDN](https://developer.mozilla.org/ru/docs/Web/JavaScript/Guide/%D0%A6%D0%B8%D0%BA%D0%BB%D1%8B_%D0%B8_%D0%B8%D1%82%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D0%B8)

### [![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSdsKuS6kG1r5O3H62G_m32NK8a88jmFmJ5e4N2uAiDLAb31xQ/viewform)