`range()`는 파이썬의 내장 함수 중 하나입니다. 이 함수는 정수 범위를 생성하는 데 사용됩니다. `range()` 함수는 주어진 범위 내의 정수들을 생성하여 이터레이터를 반환합니다.

`range()` 함수는 다음과 같은 세 가지 형태로 사용될 수 있습니다:

 1. `range(stop)`: 0부터 `stop - 1`까지의 정수를 생성합니다.
 2. `range(start, stop)`: `start`부터 `stop - 1`까지의 정수를 생성합니다.
 3. `range(start, stop, step)`: `start`부터 `stop - 1`까지의 정수를 `step`만큼의 간격으로 생성합니다.

예제:

> ```python
> num_list = [10, 20, 30, 40, 50]
>
> for i in range(len(num_list) - 1, -1, -1):
>     print(i)  

위 코드를 실행하면 다음과 같은 결과를 얻을 수 있습니다 :

> ```diff
> 4
> 3
> 2
> 1
> 0

따라서 range(len(num_list) - 1, -1, -1)은 `len(num_list) - 1`부터 `0`까지의 정수를 `-1 == 역순`으로 생성합니다.