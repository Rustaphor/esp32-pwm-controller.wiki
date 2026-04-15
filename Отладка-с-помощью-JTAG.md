ESP32 поддерживает отладку посредством JTAG-адаптеров. Для работы такого отладчика понадобится аппратно-программная настройка.


Для примера использовался JTAG-программатор **ESP-Prog** на базе чима _FTDI FT2232HL_, фото представлено ниже

![ESP-Prog](imgs/esp-prog.png)


> [!TIP]
> Полное описание о JTAG-отладке и настройке представлено в официальной документации в нескольких статьях:
>
> * Отладка основные положения [Debug Your Project][1]
> * Основные сведения [JTAG Debugging][2]
> * И еще статья [GDB OpenOCD Debugging][3]
> * [Tips and Quirks: Configuration of OpenOCD for Specific Target][4]
>
> Это довольно большой цикл статей об отладке и настройке.

## 1. Подготовка аппратной части
<!-- TODO: Описать подключение программатора -->


## 2. Программная настройка

После подлючения программатора, следует установить драйвера FTDI (на Windows происходит автоматически). Однако это не тот драйвер, который нуден для работы адаптера _OpenOCD_, нужно переустановить.

> [!TIP]
> В официальной документации _Espressif_ есть подробная [инструкция Configure ESP-WROVER-KIT JTAG Interface с пошаговым описанием][5].

1. Для первого устройства _COM-A_ нужно заменить драйвера _WinUSB_. Сделать это можно вручную, [скачав драйвер ESP-Prog][6]. А затем установить этот драйвер (см. [официальное руководство Microsoft установки inf-драйвера][7]), например командой из консоли ниже.

```shell
RUNDLL32.EXE SETUPAPI.DLL,InstallHinfSection DefaultInstall 132 <path-to-inf>\esp-prog.inf
```
Либо с помощью утилиты [Zadig tool (USB driver installation made easy)][8].


2. Запуск адаптора OpenOCD

Для работы JTAG необходим адаптер OpenOCD, его можно запустить вручную в командной строке (в среде переменных IDF), например, ниже

```shell
openocd -f board/esp32-wrover-kit-3.3v.cfg
```

При успехе, должно быть что-то подобное ниже

```txt
PS D:\MyProjects\Coding\esp32-pwm-controller> openocd -f board/esp32-wrover-kit-3.3v.cfg
Open On-Chip Debugger v0.12.0-esp32-20251215 (2025-12-15-18:17)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : ftdi: if you experience problems at higher adapter clocks, try the command "ftdi tdo_sample_edge falling"
Info : clock speed 20000 kHz
Info : JTAG tap: esp32.tap0 tap/device found: 0x120034e5 (mfg: 0x272 (Tensilica), part: 0x2003, ver: 0x1)
Info : JTAG tap: esp32.tap1 tap/device found: 0x120034e5 (mfg: 0x272 (Tensilica), part: 0x2003, ver: 0x1)
Info : [esp32.cpu0] Examination succeed
Info : [esp32.cpu1] Examination succeed
Info : [esp32.cpu0] starting gdb server on 3333
Info : Listening on port 3333 for gdb connections
Info : [esp32.cpu0] Target halted, PC=0x40083FEE, debug_reason=00000000
Info : [esp32.cpu0] Reset cause (16) - (RTC WDT core and rtc reset)
Info : [esp32.cpu1] Target halted, PC=0x40083FEE, debug_reason=00000000
Info : [esp32.cpu1] Reset cause (14) - (CPU1 reset by CPU0)
```

### 2.1. Настройка среды Visual Studio Code (с расширением ESP-IDF) для отладки JTAG

В меню команд <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> Выбрать команду `ESP-IDF: Select OpenOCD Board Configuration` и в выпадающем списке выбрать `ESP32 chip (via ESP-PROG)`.

Также, с учетом наличия программатора крайне рекомендуется прошивать теперь устройство посредством самого JTAG-программатора, что удобно. Для этого следует в меню команд <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> выбрать `ESP-IDF: Select Flash Method` и в выпадающем списке выбрать `JTAG`.


## 3. Отладка

Для отладки сначала следует запустить сервер _OpenOCD_. Сам процесс отладки ничем не отличается от привычного в любых других системах.

> [!IMPORTANT]
> Для корректной работы отладчика в случае значительных изменений файлов проекта (переключения в CVS-системах) или глобальных настроек, рекомендуется выполнять команду `idf.py fullclean` с последующей пересборкой всего проекта.


### 3.1. Запуск в Visual Studio Code

В IDE _Visual Studio Code_ с помощью расширения _ESP-IDF_ это делается просто.

1. Запускаем _OpenOCD_ сервер специальной командой расширения `ESP-IDF: OpenOCD Server`

2. В меню `Run` выбираем запуск настройки `Eclipse CDT GDB Adapter`, который автоматически добавляется в конфигурации `launch.json` при установке расширения _ESP-IDF_.


> [!TIP]
> В статье [Debug Your Project][1] официальной документации _Espressif_ подробно описан процесс отладки и все дополнительные настройки настройки.


> [!TIP]
> **Flashing via JTAG**. В _ESP-IDF_ предусмотрена возможность загрузки прошивки посредством тогоже самого JTAG-отладчика (программатора), что по факту гораздо быстрее _UART_. Подробно об этом в официальной документации в [статье Upload Application][9]. 


[1]: https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/debugproject.html "Debug Your Project"
[2]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html "JTAG Debugging"
[3]: https://docs.espressif.com/projects/espressif-ide/en/latest/openocddebugging.html "ESP-IDF GDB OpenOCD Debugging"
[4]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/tips-and-quirks.html#configuration-of-openocd-for-specific-target "Configuration of OpenOCD for Specific Target"
[5]: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/jtag-debugging/configure-ft2232h-jtag.html "Пошаговая инструкция конфигурирования ESP-WROVER-KIT JTAG Interface"
[6]: https://github.com/espressif/esp-win-usb-drivers/releases "ESP Prog Driver"
[7]: https://learn.microsoft.com/en-us/previous-versions/windows/drivers/ifs/using-an-inf-file-to-install-a-file-system-filter-driver#right-click-install "Install inf-driver"
[8]: https://zadig.akeo.ie/ "Zadig Tool: USB driver installation made easy"
[9]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html#upload-application-for-debugging "Upload Application via JTAG"
