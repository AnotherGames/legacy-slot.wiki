# Preload State

![Preload](http://i.imgur.com/L81A5rS.png)

## View

* В начале => выход из затемнения
* Вращающаяся монетка
* Полоса загрузки, которая заполняется по мере загрузки ассетсов
* Элементы горизонтально центрированны, видимые на экране
* В конце => вход в затемнение

## Logic

1. Загружаются звуки ( [Assets Names Spec](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
2. Загружаются картинки и атласы ( [Assets Names Spec](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
3. Загружаются Spine анимации ( [Assets Names Spec](https://github.com/AnotherGames/core-slot/wiki/Assets-Names) )
4. По завершению загрузки => [Init State](https://github.com/AnotherGames/core-slot/wiki/Init-State)

(!!! Обдумать error handler !!!)