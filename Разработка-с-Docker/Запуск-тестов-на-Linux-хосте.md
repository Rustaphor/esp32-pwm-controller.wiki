С помощью [Docker][1] в [предыдущей статье](Компиляция-в-docker.md) можно успешно компиллировать приложение. Также можно компиллировать тестовое приложение и проверять тесты.

В _ESP-IDF_ предусмотрено также быстрое текстирование приложений в нативной среде (хосте Linux) посредством **FreeRTOS POSIX/Linux Simulator**. В статье [Running ESP-IDF Applications on Host][4] дана подробная инструкция. В текущей статье кратко приведен способ наиболее быстрого тестирования в _Docker_.

ESP-IDF Toolchain содержит образы [Docker][1]. В официальной документации [ESP-IDF есть статья о Docker и его использовани][2], настройка, работа, ограничения. Также немного [общей информации о idf Docker Container][3].

Хотя тестовое приложение имеет ряд существенных ограничений, зато предосталяет наиболее удобную и быструю отладку кода без перепрошивок. Запуск самого тестового приложения производится в том же самом docker-образе от _Espressif_.

> [!TIP]
> Компания _Espressif_ регулярно обновляет образ ESP-IDF в докере. В образ также включены утилиты `git`, `wget`, `curl`, `ruby` и `zip`.

> [!IMPORTANT]
> Все команды _docker_-а ниже настроены на запуск из корневой директории проекта (главного приложения)


## 1. Конфигурирование test-app в Docker под хост Linux

> [!IMPORTANT]
> Удалите вручную поддиректорию `test-app/build`, если имеется.

1. Рекомендуется во избежании багов полностью очистить директорию сборки, если были раннии компиляции, например, командой:

```
docker run --rm -v .:/home/myproj -w /home/myproj/test-app -e HOME=/tmp -t espressif/idf idf.py fullclean
```

> [!TIP]
> Полную очистку можно выполнить и без docker, командой `idf.py fullclean`.

2. Сперва требуется сконфигурировать таргетовую платформу `linux`. Для этого необходимо зайти в интерактивный режим контейнера командой:

```
docker run --rm -v .:/home/myproj -w /home/myproj/test-app -e HOME=/tmp -it espressif/idf
```

> [!TIP]
> Интерактивный режим docker-контейнера запускается с ключом `-i`. Этот режим позволяет работать, как в привычной командной строке Linux.

или командой *Docker Compose*:

```
docker compose run default
```

и далее (в контейнере докера) перейти в каталог тест-приложения `cd ./test-app`.

После того, как попали в консоль и находитесь в поддиректории `/test-app`, выполнить команду конфигурация:

```
idf.py --preview set-target linux
```


## 2. Сборка тестового-приложения

Тестовое приложение собирается обычным способом, если из интерактивного режима `idf.py build` или _docker_-командой:

```
docker run --rm -v .:/home/myproj -w /home/myproj/test-app -e HOME=/tmp espressif/idf idf.py build
```

или через _Docker Composer_:

```
docker compose run test_build
```


## 3. Запуск тест-приложения

Тестовое приложение можно запустить несколькими способами:

Через _Docker_:

```
docker run --rm -v .:/home/myproj -w /home/myproj/test-app -e HOME=/tmp espressif/idf idf.py monitor
```

или _Docker Composer_:

```
docker compose run test
```

или из интерактивного режима docker-контейнера

```
./build/unit_test_app.elf
```

либо 

```
idf.py monitor
```




[1]: https://www.docker.com/ "Docker Official Page"
[2]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-docker-image.html "IDF Docker Image"
[3]: https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/additionalfeatures/docker-container.html "Using Docker Containers"
[4]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/host-apps.html#component-linux-mock-support "Running ESP-IDF Applications on Host"
