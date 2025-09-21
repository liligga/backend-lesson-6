
### Множественное наследование в Python

Python поддерживает множественное наследование, но это может привести к **Diamond Problem**
, то есть проблема порядка вызова методов из родительских классов

<v-click hide>

![](./assets/diamond.png)

</v-click>
<v-click hide>

![](./assets/diamond-solved.png)

</v-click>

<v-click>

#### MRO (Method Resolution Order)

Python использует **C3 linearization** для определения порядка вызова методов

</v-click>

::right::


```python
class A:
    def method(self):
        print("A.method")

class B(A):
    def method(self):
        print("B.method")
        super().method()  # Вызывает следующий в MRO

class C(A):
    def method(self):
        print("C.method")
        super().method()

class D(B, C):  # MRO: D -> B -> C -> A
    def method(self):
        print("D.method")
        super().method()

# Использование
d = D()
d.method()  # Выведет: D.method, B.method, C.method, A.method
print(D.__mro__)  # Показывает порядок разрешения методов
```

---

### Mixins

Классы, которые не имеют своих свойств и методов, но могут использоваться для расширения других классов

Best practices:
To avoid common pitfalls, follow these guidelines when working with mixins:

- Prioritize mixins: Always list mixins to the left of the main base class in the inheritance list to ensure their methods are called first by the MRO.
- Use super(): Call super().method() from within a mixin's method to ensure the next method in the MRO is executed. This enables cooperative multiple inheritance, allowing the mixin to enhance rather than replace the base class's behavior.
- Keep mixins stateless: Mixins should typically contain only behavior (methods) and rely on the host class for state (instance variables). This prevents naming conflicts and makes your code more modular and predictable.
- Name mixins clearly: A common convention is to append Mixin to the class name (e.g., LoggingMixin) to explicitly indicate its purpose and prevent it from being instantiated directly. 
