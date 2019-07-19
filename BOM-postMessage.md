# :mortar_board: Browser Object Model

## :mortar_board: window.postMessage()

<sup>:warning: Для понимания этого раздела нужно познакомиться с событийной моделью браузера</sup>
___________________________________________________

<sup>Все свойства объекта window, начинающиеся на "on", позволяют привязать функции к событиям окна</sup>

~~~js
for ( let key in window ) {
    key.indexOf("on") === 0 && console.log ( key )
}
~~~

<sup>После "on" в имени свойства следует название типа события</sup>

#### :mortar_board: onmessage

<sup>Событие **`message`** возникает при получении окном сообщения из другого открытого окна браузера</sup><br>
<sup>Если на свойство **`onmessage`** "повесить" функцию ( callback ), то эта функция будет вызвана при наступлении события **`message`**</sup>

~~~js
window.onmessage = function ( event ) {
    console.log ( event )
}
~~~

<sup>Предположим, текущее окно получило сообщение "_Hello, I'm listening to you_"<br>
Теперь будет вызван обработчик события и в консоли мы увидим примерно следующее:</sup>

~~~console
▼ MessageEvent {isTrusted: true, data: "Hello, I'm listening to you", origin: "null", lastEventId: "", source: Window, …}
    bubbles: false
    cancelBubble: false
    cancelable: false
    composed: false
  ► currentTarget: Window {postMessage: ƒ, blur: ƒ, focus: ƒ, close: ƒ, parent: Window, …}
    data: "Hello, I'm listening to you"
    defaultPrevented: false
    eventPhase: 0
    isTrusted: true
    lastEventId: ""
    origin: "null"
  ► path: [Window]
  ► ports: []
    returnValue: true
  ► source: Window {postMessage: ƒ, blur: ƒ, focus: ƒ, close: ƒ, parent: Window, …}
  ► srcElement: Window {postMessage: ƒ, blur: ƒ, focus: ƒ, close: ƒ, parent: Window, …}
  ► target: Window {postMessage: ƒ, blur: ƒ, focus: ƒ, close: ƒ, parent: Window, …}
    timeStamp: 5.620000010821968
    type: "message"
    userActivation: null
  ► __proto__: MessageEvent
~~~

<sup>Как мы видим, переданный обработчику объект события несет в себе много полезной информации<br>
В частности, мы можем узнать, из какого окна пришло сообщение ( свойство **_`source`_** объекта **`event`** )<br>
Текст сообщения мы получим в свойстве **_`data`_** объекта **`event`**<br>
В свойстве **_`target`_** объекта **`event`** будет ссылка на окно ( вкладку ), которое получило сообщение</sup>

<sup>Пришло время разобраться, как отправить сообщение из одной открытой вкладки бразера в другую</sup>
_____________________________________

**postMessage()** - метод, позволяющий послать сообщение из одного открытого окна в другое открытое окно браузера

:coffee: **Пример**

<sup>Откройте пустую вкладку ( в адресной строке браузера наберите **`about:blank`** )</sup><br>
<sup>Установим значение "parentWin" для свойства **`name`** активного окна ( вкладки )</sup><br>
<sup>Для этого в консоли активного окна ( вкладки ) выполним код:</sup>

~~~js
window.name = "parentWin"
~~~

<sup>Теперь установливаем обработчика события **`message`** активной вкладки ( анонимную функцию связываем со свойством **`onmessage`** объекта `window` ):</sup>

~~~js
window.onmessage = function ( event ) {
    this.document.write ( `<h3>${this.name}</h3><p>Message received</p><b><em>${event.data}</em></b>` )
}
~~~

<sup>:warning: Обработчик события должен всегда получать объект события <br>
( для этого нужно устанавливать формальный параметр обработчика )<br>
В нашем примере формальный параметр имеет идентификатор **event**, и внутри анонимной функции-обработчика в этой переменной будет ссылка на объект события, которое привело к вызову этой функции</sup>

<sup>Теперь откроем новое ( "дочернее" ) окно ( вкладку ):</sup>

~~~js
var childWin = window.open( "about:blank", "childWin" )
~~~

<sup>Как видите, ссылку на новую открытую вкладку мы поместили в переменную **childWin**<br>
Установим обработчика события **`onmessage`** новой вкладки:</sup>

~~~js
childWin.onmessage = function ( event ) {
    childWin.document.write ( `<h3>${this.name}</h3><p>I've received the message from ${event.source.name}</p><b><em>${event.data}</em></b>` )
    event.source.postMessage( "Wecome any time, my dear!", "*" )
}
~~~

<sup>При получении сообщения вкладка выведет его на страницу, указав при этом свое имя ( this.name ) имя окна, отправившего сообщение ( event.source.name )<br>
Кроме того, вкладка отправит сообщение в ответ с текстом "Wecome any time, my dear!"</sup>

<sup>Нам осталось только отправить сообщение новой открытой нами вкладке:</sup>

~~~js
childWin.postMessage( "Hello, I'm listening to you", "*" )
~~~

____________________________________________

**Полный код примера**

~~~js
window.name = "parentWin"

window.onmessage = function ( event ) {
    this.document.write ( `<h3>${this.name}</h3><p>Message received</p><b><em>${event.data}</em></b>` )
}

let childWin = window.open( "about:blank", "childWin" )

childWin.onmessage = function ( event ) {
    childWin.document.write ( `<h3>${this.name}</h3><p>I've received the message from ${event.source.name}</p><b><em>${event.data}</em></b>` )
    event.source.postMessage( "Wecome any time, my dear!", "*" )
}

childWin.postMessage( "Hello, I'm listening to you", "*" )
~~~
________________________________________________