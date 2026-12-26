# Spring Bean Wiring

Учебный проект: автоматическое связывание бинов в Spring.

## Технологии
- Java 17+
- Maven
- Spring 5.3
- JUnit 4

## Что делает
- `AnimalsCage` получает `Dog` по имени через `@Qualifier`
- `Timer` — singleton, поэтому время всегда одинаковое

## Запуск
1. Открыть проект в IntelliJ IDEA и обновить Maven.
2. Запустить `Application`.
3. Тест: запустить `MainTest`.