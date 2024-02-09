# 1. `%` 연산자를 사용한 포매팅

> ```python
> name = "John"
> age = 30
> formatted_string = "My name is %s and I am %d years old." % (name, age)
> print(formatted_string) # 출력: My name is John and I am 30 years old.

> 이 경우 %s는 문자열, %d는 정수를 의미합니다. % 연산자 뒤에 튜플을 사용하여 변수나 값을 순서대로 포맷 문자열에 대입합니다.

# 2. format() 메서드를 사용한 포매팅

> ```python
> name = "John"
> age = 30
> formatted_string = "My name is {} and I am {} years old.".format(name, age)
> print(formatted_string) # 출력: My name is John and I am 30 years old.

> {}를 사용하여 문자열 내의 위치에 변수나 값을 대입합니다. format() 메서드에 변수나 값을 순서대로 전달하면 해당 위치에 대입됩니다.

# 3. f-string을 사용한 포매팅 (Python 3.6 이상)

```python
> name = "John"
> age = 30
> formatted_string = f"My name is {name} and I am {age} years old."
> print(formatted_string) # 출력: My name is John and I am 30 years old.

> f" "로 시작하는 문자열에서 {}를 사용하여 변수나 값을 대입합니다. 이때 변수나 값을 그대로 사용할 수 있습니다.