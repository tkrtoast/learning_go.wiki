## 타입 변환 시 주의 점
각 타입 별로 범위가 다르기 때문에 큰 범위에서 작은 범위를 갖는 타입으로 변경시에는 값이 달라 질 수 있다  

``` go
package main
import "fmt"
func main() {
  var a int16 = 3456
  var c int8 = int8(a) // int16을 int8로 변환

  fmt.Println(a) //3456
  fmt.Println(b) //-128
}
```
위의 예에서 3456은 2byte내에 2진수로 00001101 10000000 으로 표현되고
이걸 int8로 변환시에 상위byte(0001101)이 없어지고 10000000 만 남아 int8에서는 이거는 
-128(2의 보수) 로 표현 된다

## 변수의 범위
```go
package main
import "fmt"
var g int = 10 // package전역변수

func main() {
  var m int = 20 // main 함수 지역 변수
  {
    var s int = 50 // 지역 변수
    fmt.Println(m,s,g)
  }
  m = s + 20 // error, s는 {} 내 지역변수로 범위 밖
}
```

### 실수 연산의 경우에 32type의 경우에 소수부가 7자리(23비트) 64type의 경우에 소수부가 15자리 만 표현 가능하므로 연산시 조심해야 한다