[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png

[cap]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png

[warn]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png

[wink]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png

# ![ico25] slot

Классная фича, которая позволяет динамически изменять контент элемента

![warn] Поддержка в браузерах еще не полная, **Edge** пока догоняет вечнозеленые 

<table><tr><td>

#### ![cap] 1

Пример с именованным слотом

Здесь все элементарно:

В шаблоне разметки мы вставим именованный слот:

```html
<slot name="script">Default script</slot>
```

Вставим шаблон со слотом в DOM:

```javascript
const template = document.body.appendChild (
    document.createElement ( "template" )
)

template.innerHTML = `
    <style>
        .code { color: magenta; }
        .div { border: inset 1px; padding: 10px 20px; }
    </style>
    <div class="div">
        <p class="code"><slot name="script">Default script</slot></p>
    </div>
`
```

Теперь можно динамически изменять текст внутри слота

Давайте для начала создадим кастомный элемент **`sample-element`** с этим шаблоном разметки:

```javascript
customElements.define( 'sample-element',
  class extends HTMLElement {
    constructor() {
      super()
      const shadowRoot = this.attachShadow({ mode: 'open' })
        .appendChild( template.content.cloneNode(true) )
  }
})
```

Создадим переменную **_`codeText`_**, в которой будем хранить текст для вставки:

```javascript
let codeText = `
function () {
    console.log ( "Hello!" )
}`
```

Теперь можно вставлять кастомный элемент на страницу с заданным контентом:

```javascript
document.body.appendChild (
    document.createElement ( "sample-element" )
).appendChild(
    (
        text => {
            let elem = document.createElement ( "pre" )
            elem.setAttribute ( "slot", "script" )
            elem.innerText = text
            return elem
        }
    )( codeText )
)
```

Вот и все!

___________________________________________________________

###### Полный код сниппета:

```javascript
const template = document.body.appendChild (
    document.createElement ( "template" )
)

template.innerHTML = `
    <style>
        .code { color: magenta; }
        .div { border: inset 1px; padding: 10px 20px; }
    </style>
    <div class="div">
        <p class="code"><slot name="script">Default script</slot></p>
    </div>
`

customElements.define( 'sample-element',
  class extends HTMLElement {
    constructor() {
      super();
      const shadowRoot = this.attachShadow({mode: 'open'})
        .appendChild( template.content.cloneNode(true) );
  }
})

let codeText = `
function () {
    console.log ( "Hello!" )
}`

document.body.appendChild (
    document.createElement ( "sample-element" )
).appendChild(
    (
        text => {
            let elem = document.createElement ( "pre" )
            elem.setAttribute ( "slot", "script" )
            elem.innerText = text
            return elem
        }
    )( codeText )
)
```
</td></tr></table>

_____________________________________________________________________________________________

| [![cap] 2](https://repl.it/@garevna/web-component) |
|-|