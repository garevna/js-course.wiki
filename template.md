[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png

[cap-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png

[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

[wink-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png


# ![ico25] &lt;template>

* [DocumentFragment](#fragment)
* [content](#constent)
* [cloneNode()](#clone)

_______________________________________________________________________________________________

Элемент `<template>` предназначен для хранения шаблона разметки

![warn-25] **Он не отображается на странице**

![warn-25] **Он парсится браузером, поэтому должен содержать только валидный код разметки**

___________________________________________________________________________________________________

<a name="fragment"></a>
### ![ico25] DocumentFragment

это фрагмент документа, у которого нет родителя в дереве DOM

DocumentFragment содержит DOM-элементы ( nodes ), как и объект document

Но поскольку фрагмент документа не является частью структуры DOM, он не отображается на странице

Это шаблон разметки, который при необходимости может быть вставлен в нужное время в нужном месте

__________________________________________________________________________________________

#### ![cap-25] 1

<sup>Откроем вкладку _Elements_ инструментов разработчика и вставим в элемент `body` следующий код разметки:</sup>

```html
<body>
    <template id="sample">
        <h3>Template header</h3>
        <p>Template text</p>
    </template>
</body>
```

<sup>При этом на странице ничего не появится, а вот во вкладке  **Elements**  мы увидим следующую картинку</sup>

```html
▼ <template id="sample">
  ▼ #document-fragment
     <h3>Template header</h3>
     <p>Template text</p>
  </template>
```

_________________________________________________________________________________________________

<a name="content"></a>
### ![ico25] content

Свойство  _**`content`**_  элемента  `template`  содержит код разметки, находящийся  в контейнере `<template>...</template>`


#### ![cap-25] 2

###### Шаблон разметки

```html
<template id="svg">
    <svg width="400" height="400">
        <circle cx="200" cy="200" 
                r="100" 
                fill="transparent"
                stroke="red" 
                style="stroke-width:5">
        </circle>
    </svg>
</template>
```

<sup>Выведем в консоль свойство `content`</sup>

###### content

```javascript
const circle = document.querySelector ( "#svg" )
console.dir ( circle.content )
```

###### Результат

```console
▼ #document-fragment
    baseURI: "about:blank"
    childElementCount: 2
  ► childNodes: NodeList(5) [text, h3, text, p, text]
  ► children: HTMLCollection(2) [h3, p]
  ► firstChild: text
  ► firstElementChild: h3
    isConnected: false
  ► lastChild: text
  ► lastElementChild: p
    nextSibling: null
    nodeName: "#document-fragment"
    nodeType: 11
    nodeValue: null
  ► ownerDocument: document
    parentElement: null
    parentNode: null
    previousSibling: null
    textContent: "↵        Template header↵        Template text↵    "
  ► __proto__: DocumentFragment
```

______________________________________________________________________________________

<a name="clone"></a>
### ![ico25] Вставка в DOM

<sup>Если выполнить код:</sup>

```javascript
document.body.appendChild ( circle.content )
```

<sup>то после вставки в DOM содержимого шаблона контейнер  `<template id="svg"></template>`  будет пустым</sup>

<sup>Можно проверить это:</sup>

```javascript
console.dir ( circle.content )
```

<sup>Свойство  **`childNodes`**  будет  **_`NodeList [ ]`_** ( пустая коллекция узлов )</sup>

<sup>Свойство  **`children`**  будет  **_`HTMLCollection [ ]`_** ( пустая коллекция элементов )</sup>

###### ![warn-25] Для многоразового использования шаблона разметки нужно использовать метод `cloneNode ( true )`

```javascript
document.body.appendChild ( circle.content.cloneNode ( true ) )
```

###### ![warn-25] `true` указывает на глубокое копирование, т.е. всех подузлов дерева

_______________________________________________________________________________________

#### ![cap-25] 3

###### Шаблон разметки

```html
<template id="sample">
    <style>
        svg { border: dotted 1px; }
        circle { stroke-width:5; }
    </style>
    <svg width="400" height="400" id="svg">
        <circle cx="200" cy="200" r="100" 
                id="circle"
                fill="transparent" 
                stroke="red">
        </circle>
    </svg>
</template>
```

###### Класс

```javascript
class CanvasElement extends HTMLElement {
    constructor () {
        super()
        var shadow = this.attachShadow ( { mode: 'open' } )
        var sample = document.querySelector ( "#sample" )
        shadow.appendChild ( sample.content )
    }
}
customElements.define ( 'canvas-element', CanvasElement )
```

###### Вставка на страницу

```html
<canvas-element></canvas-element>
```

_______________________________________________________________________

#### ![cap-25] 4

<sup>Теперь давайте все сделаем на чистом JS:</sup>

```javascript
const template = document.body.appendChild (
    document.createElement ( "template" )
)

template.innerHTML = `
    <style>
        .red { color: red; }
        .div { width: 100px; height: 50px; border: solid 1px green; }
    </style>
    <div class="div"></div>
    <p class="red">Hello!</p>
`

customElements.define( 'sample-element',
  class extends HTMLElement {
    constructor() {
      super()
      const shadowRoot = this.attachShadow({ mode: 'open' })
        .appendChild( template.content.cloneNode(true) )
  }
})
```

<sup>Теперь вы можете сколько угодно раз вставить на страницу:</sup>

```javascript
document.body.appendChild (
    document.createElement ( "sample-element" )
)
```

<sup>Жутко удобно, правда ?</sup> ![wink-25]
