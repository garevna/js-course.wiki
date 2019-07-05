# :mortar_board: Методы работы со строками

:file_folder: `Операции со строками`

* [`+`](Strings-methods-concat)

:file_folder: `Методы строк`

[<sup>• indexOf()</sup>](Strings-methods-indexOf)<br>
[<sup>• slice()</sup>](Strings-methods-slice)<br>
[<sup>• substring()</sup>](Strings-methods-substring)<br>
[<sup>• substr()</sup>](Strings-methods-substr)<br>
[<sup>• toLowerCase()</sup>](Strings-methods-toLowerCase)<br>
[<sup>• toUpperCase()</sup>](Strings-methods-toUpperCase)<br>
[<sup>• split()</sup>](Strings-methods-split)<br>
[<sup>• trim()</sup>](Strings-methods-trim)<br>
[<sup>• charAt()</sup>](Strings-methods-charAt)<br>
[<sup>• charCodeAt()</sup>](Strings-methods-charCodeAt)<br>
[<sup>• repeat()</sup>](Strings-methods-repeat)<br>
[<sup>• replace()</sup>](Strings-methods-replace)<br>

______________________________________________________________________

## :mortar_board: padStart & padEnd

###### ES8 ( 2017 )

Методы `padStart ()` и `padEnd ()` дополняют строку другой строкой до тех пор, пока результирующая строка не достигнет указанной длины

Дополняющая строка будет повторяться необходимое число раз

Первый аргумент - результирующая длина строки

Второй аргумент - строка-заполнитель

Если второй аргумент опущен, то заполнение происходит символом пробела

`padStart` дополняет строку слева

`padEnd`  дополняет строку справа

### :coffee: :one:

```javascript
"Google".padStart(5)               //  "Google"
"Google".padStart(10)              //  "    Google"
"Google".padStart(10).padEnd(15)   //  "    Google     "
"Google".padStart( 10, "789" )
        .padEnd( 15, "45" )        //  "7897Google45454"
```

### :coffee: :two:

```javascript
var cities = [ "Неаполь", "Вашингтон", "Женева" ]

for ( var city of cities ) {
    console.log (
        `Город: ${ city.padEnd (16) } ( ${ cities.indexOf ( city ) } )`
    )
}
```
###### Результат в консоли:
```
Город: Неаполь          ( 0 )
Город: Вашингтон        ( 1 )
Город: Женева           ( 2 )
```

______________________________________________________

[<sup>• startsWith()</sup>](Strings-methods-startsWith)
_____________________________________________________

:file_folder:` Дополнительно`

[<sup>• String.fromCharCode()</sup>](String-fromCharCode)<br>
[<sup>• Переменные в литералах</sup>](Strings-vars-and-literals)

______________________________________________________

#### [:briefcase: Тесты](https://garevna.github.io/js-quiz/#stringMethods)

____________________________________________________________

| [:link:` MDN`](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/String "Открывайте в новой вкладке") | [:link:` String Methods`](https://www.w3schools.com/js/js_string_methods.asp "Открывайте в новой вкладке") | [:link:` String Reference`](https://www.w3schools.com/jsref/jsref_obj_string.asp "Открывайте в новой вкладке") |
|-|-|-|