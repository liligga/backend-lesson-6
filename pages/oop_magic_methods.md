### Магические методы

В python магические методы - это специальные функции, которые вызываются автоматически при определенных действиях.

примеры:
```python
class Vector2D:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        if not isinstance(other, Vector2D):
            raise TypeError("Можно сложить только векторы")
        return Vector2D(self.x + other.x, self.y + other.y)

    def __sub__(self, other):
        if not isinstance(other, Vector2D):
            raise TypeError("Можно вычесть только векторы")
        return Vector2D(self.x - other.x, self.y - other.y)

    def __str__(self):
        return f"экземпляр Vector(x={self.x}, y={self.y})"

v1 = Vector2D(1, 2)
v2 = Vector2D(3, 4)
print(v1, v2)
v3 = v1 + v2
print(v3)
```

Raise - выбросить исключение(ошибку), чтобы программа остановилась. Можно выбрасывать разные исключения, например `ValueError`(ошибка значения), `TypeError`(ошибка типа)

---

### Магические методы

`__init__` - инициализация экземпляра
`__str__` - возвращает строковое представление экземпляра
`__add__` - сложение между экземплярами класса
`__sub__` - вычитание между экземплярами класса
`__mul__` - умножение между экземплярами класса
`__eq__` - проверка равенства экземпляров напрямую
`__lt__` - проверка что первый экземпляр строго меньше-чем второго
`__gt__` - проверка что первый экземпляр строго больше-чем второго 
`__le__` - проверка что первый экземпляр меньше или равно-чем второму
`__ge__` - проверка что первый экземпляр больше или равно-чем второму 
`__getitem__` - получение элемента по индексу
`__setitem__` - установка значения элемента по индексу
`__len__` - возвращает длину экземпляра
`__delitem__` - удаление элемента по индексу
`__contains__` - проверка наличия элемента в экземпляре
`__iter__` - итерация по экземпляру, для создания итераторов
`__next__` - возвращает следующий элемент итератора
`__call__` - вызов экземпляра как функции
`__enter__` - вход в контекстный менеджер
`__exit__` - выход из контекстного менеджера
`__aenter__` - вход в контекстный менеджер
`__aexit__` - выход из контекстного менеджера

---

### Магические методы

Примеры использования магических методов:

```python
class Vector2D:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        if isinstance(other, Vector2D):
            return self.x == other.x and self.y == other.y
        return False

    def __gt__(self, other):
        if isinstance(other, Vector2D):
            return self.x > other.x and self.y > other.y
        return False

    def __lt__(self, other):
        if isinstance(other, Vector2D):
            return self.x < other.x and self.y < other.y
        return False
```

---

