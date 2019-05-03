[question]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/question-25.png
[yes-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/yes-25.png
[yes-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/yes-30.png

[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png

[hw-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-20.png
[hw-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-30.png

[cap]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png

[warn]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[link]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[error]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-20.png

[file]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-20.png
[dir]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-20.png
[wink]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-20.png

[point]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-20.png
[ok]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-20.png
[super]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-20.png
[green-ok]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/green-ok-20.png

[search]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/search-20.png

# ![ico25] Set

###### ES6

Конструктор

Создает итерабельный объект с уникальными элементами

#### ![cap] new Set

```js
const sample = new Set ( [ 5, 1, 3, 8, 1, 5, 3, 3, 8 ] )

console.log ( sample )

// ► Set(4) {5, 1, 3, 8}

console.log ( Array.from ( sample ) )

// ► (4) [5, 1, 3, 8]
```

Давайте посмотрим, на что он способен:

###### Set.prototype

```console
▼ Set {constructor: ƒ, has: ƒ, add: ƒ, delete: ƒ, clear: ƒ, …}
  ► add: ƒ add()
  ► clear: ƒ clear()
  ► constructor: ƒ Set()
  ► delete: ƒ delete()
  ► entries: ƒ entries()
  ► forEach: ƒ forEach()
  ► has: ƒ has()
  ► keys: ƒ values()
    size: (...)
  ► values: ƒ values()
  ► Symbol(Symbol.iterator): ƒ values()
    Symbol(Symbol.toStringTag): "Set"
  ► get size: ƒ size()
  ► __proto__: Object
```

#### ![cap] values()

**`sample.values()`** создает и возвращает объект итератора

Создадим итератор и будем вызывать его метод **`next()`** в цикле:

```js
let done, iterator = sample.values()

while ( !done ) {
    ( { value: item, done } = iterator.next() );
    console.log ( item )
}
```

В консоль будут выведены все значения, находящиеся в объекте **`sample`**

#### ![cap] add()

Добавляет новое значение в объект, если его там нет

<sup>Если такое значение уже существует, то ничего не изменится</sup>

```js
sample.add ( 1 )
console.log ( sample ) 

// ► Set(4) {5, 1, 3, 8}

sample.add ( 7 )
console.log ( sample ) 

// ► Set(4) {5, 1, 3, 8, 7}
```

#### ![cap] delete()

Удаляет значение, если оно есть в объекте, и возвращает `true`

<sup>Если такого значения нет, то вернет `false`</sup>

```js
sample.delete ( 9 )
// false

sample.delete ( 7 )
// true

console.log ( sample ) 
// ► Set(4) {5, 1, 3, 8}
```

__________________________________________________________________________________________________

#### ![cap] Ссылки

Мы знаем, что массивы и объекты передаются по ссылке

Поэтому **`userSet`** будет содержать все объекты из массива **`users`**,

хотя содержимое объектов дублируется

```js
const users = [
    {
        name: "Stephan",
        job: "java-developer"
    },
    {
        name: "Margaret",
        job: "markup-developer"
    },
    {
        name: "Stephan",
        job: "java-developer"
    },
    {
        name: "Margaret",
        job: "markup-developer"
    }
]

const userSet = new Set ( users )

console.log ( userSet )
```

Однако если мы сделаем так:

```js
const user1 = {
    name: "Stephan",
    job: "java-developer"
}

const user2 = {
    name: "Margaret",
    job: "markup-developer"
}

const usersDoubled = [
    user1, user2, user1, user1, user2
]

const usersNewSet = new Set ( usersDoubled )

console.log ( usersNewSet )
```

то дублирующиеся ссылки будут исключены

_________________________________________________________________________________________

#### ![cap] Объекты

Создадим итерабельный объект **`human`** и убедимся, что дублирующиеся значения будут исключены:  

```js
const human = {
    a: "Alex",
    b: "Mary",
    c: "Helen",
    d: "Nicolas",
    e: "Jeck",
    f: "Henry",
    i: "Mary",
    g: "Alex"
}

human[Symbol.iterator] = function* () {
    for ( let prop in this )
        yield this [prop]
}

const humanSet = new Set ( human )

console.log ( humanSet )
```

###### humanSet

```
▼ Set(6) {"Alex", "Mary", "Helen", "Nicolas", "Jeck", …}
    size: 6
  ► __proto__: Set
  ▼ [[Entries]]: Array(6)
     ▼ 0: "Alex"
          value: "Alex"
     ► 1: "Mary"
     ► 2: "Helen"
     ► 3: "Nicolas"
     ► 4: "Jeck"
     ► 5: "Henry"
       length: 6
```