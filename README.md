# Diplom_3

## Структура проекта
stellarburgers_tests/
- locators/ # Локаторы элементов
- pages/ # Page Object модели
- tests/ # Тесты
- test_data/ # Тестовые данные
- config.py # Конфигурация
- conftest.py # Фикстуры pytest
- requirements.txt # Зависимости

## Запуск тестов
# Установка зависимостей
pip install -r requirements.txt

# Запуск всех тестов
pytest tests/ --alluredir=allure-results -v

# Запуск тестов в разных браузерах
pytest tests/ --browser=chrome
pytest tests/ --browser=firefox

# Генерация Allure отчета
allure serve allure-results

# В Chrome
pytest tests/ --browser=chrome

# В Firefox  
pytest tests/ --browser=firefox

# По умолчанию (Chrome)
pytest tests/