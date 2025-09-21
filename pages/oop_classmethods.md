### Методы класса: classmethod, staticmethod

Переменные класса - переменные, которые являются общими для всех экземпляров класса. При обращении к ним для поиска используется MRO(объект -> класс -> родительский класс и т.д.)

Методы класса - методы, которые вызываются у класса, а не у экземпляра. В них есть доступ к переменным класса. Наследуются.

Статические методы - методы, которые не имеют доступа к self или cls. То есть это простые функции внутри класса. Наследуются. Используются для как вспомогательные функции, например для валидации, математических вычислений, форматирования/преобразования данных и т.д.

---
````md magic-move {lines:true}
```python
class User:
    # Переменная класса - общая для всех экземпляров
    total_users = 0
    default_role = "user"

    def __init__(self, name, email):
        self.name = name
        self.email = email
        self.role = self.default_role  # Обращение к переменной класса
        User.total_users += 1  # Обращение к переменной класса

    @classmethod
    def get_total_users(cls):
        """Метод класса - имеет доступ к cls (классу)"""
        return cls.total_users

    @classmethod
    def create_user(cls, name, email):
        # cls - ссылка на класс
        if not cls.validate_email(email):
            raise ValueError(f"Invalid email: {email}")
        return cls(name, email)
```

```python
class User:
    # Переменная класса - общая для всех экземпляров
    total_users = 0
    default_role = "user"
    
    @classmethod
    def create_admin(cls, name, email):
        # Альтернативный конструктор
        # cls - ссылка на класс
        if not cls.validate_email(email):
            raise ValueError(f"Invalid email: {email}")
        admin = cls(name, email)
        admin.role = "admin"
        return admin

    @staticmethod
    def validate_email(email):
        # Статический метод - не имеет доступа к self или cls
        return "@" in email and "." in email

    def __str__(self):
        return f"{self.name} ({self.email})"
```

```python
class User:
    ...

# Использование
user1 = User("Alice", "alice@example.com")
user2 = User.create_user("Bob", "bob@example.com")
admin = User.create_admin("Charlie", "charlie@example.com")

print(User.get_total_users())  # 3
print(User.validate_email("test@mail.com"))  # True
print(User.default_role)  # "user"
```
````

