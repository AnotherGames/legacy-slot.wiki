![Init State](http://i.imgur.com/h9ZS6pD.png)

## View

* В начале => выход из затемнения
* Проигрывание музыки ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) )
* Фоновая картинка
* Лого
* Кнопка "play"
* Анимирование движения кнопки "Play"
* Переключатель звука

## Logic

1. Тригер звука ставится на нужную позицию в зависимости от сохраненных настроек ( [Settings Spec](https://github.com/AnotherGames/core-slot/wiki/Settings-Spec) ) ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) )
2. Кнопка переключателя звука включает и выключает общий звук игры ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) )
3. При нажатии на кнопку "Play":
   * Выключение музыки
   * => фулскрин только если мобильное устройство:
      * Переходим если поддерживается устройством
      * Если устройство "iOS" то используем "iOSHack"
   * => Затемнение
   * => [Main State](https://github.com/AnotherGames/core-slot/wiki/Main-State)
4. (!!! Возможность перейти с помощью клавиатуры !!!) ( [Keyboard Spec](https://github.com/AnotherGames/core-slot/wiki/Keyboard) )
