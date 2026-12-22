# Python07 - 오류 처리

## 배운 것
- 문법 오류(ex. Print 대문자): 코드를 고쳐서 해결한다. try-except로 처리하는 오류가 아니다
- 예외: 문법은 맞지만 실행할 때 상황에 따라 생기는 오류. ex) int(input())에 12.3이나 문자를 입력하면 ValueError
- try-except: try 블록을 실행하다 에러가 나면 그 줄부터 나머지를 건너뛰고 except 블록을 실행한다. 프로그램이 멈추지 않는다
- 에러가 없으면 except 블록은 실행되지 않는다
- except 에러이름 as 별명: 에러 종류별로 따로 처리하고, 별명으로 에러 메시지를 출력할 수 있다. ex) except ValueError as e: print(e)
- except를 여러 개 쓸 수 있다. ex) ValueError, ZeroDivisionError(0으로 나누기)
- else: try에서 에러가 없을 때만 실행 / finally: 에러가 나든 안 나든 항상 실행
- while True + try-except + break: 올바른 값을 입력할 때까지 다시 입력받는다

## 헷갈렸던 것
- int('7.5')는 ValueError. 정수가 아닌 문자열은 int로 바꿀 수 없다
- 에러가 난 줄 아래의 try 안 코드는 실행되지 않고, except가 끝나면 try-except 다음 줄부터 이어서 실행된다
