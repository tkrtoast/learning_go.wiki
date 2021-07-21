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
 
 
##21.3 함수 타입 변수
함수 타입 변수란 함수를 값으로 가지는 변수

``` go
func add(a,b int) int {
 return a+b
}
```
위 함수의 signature는 아래와 같음
```go
func (int, int) int
```

함수 변수 타입
var operator func (int, int) int // 함수 시그니쳐

``` go
//ch21/ex21.3/ex21.3.go
package main

import "fmt"

func add(a, b int) int {
	return a + b
}

func mul(a, b int) int {
	return a * b
}

func getOperator(op string) func(int, int) int { // ❶ op에 따른 함수 타입 반환
	if op == "+" {
		return add
	} else if op == "*" {
		return mul
	} else { // ❷ +나 *가 아니면 nil 반환
		return nil
	}
}

type opFunc func (int, int) int //별칭 타입

func main() {
	// ❸ int 타입 인수 2개를 받아서 int 타입 반환을 하는 함수 타입 변수
	var operator func(int, int) int
        // var operator opFunc 이런식으로 별칭으로 줄여 쓸 수 있음
	operator = getOperator("*")

	var result = operator(3, 4) // ❹ 함수 타입 변수를 사용해서 함수 호출
	fmt.Println(result)
}
```

## 21.4 함수 리터럴
내부 상태, capture 개념 확인 필요

## 21.4 의존성 주입
외부에서 로직을 주입하는것을 의존성 타입이라고 함

