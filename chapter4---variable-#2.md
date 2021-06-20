변수의 4가지 속성
* 이름
* 값
* 주소
* 타입

***

### 숫자 타입
**uint8,uint16,uint32,uint64**  
**int8,int16,int32,int64**  
**float32,float64**  
**byte** - uint8의 별칭  
**rune** - int32의 별칭(문자를 나타낼때 사용 UTF-8)  
**int** - 32bit 에서는 int32, 64bit 에서는 int64
**uint** - 32bit 에서는 uint32, 64bit 에서는 uint64

***

### 그외 타입
**bool**<br>
**string**<br>
**array**<br>
**슬라이스**  
**구조체**  
**포인터**  
**함수타입**  
**맵**  
**인터페이스**  
**채널**  
***
### 변수 선언법
``` go
var a int = 10 // 기본형태
var a int      // 초기값 생략
var a = 10     // 타입 생략, 우변 값의 타입이 됨
a:=10          // := 로 var와 type생략
```
## 타입별 기본값
타입 | 기본값
:---|:---
모든 정수 타입 | 0
모든 실수 타입 | 0.0
bool | false
string | ""(빈 문자열
그외 | nil(정의 되지 않은 메모리 주소를 나타내는 go keword)


## 타입 변환
go는 강타입 언어로 연산의 각 항목의 타입은 **반드시** 같아야 한다

### 타입 변환 example
```go
package main

import "fmt"

func main() {
	a := 3                 //int
	var b float64 = 3.5    //float64

	var c int = int(b)     //float64 to int, 3
	d := float64(a * c)    //int to float64, 9.0

	var e int64 = 7         
	f := int64(d) * e      //float64 to int64, 63

	var g int = int(b * 3) //float64 to int 10.5->10
	var h int = int(b) * 3 //3.5->3 , 3*3->9
	fmt.Println(g, h, f) // 10,9,63

}
```