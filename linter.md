[ico20]: https://github.com/garevna/js-course/blob/master/ico/a-level-20.png
[ico25]: https://github.com/garevna/js-course/blob/master/ico/a-level-25.png
[ico50]: https://github.com/garevna/js-course/blob/master/ico/a-level-50.png

[bash-20]: https://github.com/garevna/js-course/blob/master/ico/bash-20.png
[bash-25]: https://github.com/garevna/js-course/blob/master/ico/bash-25.png
[bash-30]: https://github.com/garevna/js-course/blob/master/ico/bash-30.png
[bash-40]: https://github.com/garevna/js-course/blob/master/ico/bash-40.png

[wink-20]: https://github.com/garevna/js-course/blob/master/ico/wink-20.png
[wink-25]: https://github.com/garevna/js-course/blob/master/ico/wink-25.png
[wink-30]: https://github.com/garevna/js-course/blob/master/ico/wink-30.png

[warn-25]: https://www.webfx.com/tools/emoji-cheat-sheet/graphics/emojis/warning.png
[eslint]: https://eslint.org/assets/img/logo.svg

# <img src="https://eslint.org/assets/img/logo.svg" width="40"/> eslint

Линтеры следят за соблюдением правил "чистого кода"

ESLint прост в установке

______________________________________________________________________

<img src="http://cwer.ws/media/files/u2497428/d8548f4ce56f1599.png" width="25"/> Например, можно установить его в своем редакторе кода

~~~console
File → Settings
~~~

###### Atom

![](http://icecream.me/uploads/ffec41657d6bb80e6fefcd6a5d6f6f55.png)

После чего он несколько раз поросит установить дополнительные плагины,

но в итоге в нижнем правом углу редактора при просмотре любого js-файла вы будете видеть вот такую статистику:

![](http://icecream.me/uploads/a1dd6306080c0bcd0338b811dd753eee.png)

_________________________________________________________________________________

![bash-25] Можно установить его глобально с помощью пакетного менеджера [**`npm`**](npm)

```
$ npm i -g eslint [eslint-plugins]
```

<sup>Для работы с глобально установленным ESLint плагины также должны быть установлены глобально</sup>

![bash-25] Можно установить локально в папке проекта

```
$ npm i --save-dev eslint [eslint-plugins]

eslint --init
```

Команда `eslint --init` предназначена для настройки ESLint для каждого отдельного проекта

В результате ее выполнения в папке проекта появится конфигурационный файл [**`.eslintrc`**](https://eslint.org/docs/user-guide/configuring)

Этот файл содержит [**правила**](https://eslint.org/docs/user-guide/getting-started#configuration)

<img src="https://www.webfx.com/tools/emoji-cheat-sheet/graphics/emojis/warning.png" height="30"/> В последних версиях ESLint _по умолчанию_ **не используются** никакие [правила](https://eslint.org/docs/rules/)

![bash-25] Можно использовать набор правил, созданных Google, с помощью следующей команды:

```
$ npm install --save-dev eslint eslint-config-google
```

После этого вам нужно добавить в ваш файл .erlintrc:

```javascript
{
    “extends”: “eslint-config-google”
}
```