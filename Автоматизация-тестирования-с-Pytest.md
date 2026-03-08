
Запуск [unit-тестов](Запуск-Unit-тестов-на-ESP32.md) и вывода приложения можно автоматизировать с помощью _pytest-embedded_ избавляя от ненужной рутины.

### 1. Установка компонентов Pytest
Необходимо установить основной компонент `pytest-embedded` и `pytest-embedded-idf`, в консоли требуется выполнить команду ниже. Также дополнительно `pytest-embedded-serial` (в случае тестирования на целевой системе через COM-порт):
```
pip install -U pytest-embedded~=2.0 pytest-embedded-idf~=2.0 pytest-embedded-serial~=2.0
```

### 2. Запуск тестового приложения
Сначала нужно перейти в директорию тестового приложения (обычно `test`, `tests` или `test-app`). Для запуска всех тестов выполнить команду ниже:
<!-- не проверено -->
```
pytest --port COMx
```



> [!TIP]
> Подробная справочная документация по Pythest в проектах с ESP описана в официальной документации
>   * [Espressif Project Pythest][1] и она же в [GitHub-документации][2]
>   * Дополнительная инфомация больше для разработчиков SDK [Pythest IDF for contributors][3]



[1]: https://docs.espressif.com/projects/pytest-embedded/en/latest/ "Espressif Project Pythest"
[2]: https://github.com/espressif/pytest-embedded/tree/main "Espressif GitHub Pytest Embedded"
[3]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/contribute/esp-idf-tests-with-pytest.html "Pythest IDF for contributors"