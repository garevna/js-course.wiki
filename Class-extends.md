| [:rewind:](Class#es6--ecmascript-2015-) |
|-|

###### Наследование

### extends

Ключевое слово **`extends`** используется для создания дочернего класса<br/>
Фактически мы передаем с помощью  extends  ссылку на прототип

Если в классе исполь

:coffee: **1**

Объявим класс **Provider**

~~~js
class Provider extends Array {
    constructor () {
        super();
        [ "Google", "Mozilla", "Opera", "Safari", "IE" ].forEach (
            ( item, index ) => this[ index ] = item
        )
    }
    valueOf() {
        return this.length
    }
}
~~~

<sup>Обратите внимание, что в конструкторе класса первым делом с помощью **super()** мы вызываем конструктор родительского класса</sup>

Создадим экземпляр класса Provider

~~~js
let provider = new Provider
~~~

Посмотрим на цепочку прототипов 

~~~console
▼ Provider(5) ["Google", "Mozilla", "Opera", "Safari", "IE"]
    0: "Google"
    1: "Mozilla"
    2: "Opera"
    3: "Safari"
    4: "IE"
    length: 5
  ▼ __proto__: Array
      ► constructor: class Provider
      ► valueOf: ƒ valueOf()
      ► __proto__: Array(0)
~~~

Теперь протестируем экземпляр:

~~~js
provider instanceof Provider  // true
provider instanceof Array     // true

provider + 5   // 10
provider * 3   // 15
~~~

______________________________

:coffee: **2**

~~~js
const Canvas = class {
    constructor () {
        this.canvas = document.createElement ( 'canvas' )
        document.body.appendChild ( this.canvas )
        this.canvas.height = "400"
        this.area = this.canvas.getContext ( "2d" )
    }
    drawLine ( points ) {
        this.area.beginPath()
        this.area.moveTo( points[0].x, points[0].y )
        this.area.lineTo( points[1].x, points[1].y )
        this.area.stroke()
    }
}

class ExtendedCanvas extends Canvas {
    drawCircle ( center, radius ) {
        this.area.beginPath()
        this.area.arc( center.x, center.y, radius, 0, 2 * Math.PI )
        this.area.stroke()
    }
}

let newCanvas = new ExtendedCanvas ()
newCanvas.drawCircle ( { x: 100, y: 100 }, 100 )
newCanvas.drawLine (  [ { x: 20, y: 20 }, { x: 300, y: 400 } ] )
~~~

:point_right: Обратите внимание, что метод **_drawCircle_** находится в прототипе экземпляра <br/>
( что логично, поскольку это метод класса ), <br/>
а метод **_drawLine_** родительского класса  Canvas<br/>
находится в прототипе прототипа <br/>
( что соответствует прототипной модели наследования - <br/>
мы получили цепочку прототипов )

| [:rewind:](Class#es6--ecmascript-2015-) |
|-|