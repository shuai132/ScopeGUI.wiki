## 所需硬件

只需一个STM32F103C8T6核心板（淘宝8元左右），烧写程序后用连接USB即可。
![stm32](img/stm32.png)

## 编译好的二进制文件

* [ScopeGUI Releases](https://github.com/shuai132/ScopeGUI/releases)  
桌面软件 包含macOS、Windows、Ubuntu
* [ScopeMCU Releases](https://github.com/shuai132/ScopeMCU/releases)  
芯片固件 STM32F103C8二进制bin和hex文件

```text
ScopeGUI:     Linux
ScopeGUI.app: macOS
ScopeGUI.exe: Windows
ScopeMCU.bin(hex): STM32F103C8Tx
```

## 截图

* 1kHz方波（自带的测试信号）
![image](img/1kHz_fb.png)

* 1kHz正弦
![image](img/1kHz_zx.png)

* 1kHz三角波
![image](img/1kHz_sjb.png)

* 空气中的50Hz信号(用手摸着PA0)
![image](img/50Hz_gr.png)

## 编译环境:

可参考: [CI](https://github.com/shuai132/ScopeGUI/blob/master/.github/workflows/build.yml)

在macOS和Ubuntu下编译比较容易，Windows使用MinGW，链接如下:
* [CMake](https://cmake.org/download/)
* MinGW [i686-8.1.0-release-posix-dwarf-rt_v6-rev0.7z](https://nchc.dl.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/8.1.0/threads-posix/dwarf/i686-8.1.0-release-posix-dwarf-rt_v6-rev0.7z)
