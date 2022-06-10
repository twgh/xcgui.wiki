## 一、先获取xcgui库
```
go get github.com/twgh/xcgui
```
## 二、到网盘下载xcgui.dll
[百度云](https://pan.baidu.com/s/1rC3unQGaxnRUCMm8z8qzvA?pwd=1111) , [蓝奏云](https://wwi.lanzoup.com/b0cqd6nkb)

网盘里有64位的和32位的dll，一般选择64位的，go编译的程序默认也是64位的。

xcgui.dll需要和编译出来的程序放在一起，但每写一个程序都重复放的话就很麻烦了。

在开发时我建议把xcgui.dll放到`C:\Windows\System32`目录下，这样就不需要每次都把dll和程序放在一起了。

## 三、开始写代码
刚开始你只需要知道3个包，程序包：`app`、窗口包：`window`、常量包：`xcc`。

## 四、最简单的程序代码
```go
package main

import (
	"github.com/twgh/xcgui/app"
	"github.com/twgh/xcgui/window"
	"github.com/twgh/xcgui/xcc"
)

func main() {
	// 炫彩_初始化, 参数填true是启用D2D硬件加速, 效果更好. 但xp系统不支持d2d, 这时候你就得填false来关闭d2d了
	a := app.New(true)
	// 创建普通窗口, 宽300, 高200, 标题是"xcgui window", xcc.Window_Style_Default是使用默认窗口风格
	w := window.NewWindow(0, 0, 300, 200, "xcgui window", 0, xcc.Window_Style_Default)
	// 显示窗口
	w.Show(true)
	// 运行消息循环, 程序会被阻塞在这里不退出, 当炫彩窗口数量为0时退出
	a.Run()
	// 退出界面库释放资源
	a.Exit()
}
```
## 五、编译程序
```
go build -ldflags="-s -w -H windowsgui"
```
参数解释：`-H windowsgui`会隐藏黑窗口，`-s -w`去除了符号表和调试信息，这样可以减小软件体积。

## 六、界面效果
直接编译后大小为1.61M，使用upx64位压缩后大小变为386K

![运行效果](https://img-blog.csdnimg.cn/2ac6f82e281f448f876d2d51b0c2b688.png#pic_center)

## 七、把dll编译进程序里，运行时写出
先把xcgui.dll放到项目目录里，然后看下面代码：
```go
package main

import (
	_ "embed"
	"os"

	"github.com/twgh/xcgui/app"
	"github.com/twgh/xcgui/window"
	"github.com/twgh/xcgui/xcc"
)

//go:embed xcgui.dll
var dll []byte

func main() {
	os.WriteFile("xcgui.dll", dll, 0666)
	// 炫彩_初始化, 参数填true是启用D2D硬件加速, 效果更好. 但xp系统不支持d2d, 这时候你就得填false来关闭d2d了
	a := app.New(true)
	// 创建普通窗口, 宽300, 高200, 标题是"xcgui window", xcc.Window_Style_Default是使用默认窗口风格
	w := window.NewWindow(0, 0, 300, 200, "xcgui window", 0, xcc.Window_Style_Default)
	// 显示窗口
	w.Show(true)
	// 运行消息循环, 程序会被阻塞在这里不退出, 当炫彩窗口数量为0时退出
	a.Run()
	// 退出界面库释放资源
	a.Exit()
}
```
