package main

import (
	"fmt"
	"io"
)

type myWriter struct {
}

func (w *myWriter) Write(p []byte) (n int, err error) {
	fmt.Println("writhe in")
	return
}

type myWriter1 struct {
	myWriter
}

func main() {
	// 检查 *myWriter 类型是否实现了 io.Writer 接口
	var _ io.Writer = (*myWriter)(nil)

	// 检查 myWriter 类型是否实现了 io.Writer 接口
	/*	var _ io.Writer = myWriter{}*/

	var tmp interface{} = &myWriter1{}
	_, ok := tmp.(io.Writer)
	fmt.Println(ok) //true

	var tmp1 interface{} = myWriter1{}
	_, ok1 := tmp1.(io.Writer)
	fmt.Println(ok1) //false

	var tmp2 interface{} = myWriter{}
	_, ok2 := tmp2.(io.Writer)
	fmt.Println(ok2) //false

	var tmp3 interface{} = &myWriter{}
	_, ok3 := tmp3.(io.Writer)
	fmt.Println(ok3) //true
}