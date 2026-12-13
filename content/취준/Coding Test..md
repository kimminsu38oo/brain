> text.strip(".")
- 문자열 양 끝의 .를 없엠. 
- 이를 응용하면, text.strip(" ")와 같이 활용해서 문자 양 끝의 공백 "   hello    "등을 잘 정리할 수 있음.

> text.replace("a", "b")
- 문자열 내의 a를 전부 b로 변경. 

> 문자열을 전부 각각의 char list로 변환하는 방법.
- list = list('~!@#$%^&()=+[{]}:?,<>/')와 같이 활용한다면, 알아서, 내부 char list로 변환.

> text.split() 문자열을 공백을 기준으로 자르기
- text = "파이썬   공백   분리"라는 문자열이 주어졌을때, list=text.split()을 하면 ['파이썬', '공백', '분리'] 와 같이 리스트로 쪼개져서 들어감.
- 반대로 이를 하나의 문자열로 합치려면, " ".join(['파이썬', '공백', '분리']) 로 하면댐

> 행렬의 모든 row, column의 합을 저장하는 벡터.
``` python
matrix = [[i for i in range(n)] for _ in range(n)]

row_sum_vector = [sum(row) for row in matrix]
col_sum_vector = [sum(col) for col in zip(*matrix)]
```
> dic의 key와 value값을 같이 가져오는 함수 .items()
``` python
dict = {"사과": 5000, "배": 3000, "귤": 1000}
for key, value in dict.items():
	dict[key] += 1000
```
> global variable사용할때의 주의점


> deque

``` python
from collections import deque
dq = deque()

dq.append("a")
dq.appendleft("b")

dq.pop()
dq.popleft()

```

> BFS

BFS를 짤때, next_x, next_y를 큐에 넣는 즉시 방문 처리를 해주자. 이를 통해 중복된 next를 넣는 경우를 없엔다--> 더 효율적인 구현이 가능하다. 