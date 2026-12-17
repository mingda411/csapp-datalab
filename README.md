# CS:APP Data Lab

CS:APP 第三版 Data Lab 自学记录，2026-12-17 在 WSL2 Ubuntu 下复测。

- [bits.c](bits.c) 包含 13 道题的实现，涉及位运算、补码和 IEEE 754 单精度浮点数。
- `dlc -e bits.c` 通过规则检查，`btest` 得分 36/36。

## 复测

从 [CMU 实验页](https://csapp.cs.cmu.edu/3e/labs.html) 下载 Data Lab 的 Self-Study Handout，在新解压的实验目录中用本仓库的 `bits.c` 替换模板，再运行以下命令。需要支持 32 位编译的 GCC 环境。

```sh
make btest && ./dlc -e bits.c && ./btest
```
