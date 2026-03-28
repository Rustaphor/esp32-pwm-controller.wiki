ESP-IDF Toolchain также доступна для разработки с помощью [Docker][1]. В официальной документации [ESP-IDF есть статья о Docker и его использовани][2], настройка, работа, ограничения. Также немного [общей информации о idf Docker Container][3].

> [!TIP]
> Компания _Espressif_ регулярно обновляет образ ESP-IDF в докере. В образ также включены утилиты `git`, `wget`, `curl` и `zip`.


## Сборка проекта Docker

> [!NOTE]
> Если директория `./build` уже существует, возможно придется очистить ей командой
> `idf.py fullclean` (можно через compose `docker compose run idf.py fullclean`)

```
docker run --rm -v $PWD:/project -w /project -e HOME=/tmp espressif/idf idf.py build
```
или через _Docker Composer_
```
docker compose run build
```

> [!TIP]
> Для интерактивного режиме сборки можно добавить ключ `-i` и работать, как в командной строке, например:
> ```
> docker run --rm -v $PWD:/project -w /project -e HOME=/tmp -it espressif/idf espressif/idf
> ```
> или с помощью Docker Compose
> ```
> docker compose run default
> ```



[1]: https://www.docker.com/ "Docker Official Page"
[2]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-docker-image.html "IDF Docker Image"
[3]: https://docs.espressif.com/projects/vscode-esp-idf-extension/en/latest/additionalfeatures/docker-container.html "Using Docker Containers"
