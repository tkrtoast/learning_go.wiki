## slice
### slice는 Go에서 제공하는 동적 배열 타입  
### slice는 Go에서 제공하는 배열을 가르키는 포인터 타입

dynamic - runtime에 바뀔 수 있음  
static - runtime에 바뀔 수 없음

```go
 var a []int // []안에 사이즈를 넣지 않는다
 a := []int
```

```go
package main

func main() {
  var slice []int

  if len(slice) == 0 {
    fmt.Println("slice is empty", slice)
  }

  slice[1] = 10 // error
  fmt.Println(slice)
}
```

## 슬라이스 초기화
```go
var slice1 = []int{1, 2, 3}
var slice2 = []int{1, 5:2, 10:3} //{1,0,0,0,0,2,0,0,0,0,3}
var slice = make([]int, 3) // 3개의 요소를 가진 slice초기화
```

## 슬라이스 순회
```go
len(slice)를 쓰거나 range slice를 쓴다
```

## 슬라이스 요소 추가 - append()
### 슬라이스에 요소를 추가한 새로운 슬라이스 반환.

```go
var slice = []int{1, 2, 3}
slice2 := append(slice, 4) //기존 slice는 변경되지 않음
slice = append(slice,5,6,7,8) //return을 기존 slice가 받아서 기존 slice 변경 됨
```

slice는 
배열을 가르키는 포인터  
len (현재 사용 길이)  
cap (최대 사용 길이)  

```go
var slice = make([]int, 3)
```
len : 3. 
cap : 5. 

```go
var slice = make([]int, 3, 5)
```
len : 3. 
cap : 5. 

## array와 slice의 차이점
### array : func안에 변수로 넣을때 값이 복사되서 들어감
```go
func changeArray(array2 [5]int) {
    array2[2] = 200
}
changeArray(array1) // array1은 변하지 않음, array2로 값이 복사됨
```
### slice : func안에 slice structure 값이 복사되지만 배열을 가르키는 포인터가 값중에 있기때문에 동일 배열을 가르키게 됨
```go
func changeSlice(slice2 []int) {
    slice2[2] = 200
}
changeArray(slice1) // slice1의 structure(pointer,len,cap)24byte 가 복사됨, 즉 같은 배열을 가르키게됨
//추후에 slice1을 print하면 3번째 원소는 200이 됨
```

append()동작 원리  
빈 공간이 있으면 기존 slice의 배열공간을 공유함, 빈 공간이 없으면 배열을 새로 할당하고 copy함  
(남은 빈 공간 = cap - len)  







