# :mortar_board: Методы работы со строками

:file_folder: `Операции со строками`

* [`+`](Strings-methods-concat)

:file_folder: `Методы строк`

[<sup>• indexOf()</sup>](Strings-methods-indexOf)<br>
[<sup>• slice()</sup>](Strings-methods-slice)<br>
[<sup>• substring()</sup>](Strings-methods-substring)<br>

______________________________________________

### substr()

Извлекает подстроку из строки

Этот метод похож на `slice()`, но второй аргумент указывает длину извлекаемой подстроки

Исходная строка не меняется

:coffee: :one:

```javascript
var str = "Веселый денек был сегодня"
console.log ( str.substr ( 8, 5 ) )
```

в консоли будет:
```
денек
```

:coffee: :two:

```javascript
var str = "Веселый денек был сегодня"
console.log ( str.substr ( 0, 7 ) )
```
> `в консоли будет: Веселый`

__________________________________________

[<sup>• toLowerCase()</sup>](Strings-methods-toLowerCase)<br>
[<sup>• toUpperCase()</sup>](Strings-methods-toUpperCase)<br>
[<sup>• split()</sup>](Strings-methods-split)<br>
[<sup>• trim()</sup>](Strings-methods-trim)<br>
[<sup>• charAt()</sup>](Strings-methods-charAt)<br>
[<sup>• charCodeAt()</sup>](Strings-methods-charCodeAt)<br>
[<sup>• repeat()</sup>](Strings-methods-repeat)<br>
[<sup>• replace()</sup>](Strings-methods-replace)<br>
[<sup>• padStart & padEnd</sup>](Strings-methods-padStart-padEnd)<br>
[<sup>• startsWith()</sup>](Strings-methods-startsWith)

:file_folder:` Дополнительно`

[<sup>• String.fromCharCode()</sup>](String-fromCharCode)<br>
[<sup>• Переменные в литералах</sup>](Strings-vars-and-literals)

***

#### [:briefcase: Тесты](https://garevna.github.io/js-quiz/#stringMethods)

***

| [:link:` MDN`](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/String "Открывайте в новой вкладке") | [:link:` String Methods`](https://www.w3schools.com/js/js_string_methods.asp "Открывайте в новой вкладке") | [:link:` String Reference`](https://www.w3schools.com/jsref/jsref_obj_string.asp "Открывайте в новой вкладке") |
|-|-|-|
