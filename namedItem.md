### <img src="https://garevna.github.io/a-level-js-lessons/src/icons/a-level-ico.png" width="25" /> namedItem

С помощью метода **`namedItem`** можно получить ссылку на именованный элемент из таких HTML-коллекций ( _**`HTMLCollection`**_ ), как:

    ✅ document.forms
    ✅ document.images
    ✅ document.anchors
    ✅ document.all
    ✅ document.scripts
    ✅ document.links
    ✅ document.plugins

_______________________________________

:coffee: **1**

~~~html
<html>
  <head>
    <link name="Google" 
          id="fonts" 
          href="https://fonts.googleapis.com/css?family=Roboto|&amp;display=swap" 
          rel="stylesheet">
  </head>
  <body>
    <form name="form">
      <a name="ref">Home</a>
      <img name="picture">
    </form>
    <div id="div"></div>
    <script name="script"></script>
  </body>
</html>
~~~

Попробуем получить элемент `link` по значению его атрибута **`name`**:

~~~js
document.all.namedItem ( "Google" )  // null
~~~

а теперь по значению атрибута **`id`**:

~~~js
document.all.namedItem ( "fonts" )
~~~

**Результат**

~~~console
<link name="Google" id="fonts" href="https://fonts.googleapis.com/css?family=Roboto|&amp;display=swap" rel="stylesheet">
~~~

Как видим, для элементов `link` метод **_`namedItem`_** возвращает элемент по его **`id`**, но не по его **`name`**

_________________________________________

:coffee: **2**

Посмотрим на поведение метода **_`namedItem`_** с другими элементами:

~~~js
console.log (
    document.all.namedItem ( "div" )
    document.forms.namedItem ( "form" ),
    document.anchors.namedItem ( "ref" ),
    document.images.namedItem ( "picture" ),
    document.scripts.namedItem ( "script" ),
    document.all.namedItem ( "div" )
)
~~~

Все элементы были найдены по значению их атрибута **`name`**

________________________________________________

:coffee: **3**

Для получения инфо о том, как работает метод **_`namedItem`_** с различными элементами DOM, воспользуемся функцией:

~~~javascript
function testNamedItem ( tagName ) {
    var elem = document.body.appendChild ( 
        document.createElement ( tagName )
    )
    elem.id = "testId"
    elem.name = "testName"
    console.log ( 'by id:   ', document.all.namedItem ( "testId" ) ? "+" : "&ndash;" )
    console.log ( 'by name: ', document.all.namedItem ( "testName" ) ? "+" : "&ndash;" )
    document.body.removeChild ( elem )
}
~~~

Эта функция получает в качестве аргумента валидное имя тега html, создает и вставляет на страницу этот элемент, устанавливает ему атрибуты **`name`** и **`id`**, а затем проверяет работу метода **_`namedItem`_** с этими атрибутами

С помощью этой функции легко установить, что метод **_`namedItem`_** работает по-разному для различных элементов:

| Element | id | name |
|-|-|-|
| form | + | + |
| a | + | + |
| img | + | + |
| input | + | + |
| select | + | + |
| textarea | + | + |
| script | + | &ndash; |
| link | + | &ndash; |
| div | + | &ndash; |
| ul | + | &ndash; |
| li | + | &ndash; |

<sup>Самостоятельно проверьте остальные элементы</sup>

_____________________________________________________

### <img src="https://garevna.github.io/a-level-js-lessons/src/icons/a-level-ico.png" width="25" /> HTMLCollections

Если проверить работу метода на различных HTMLCollections, то можно обнаружить, что этот метод не работает с коллекцией элементов link:

| Element | id | name |
|-|-|-|
| documenmt.forms | + | + |
| document.anchors | + | + |
| document.images | + | + |
| document.scripts | + | + |
| document.links | &ndash; | &ndash; |


