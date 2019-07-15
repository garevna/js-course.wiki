# :mortar_board: Объект `document`

воспользуемся рекурсивной функцией **showProto**:

~~~js
function showProto ( elem ) {
    var proto = elem.__proto__
    if ( !proto ) return
    console.info ( proto.constructor.name )
    showProto ( proto )
}
~~~

для получения цепочки прототипов объекта **`document`**

~~~js
showProto ( document )
~~~

Результат:

<sup>• **HTMLDocument**</sup><br>
<sup>• **Document**</sup><br>
<sup>• **Node**</sup><br>
<sup>• **EventTarget**</sup><br>
<sup>• **Object**</sup>

Объект **`document`** включает две структурные части:

<sup>• **document.head**</sup><br>
<sup>• **document.body**</sup>

Если применить функцию **_showProto_** к **`document.head`**:

~~~js
showProto ( document.head )
~~~

то мы получим такую цепочку протипов:

<sup>• **HTMLHeadElement**</sup><br>
<sup>• **HTMLElement**</sup><br>
<sup>• **Element**</sup><br>
<sup>• **Node**</sup><br>
<sup>• **EventTarget**</sup><br>
<sup>• **Object**</sup>

Применим функцию **_showProto_** к **`document.body`**:

~~~js
showProto ( document.body )
~~~

цепочка протипов будет такой:

<sup>• **HTMLBodyElement**</sup><br>
<sup>• **HTMLElement**</sup><br>
<sup>• **Element**</sup><br>
<sup>• **Node**</sup><br>
<sup>• **EventTarget**</sup><br>
<sup>• **Object**</sup>


| <sup>document</sup> | <sup>document.head</sup> | <sup>document.body</sup> |
|:-:|:-:|:-:|
|  | <sup>HTMLHeadElement</sup> | <sup>HTMLBodyElement</sup> |  |
| <sup>HTMLDocument</sup> | <sup>HTMLElement</sup> | <sup>HTMLElement</sup> |
| <sup>Document</sup> | <sup>Element</sup> | <sup>Element</sup> |
| <sup>Node</sup> | <sup>Node</sup> | <sup>Node</sup> |
| <sup>EventTarget</sup> | <sup>EventTarget</sup> | <sup>EventTarget</sup> |
| <sup>Object</sup> | <sup>Object</sup> | <sup>Object</sup> |

<sup>:warning: Все цепочки прототипов заканчиваются **Object**</sup>

<sup>:warning: Все html-элементы наследуют от класса **HTMLElement**</sup>

_____________________________________________________

## :mortar_board:  Свойства объекта **`document`**:

| <sup>Свойство</sup> | <sup>Содержание</sup> |
|-|-|
| <sup>✅ document.head</sup>          | <sup>HTMLHeadElement</sup> |
| <sup>✅ document.body</sup>          | <sup>HTMLBodyElement</sup> |
| <sup>✅ document.doctype</sup>       | <sup>строка</sup> |
| <sup>✅ document.URL</sup>           | <sup>строка</sup> |
| <sup>✅ document.location</sup>      | <sup>объект</sup> |
| <sup>✅ document.images</sup>        | <sup>HTMLCollection</sup> |
| <sup>✅ document.forms</sup>         | <sup>HTMLCollection</sup> |
| <sup>✅ document.links</sup>         | <sup>HTMLCollection</sup> |
| <sup>✅ document.scripts</sup>       | <sup>HTMLCollection</sup> |
| <sup>✅ document.styleSheets</sup>   | <sup>StyleSheetList</sup> |
| <sup>✅ document.cookie</sup>        | <sup>строка</sup> |
| <sup>✅ document.cookie</sup>        | <sup>строка</sup> |
| <sup>✅ document.lastModified</sup>  | <sup>строка ( '09/30/2018 11:00:15' )</sup> |
| ... | |


:coffee: **document.scripts**

~~~js
for ( var script of document.scripts )
     console.log ( script.innerText )
~~~

:coffee: **document.styleSheets**

~~~js
for ( var sheet of document.styleSheets ) {
     for ( var rule of sheet.cssRules ) {
          console.warn ( rule.selectorText )
          console.info ( rule.cssText )
     }
}
~~~

Выполним код в консоли:

~~~js
for ( var prop in document ) 
    prop.indexOf ( "on" ) === 0 ? 
       console.info ( prop.slice(2) ) : ""
~~~

Мы получим длинный перечень событий объекта **`document`**

<sup>:warning: Все свойства, имена которых начинаются на **on**, могут содержать ссылку на обработчика события, тип которого определяется тем, что следует за **on** в имени свойства</sup>

<sup>по умолчанию эти значениями этих свойств будет **`null`**</sup>

:coffee: **1**

<sup>например, присвойте свойству onmouseover объекта document ссылку на функцию:</sup>

~~~js
document.onmouseover = function ( event ) {
    console.info ( `${event.clientX} : ${event.clientY}` )
} 
~~~

_________________________________________________

## :mortar_board:  Методы объекта `document`

##### ✅ document.createElement

Создает элемент DOM и возвращает ссылку на него

<sup>Аргументом метода является строка, содержащая имя тега html-элемента ( регистр не имеет значения )</sup>

<sup>Если переданная строка не соответствует никакому тегу в спецификации языка html, то созданный элемент будет иметь класс **`HTMLUnknownElement`**</sup>

:coffee: **2**

~~~js
var style = document.createElement ( 'style' )
style.appendChild (
    document.createTextNode (
        `section { border: inset 1px; }`
    )
)
console.log ( style )
~~~

##### ✅ document.createTextNode

:coffee: **3**

~~~js
style.appendChild ( 
    document.createTextNode (
        `div { color: blue; }`
    ) 
)
~~~

____________________________________________________________

Для поиска элементов на странице у объекта **`document`** есть несколько методов:

##### ✅ document.getElementById

<sup>ищет элемент по его атрибуту **id**</sup>

##### ✅ document.getElementsByTagName
##### ✅ document.getElementsByClassName
##### ✅ document.getElementsByName

<sup>Возвращают коллецию html-элементов ( итерабельный объект класса **`HTMLCollection`** ) либо по имени тега, либо по имени класса, либо по значению атрибута **name**</sup>

:coffee: **4**

<sup>Разметка</sup>

~~~html
<body>
   <main name="main">
      <section>
         <div class="content"></div>
         <figure class="content"></figure>
      </section>
   </main>
</body>
~~~

<sup>JS</sup>

~~~js
document
    .getElementsByName("main")[0]
        .getElementsByTagName("section")[0]
            .getElementsByClassName("content")
~~~

<sup>Результат:</sup>

~~~console
▼ HTMLCollection(2) [div.content, figure.content]
  ► 0: div.content
  ► 1: figure.content
    length: 2
  ► __proto__: HTMLCollection
~~~

_____________________________________________________

##### ✅ document.querySelector

<sup>Возвращает первый найденный элемент по указанному селектору</sup>

:coffee: **5**

~~~html
<body>
    <h3 id="demo">demo</h3>
    <section>
        <div title="figure">figure</div>
        <figure class="promoClass">promoClass</figure>
    </section>
    <input type="number">
    <input type="color">
</body>
~~~

~~~js
document.querySelector ( "section" )
document.querySelector ( "#demo" )
document.querySelector ( ".promoClass" )
document.querySelector ( "[type='number']" )
document.querySelector ( "[title]" )
~~~

##### ✅ document.querySelectorAll

<code>Возвращает итерабельный объект класса **`NodeList`**, содержащий все элементы, соответствующие указанному селектору</code>
_______________________________________________________________

### [:briefcase: Упражнения](https://docs.google.com/forms/d/e/1FAIpQLSfOAAnZrszP3EiO3zgYzfkqBpH68ggE9mFzsDyK40_WUjB89A/viewform)

________________________________________________________________________________

[:link: MDN](https://developer.mozilla.org/en-US/docs/Web/API/Document)
