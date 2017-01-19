## Logic

### Initialize ( [Boot State](https://github.com/AnotherGames/core-slot/wiki/Boot-State) )

   * Сумма в долларах **=>** ( _coinCash_ = ScoreCents / 100 )
   * Сумма в монетах **=>**( _coinSum_ = ScoreCoins )
   * Шкала изменения деноминации монет **=>** ( _coinSteps_ = _CoinValue_ )
   * Шкала изменения уровня ставки **=>** ( _betSteps_ = _BetLevel_ )
   * Начальное значение деноминации монет **=>** ( _coinValue_ = _coinSteps_[0] / 100 )
   * Начальное значение уровня ставки **=>** ( _betValue_ = _betSteps_[0] )
   * Значение ставки в монетах **=>** ( _betSum_ = _betValue_ * _numberOfLines_ )
   * Значение ставки в долларах **=>** ( _betCash_ = _betSum_ * _coinValue_ )
   * Валюта **=>** ( _currency_ = Currency )
   * Выигришь в долларах **=>** ( _winCash_ = 0.00 )

### Change Bet and Coin ( [Mobile](https://github.com/AnotherGames/core-slot/wiki/Mobile-Menu#set-bet--balance-) and [Desktop](https://github.com/AnotherGames/core-slot/wiki/Buttons#balance) )

   * При именении уровня ставки ( _betValue_ ) **=>**

      * **UP** => _betValue_ = _betSteps_ [ +1 ]
      * **DOWN** => _betValue_ = _betSteps_ [ -1 ]
      * **MAXBET** => _betValue_ = _betSteps_ [ **max** ]
      * Ниже **min** и больше **max** быть не может


   * При именении уровня деноминации ( _coinValue_ ) **=>**

      * **UP** => _coinValue_ = _coinSteps_ [ +1 ]
      * **DOWN** => _coinValue_ = _coinSteps_ [ -1 ]
      * Ниже **min** и больше **max** быть не может


   * Остальные значения которые зависят от _betValue_ и _coinValue_ изменяются по формулам **=>**

      * _betSum_ = _betValue_ \* _numberOfLines_
      * _betCash_ = _betValue_ \* _numberOfLines_ \* _coinValue_
      * _coinSum_ = Math.floor( _coinCash_ / _coinValue_ )

### Start Roll

   * Проверяем достаточно ли средств на крутку **=>**
      * _coinSum_ > _betSum_
   * В начале крутки мы снимаем с баланса монет значение ставки **=>**
      * _coinSum_ = _coinSum_ - _betSum_
   * Также мы снимаем с долларового баланса значение ставки в деньгах **=>**
      * _coinCash_ = ( _coinCash_ \* 100 - _betCash_ \* 100 ) / 100
   * И обнуляем значение выигриша **=>**
      * _winCash_ = 0.00

### End Roll

   * В конце крутки считываем из ответа сервера значение выигриша **=>**
      * _winCash_ = TotalWinCents / 100
   * А также сумму оставшихся монет **=>**
      * _coinSum_ = ScoreCoins
   * И обнуляем значение выигриша **=>**
      * _winCash_ = 0.00

### Start of FS Bonus

   * Обнуляем значение выигриша **=>**
      * _winCash_ = 0.00

### End of FS Bonus

   * Обновляем баланс в соответствии с ответом сервера **=>**
      * _coinSum_ = ScoreCoins
      * _coinCash_ = ScoreCents / 100
   * Обнуляем значения общего выигриша и выигриша за крутку **=>**
      * _fsWin_ = 0
      * _totalWin_ = 0

### Start of FS Roll

   * Добавляем к общему выигришу последний выигриш **=>**
      * _totalWin_ = _totalWin_ + _fsWin_
   * Обновляем выигрыш в деньгах **=>**
      * _winCash_ = _totalWin_ \* _coinValue_
   * Обнуляем значение выигрыша за крутку **=>**
      * _fsWin_ = 0


### End of FS Roll

   * Считываем значение выигриша из ответа сервера **=>**
      * _fsWin_ = TotalWinCoins
   * Также считываем общий выигриш за FS **=>**
      * _totalWin_ = TotalFSWinCoins
   * Обновляем выигриш в деньгах **=>**
      * Если крутка не последняя, то **=>**
         * _winCash_ = TotalFSWinCents / 100
      * Если крутка последняя, то добавляем еще последний выигриш **=>**
         * _winCash_ = ( TotalFSWinCents + TotalWinCents ) / 100

## View

### Desktop ( [Buttons](https://github.com/AnotherGames/core-slot/wiki/Buttons) )

   * Денежный баланс ( _coinCash_, _betCash_, _winCash_ ) отображается в футере со знаком валюты ( $, €, ₽, ₴ ) ( [Footer](https://github.com/AnotherGames/core-slot/wiki/Footer#%D0%9E%D0%B1%D0%BB%D0%B0%D1%81%D1%82%D1%8C-%D0%BE%D1%82%D0%BE%D1%80%D0%B0%D0%B1%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F) )
   * Баланс в монетах ( _coinSum_, _betSum_ ) отображается в панели управления ( [Buttons](https://github.com/AnotherGames/core-slot/wiki/Buttons#balance) )
   * Деноминация и уровень ставки ( _betValue_, _coinValue_ ) отображается также в панели управления ( [Buttons](https://github.com/AnotherGames/core-slot/wiki/Buttons#balance) )

### Mobile ( [Buttons](https://github.com/AnotherGames/core-slot/wiki/Mobile-Buttons) )

   * Денежный баланс ( _coinCash_, _betCash_, _winCash_ ) и баланс в монетах ( _coinSum_, _betSum_ ) отображаются в футере ( [Footer](https://github.com/AnotherGames/core-slot/wiki/Mobile-Footer#%D0%9E%D0%B1%D0%BB%D0%B0%D1%81%D1%82%D1%8C-%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B1%D0%B0%D0%BB%D0%B0%D0%BD%D1%81%D0%B0) )
   * Деноминация и уровень ставки ( _betValue_, _coinValue_ ) отображается в боковой панели меню ( [Mobile Menu](https://github.com/AnotherGames/core-slot/wiki/Mobile-Menu#setbet) )
