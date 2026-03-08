## Автоматизация тестирования с Pytest

Запуск [unit-тестов](Запуск-Unit-тестов-на-ESP32.md) приложения можно автоматизировать с помощью _pytest-embedded_ избавляя от ненужной рутины.

### Установка pytest
Необходимо установить `pytest-embedded`, в консоли требуется выполнить команду:
```
pip install -U pytest-embedded~=2.0
```

> [!TIP]
> Подробная справочная документация по Pythest в проектах с ESP описана в официальной документации
>   * [Espressif Project Pythest][1] и она же в [GitHub-документации][2]
>   * Дополнительная инфомация больше для разработчиков SDK [Pythest IDF for contributors][3]



[1]: https://docs.espressif.com/projects/pytest-embedded/en/latest/ "Espressif Project Pythest"
[2]: https://github.com/espressif/pytest-embedded/tree/main "Espressif GitHub Pytest Embedded"
[3]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/contribute/esp-idf-tests-with-pytest.html "Pythest IDF for contributors"