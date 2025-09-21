
### Декораторы в Python

Декораторы - это функции, которые модифицируют поведение других функций

#### Что такое декораторы?

- Паттерн проектирования **Decorator**
- Функции высшего порядка
- Синтаксический сахар с `@`

#### Применение декораторов

- Логирование и мониторинг
- Кэширование результатов
- Проверка прав доступа
- Измерение времени выполнения
- Валидация входных данных

---

### Декораторы в Python


````md magic-move {lines:true}
```python
import time
import functools

def timer(func):
    """Декоратор для измерения времени выполнения"""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} выполнилась за {end - start:.4f} секунд")
        return result
    return wrapper
```

```python
def cache(func):
    """Простой декоратор кэширования"""
    cache_dict = {}

    @functools.wraps(func)
    def wrapper(*args):
        if args in cache_dict:
            print(f"Кэш попадание для {args}")
            return cache_dict[args]
        result = func(*args)
        cache_dict[args] = result
        return result
    return wrapper

@timer
@cache
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Использование
print(fibonacci(10))  # Первый вызов - медленно
print(fibonacci(10))  # Второй вызов - из кэша
```
````

---

### Декораторы с параметрами

Декораторы, которые принимают аргументы для настройки поведения

````md magic-move {lines:true}
```python
import functools
import time

def retry(max_attempts=3, delay=1):
    """Декоратор с параметрами для повторных попыток"""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None

            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exception = e
                    print(f"Попытка {attempt + 1} неудачна: {e}")
                    if attempt < max_attempts - 1:
                        time.sleep(delay)

            print(f"Все {max_attempts} попыток исчерпаны")
            raise last_exception
        return wrapper
    return decorator
```

```python
# Использование декораторов с параметрами
@retry(max_attempts=5, delay=0.5)
def unstable_network_call():
    import random
    if random.random() < 0.7:  # 70% вероятность ошибки
        raise ConnectionError("Сеть недоступна")
    return "Данные получены успешно"


# Примеры использования
try:
    result = unstable_network_call()
    print(result)
except ConnectionError:
    print("Не удалось получить данные")

```
````
