# Boot State


1. Определение устройства пользователя ( **_checkDevice_** )
   * => Mobile => **HD**
   * => Desktop => **FullHD**
   * Игра масштабируется в соответствии с размером экрана ( [Screen Spec](https://github.com/AnotherGames/core-slot/wiki/Screen) ) 

2. Отправляем запрос инициализации ( [Balance](https://github.com/AnotherGames/core-slot/wiki/Balance#initialize) )
   * => initData ( **OK** )

       1. Загрузка картинок для прелоадера ( [Assets Names Spec](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
       2. Записываются начальные значения баланса ( [Balance Spec](https://github.com/AnotherGames/core-slot/wiki/Balance) )
       3. Проводим проверку восстановления сессии ( [Session Recovery Spec](https://github.com/AnotherGames/core-slot/wiki/Session-Recovery) )
       4. Проверяем наличие сохраненных настроек ( [Settings Spec](https://github.com/AnotherGames/core-slot/wiki/Settings) )
       5. Инициализируем начальные состояния ( [State Spec](https://github.com/AnotherGames/core-slot/wiki/State) )
   * => error ( **FAIL** )

       1. Выпадает попап HTML, текст: “Connection lost” (!!!посмотреть какие конкретно ошибки выпадают у конкурентов)
       2. На попапе есть кнопка “Reload”, при нажатии перезагружается страница (!!! либо iFrame !!!)

3. При загрузке всех необходимых картинок => [Preload State](https://github.com/AnotherGames/core-slot/wiki/Preload-State)


