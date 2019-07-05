# :mortar_board: Методы работы со строками

:file_folder: `Операции со строками`

* [`+`](Strings-methods-concat)

:file_folder: `Методы строк`

[<sup>• indexOf()</sup>](Strings-methods-indexOf)<br>
[<sup>• slice()</sup>](Strings-methods-slice)<br>
[<sup>• substring()</sup>](Strings-methods-substring)<br>
[<sup>• substr()</sup>](Strings-methods-substr)<br>
[<sup>• toLowerCase()</sup>](Strings-methods-toLowerCase)<br>
[<sup>• toUpperCase()</sup>`](Strings-methods-toUpperCase)<br>
[<sup>• split()</sup>](Strings-methods-split)<br>
[<sup>• trim()</sup>](Strings-methods-trim)<br>
[<sup>• charAt()</sup>](Strings-methods-charAt)<br>
[<sup>• charCodeAt()</sup>](Strings-methods-charCodeAt)<br>
[<sup>• repeat()</sup>](Strings-methods-repeat)<br>
[<sup>• replace()</sup>](Strings-methods-replace)<br>
[<sup>• padStart & padEnd</sup>](Strings-methods-padStart-padEnd)

____________________________________________

## :mortar_board: startsWith

###### ES6 ( 2015 )

Метод `startsWith()` получает в качестве аргумента подстроку

Если тестируемая строка начинается с подстроки, переданной аргументом, то возвращает `true`

### :coffee: :one:

~~~js
"Google".startsWith( "Goo" )         //  true
"Google".startsWith( "Gh" )          //  false
~~~

### :coffee: :two:

~~~js
var cities = [ "Неаполь", "Вашингтон", "Ницца", "Женева", "Париж" ]

for ( var city of cities ) {
    console.log ( city.startsWith( "Н" ) ? city : "-" )
}
~~~

###### Результат в консоли:

~~~console
Неаполь
-
Ницца
-
-
~~~

_____________________________________________________________

:file_folder:` Дополнительно`

[<sup>• String.fromCharCode()</sup>](String-fromCharCode)<br>
[<sup>• Переменные в литералах</sup>](Strings-vars-and-literals)

_________________________________________________________________

#### [:briefcase: Тесты](https://garevna.github.io/js-quiz/#stringMethods)

__________________________________________________________________

| [:link:` MDN`](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/String "Открывайте в новой вкладке") | [:link:` String Methods`](https://www.w3schools.com/js/js_string_methods.asp "Открывайте в новой вкладке") | [:link:` String Reference`](https://www.w3schools.com/jsref/jsref_obj_string.asp "Открывайте в новой вкладке") |
|-|-|-|