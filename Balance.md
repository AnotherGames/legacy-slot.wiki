# Balance

## Initialize

   * Сумма в долларах **=>** ( _coinCash_ = ScoreCents / 100 )
   * Сумма в монетах **=>**( _coinSum_ = ScoreCoins )
   * Шкала изменения деноминации монет **=>** ( _coinSteps_ = CoinValue )
   * Шкала изменения уровня ставки **=>** ( _betSteps_ = BetLevel )
   * Начальное значение деноминации монет **=>** ( _coinValue_ = coinSteps[0] / 100 )
   * Начальное значение уровня ставки **=>** ( _betValue_ = betSteps[0] )
   * Значение ставки в монетах **=>** ( _betSum_ = betValue * numberOfLines )
   * Значение ставки в долларах **=>** ( _betCash_ = betSum * coinValue )
   * Валюта **=>** ( _currency_ = Currency )
   * Выигришь в долларах **=>** ( _winCash_ = 0.00 )

## Change Bet and Coin

   * При именении уровня ставки ( _betValue_ ) **=>**

      * **UP** => betValue = betSteps [ +1 ]
      * **DOWN** => betValue = betSteps [ -1 ]
      * **MAXBET** => betValue = betSteps [ **max** ]
      * Ниже **min** и больше **max** быть не может


   * При именении уровня деноминации ( _coinValue_ ) **=>**

      * **UP** => coinValue = coinSteps [ +1 ]
      * **DOWN** => coinValue = coinSteps [ -1 ]
      * Ниже **min** и больше **max** быть не может


   * Остальные значения которые зависят от _betValue_ и _coinValue_ изменяются по формулам **=>**

      * betSum = betValue \* numberOfLines
      * betCash = betValue \* numberOfLines \* coinValue
      * coinSum = Math.floor( coinCash / coinValue )

## Roll Start

   * Проверяем достаточно ли средств на крутку **=>**
      * coinSum > betSum
   * В начале крутки мы снимаем с баланса монет значение ставки **=>**
      * coinSum = coinSum - betSum
   * Также мы снимаем с долларового баланса значение ставки в деньгах **=>**
      * coinCash = ( coinCash \* 100 - betCash \* 100 ) / 100
   * И обнуляем значение выигриша **=>**
      * winCash = 0.00

## Roll End

   * В конце крутки считываем из ответа сервера значение выигриша **=>**
      * winCash = TotalWinCents / 100
   * А также сумму оставшихся монет **=>**
      * coinSum = ScoreCoins
   * И обнуляем значение выигриша **=>**
      * winCash = 0.00
