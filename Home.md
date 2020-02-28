Go 设计模式:https://books.studygolang.com/go-patterns/

Go RPC 开发指南:https://books.studygolang.com/go-rpc-programming-guide/

https://doc.oschina.net/grpc?t=56831

protocol buffers: https://www.ibm.com/developerworks/cn/linux/l-cn-gpb/index.html

https://developers.google.com/protocol-buffers/docs/overview

Effective Go:https://bingohuang.gitbooks.io/effective-go-zh-en/content/

Go语言高级编程: https://chai2010.gitbooks.io/advanced-go-programming-book/content/
https://books.studygolang.com/advanced-go-programming-book/

Go语言圣经: https://books.studygolang.com/gopl-zh/index.html

Go语言知识图谱:https://www.processon.com/view/link/5a9ba4c8e4b0a9d22eb3bdf0#map

go run go build go install 命令解释:https://blog.csdn.net/zyz770834013/article/details/78656985

Go中slice作为参数传递的一些“坑”:https://juejin.im/post/5a9f543a6fb9a028cb2d2b91

关于 Go 中 Map 类型和 Slice 类型的传递：https://www.cnblogs.com/snowInPluto/p/7477365.html

使用指针接收器时，值对象自动取指针的奇怪问题:https://gocn.vip/question/1212

Defer:
https://segmentfault.com/a/1190000006823652

https://tiancaiamao.gitbooks.io/go-internals/content/zh/03.4.html

https://qcrao.com/2019/02/12/how-to-keep-off-trap-of-defer/

反射：
https://www.cnblogs.com/dajianshi/p/4220332.html
https://www.cnblogs.com/golove/p/5909541.html

闭包：

一般的函数都有函数名，但是匿名函数就没有。匿名函数不能独立存在，但可以直接调用或者赋值于某个变量。匿名函数也被称为闭包，一个闭包继承了函数声明时的作用域。在Golang中，所有的匿名函数都是闭包。

有个不太恰当的例子，可以把闭包看成是一个类，一个闭包函数调用就是实例化一个类。闭包在运行时可以有多个实例，它会将同一个作用域里的变量和常量捕获下来，无论闭包在什么地方被调用（实例化）时，都可以使用这些变量和常量。而且，闭包捕获的变量和常量是引用传递，不是值传递。

https://www.sulinehk.com/post/golang-closure-details/#%E7%AC%AC%E4%B8%80%E4%B8%AA%E4%BE%8B%E5%AD%90

部分涉及：https://qcrao.com/2019/02/12/how-to-keep-off-trap-of-defer/ 

内存对齐：
http://www.imooc.com/article/269793?block_id=tuijian_wz 

字符串拼接：https://www.flysnow.org/2018/10/28/golang-concat-strings-performance-analysis.html

golang 中 sync.Mutex 和 sync.RWMutex: https://www.jianshu.com/p/679041bdaa39

由浅入深聊聊Golang的sync.Map: https://juejin.im/post/5d36a7cbf265da1bb47da444


go逃逸分析： https://cloud.tencent.com/developer/article/1165660

https://studygolang.com/articles/12444

Go pprof性能调优： https://www.cnblogs.com/Dr-wei/p/11742414.html

https://segmentfault.com/a/1190000016412013

https://www.jianshu.com/p/162f44022eb7

go benchmark:https://www.flysnow.org/2017/05/21/go-in-action-go-benchmark-test.html

go through:https://blog.csdn.net/hzwy23/article/details/82872223

GoGc:https://www.jdon.com/48706

