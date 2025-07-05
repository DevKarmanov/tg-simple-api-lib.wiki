# 🔧 Расширяемость

По умолчанию все внутренние компоненты библиотеки (например, `DefaultStateManager`) можно переопределить. Для этого достаточно определить бин с таким же типом. Библиотека использует `@ConditionalOnMissingBean`, чтобы ваши реализации автоматически подменяли дефолтные.

Например, чтобы переопределить `StateManager`:

```java
@Bean
public StateManager myCustomStateManager() {
    return new MyStateManager();
}
```
