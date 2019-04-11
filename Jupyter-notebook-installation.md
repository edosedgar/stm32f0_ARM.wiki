_Автор: Казиахмедов Эдгар_

Для удобной работы с модулем USART вам потребуется клиент на компьютере, с помощью которого можно будет обмениваться данными с микроконтроллером. Существуют разные клиенты под различные платформы, такие как `gtkterm` под Linux, `Serial` под MacOS и т.д. Но для более гибкой работы с полученными данными предлагается использовать собственные скрипты, написанные на Python. 

Википедия: Python - высокоуровневый язык программирования общего назначения, ориентированный на повышение производительности разработчика и читаемости кода. Синтаксис ядра Python минималистичен. В то же время стандартная библиотека включает большой объём полезных функций.

В первую очередь необходимо установить сам интерпретатор языка.

## Установка Python

### Ubuntu-based

```sudo apt-get install python3```

### MacOS

```brew install python3```

После установки запустите следующую команду, чтобы убедиться, что все работает:

```python --version```

Версия должна быть вида `3.x.x`.

Теперь необходимо установить библиотеку для работы с последовательным портом:

```python -m pip install pyserial```

Для работы с модулем USART в МК предлагается использовать преобразователь USB<->UART (здесь именно UART, а не USART), который эмулирует COM-порт. На рисунке представлен его внешний вид.

<p align="center">
  <img width="500" src="https://raw.githubusercontent.com/wiki/edosedgar/stm32f0_ARM/uart_adapter.jpg" alt="uart_adapter.jpg"/>

</p>
<p align="center"> Рис. 1. Преобразователь USB&lt;-&gt;UART <p align="center">

Теперь напишем три простые функции-обертки, которые будут использоваться для работы с конвертером: `serial_init`, `serial_recv` и `serial_send`.

```Python
import serial

def serial_init():
    dev = serial.Serial(
        # Здесь указывается устройство, с которым будет производится работа
        # ttyUSBx - для Linux
        # /dev/tty.SLAB_USBtoUART - для MacOS 
        # Также для MacOS надо поставить дополнительный [драйвер](https://www.silabs.com/documents/public/software/Mac_OSX_VCP_Driver.zip)
        port='/dev/ttyUSB0', 
        baudrate=9600,
        parity=serial.PARITY_NONE,
        stopbits=serial.STOPBITS_ONE,
        bytesize=serial.EIGHTBITS,
        timeout=0.1
    )
    return dev

def serial_recv():

def serial_send():
```

## Установка Jupyter Notebook

В последующих примерах нам может понадобится визуализировать данные. Для этих целей будет удобно установить Jupyter Notebook, это некоторая интерактивная командная оболочка, которая умеет хранить не только код, но и другие элементы (например, результат работы программы, различные графики):

<p align="center">
  <img width="800" src="https://raw.githubusercontent.com/wiki/edosedgar/stm32f0_ARM/ipython.png" alt="ipython.png"/>

</p>
<p align="center"> Рис. 2. Интерфейс Jupyter Notebook (credits: Wikipedia) <p align="center">

Видно, что одновременно можно хранить формулы, графики и код (клетка Out - результат выполнения клетки In).

## Пример работы