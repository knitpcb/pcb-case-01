# PCB 改板案例 01 · 最后一条飞线

**[下载两版 Altium Designer 工程（ZIP）](./PCB-01-DAQ-AD.zip?raw=true)**　·　[看改板过程](https://knitpcb.com/case-ethernet-daq.html)　·　[查看布线前后对比图](https://github.com/knitpcb/knit/blob/main/cases/zh/ethernet-daq.md)

这是一块带千兆网口的六层数据采集板。Knit 辅助布线后，551 条飞线剩下 1 条。最后这 1.5 mm，为什么不能直接拉过去？

## 在 AD 里找到这条线

1. 解压后进入 `02-after`，用 Altium Designer 打开 `41-DAQ_1G_Ethernet.PrjPcb`，再打开 `DAQ_1G_Ethernet.PcbDoc`。
2. 在 PCB Filter 面板输入下方表达式，选中未布线连接并放大到 U15。
3. 沿着 U15 右侧的焊盘依次核对 60、59、58、57 脚。60 和 57 同属 `3V3_ADC`，中间是差分时钟 `ACLK_N` 和 `ACLK_P`。飞线只标出连接关系，沿中心线直连会碰到这两个时钟焊盘。

~~~text
IsConnection And InNet('3V3_ADC')
~~~

## 两份工程怎么对照

| 版本 | 飞线 | 过孔 | 器件 | 焊盘 | 网络 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `01-before` 布线前 | 551 | 0 | 318 | 1,287 | 235 |
| `02-after` 布线后 | 1 | 389 | 318 | 1,287 | 235 |

两份工程的器件位置、朝向和焊盘网络一致。每份各含一个项目、10 张原理图、PCB、封装库和等长表。两个目录内文件同名，请分开打开。

**本例停在补线前，不能直接投板。** 还要补齐供电连接、复核高速线和差分对、完成覆铜，再运行最终 DRC，检查未连接、短路和间距等问题。

<details>
<summary>下载校验与文件说明</summary>

ZIP 的 SHA-256 为 `fa688b86ac2a70949ba02ba862c9ddd99a9d3ea239b09f4243b1e4813de84ab4`。

发布副本已清理本机目录和表格作者信息，同步更新等长表校验值。PCB 的器件、焊盘、网络、走线、过孔及规则数据与对应原工程一致。

</details>
