## 所需硬件

只需一个STM32F103C8T6核心板（淘宝8元左右），烧写程序后用连接USB即可。
![stm32](img/stm32.png)

## 编译好的二进制文件

[Releases](https://github.com/shuai132/ScopeGUI/releases)

包含macOS、Win32、Linux 和 STM32F103C8二进制文件

```text
ScopeGUI:     Linux
ScopeGUI.app: macOS
ScopeGUI.exe: Windows
ScopeMCU.bin(hex): STM32F103C8Tx
```

## 截图（不一定是最新的，更新见最后章节）

* 1kHz的测试信号（一）
![image](img/1kHz_5kFs_2048Fn.png)

* 1kHz的测试信号（二）
![image](img/1kHz_5kFs_512Fn.png)

* 空气中的50Hz信号(用手摸着PA0)
![image](img/50Hz.png)

## 编译环境:

可参考: [CI](https://github.com/shuai132/ScopeGUI/blob/master/.github/workflows/build.yml)

在macOS和Ubuntu下编译比较容易，Windows使用MinGW，链接如下:
* [CMake](https://cmake.org/download/)
* MinGW [i686-8.1.0-release-posix-dwarf-rt_v6-rev0.7z](https://nchc.dl.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/8.1.0/threads-posix/dwarf/i686-8.1.0-release-posix-dwarf-rt_v6-rev0.7z)

## 更新说明

* 2019-12-09 FFT x坐标的刻度值自动定位到合适的位置
![](img/2019-12-09.png)

* 2019-12-09-2 AMP x坐标增加刻度值和鼠标悬停点高亮信息
![](img/2019-12-09-2.png)
