[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png
[ico50]: https://github.com/garevna/js-course/blob/master/ico/a-level-30.png

[hw-20]: https://github.com/garevna/js-course/blob/master/ico/briefcase-20.png
[hw-30]: https://github.com/garevna/js-course/blob/master/ico/briefcase-30.png
[hw-40]: https://github.com/garevna/js-course/blob/master/ico/briefcase-40.png

[cap-20]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-25]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-30]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png
[cap-40]: https://github.com/garevna/js-course/blob/master/ico/coffee-20.png

[warn-25]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-30]: https://github.com/garevna/js-course/blob/master/ico/warning.png
[warn-40]: https://github.com/garevna/js-course/blob/master/ico/warning.png

[link-20]: https://github.com/garevna/js-course/blob/master/ico/link-20.png
[link-25]: https://github.com/garevna/js-course/blob/master/ico/link-25.png

[err-20]: https://github.com/garevna/js-course/blob/master/ico/no_entry-20.png
[err-25]: https://github.com/garevna/js-course/blob/master/ico/no_entry-25.png
[err-30]: https://github.com/garevna/js-course/blob/master/ico/no_entry-30.png

[file-20]: https://github.com/garevna/js-course/blob/master/ico/pencil-20.png
[file-25]: https://github.com/garevna/js-course/blob/master/ico/pencil-25.png
[file-30]: https://github.com/garevna/js-course/blob/master/ico/pencil-30.png

[dir-20]: https://github.com/garevna/js-course/blob/master/ico/folder-20.png
[dir-25]: https://github.com/garevna/js-course/blob/master/ico/folder-25.png
[dir-30]: https://github.com/garevna/js-course/blob/master/ico/folder-30.png
[dir-40]: https://github.com/garevna/js-course/blob/master/ico/folder-40.png

[bash-20]: https://github.com/garevna/js-course/blob/master/ico/bash-20.png
[bash-25]: https://github.com/garevna/js-course/blob/master/ico/bash-25.png
[bash-30]: https://github.com/garevna/js-course/blob/master/ico/bash-30.png
[bash-40]: https://github.com/garevna/js-course/blob/master/ico/bash-40.png

[git-20]: https://github.com/garevna/js-course/blob/master/ico/github-20.png
[git-25]: https://github.com/garevna/js-course/blob/master/ico/github-25.png
[git-30]: https://github.com/garevna/js-course/blob/master/ico/github-30.png

[wink-20]: https://github.com/garevna/js-course/blob/master/ico/wink-20.png
[wink-25]: https://github.com/garevna/js-course/blob/master/ico/wink-25.png
[wink-30]: https://github.com/garevna/js-course/blob/master/ico/wink-30.png

[point-20]: https://github.com/garevna/js-course/blob/master/ico//point_up-20.png
[point-25]: https://github.com/garevna/js-course/blob/master/ico/point_up-25.png
[point-30]: https://github.com/garevna/js-course/blob/master/ico/point_up-30.png

[ok-20]: https://github.com/garevna/js-course/blob/master/ico/ok-20.png
[ok-25]: https://github.com/garevna/js-course/blob/master/ico/ok-25.png
[ok-30]: https://github.com/garevna/js-course/blob/master/ico/ok-30.png

[super-20]: https://github.com/garevna/js-course/blob/master/ico/super-20.png
[super-25]: https://github.com/garevna/js-course/blob/master/ico/super-25.png
[super-30]: https://github.com/garevna/js-course/blob/master/ico/super-30.png

[debagger]: https://github.com/garevna/js-course/blob/master/ico/debag-paused.png "Resume script execution F8 Ctrl+\"
[reload]: https://github.com/garevna/js-course/blob/master/ico/reload.png
[file-20]: https://github.com/garevna/js-course/blob/master/ico/pencil-20.png
[yt-20]: https://github.com/garevna/js-course/blob/master/ico/youtube.png

# ![ico25] Chrome DevTools

#### ![cap-30] 1

Открываем [страницу](garevna.github.io)

Переходим на вкладку **Sources** панели разработчика

| <sub>navigator</sub> | <img width="800"/> | <sub>debugger</sub> |
|-|-|-|

![](https://raw.githubusercontent.com/garevna/js-course/master/images/lessons/01.png)

Для просмотра кода загруженной страницы используем кнопку **`>>`** и открываем **_Pages_**

Слева вы видите структуру проекта, где можно выбрать файл для просмотра

выбираем файл проекта, содержимое которого будет отображаться в центре ( index02.js )

_________________________________________________________

#### ![cap-30] 2

В отладчике можно не только работать с кодом открытой страницы

Можно создать свой фрагмент кода, который хотите отладить

С помощью той же кнопки **`>>`** выберем **_Snippets_**

Можно:

* добавить новый сниппет ( слева )
* вставить код ( в центре )
* сохранить сниппет ( Ctrl+S )
* запустить код сниппета ( правая кнопка мышки ⇾ контекстное меню ⇾ Run )

![](https://raw.githubusercontent.com/garevna/js-course/master/images/lessons/02.png)

________________________________________________________________________

## ![ico25] debugger

| Watch | Call Stack | Scope | Breakpoints |
|-|-|-|-|

Для отслеживания значений переменных используем секцию  **`Watch`**  в панели  **`debugger`**

Нужно добавить имена переменных, значения которых мы хотим отслеживать

Точки останова **`Breakpoints`** в панели `debugger` позволяют приостановить выполнение кода и посмотреть значения отслеживаемых переменных

Для возобновления выполнения кода используем кнопку ![debagger]

После установки `breakpoints` перезагрузите страницу ![reload]

![file-20] Можно внести изменения в код, отображаемый в центре ( между панелями `navigator` и `debugger` )

После внесения изменений нужно сохранить их  ( *`Ctrl + S`* )

Теперь будет работать новая версия кода

Если изменения не были сохранены, в панели  **navigator**  измененный файл будет отмечен символом `*`

![ico20] Mожно отслеживать изменение значений переменных еще и  в секции  **`Scope`**  дебаггера:
* Local - локальные переменные исполняемой функции,
* Block - переменные контекста вызова исполняемой функции

![ico20] Следите, какая функция сейчас выполняется, в секции **`Call Stack`**

_____________________________________________________________________________

### ![ico25] Event Listener Breakpoints

В  Chrome DevTools  можно также приостанавливать выполнение кода, когда происходят события DOM

#### ![cap-20] Перейдем по [![link-20] ссылке](https://garevna.github.io/js-samples/#02)  

Посмотрите код примера

<table><tr><td>

<sup>На событие `click` элемента **`button`** повешен обработчик, который скрывает / показывает элемент `div.circle`,
изменяя значение свойства `circle.style.visibility`</sup>

<sup>Опять откроем панель разработчика, вкладку `Sources`</sup>

<sup>В закладке  **Watch**  укажем   `circle.style.visibility`, чтобы отслеживать изменение значения этого свойства</sup>

<sup>Развернем закладку **Event Listener Breakpoints**</sup>

<sup>развернем пункт **Mouse**</sup>

<sup>выберем событие  **`click`**</sup>

<sup>Теперь при клике левой кнопкой мышки выполнение кода будет приостановлено, и мы сможем пошагово проследить работу всех обработчиков события **`click`**</sup>

<sup>Поскольку в браузере есть свои обработчики события **`click`**, будем "пролистывать" их с помощью уже известной нам кнопки ![debagger], пока не дойдем до нашего обработчика события  click  на кнопке</sup>

<sup>Здесь мы будем отслеживать работу кода пошагово с помощью кнопки  **Step into next function call**</sup>

</td></tr>
<tr><td><br/>


<sup>![hw-20] Самостоятельно установите наблюдение за свойством **`button.innerHTML`**</sup><br/>
<sup>![hw-20] Подкорректируйте код в **Sources** так, чтобы при наведении указателя мышки на схему она плавно поворачивалась на 90 градусов</sup>

</td></tr></table>

## [![yt-20]](https://youtu.be/PQYG2aJf6uI)

[![link-20] google](https://developers.google.com/web/tools/chrome-devtools/)