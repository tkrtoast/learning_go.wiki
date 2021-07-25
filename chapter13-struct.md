
**모든 필드 값이 복사된다**
```go
type Student struct {
 Age int
 Num int
 Score float64
}

func main() {
 var student Student = Student{23,10123,98.7}
 var student2 = student // 모든 필드가 값복사 됨
}
```

struct 의 크기는 필드의 합이다, 하지만 alignment를 맞춰준다

type a struct {
 age int32    // 4byte
 score float64 // 8byte
}
위의 구조체의 경우에 unsafe.Sizeof(a) 하면 12가 나올거 같은데,  
메모리 정렬로 인해서 16이 나오게 된다(중간에 age와 score사이에 padding 4byte가 들어가 있음  

_**8바이트 보다 작은 필드는 8바이트 크기(단위)를 고려해서 몰아서 배치하자**_

**구조체의 역할 : 결합도(의존성)은 낮게 응집도는 높게 만들어 준다**


