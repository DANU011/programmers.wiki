# enumerat#e()
`enumerate()` 함수는 주어진 시퀀스(리스트, 튜플 등)의 각 요소와 해당 요소의 인덱스를 함께 반환합니다. 이 함수는 반복문에서 요소와 인덱스를 동시에 사용해야 할 때 유용하게 활용됩니다.

예제 :

```python
> my_list = ['apple', 'banana', 'orange']
>
> for index, value in enumerate(my_list):
>     print("Index:", index, "Value:", value)

이 코드는 my_list 리스트의 각 요소와 해당 요소의 인덱스를 출력합니다. 출력 결과는 다음과 같습니다:

```diff
> Index: 0 Value: apple
> Index: 1 Value: banana
> Index: 2 Value: orange

여기서 enumerate(my_list)는 각 요소와 해당 요소의 인덱스를 순회 가능한 객체로 만듭니다. 따라서 for 반복문에서 이를 순회하면서 index에는 인덱스가, value에는 요소가 할당됩니다.

이를 주어진 코드와 연결해서 살펴보면, enumerate() 함수는 문자열 code의 각 문자와 해당 문자의 인덱스를 순회하며 반복문을 실행합니다. 이때 idx 변수에는 인덱스가, val 변수에는 문자가 할당됩니다.