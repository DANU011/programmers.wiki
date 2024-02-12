replace() 메서드는 문자열 내에서 특정 부분 문자열을 다른 문자열로 대체하는 데 사용됩니다. 이 메서드는 원본 문자열을 변경하는 것이 아니라 새로운 문자열을 반환합니다. 이를테면, "hello".replace("l", "L")을 호출하면 "hello" 문자열에서 모든 "l"이 "L"로 대체된 새로운 문자열인 "heLLo"를 반환합니다.

예제:

> ```python
>
> # 예제 1
> original_string = "banana"
> new_string = original_string.replace("a", "o")
> print(new_string)  # 출력: "bonono"
>
> # 예제 2
> sentence = "The cat sat on the mat"
> new_sentence = sentence.replace("cat", "dog")
> print(new_sentence)  # 출력: "The dog sat on the mat"
>
> # 예제 3
> text = "I like apples, apples are tasty."
> new_text = text.replace("apples", "bananas")
> print(new_text)  # 출력: "I like bananas, bananas are tasty."

위의 예제에서 볼 수 있듯이, replace() 메서드는 원본 문자열에서 특정 부분 문자열을 찾아 지정된 다른 문자열로 대체합니다. 만약 대체할 문자열이 여러 번 등장하는 경우 모든 등장을 대체합니다.