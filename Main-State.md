# Main State
![mainstate](http://i.imgur.com/4Uae7vi.png)
![mainstate](http://i.imgur.com/dNtUazk.png)

## View:
* Фоновая картинка
* Игровая машина:
    * Фоновая картинка
    * Рамка
* Маска элементов колес
* Цифровые значения выигрышных линий с правой стороны
* Цифровые значения выигрышных линий с левой стороны
* Анимация выиграшной линии
* Попап
* Десктопная игровая панель:
    * Фоновая картинка
    * Кнопки:
        * "Spin" - отрисовывается поверх меню кнопки "Auto Play"
        * "Stop" - изначально значение visible = false, отрисовывается там же где и "Spin"
        * "Max Bet"
        * "Auto play"
        * "info"
        * "+" увеличения ставки
        * "-" уменьшения ставки
        * "+" увеличение стоимости монеты
        * "-" уменьшения стоимости монеты
    * Меню кнопки "Auto play":
        * 6 кнопок с числами (10, 25, 50, 100, 250, 500)
    * Область отображения:
        * "Bet "Ставка
        * "Bet level" Текущий уровень ставки
        * "Coins" Количество монет
        * "Coin value" Текущая стоимость монеты
        * "Lines" Количество линий
* Мобильная игровая панель:
    * Кнопки:
        * "Spin"
        * "Auto Play"
        * "Set Bet"
        * "Mobile Settings"
        * Включение | выключение звука
* Меню мобильной кнопки "Set Bet":
    * "Max Bet"
    * "+" увеличения ставки
    * "-" уменьшения ставки
    * "+" увеличение стоимости монеты
    * "-" уменьшения стоимости монеты
    * "Return"
* Меню мобильной кнопки "Auto Play":
    * * 6 кнопок с числами (10, 25, 50, 100, 250, 500)
    * "Return"

## Logic:

### Создание:
* Проигрывается музыка ( [Sound Spec](https://github.com/AnotherGames/core-slot/wiki/Sound-Spec) ) ( [Assets Names](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
* Отрисовка:
   * Фон
   * Элементы колес ( [Elements](https://github.com/AnotherGames/core-slot/wiki/Elements) )
   * Маска элементов колес
   * Игровая машина
   * Цифровые значения выиграшных линий с левой стороны
   * Цифровые значения выиграшных линий с правой стороны
   * Панель игровой машины (мобильная или десктопная)
   * Множитель
   * Количество оставшихся круток
   * Футер ( [Mobile Footer](https://github.com/AnotherGames/core-slot/wiki/Mobile-Footer) ) или ( [Desktop Footer](https://github.com/AnotherGames/core-slot/wiki/Footer) )
* Инициализируется ( [Roll](https://github.com/AnotherGames/core-slot/wiki/Roll) )
* Инициализируется ( [Keyboard](https://github.com/AnotherGames/core-slot/wiki/Keyboard) )
* Проверка сохраненной сессии
* Проверка остались ли автокрутки
* Выход из затемнения (0.5с)

### Игровая машина:
* Цифровые значения выигрышных линий:
   * Если десктоп => при наведении отображают возможную выиграшную линию
   * Есои моб. устройство => при нажатии отображают возможную выиграшную линию 4 секунды

### Кнопки:
* [Desktop buttons](https://github.com/AnotherGames/core-slot/wiki/Buttons)
* [Mobile buttons](https://github.com/AnotherGames/core-slot/wiki/Mobile-Buttons)
