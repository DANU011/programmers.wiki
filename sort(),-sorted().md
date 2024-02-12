# `sort()`
`sort()` 메서드는 리스트의 요소를 정렬하는 데 사용됩니다. 기본적으로는 오름차순(작은 값부터 큰 값 순서)으로 정렬되지만, 선택적으로 내림차순(큰 값부터 작은 값 순서)으로 정렬할 수도 있습니다. 이 메서드는 `원본 리스트를 변경`하며, 새로운 리스트를 반환하지 않습니다.
기본적으로는 오름차순으로 정렬되며, 선택적으로 reverse=True를 지정하여 내림차순으로 정렬할 수 있습니다.

예제:
> ```python
> # 오름차순 정렬
> numbers = [3, 1, 4, 1, 5, 9, 2, 6, 5]
> numbers.sort()
> print(numbers)  # 출력: [1, 1, 2, 3, 4, 5, 5, 6, 9]
>
> # 내림차순 정렬
> numbers.sort(reverse=True)
> print(numbers)  # 출력: [9, 6, 5, 5, 4, 3, 2, 1, 1]
>
> # 문자열 정렬
> words = ["apple", "banana", "cherry", "date"]
> words.sort()
> print(words)    # 출력: ['apple', 'banana', 'cherry', 'date']
>
> # 문자열 역순 정렬
> words.sort(reverse=True)
> print(words)    # 출력: ['date', 'cherry', 'banana', 'apple']

위의 예제에서 볼 수 있듯이, sort() 메서드는 리스트의 요소를 정렬하여 변경합니다. 따라서 sort()를 호출한 후에는 원본 리스트가 정렬된 순서로 변경됩니다.

# `sorted()`
`sorted()`는 `원본 리스트를 변경하지 않고` 정렬한 결과를 반환하는 메서드입니다. sorted() 함수는 원본 리스트를 변경하지 않고 정렬된 새로운 리스트를 반환합니다.
기본적으로는 오름차순으로 정렬되며, 선택적으로 reverse=True를 지정하여 내림차순으로 정렬할 수 있습니다.

예제:

> ```python
> # 오름차순 정렬
> numbers = [3, 1, 4, 1, 5, 9, 2, 6, 5]
> sorted_numbers = sorted(numbers)
> print(sorted_numbers)  # 출력: [1, 1, 2, 3, 4, 5, 5, 6, 9]
> print(numbers)          # 출력: [3, 1, 4, 1, 5, 9, 2, 6, 5] (원본 리스트는 변경되지 않음)
>
> # 내림차순 정렬
> reverse_sorted_numbers = sorted(numbers, reverse=True)
> print(reverse_sorted_numbers)  # 출력: [9, 6, 5, 5, 4, 3, 2, 1, 1]
> print(numbers)                  # 출력: [3, 1, 4, 1, 5, 9, 2, 6, 5] (원본 리스트는 변경되지 않음)
>
> # 문자열 정렬
> words = ["apple", "banana", "cherry", "date"]
> sorted_words = sorted(words)
> print(sorted_words)    # 출력: ['apple', 'banana', 'cherry', 'date']
> print(words)           # 출력: ['apple', 'banana', 'cherry', 'date'] (원본 리스트는 변경되지 않음)
>
> # 문자열 역순 정렬
> reverse_sorted_words = sorted(words, reverse=True)
> print(reverse_sorted_words)  # 출력: ['date', 'cherry', 'banana', 'apple']
> print(words)                 # 출력: ['apple', 'banana', 'cherry', 'date'] (원본 리스트는 변경되지 않음)

# `sort(), sorted()와 문자열`
sorted() 함수를 사용하면 원본 리스트를 변경하지 않고도 정렬된 새로운 리스트를 얻을 수 있습니다.
sorted() 함수는 리스트의 메서드인 sort() 함수와 유사하지만, sorted()는 원본 리스트를 변경하지 않고 새로운 정렬된 리스트를 반환합니다. 
반면에 sort()는 원본 리스트를 정렬하고 반환하지 않습니다.
따라서 문자열에서 sort()를 사용하기 위해서는 문자열을 리스트로 변환한 후에 sort() 메서드를 호출할 수 있습니다.


