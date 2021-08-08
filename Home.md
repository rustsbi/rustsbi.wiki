## RustSBI: RISC-V指令集监管者模式二进制接口Rust语言实现
### 简介
`RustSBI`项目源于`2020年清华操作系统夏令营`，旨在使用`Rust`语言编写RISC-V指令集中的[SBI](https://github.com/riscv/riscv-sbi-doc)实现，支撑上层系统软件比如操作系统的运行。在国际SBI实现列表中获得[编号四](https://github.com/riscv/riscv-sbi-doc/blob/master/riscv-sbi.adoc#39-sbi-implementation-ids)。  
### 模块式开发
`RustSBI`以依赖库和二进制项目两种形式呈现，该项目是依赖库。针对具体RV硬件平台，会分别有具体的具体实现项目。目前我们提供了`qemu`和勘智`k210`两个平台的参考实现：  
* [rustsbi-qemu](https://github.com/rustsbi/rustsbi-qemu)
* [rustsbi-k210](https://github.com/rustsbi/rustsbi-k210)

具体平台实现可以由芯片或者SOC产商或者开源社区提供，作为底层支持软件的一部分。

### Features
* RISC-V指令集下支持操作系统运行的多功能且可扩展的底层运行时
* 兼容0.2版本的[SBI标准](https://github.com/riscv/riscv-sbi-doc)
* 实现了大部分[OpenSBI](https://github.com/riscv/opensbi)中的功能(有些功能自主选择不支持)
* 附带SBI标准的测试框架
* 对不同的RV硬件平台有很好的兼容性
* 纯使用Rust语言实现

### TODO
* 全志哪吒开发板平台支持
* HiFive Unleashed 开发版平台支持
* SBI标准的更多拓展功能

### Q&A
1.RustSBI可不可以用于C语言编写的操作系统？

当然可以。RustSBI严格遵循SBI标准，可以支持任何系统编程语言。

如果你的内核支持其他SBI实现比如bbl，OpenSBI，那么它也能支持RustSBI。

### 文档
* [Rust in Embedded World](https://www.yuque.com/chaosbot/rust_magazine_2021/biydon), Jan 2021
* [rCore Operating System Lab Final Report](https://github.com/luojia65/rcore-os-blog/blob/master/source/_posts/os-report-final-luojia65.md), Aug 2020
* [Design and Implementation of RustSBI](https://github.com/luojia65/DailySchedule/blob/master/2020-slides/RustSBI%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0.pdf), Dec 2020
* [The Rust Embedded System Development](https://github.com/luojia65/DailySchedule/blob/master/2020-slides/Rust%E5%B5%8C%E5%85%A5%E5%BC%8F%E5%BC%80%E5%8F%91.pdf), Dec 2020
* [Operating Systems on Rust and RISC-V](https://github.com/luojia65/DailySchedule/blob/master/2020-slides/Rust%E8%AF%AD%E8%A8%80%E4%B8%8ERISC-V%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F.pdf), Aug 2020

### 关于平台实现
* 本项目应该作为一个依赖库，结合某个具体硬件平台的Rust嵌入式支持库，去实现具体平台的RustSBI实现
* 我们欢迎开源社区的朋友们来贡献代码，拓展RustSBI的多平台支持，无论是FPGA还是经过流片的芯片还是模拟器，你们的PR我们都欢迎！

### 开源协议
本项目支持双开源协议：  
* MIT license ([LICENSE-MIT](LICENSE-MIT) or [http://opensource.org/licenses/MIT](http://opensource.org/licenses/MIT))
* Mulan PSL v2 ([LICENSE-MULAN](LICENSE-MULAN) or [https://opensource.org/licenses/MulanPSL-2.0](https://opensource.org/licenses/MulanPSL-2.0))

Documents from RISC-V SBI Specification are used in this project. These documents are (C) RISC-V Founcation 
under Creative Commons Attribution 4.0 International License (CC-BY 4.0).
The full license text is available at https://creativecommons.org/licenses/by/4.0/.
