Python 3.5 introduced typing with Optional. But Optional has no functionalities like in Java.
PyOptional is a rough represantation of Javas Optional in Python.

**Examples**

**Using or_else()**
```python
timeout: int = user_config.get_timeout()
                          .or_else(default=100)
```
**Using if_present()**
```python
is_user_birthday: bool = user.get_birthday()
                             .if_present(lambda date: date.is_today(), default=False)
```

**Using the assignment expression := (Python 3.8):**

In general, get() defeats the purpose of the PyOptional, but can be used with the := operator to make sure the object is not None. (Take a look at [DBServices](https://github.com/felixhertrampf/flask-DBServices/wiki)

```python
if user := OptionalModelService(db, User).find_by(id=user.id).get():
    print(user)
else:
    print("User is None")
```

**Using in Assertions (or_raise())**
```python
user: User = self.OptionalModelService(db, User).find_by(id=request.user.id)
                 .or_raise(AssertionError("User is unexpectedly None"))
self.assertEqual(request.user.username, user.username)
```
