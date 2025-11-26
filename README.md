###  BETA v0.1  


###  Библиотека примеров - N32G45x    VSCode + EIDE 

Примеры с библиотекой STD от Nations<br>
А также примеры работы на регистрах CMSIS.

### Примеры
```
пока только один пример LedBlink
  PB10 - Led - всегда включен; 
  PB15 - Led - моргание;
  Дополнительно
  PA5,6,9 - также переключение уровней, можно подключить светодиоды
```

### Подопытный  N32G452CCL7

Распаян на плату  BluePill  вместо  stm32f103c8t6<br>

<img src="./Images/N32G452CCL_x.jpg" alt="drawing" width="400"/>


###  N32G45x  кратко на примере  N32G452CCL7 / N32G455CCL7
```
     Cortex-M4F 144MHz, 1.8-3.6 V
Flash - 256K;  RAM - 144K

DMA:     2 (16ch)
Comm:    3xUSART, 3xUART, 3xSPI, 3xI2C, USB, 2xCAN
Timers:  Base - 2, Adv - 2, GP - 4, RTC, IWDT, WWDT
Analog:  2xADC 12bit, 2xDAC 12bit, TempSensor
Add:     CRC16/32, TRNG, DES, AES, SHA

N32G455: add 
+ 2xADC 12bit -> итого 4xADC 
+ 4 OPA, + 5 Comp

LQFP48

особенности
- iCache - 8K 
- 16K RAM retention in standby and low modes 
- -40~105℃

- при тестировании N32G452CCL7 Flash - вместо 256K оказалось 512K
```

