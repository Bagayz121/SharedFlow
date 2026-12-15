# SharedFlow

Лабораторная работа №6 «SharedFlow»: демонстрация `SharedFlow` в Android-приложении
на Jetpack Compose.

## Что делает приложение

`DemoViewModel` создаёт `MutableSharedFlow<Int>` и каждые две секунды отправляет в него
новое значение (от 1 до 1000). `MainScreen` собирает значения и добавляет их в
`LazyColumn`, поэтому список обновляется по мере поступления данных.

Сбор выполняется внутри `repeatOnLifecycle(Lifecycle.State.STARTED)`: когда приложение
уходит в фон, коллектор останавливается, а при возвращении в foreground продолжает
работу с последнего отправленного значения. Сама эмиссия при этом не прекращается —
`SharedFlow` живёт в `ViewModel`.

## Структура

- `DemoViewModel.kt` — создание и эмиссия `SharedFlow`.
- `MainActivity.kt` — `ScreenSetup`, `MainScreen` и сбор потока в `LazyColumn`.
- `ui/theme` — тема приложения Compose.

## Как проверить

1. Запустить приложение на устройстве или эмуляторе (minSdk 27).
2. Убедиться, что значения появляются в списке каждые две секунды.
3. Повернуть устройство: счёт продолжается без сброса, так как поток хранится во
   `ViewModel`.
4. Открыть Logcat, отфильтровать по `System.out` и увидеть пары сообщений
   `Emitting N` / `Collecting N`.
5. Перевести приложение в фон: сообщения `Collecting N` перестанут появляться, останутся
   только `Emitting N`.
6. Вернуть приложение на экран: сбор возобновится.

## Сборка

```bash
./gradlew assembleDebug
```

Проект создан в Android Studio (Empty Activity, Compose), пространство имён
`com.example.sharedflow`.
