# `index()` 메서드

> `index()` 메서드는 주어진 값의 리스트 또는 배열 내에서의 위치(인덱스)를 찾아 반환하는 메서드입니다. 만약 주어진 값이 리스트나 배열 내에 존재하지 않으면 ValueError를 발생시킵니다.

> ## 역할:
> `index()` 메서드는 다음과 같은 역할을 합니다:
> - 리스트나 배열 내에서 주어진 값의 첫 번째 등장하는 위치(인덱스)를 찾습니다.
> - 값이 발견되면 해당 값을 가지고 있는 요소의 인덱스를 반환합니다.
> - 값을 찾을 수 없는 경우 ValueError를 발생시킵니다.

> ## 예제:

> ```python
> # 리스트에서의 index() 메서드 예제
> my_list = ['apple', 'banana', 'orange', 'banana', 'grape']

> # 'banana'의 인덱스를 찾음
> banana_index = my_list.index('banana')
> print(banana_index)  # 출력: 1

> # 'orange'의 인덱스를 찾음
> orange_index = my_list.index('orange')
> print(orange_index)  # 출력: 2

> # 'grape'의 인덱스를 찾음
> grape_index = my_list.index('grape')
> print(grape_index)  # 출력: 4

> # 리스트에 존재하지 않는 값의 인덱스를 찾으려고 하면 ValueError가 발생함
> try:
>     index = my_list.index('melon')
> except ValueError as e:
>     print("ValueError:", e)  # 출력: ValueError: 'melon' is not in list


# Python 출력문에서 `\n`의 설명과 예제

> `\n`은 Python에서 줄 바꿈을 나타내는 이스케이프 시퀀스입니다. 이를 통해 문자열 내에서 새로운 줄을 만들 수 있습니다.

> - `\n`: 이스케이프 시퀀스로, 줄 바꿈을 나타냅니다.

> ## 예제:

> ```python
> # 줄 바꿈을 이용한 출력
> print("첫 번째 줄\n두 번째 줄") # 출력: 첫 번째 줄
>                                       두 번째 줄


# `strip()` 메서드

> `strip()` 메서드는 문자열의 양쪽 끝에서 특정한 문자를 제거하는 메서드입니다. 이 메서드는 문자열에서 왼쪽 끝과 오른쪽 끝에 있는 공백(공백 문자, 탭 문자, 개행 문자 등)을 제거합니다. 만약 `strip()` 메서드에 인자로 문자열을 전달하면, 해당 문자열에 포함된 문자들을 양쪽 끝에서 제거합니다. 만약 인자를 전달하지 않으면 기본적으로 공백 문자를 제거합니다.

> ## 예제:

> ```python
> # strip() 메서드 예제
> text = "   Hello, world!   "
> print(text.strip())  # 양쪽 공백 제거, 출력: "Hello, world!"

> # 특정 문자 제거 예제
> text_with_symbols = "***Hello, world!***"
> print(text_with_symbols.strip("*"))  # 양쪽 '*' 제거, 출력: "Hello, world!"


# `split()` 메서드

> `split()` 메서드는 문자열을 특정 구분자를 기준으로 분할하여 리스트로 반환하는 메서드입니다. 예를 들어, 문자열을 공백을 기준으로 분할하면 공백을 경계로 한 단어들이 리스트의 요소로 들어가게 됩니다.

> ### `split()` 메서드:

> `split()` 메서드는 다음과 같은 역할을 합니다:
> - 문자열을 지정된 구분자를 기준으로 분할하여 각 부분을 요소로 가지는 리스트를 반환합니다.
> - 기본적으로는 공백을 기준으로 문자열을 분할합니다.

> ### 예제:

> ```python
> # 문자열을 공백을 기준으로 분할하여 리스트로 반환
> sentence = "Hello, world! This is an example."
> words = sentence.split()
> print(words) # 출력: ['Hello,', 'world!', 'This', 'is', 'an', 'example.']


# `isupper()` 메서드
`isupper()` 메서드는 문자열이 모두 대문자로 구성되어 있는지를 확인합니다. 모든 문자가 대문자이면 `True`를 반환하고, 그렇지 않으면 `False`를 반환합니다.

> ## 예제:
> ```python
> text = "HELLO"
> print(text.isupper())  # 출력:True

> text = "Hello"
> print(text.isupper())  # 출력:False


# `islower()` 메서드

`islower()` 메서드는 문자열이 모두 소문자로만 구성되어 있는지 확인하는 메서드입니다. 문자열에 소문자가 하나 이상 포함되어 있고, 다른 문자가 모두 소문자인 경우에만 True를 반환합니다.

> ## 예제:

> ```python
> # islower() 메서드 예제
> string1 = "hello"
> string2 = "Hello"
> string3 = "123abc"

> print(string1.islower())  # 출력: True
> print(string2.islower())  # 출력: False
> print(string3.islower())  # 출력: True


# `upper()`, `lower()` 메서드

`upper()` 메서드는 문자열 내의 모든 알파벳 문자를 대문자로 변환한 새로운 문자열을 반환합니다. 반면에 `lower()` 메서드는 문자열 내의 모든 알파벳 문자를 소문자로 변환한 새로운 문자열을 반환합니다.

> ## 예제:

> ```python
> # upper()와 lower() 메서드 사용 예제
> my_string = "Hello, World!"

> upper_case = my_string.upper()
> lower_case = my_string.lower()

> print("Upper case:", upper_case)  # 출력: "HELLO, WORLD!"
> print("Lower case:", lower_case)  # 출력: "hello, world!"

