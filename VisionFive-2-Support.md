## RustSBI在VisionFive 2上的支持现状与技术路线

### 支持现状

RustSBI独立仓库（类似[QEMU](github.com/rustsbi/rustsbi-qemu), [K210](github.com/rustsbi/rustsbi-k210), [D1](github.com/rustsbi/rustsbi-d1)）中目前没有VisionFive 2的支持包。RustSBI下游项目（Oreboot等）提供对VisionFive 2有限的支持。

### 技术堵点

目前支持的技术堵点在于：DDR外设驱动和引导流程不开放。这个问题影响U740、VisionFive 1和VisionFive 2平台。
DDR外设驱动在已有平台上的解决方法：
- QEMU和K210无DDR，不需要编写驱动。
- 全志D1芯片由欧洲Open Source Firmware（OSFW）社区提供基于逆向分析结果的实现。
- SG2002（CV1800B的别名）已经和厂家沟通，得到DDR驱动的C语言源码，重写工作正在进行中。

兼容VisionFive 2平台DDR驱动可能的解决方法是：
- 和厂家沟通，得到DDR手册或DDR驱动源码，在此基础上整理、重写得到Rust语言驱动。
- 逆向分析，基于逆向分析结果，得到DDR驱动。但是此路径得到的驱动功能有限。

针对引导流程，U-Boot软件的编译和使用方法对RustSBI的适配工作没有帮助。RustSBI本身需要作为镜像被SoC芯片的ROM代码识别，才能从Rust语言出发保证引导链的安全性。由此，需要以ROM之后第一阶段镜像的形式启动RustSBI。

### 解决方案

由此，RustSBI在VisionFive 2上可能采用两种技术路线。

1. 独立包模式。在DDR驱动的基础上，编写启动模块（相当于U-Boot SPL）。在启动模块之后，编写RustSBI实现，从而能够SBI直接启动的方式启动简单操作系统。
2. 平替项目。制作和OpenSBI功能相似、引导链兼容的RustSBI实现，从而直接使用OpenSBI生态的引导程序，如U-Boot和EDK II。制作平替项目时，以兼容C语言生态为目标，而不以“适配OpenSBI”为目标。

### 应用场景

RustSBI的VisionFive 2支持可以应用于（包括但不限于）以下场景。

- 高等院校教育教学；
- 高校、科研单位在体系架构、计算机系统和系统安全领域的科学研究；
- 开源软件、高安全性产业界应用。

