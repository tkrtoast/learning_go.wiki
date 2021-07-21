## 21.2 defer

함수가 종료되기 직전에 실행해야 하는 코드(주로 OS자원을 사용하는 경우, 자원 반환)  
```go
 defer 명령문
```

### defer 명령어를 쓴 후에 runtime panic이 발생하더라도 실행됨

case 1)
runtime panic 발생
defer something //defer 실행안됨
case 2)
defer something
runtime panic 발생 //여기서 종료될때 something 종료됨

### 여러개의 defer문이 있을때는 stack처럼 동작함(first in last out)

defer something1. 
defer something2. 
defer something3. 

위 상황에서 함수가 종료될 때 something3->something2->something1 순서대로 호출됨
 
 

