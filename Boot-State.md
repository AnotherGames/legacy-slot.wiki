# Boot State


1. Определение устройства пользователя ( **_checkDevice_** )
   * => Mobile => **HD**
   * => Desktop => **FullHD**
2. Отправляем запрос инициализации ( **_Initialise_** )
   * => initData ( **OK** )
       1. Загрузка картинок для прелоадера ( [Assets Names Spec](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
       2. Записываются начальные значения баланса ( [Balance Spec](https://github.com/AnotherGames/core-slot/wiki/Balance) )
       3. Проводим проверку восстановления сессии ( [Session Recovery Spec](https://github.com/AnotherGames/core-slot/wiki/Session-Recovery) )
       4. Проверяем наличие сохраненных настроек ( _Settings Spec_ )
       5. Инициализируем начальные состояния ( _State Spec_ )
   * => error ( **FAIL** )
       1. Выпадает попап HTML, текст: “Connection lost”
       2. На попапе есть кнопка “Reload”, при нажатии перезагружается страница (!!! либо iFrame !!!)
3. При загрузке всех необходимых картинок => **Preload State**


