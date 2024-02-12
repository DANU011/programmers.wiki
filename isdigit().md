isdigit() 메서드는 주어진 문자열이 모두 숫자로 이루어져 있는지를 판별하는 함수입니다. 이 함수는 문자열이 모두 숫자로만 이루어져 있으면 True를 반환하고, 그렇지 않으면 False를 반환합니다.

예제:

```python
> # 숫자로만 이루어진 경우
> print("12345".isdigit())  # 출력: True
>
> # 알파벳과 숫자로 이루어진 경우
> print("abc123".isdigit())  # 출력: False
>
> # 공백이 포함된 경우
> print("   123   ".isdigit())  # 출력: False
>
> # 실수로 이루어진 경우
> print("3.14".isdigit())  # 출력: False
>
> # 음수인 경우
> print("-123".isdigit())  # 출력: False
>
> # 빈 문자열인 경우
> print("".isdigit())  # 출력: False

isdigit() 함수는 문자열에 속한 모든 문자가 숫자로만 이루어져 있는지를 확인하기 때문에, 문자열이 비어 있거나, 숫자가 아닌 문자가 포함되어 있거나, 공백이 있는 경우에는 False를 반환합니다.