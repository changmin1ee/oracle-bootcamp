# Python06 - 딕셔너리

## 배운 것
- 딕셔너리: 키(key)와 값(value)의 쌍으로 저장하는 데이터 타입. 리스트는 인덱스로, 딕셔너리는 키로 값을 찾는다. ex) book = {'title': '파이썬', 'price': 10000}
- 값 꺼내기: book['title'] 또는 book.get('title'). 없는 키를 쓰면 [ ]는 에러(KeyError), get은 None
- 추가와 수정: book['author'] = '홍길동'. 키가 없으면 새로 추가, 키가 있으면 값을 수정
- len(딕셔너리): 키-값 쌍의 개수
- for k in 딕셔너리: 키를 하나씩 꺼낸다
- for k, v in 딕셔너리.items(): 쌍을 하나씩 꺼내서 k에는 키, v에는 값을 넣는다
- keys(): 키들만 리턴
- 값으로 리스트나 딕셔너리를 넣을 수 있다. 왼쪽부터 한 단계씩 꺼낸다. ex) contact['email'][-1], contact['phone']['mobile']
- zip(리스트1, 리스트2): 두 리스트에서 같은 위치의 원소를 하나씩 짝지어 꺼낸다
- Dictionary Comprehension: {x: len(x) for x in fruits}처럼 for문을 한 줄로 써서 딕셔너리를 만든다

## 헷갈렸던 것
- d['a'] = 5에서 'a'가 이미 있으면 새 키가 생기지 않고 값만 바뀐다. 키 이름은 그대로
- print(d)는 { }와 키까지 전부 출력되고, for 안의 print(k, v)는 바퀴마다 한 줄씩 중괄호 없이 출력된다
- for k, v in d.items(): k에는 항상 키, v에는 항상 값이 들어간다. 쌍이 몇 개든 규칙은 같고, 쌍 개수만큼 반복한다
- print(k, v + 10)은 출력할 숫자만 계산하고, 딕셔너리 안의 값은 바뀌지 않는다
