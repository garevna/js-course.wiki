# AJAX

_____________________________________________________

## CORS

<sup>По соображениям безопасности браузеры ограничивают кросс-доменные запросы, инициированные из скриптов</sup><br>
<sup>XMLHttpRequest и Fetch API следуют политике одинакового происхождения</sup><br>
<sup>Это означает, что веб-приложение, использующее эти API, может запрашивать только ресурсы из того же источника, из которого было загружено приложение ( если только ответ от другого источника не содержит правильные заголовки CORS )</sup><br>

**_Cross-Origin Resource Sharing_** ( **CORS** ) - это механизм, который использует дополнительные заголовки HTTP, чтобы сообщить браузеру, что веб-приложение, работающее в одном домене, имеет разрешение на доступ к выбранным ресурсам другого домена

______________

## :mortar_board: Fetch API

<sup>Fetch API является продвинутой альтернативой XMLHttpRequest</sup>

Fetch API предоставляет глобальный метод **`fetch()`** для асинхронного доступа к ресурсам в сети

:pushpin: Метод **`fetch`** возвращает **_промис_** 

:pushpin: Обязательный первый аргумент метода **`fetch`** - это URI ресурса

~~~js
fetch ( "message.txt" )
    .then ( response => {
        ...
    })
~~~

<sup>При возникновении ошибок HTTP ( 404, 500 и т.д. ) возвращаемый методом fetch() промис разрешится нормально </sup><br>
<sup>( В таком случае он вернет значение `false` опции статуса **`ok`** )</sup><br>
<sup>:warning: Он завершится с ошибкой только при сбое сети</sup><br>

Когда промис завершится, он вернет объект **`Response`**

_____________________________________________________________

## :mortar_board: Request

Конструктор

С его помощью можно создать объект запроса

Свойство **`prototype`** конструктора **`Request`**:

| Свойства | Методы |
|-|-|
| `bodyUsed` | `arrayBuffer()` |
| `cache` | `blob()` |
| [**`credentials`**](#information_source-credentials) | `clone()` |
| `destination` | `formData()` |
| [**`headers`**](#information_source-headers) | `json()` |
| `integrity` | `text()` |
| `isHistoryNavigation` |  |
| `keepalive` |  |
| [**`method`**](#information_source-method) |  |
| [**`mode`**](#information_source-mode) |  |
| `redirect` |  |
| `referrer` |  |
| `referrerPolicy` |  |
| `signal` |  |
| [**`url`**](#url) |  |

:coffee: **1**

Создадим с помощью конструктора **`Request`** простой объект запроса:

~~~js
let request = new Request ( "https://api.github.com/users" )
~~~

и выведем его в консоль:

~~~console
▼ Request {method: "GET", url: "https://api.github.com/users", headers: Headers, destination: "", referrer: "about:client", …}
    bodyUsed: false
    cache: "default"
    credentials: "same-origin"
    destination: ""
  ► headers: Headers {}
    integrity: ""
    isHistoryNavigation: false
    keepalive: false
    method: "GET"
    mode: "cors"
    redirect: "follow"
    referrer: "about:client"
    referrerPolicy: ""
  ► signal: AbortSignal {aborted: false, onabort: null}
    url: "https://api.github.com/users"
  ► __proto__: Request
~~~

Мы видим дефолтные значения опций запроса, которые мы не устанавливали

Давайте установим некоторые опции:

~~~js
let request = new Request ( "https://api.github.com/users", {
    credentials: "include",
    mode: "same-origin",
    headers: new Headers ({
        "Content-Type" : "application/json"
    })
} )

request.headers.get ( "Content-Type" )
~~~

Посмотрим в консоли, что у нас получилось:

~~~console
▼ Request {method: "GET", url: "https://api.github.com/users", headers: Headers, destination: "", referrer: "about:client", …}
    bodyUsed: false
    cache: "default"
    credentials: "include"
    destination: ""
  ► headers: Headers {}
    integrity: ""
    isHistoryNavigation: false
    keepalive: false
    method: "GET"
    mode: "same-origin"
    redirect: "follow"
    referrer: "about:client"
    referrerPolicy: ""
  ► signal: AbortSignal {aborted: false, onabort: null}
    url: "https://api.github.com/users"
  ► __proto__: Request
~~~

Обратите внимание, что в консоли мы видим как бы "пустой" объект заголовков:

~~~console
► headers: Headers {}
~~~

Однако это объект, данные которого "спрятаны" в приватных свойствах, и для доступа к ним у этого объекта есть ряд интефейсных методов:

~~~console
▼ Headers {}
  ▼ __proto__: Headers
      ► append: ƒ append()
      ► delete: ƒ delete()
      ► entries: ƒ entries()
      ► forEach: ƒ forEach()
      ► get: ƒ ()
      ► has: ƒ has()
      ► keys: ƒ keys()
      ► set: ƒ ()
      ► values: ƒ values()
      ► constructor: ƒ Headers()
      ► Symbol(Symbol.iterator): ƒ entries()
        Symbol(Symbol.toStringTag): "Headers"
      ► __proto__: Object
~~~

Воспользуемся методом get() для получения значения заголовка _Content-Type_:

~~~js
request.headers.get ( "Content-Type" ) // "application/json"
~~~

Для создания заголовков запроса мы воспользовались конструктором **Headers**, хотя точно такой же результат мы получим в результате:

~~~js
let request = new Request ( "https://api.github.com/users", {
    credentials: "include",
    mode: "same-origin",
    headers: {
        "Content-Type" : "application/json"
    }
} )
~~~

Давайте разберемся, что означают некоторые опции объекта запроса

_______________________________________________

### :information_source: Опция method

**Метод доступа к ресурсу** идентифицирует операцию с ресурсом

<sup>Ресурс - это любые данные на стороне сервера, имеющие **URI** ( идентификатор ресурса )</sup><br/>
<sup>**URI** ( _Uniform Resource Identifier_ )</sup><br/>
<sup>Ресурсом может быть файл, база данных, запись в базе данных и т.д.</sup>

| `GET` | `POST` | `PUT` | `DELETE` | `HEAD` |
|-|-|-|-|-|

* `GET` - получить данные
* `POST` - Создание нового ресурса
* `PUT` - Обновление существующего ресурса
* `DELETE` - удаление ресурса
* `HEAD` - получение информации о ресурсе

~~~javascript
var request = new Request( 
    'https://httpbin.org/post', 
    {
        method: 'GET'
    }
)
~~~

_______________________________________________

### :information_source: Опция mode

Режим запроса
___________________________________________________________

| [:arrow_heading_up:](#mortar_board-request) | [`cors`](#cors) | [`no-cors`](#no-cors) | `same-origin` | `navigate` |
|-|-|-|-|-|

___________________________________________________________

#### same-origin

Запросы из других источников будут приводить к генерации исключения

:coffee: **2**

Например, такой запрос из консоли пустой страницы ( _about:blank_ )

~~~js
var request = new Request( 
    'https://avatars2.githubusercontent.com/u/46?v=4',
    {
        mode: 'same-origin'
    }
)
fetch ( request )
    .then ( response => console.log ( response ) )
~~~

приведет к генерации следующего исключения:

~~~console
Fetch API cannot load https://avatars2.githubusercontent.com/u/46?v=4
Request mode is "same-origin" 
but the URL's origin is not same as the request origin null
~~~

Режим запроса **same-origin** ( одного происхождения ), 
а домен, которого сделан запрос ( null ) не совпадает с доменом, на который был отправлен запрос

в результате чего промис завершится неудачей:

~~~console
Promise {<rejected>: TypeError: Failed to fetch
~~~

__________________________________________________

#### no-cors

В таком режиме при кросс-доменном запросе исключение не будет сгенерировано, но ответ будет пустым

:coffee: **3**

~~~js
var request = new Request( 
    'https://avatars2.githubusercontent.com/u/46?v=4',
    {
        mode: 'no-cors'
    }
)

fetch ( request )
    .then ( response => response.blob()
        .then ( response => console.log ( response ) )
    )
~~~

На такой запрос ответ будет: `Blob(0) { size: 0, type: "" }`

Если тот же запрос сделать без `mode: 'no-cors'`

то ответ будет: `Blob(35635) { size: 35635, type: "image/jpeg" }`

_______________________________________________________

#### cors

Разрешает кросс-доменные запросы ( :warning: если домен, куда направляется запрос, поддерживает CORS )

:coffee: **4**

Например, запрос:

~~~javascript
var request = new Request( 
    'http://bm.img.com.ua/img/prikol/images/large/0/0/307600.jpg',
    {
        mode: 'cors'
    }
)
fetch ( request )
    .then ( response => {
        console.log ( response )
    })
~~~

:no_entry: приведет к генерации исключения:

~~~console
Failed to load http://bm.img.com.ua/img/prikol/images/large/0/0/307600.jpg: 
No 'Access-Control-Allow-Origin' header is present on the requested resource
Origin 'null' is therefore not allowed access
If an opaque response serves your needs, 
set the request's mode to 'no-cors' to fetch the resource with CORS disabled
~~~

:no_entry: и соответствующему "провалу" запроса:

~~~console
Uncaught (in promise) TypeError: Failed to fetch
~~~

Это происходит потому, что в режиме **`cors`** требуется, чтобы сервер запрошенного ресурса вернул заголовок **`Access-Control-Allow-Origin`** со значением, совпадающим со значением **`Origin`** запроса ( а заголовок **`Origin`** нельзя подделать, он устанавливается браузером при отправке запроса на сервер )

Если сервер запрошенного ресурса вернет заголовок **`Access-Control-Allow-Origin`** со значением **`*`**, то запрос будет выполнен нормально

:coffee: **5**

~~~js
var request = new Request( 
    'https://httpbin.org/get',
    {
        mode: 'cors'
    }
)
fetch ( request )
    .then ( response => response.text()
        .then ( response => console.log ( response ) )
    )
~~~

~~~console
{
  "args": {}, 
  "headers": {
    "Accept": "*/*", 
    "Accept-Encoding": "gzip, deflate, br", 
    "Accept-Language": "en-US,en;q=0.9,ru;q=0.8", 
    "Connection": "close", 
    "Host": "httpbin.org", 
    "Origin": "null", 
    "Save-Data": "on", 
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/69.0.3497.100 Safari/537.36"
  }, 
  "origin": "185.38.217.69", 
  "url": "https://httpbin.org/get"
}
~~~

______________________________________

Когда объект запроса создается с помощью конструктора **`Request`**, значение свойства `mode` для этого запроса устанавливается в _`cors`_

~~~javascript
var request = new Request (
   'http://bm.img.com.ua/img/prikol/images/large/0/0/307600.jpg'
)
console.log ( request.mode ) // cors
~~~

В противном случае в качестве режима обычно используется **`no-cors`**

например, когда запрос инициируется из разметки, и атрибут `crossorigin` отсутствует 

<sup>( для элементов `<link>`, `<script>`, `<img>`, `<audio>`, `<video>`, `<object>`, `<embed>` или `<iframe>` запрос выполняется в режиме **`no-cors`** )</sup>

Ответ ( Response ) имеет свойство **`type`**, которое может иметь значения _`basic`_, _`cors`_ или _`opaque`_

Если запрос выполняется в пределах одного домена, то свойство **`type`** ответа будет _`basic`_ ( запрос без ограничений )

В случае кросс-доменного запроса все зависит от ответа

Если ответ содержит CORS заголовки, то свойство **`type`** ответа будет _`cors`_

Такой ответ ограничивает доступ к заголовкам - доступны будут только заголовки **_Cache-Control_**, **_Content-Language_**, **_Content-Type_**, **_Expires_**, **_Last-Modified_**, и **_Pragma_**

Если значением опции **`mode`** запроса было _`cors`_, но удаленный ресурс не вернул CORS-заголовки, то свойство **`type`** ответа будет _`opaque`_

____________________________________________________

### :information_source: credentials

Инфо для браузера, должны ли файлы cookie отправляться с запросом
| | |
|-|-|
|  **`credentials`**  | <sup>**omit** - Никогда не использовать куки<br>**same-origin** - Значение по умолчанию<br>Учетные данные пользователя ( файлы cookie, данные http-аутентификации и т.д. ) отправляются с запросом только в том случае, если домен вызывающего скрипта и запрашиваемого ресурса совпадают<br>**include** - Учетные данные пользователя ( файлы cookie, данные http-аутентификации и т.д. ) отправляются в любом случае, даже в случае кросс-доменного запроса</sup> |
| **`integrity`** | <sup>дайджест ( цифровая подпись ) ресурса<br>( Подробнее: SHA )</sup> |
| **`cache`** | <sup>режим кэширования<br>default / reload / no-cache</sup> |


~~~js
fetch( 'https://httpbin.org/post', {
    credentials: 'include'  
})
~~~

_____________________________________________________

## :mortar_board: Response

| Свойства | объекта Response |
|-|-|
| **`type`** | <sup>строка, информирующая о том, откуда пришел ресурс<br>**basic** - запрос с того же домена<br>**cors** - данные получены с другого домена с использованием CORS-заголовков<br>**opaque** - непрозрачный ответ на запрос другого происхождения, который не возвращает заголовки CORS<br>не позволяет прочитать возвращенные данные или просмотреть статус запроса ( нет возможности проверить успешность запроса )</sup> |
| **`url`** | <sup>URL адрес ответа сервера</sup> |
| **`status`** | <sup>код статуса ответа сервера</sup> |
| **`statusText`** | <sup>текст статуса ответа сервера</sup> |
| **`ok`** | <sup>логическое выражение; принимает значение `true`, если получение данных произошло без ошибок ( status от 200 до 299 )</sup> |
| **`bodyUsed`** | <sup>логическое выражение; принимает значение `true`, если `body` загружено</sup> |

_____________________________________

### :information_source: body

Это объект _ReadableStream_, доступ к которому обеспечивают такие методы объекта **_`Response`_**, как  
**`arrayBuffer()`**,  **`blob()`**,  **`formData()`**,  **`json()`**  или   **`text()`**

Эти методы возвращают ответ сервера в заданном формате

| <sup>Методы</sup> | <sup>возвращают **_промис_**, результатом которого будет</sup> |
|-|-|
| **`arrayBuffer()`** | <sup>ArrayBuffer ( строка из нулей и единиц )</sup> |
| **`blob()`** | <sup>объект Blob ( данные в двоичном формате )</sup> |
| **`clone()`** | <sup>копию объекта Response</sup> |
| **`formData()`** | <sup>данные FormData</sup> |
| **`json()`** | <sup>данные в JSON-формате</sup> |
| **`text()`** | <sup>данные в текстовом формате</sup> |

________________________________________

#### :information_source: json()

:coffee: **1**

<sup>Воспользуемся [**сервисом**](https://api.2ip.ua) для получения полной информации о пользователе ( в данном случае - о самом себе )</sup><br>
<sup>Для получения такой инфо методу  **`fetch`**  нужно передать в качестве аргумента строку</sup>

`https://api.2ip.ua/geo.json?ip=`

<sup>Метод  **`fetch`**  вернет промис, поэтому "повесим" обработчика успешного завершения  **`then`**</sup><br>
<sup>Как мы знаем, метод  **`then`**  принимает один аргумент - функцию, которая будет вызвана в случае успешного завершения асинхронной операции:</sup>

~~~js
fetch ( 'https://api.2ip.ua/geo.json?ip=' )
    .then ( response => {
        ...
    })
~~~

<sup>Эта функция получит в качестве аргумента ответ сервера  **_response_** ( так мы назвали эту переменную )</sup><br>
<sup>Нам не нужен весь объект  **_response_**, который вернет нам метод  **`fetch`**</sup><br>
<sup>Нам нужен результат ( данные ) в формате  _json_</sup><br>
<sup>Используем метод   **`json()`** объекта  **`Response`**</sup><br>
<sup>Мы знаем, что этот метод также вернет промис, т.е. нам нужно еще одного обработчика **`then`**:</sup>

~~~js
fetch ( 'https://api.2ip.ua/geo.json?ip=' )
    .then ( response => {
        response.json().then ( response => 
            ...
        )
    })
~~~

<sup>Осталось добавить код, который будет выполнен при успешном завершении второго промиса</sup>

<sup>Функция, которую мы передали в качестве аргумента второму **`then`**, получит на входе объект данных, являющийся результатом парсинга json-строки</sup>

__________________________________________________

:coffee: **2**

:warning: В этом примере нужно вместо **`...`** подставить имя своего _toilet_

Сначала мы получим данные юзера гитхаба, а потом запишем эти данные в свой _toilet_

```javascript
document.cookie = "name=garevna;token=qw4654Rzsxc-*/w5"
fetch ( 'https://api.github.com/users?since=135' )
   .then ( response => response.json()
      .then ( response => {
          fetch ( 
              'http://ptsv2.com/t/.../post',
              {
                 method: 'POST',
                 credentials: 'include',
                 headers: new Headers({
                   'Content-Type': 'application/json'
                 }),
                 body: JSON.stringify ( response[5] )
              }
    	  )
          .then ( response => console.log ( response ) )
      })
   )
```
### :information_source: blob()

Давайте посмотрим, что такое объект Blob

Создадим элемент img на странице:
```javascript
var picture = document.createElement ( 'img' )
document.body.appendChild ( picture )
```
Теперь загрузим с помощью fetch изображение из сети ( например, аватар пользователя github ) и итерпретируем ответ сервера как объект Blob:

```javascript
fetch ( 'https://avatars2.githubusercontent.com/u/46?v=4' )
    .then ( response => {
        response.blob().then ( response => {
    	    urlObject = URL.createObjectURL( response)
    	    picture.src = urlObject
        })
    })
```
Если вывести полученный объект в консоль, то мы увидим:
```
► Blob(35635) { size: 35635, type: "image/jpeg" }
```
Изображение получено нами в виде объекта **`Blob`**, и теперь оно является локальным объектом, который нам нужно отобразить на странице в нашем элементе  **_img_**

Поскольку на странице могут отображаться только объекты ( ресурсы ), размещенные в сети и имеющие URL, основная задача - создать такой URL для объекта, уже находящегося в нашем распоряжении и являющимся локальным объектом текущей страницы

Для этого существует метод [**URL.createObjectURL**](createObjectURL)

______________________________________________________

### :information_source: arrayBuffer()

Этот формат ответа сервера представляет собой строку из нулей и единиц

Объект **ArrayBuffer** не фрагментирует данные, не выделяет отдельные байты или другие кластеры

Для этого у объекта  ArrayBuffer  есть конструкторы:

✅ Int8Array

Для представления данных в виде последовательности байт

✅ Uint8Array

Для представления данных в виде последовательности шестнадцатибитных значений ( чисел )

Результатом работы конструкторов будет итерабельный объект

~~~js
fetch ( 'https://avatars2.githubusercontent.com/u/46?v=4' )
    .then ( response => {
        response.arrayBuffer().then ( response => {
            console.log ( response )
            console.log ( new Int8Array( response ) )
            console.log ( new Uint8Array( response ) )
        })
    })
~~~

_________________________________________________________

### :information_source: arrayBuffer --> blob

Можно получить  объект **`Blob`**  из объекта **`arrayBuffer`** с помощью конструктора  **`Blob`**, которому нужно передать объект **`arrayBuffer`**, "завернутый" в массив

:coffee: **1** 

Закиньте в консоль следующий код, и посмотрите результат:

~~~js
console.log ( new Blob ( [ 
    '01101000110000100000011101011010010001000100011101011' 
] ) )
console.log ( new Blob ( [ 
    '01101000110000100000011101011010010001000100011101011', 
    '01101000110000100000011101011010010001000100011101011' 
] ) )
~~~

:coffee: **2**

Закиньте в консоль следующий код:

~~~js
fetch ( 'https://avatars2.githubusercontent.com/u/46?v=4' )
   .then ( response => {
      response.arrayBuffer()
         .then ( response => {
            console.log ( new Blob ( [ response ] ) )
         })
   })
~~~

:coffee: **3** 

Закиньте в консоль следующий код:

~~~js
var picture = document.createElement ( 'img' )
document.body.appendChild ( picture )

fetch ( 'https://avatars2.githubusercontent.com/u/46?v=4' )
   .then ( response => {
      response.arrayBuffer()
         .then ( response => {
            var pixels = new Uint8Array( response )
    	    urlObject = URL.createObjectURL( new Blob ( [ response ] ))
    	    picture.src = urlObject
      })
   })
~~~

________________________________________________________________________


:coffee: **4**

~~~js
fetch ( 'https://httpbin.org/get' )
    .then ( response => response.json()
        .then ( response => console.log ( response.headers ) )
    )
~~~

~~~console
▼ {Accept: "*/*", Accept-Encoding: "gzip, deflate, br", Accept-Language: "en-US,en;q=0.9,ru;q=0.8", Connection: "close", Host: "httpbin.org", …}
   Accept: "*/*"
   Accept-Encoding: "gzip, deflate, br"
   Accept-Language: "en-US,en;q=0.9,ru;q=0.8"
   Connection: "close"
   Host: "httpbin.org"
   Origin: "null"
   Save-Data: "on"
   User-Agent: "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/69.0.3497.100 Safari/537.36"
 ► __proto__: Object
~~~

_________________________________________________________

:coffee: **5**

Сделаем кросс-доменный запрос:

~~~js
var request = new Request ( 
    'https://httpbin.org/post',
    {
        method: 'POST', 
        mode: 'cors', 
        redirect: 'follow',
        headers: new Headers({
            'Content-Type': 'text/plain'
        }),
        body: "Hello, students!"
    }
)

fetch( request )
    .then ( response => {
        console.log ( response )
        response.json()
            .then ( x => console.log ( x ) )
    })
~~~

Ответ сервера:

###### Объект Response

~~~console
▼ Response {type: "cors", url: "https://httpbin.org/post", redirected: false, status: 200, ok: true, …}
    body: (...)
    bodyUsed: true
  ► headers: Headers {}
    ok: true
    redirected: false
    status: 200
    statusText: "OK"
    type: "cors"
    url: "https://httpbin.org/post"
  ► __proto__: Response
~~~

###### распарсенный как json:

~~~console
▼ {args: {…}, data: "Hello, students!", files: {…}, form: {…}, headers: {…}, …}
  ► args: {}
    data: "Hello, students!"
  ► files: {}
  ► form: {}
  ► headers: {Accept: "*/*", Accept-Encoding: "gzip, deflate, br", Accept-Language: "en-US,en;q=0.9,ru;q=0.8", Connection: "close", Content-Length: "16", …}
    json: null
    origin: "185.38.217.69"
    url: "https://httpbin.org/post"
  ► __proto__: Object
~~~

_____________________________________________________________________________________

[:briefcase: **Упражнения**](https://docs.google.com/forms/d/e/1FAIpQLSf3Qcz6-DrAlgTLqpy-tZGiARxm80cdnQmvga-Oj6xGvONXTA/viewform)