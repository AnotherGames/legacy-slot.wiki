# Buttons

При нажатии на любую из кнопок проигрывается звук "buttonClick" ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) ) ( [Assets Names](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )

Все кнопки срабатывают при нажатии

## Spin

* Проигрывается звук крутки колес ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) ) ( [Assets Names](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
* Проверяется достаточно ли средств для крутки при текущей ставке (выкидывает попап если недостаточно).
* Блокирует кнопки "Auto Play", "Settings" (убирает возможность нажатия на них)
* Кнопки  "Auto Play", "Settings", "Set Bet" становятся затемненными
* Отсылается запрос "Roll"
* Проигрывается анимация крутки колес ( в конце анимации разблокирует кнопки)
* Если идет анимация крутки колес то при повторном нажатии анимация крутки колес ускоряется

## Settings

* Отрисовывает затемненную область
* Открывает меню мобильных настроек ( [Mobile Menu](https://github.com/AnotherGames/core-slot/wiki/Mobile-Menu#settings) )

## Auto Play

* Отрисовывает затемненную область
* Открывает меню "Auto Play" ( [Mobile Menu](https://github.com/AnotherGames/core-slot/wiki/Mobile-Menu#auto-play) )

## Set Bet

* Отрисовывает затемненную область
* Открывает меню "Set Bet" ( [Mobile Menu](https://github.com/AnotherGames/core-slot/wiki/Mobile-Menu#setbet) )
