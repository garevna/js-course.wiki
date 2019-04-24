[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[ico50]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-50.png

[hw-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-20.png
[hw-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-30.png
[hw-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-40.png

[cap-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png
[cap-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-40.png

[warn-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-25.png
[warn-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-30.png
[warn-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/warning-40.png

[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[link-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-25.png

[err-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-20.png
[err-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-25.png
[err-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/no_entry-30.png

[file-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-20.png
[file-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-25.png
[file-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/pencil-30.png

[dir-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-20.png
[dir-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-25.png
[dir-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-30.png
[dir-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/folder-40.png

[bash-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-20.png
[bash-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-25.png
[bash-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-30.png
[bash-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/bash-40.png

[git-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-20.png
[git-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-25.png
[git-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/github-30.png

[wink-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-20.png
[wink-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png
[wink-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-30.png

[point-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-20.png
[point-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-25.png
[point-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/point_up-30.png

[ok-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-20.png
[ok-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-25.png
[ok-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/ok-30.png

[super-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-20.png
[super-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-25.png
[super-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/super-30.png

# ![ico25] Панель веб-разработчика

## ![ico20] Консоль браузера

Далее мы будем выполнять много упражнений непосредственно в консоли браузера

Консоль находится на вкладке `Console` в панели веб-разработчика

Как открыть панель веб-разработки:

```javascript
Ctrl + Shift + I  /* Chrome, Firefox, Opera */

F12               /* IE */
```

![warn-30] В Safari 5.1.7 все несколько сложнее

<sup>Сначала откроем настройки и установим флажок Показывать меню "Разработка" </sup>

<img src="https://garevna.github.io/js-samples/pictures/safari-menu.png" title="Safari 5.1.7" width="300"/>

<img src="https://garevna.github.io/js-samples/pictures/safari-menu-1.png" title="Safari 5.1.7" width="550"/>


<sup>После этого можно будет окрыть панель разработки с помощью  **`Alt + Ctrl + C`**</sup>

_____________________________________________________________________________________________________________

### ![ico20] Вывод в консоль

Теперь можно выводить данные в консоль

###### JS

```javascript 
console.info ( "Hello" )
console.log ( "Bye", "baby", 25 )
console.warn ( "Are you ready?" )
console.error ( "It's wrong expression!" )
```