Эксперименты с некоторыми неофициальными платами.


Build
-----

Strive MiniSTM32 board with 2.4" display

```make clean && MINISTM32_STRIVE=1 DEBUG=1 make flash```

Подробнее о конфигурации дисплеев http://forum.espruino.com/conversations/265/#2284

Демо плата шедшая в комплекте с 7-дюймовым дисплеем и процессором STM32F103VET6

```make clean && MINISTM32_ANGLED_VE=1 DEBUG=1 make flash```


Демо плата шедшая в комплекте с 7-дюймовым дисплеем. Установлен процессор STM32F103VGT6 с большим объёмом flash (1024KB) и ram (96KB).

```make clean && MINISTM32_ANGLED_VG=1 DEBUG=1 make flash```

Параметр ```DEBUG=1``` нужен, что бы оставался доступ к JTAG/SWD отладочному интерфейсу.