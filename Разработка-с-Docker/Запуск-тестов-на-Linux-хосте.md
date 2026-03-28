С помощью [Docker][1] в [предыдущей статье](Компиляция-в-docker.md) можно успешно компиллировать приложение. Также можно компиллировать тестовое приложение и проверять тесты.

В _ESP-IDF_ предусмотрено также быстрое текстирование приложений в нативной среде (хосте Linux) посредством **FreeRTOS POSIX/Linux Simulator**. В статье [Running ESP-IDF Applications on Host][4] дана подробная инструкция. В текущей статье кратко приведен способ наиболее быстрого тестирования в _Docker_.

ESP-IDF Toolchain содержит образы [Docker][1]. В официальной документации [ESP-IDF есть статья о Docker и его использовани][2], настройка, работа, ограничения. Также немного [общей информации о idf Docker Container][3].

Хотя тестовое приложение имеет ряд существенных ограничений, зато предосталяет наиболее удобную и быструю отладку кода без перепрошивок. Запуск самого тестового приложения производится в том же самом docker-образе от _Espressif_.

> [!TIP]
> Компания _Espressif_ регулярно обновляет образ ESP-IDF в докере. В образ также включены утилиты `git`, `wget`, `curl`, `ruby` и `zip`.


## 1. Сборка test-app в Docker под хост Linux

Требуется перейти в директорию тестового приложения `./test/app`, вручную удалить директорию `build`, если такова имеется.

1. Сначала требуется сконфигурировать таргетовую платформу `linux`. Для этого требуется зайти в интерактивный режим.

> [!NOTE]
> Запустить интерактивный режиме docker-контейнера можно добавить ключ `-i`, далее работать, как в привычной командной строке Linux, например:
> ```
> docker run --rm -v ./..:/home/myproj -w /home/myproj/test-app -e HOME=/tmp -it espressif/idf
> ```
> или с помощью Docker Compose
> ```
> docker compose run default
> ```

> [!TIP]
> Удалить директорию `./build`, можно командой
> `idf.py fullclean` (также через docker composer: `docker compose run idf.py fullclean`)


2. После того, как попали в консоль выполнить команду конфигурации:
```
idf.py --preview set-target linux
```


## 2. Сборка тестового-приложения

Тестовое приложение собирается обычным способом, если из интерактивного режима `idf.py build` или _docker_-командой:

```
docker run --rm -v ./..:/home/myproj -w /home/myproj/test-app -e HOME=/tmp espressif/idf idf.py build
```
или через _Docker Composer_:
```
docker compose run build
```


## 3. Запуск тест-приложения

Тестовое приложение можно запустить несколькими способами:

1. Через _Docker_:
```
docker run --rm -v ./..:/home/myproj -w /home/myproj/test-app -e HOME=/tmp espressif/idf idf.py monitor
```
или _Docker Composer_:
```
docker compose run test
```

2. Вручную
Выполнить команду из интерактивного режима docker-контейнера
```
./build/unit_test_app.elf
```



[1]: https://www.docker.com/ "Docker Official Page"
[2]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-docker-image.html "IDF Docker Image"
[3]: https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/additionalfeatures/docker-container.html "Using Docker Containers"
[4]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/host-apps.html#component-linux-mock-support "Running ESP-IDF Applications on Host"
