![heck008 · Digital IC / RISC-V / FPGA](./silicon.png)

我是一名电子工程本科生，正在学习数字 IC 设计和计算机体系结构。我喜欢先在仿真里追一遍信号，再把它画成动画，讲给刚入门的同学看。

### 一条指令怎样变成电路里的动作？

我在[一生一芯](https://ysyx.oscc.cc/)里用 Verilog 搭 RISC-V 处理器，也参与了用 SpinalHDL 实现五级流水线 CPU 的课程项目。调试时，我会在 Verilator 的仿真波形里追一条指令，看它在哪一拍停住，什么时候拿到数据，最后写回了什么。

<details>
<summary><b>动手看一眼</b> · 把 ADD 变成 SUB，要改哪一位？</summary>

在 RV32I 里，保持三个寄存器不变，把下面两条指令按字段排齐。

```text
                 funct7  rs2   rs1   f3  rd    opcode
add x3, x1, x2   0000000 00010 00001 000 00011 0110011
sub x3, x1, x2   0100000 00010 00001 000 00011 0110011
                  ^
```

从最低位 bit 0 数起，差别在 **bit 30**。两条指令都读 `x1` 和 `x2`，都写入 `x3`。如果两个输入分别是 5 和 3，改这一位，写回的结果就从 8 变成了 2。

[看译码动画](https://www.bilibili.com/video/BV1m522zGEb6/) · 片中用一台 8 位教学 CPU 演示同一个原理，指令编码与 RV32I 不同。

</details>

### [芯片显微镜](https://space.bilibili.com/3747591533628982) · 我做的芯片科普短片

- [一层绝缘体隔在中间，栅极怎么控制电流？](https://www.bilibili.com/video/BV1apU5zeE2Q/)　从一只 NMOS 开始。
- [芯片怎么记住一个 1？](https://www.bilibili.com/video/BV1XCUfzZEGw/)　沿着与非门的反馈回路，走到 8 位寄存器。
- [把时间放慢十亿倍，光能跑多远？](https://www.bilibili.com/video/BV1nJSbzdERb/)　用一纳秒理解 CPU 流水线。

### 电路之外

我也在做一款关于失语症的公益叙事游戏。站在熟悉的早餐摊前，你知道自己想吃什么，却一时说不出来。你可以伸手指一指，把零散的词连起来，也可以示意对方再等几秒。
