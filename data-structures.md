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

# ![ico25] Структуры данных

## ![ico25] Массивы

###### тип данных: `object`

* Массив - это упорядоченный набор переменных
* Каждая переменная называется **элементом массива**
* Элементы массива имеют порядковый номер ( **_индекс_** элемента массива )

    ![warn-25] Индексация элементов массива начинается с нуля, т.е. первый элемент массива будет иметь индекс `0`

* Массивы JavaScript заворачиваются в квадратные скобки
* Элементы массива разделяются запятыми
* Получить элемент массива можно по его **_индексу_**

_____________________________________________________________

Запись массива в JS очень проста: элементы массива перечисляются через запятую в квадратных скобках:

```
[ 15, 50, 78 ]
```

Каждый элемент массива может иметь собственный тип данных, отличный от типов других элементов массива

#### ![cap-20] 1

```javascript
var  numbers = [ 1, 5, 78 ]
```

<table><tr><td>

<sup>Значение    `numbers[0]`     будет     1</sup><br/>
<sup>Значение    `numbers[1]`     будет     5</sup><br/>
<sup>Значение    `numbers[2]`     будет     78</sup>

</td></tr></table>

________________________________________________________

#### ![cap-20] 2

```javascript
var  students = [ "Николай", "Сергей", "Иван" ]
```

<table><tr><td>

<sup>Значение    `students[0]`     будет     "Николай"</sup><br/>
<sup>Значение    `students[1]`     будет     "Сергей"</sup><br/>
<sup>Значение    `students[2]`     будет     "Иван"</sup>

</td></tr></table>

________________________________________________________

#### ![cap-20] 3

```javascript
var  person = [ "Николай", true, 25 ]
```

<table><tr><td>

<sup>Значение    `person[0]`     будет     "Николай"</sup><br/>
<sup>Значение    `person[1]`     будет     true</sup><br/>
<sup>Значение    `person[2]`     будет     25</sup>

</td></tr></table>

________________________________________________________

#### ![cap-20] 4

Следующий код объявляет массив с именем **students**, содержащий три элемента ( имена студентов ):

```javascript
var students = [ "Иван", "Татьяна", "Дмитрий" ]
```

<table><tr><td>

<sup>students[0] :  "Иван"</sup><br/>
<sup>students[1] :  "Татьяна"</sup><br/>
<sup>students[2] :  "Дмитрий"</sup>

</td></tr></table>

В результате выполнения кода:

```javascript
var hello = "Привет, " + students[1]
```
в переменной  **hello**  будет значение "*Привет, Татьяна*"

_____________________________________________________________

## ![ico25] Объекты

###### тип данных: `object`

* Объекты объявляются с помощью фигурных скобок: `{ ... }`
* У объектов есть свойства, перечисляемые внутри фигурных скобок через запятую
* Свойства объекта записываются как пары: имя свойства и значение свойства, разделенные двоеточием


#### ![cap-20] 1

```javascript
var human = {
    name: "Дмитрий",
    age: 35,
    work: true
}
```

_____________________________________________________________

При обращении к свойству объекта сначала пишется имя объекта,

затем разделитель - **точка**,

а затем уже имя свойства объекта:


#### ![cap-20] 2

```javascript
human.name
human.age
human.work
```

________________________________________________________

#### ![cap-20] 3

```javascript
var students = {
     group: "ОП",
     course: 'Основы программирования',
     names: [
          "Иванов Семен",
          "Андриенко Михаил",
          "Костенко Павел",
          "Молчанов Алексей",
          "Примаченко Егор"
     ]
}
```

Значение  `students.course`  будет "Основы программирования"

Значение `students.names` будет массив

```javascript
[
    "Иванов Семен",
    "Андриенко Михаил",
    "Костенко Павел",
    "Молчанов Алексей",
    "Примаченко Егор"
]
```

Значение `students.names[2]` будет "Костенко Павел"

________________________________________________________

#### ![cap-20] 4

```javascript
var students = {
    group: "ОП",
    course: 'Основы программирования',
    persons: [
        {
            name: "Иванов Семен",
            homeworks: [ 10, 7, 8, 5, 9, 6, 4, 8, 7 ]
        },
        {
            name: "Андриенко Михаил",
            homeworks: [ 5, 4, 7, 6, 8, 7, 7, 6, 8 ]
        },
        {
            name: "Костенко Павел",
            homeworks: [ 9, 8, 9, 10, 7, 7, 8, 6, 8 ]
        },
        {
            name: "Молчанов Алексей",
            homeworks: [ 4, 5, 4, 6, 7, 5, 6, 7, 8 ]
        },
        {
            name: "Примаченко Егор",
            homeworks: [ 3, 5, 4, 6, 5, 7, 6, 6, 7 ]
        }
    ]
}
```

Объект  `students`  имеет три свойства: `group`,  `course`  и  `persons`

Свойство  `persons`  является массивом

К нему можно обратиться так:

```javascript
students.persons
```

Получить второй элемент массива `students.persons` можно так:

```javascript
students.persons[1]
```

Каждый элемент массива `students.persons` является объектом

```javascript      
students.persons[1].name           // "Андриенко Михаил"
students.persons[1].homeworks      // [ 5, 4, 7, 6, 8, 7, 7, 6, 8 ]
students.persons[1].homeworks[0]   // 5
```

_____________________________________________________________

### [![hw-30] Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSexcuOpJS2d0KNNU1qTUlD5Exnf0FGI9Wb9d2I5YvViwuSKDA/viewform)

________________________________________________________

[![link-20] MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)