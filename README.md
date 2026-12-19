# CH347 I²C Tools for Windows

用 CH347 在 Windows 命令行上做 I²C 调试。这个项目移植了 `i2c-tools` 的三个工具，适合先确认设备是否应答，再按其数据手册读写寄存器。

| 我想做什么 | 工具 |
| --- | --- |
| 扫描应答地址 | `i2cdetect.exe` |
| 读取寄存器内容 | `i2cdump.exe` |
| 写指定寄存器 | `i2cset.exe` |

## 从最小检查开始

1. 按 [Windows 构建与使用教程](https://blog.csdn.net/qq_43010294/article/details/151619825) 配置 CH347 驱动并编译本仓库。
2. 核对 SDA、SCL、GND、电平和上拉。先连接一个已知地址的测试外设，用 `i2cdetect` 确认应答。扫描没有结果时，先核对地址是 7 位地址还是包含读写位的地址字节。
3. 查目标芯片手册再使用 `i2cdump` 或 `i2cset`。读取也可能影响部分设备状态；不要在未知或正在运行的设备上盲目扫寄存器或写入。

[源码](src) · [CMake 工程](CMakeLists.txt) · [许可证](LICENSE)


[更多 OpenChipLab 工具](https://github.com/OpenChipLab)
