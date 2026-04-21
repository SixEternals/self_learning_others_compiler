# 编译器项目说明

本文档记录当前目录下已拉取的几个编译器相关开源项目，以及它们之间的对应关系。

## 目录

- `nncase`
- `megakernels`
- `mirage-mpk`

## 1. nncase

- 本地目录：`./nncase`
- 上游仓库：<https://github.com/kendryte/nncase>
- 项目简介：`nncase` 是一个面向 AI 加速器的神经网络编译器。
- 仓库创建时间：2018-04-04
- 说明：这个项目不是 2025 年新出现的项目，而是一个较早开源、目前仍在持续维护的编译器项目。

## 2. megakernels

- 本地目录：`./megakernels`
- 上游仓库：<https://github.com/HazyResearch/Megakernels>
- 项目简介：这是一个名称直接对应 `Megakernels` 的开源项目，README 中包含编译 megakernel 和运行低延迟 Llama demo 的说明。
- 仓库创建时间：2025-05-27
- 说明：如果你说的 `megakernel` 指的是项目名本身，那么这个仓库最直接对应。

## 3. mirage-mpk

- 本地目录：`./mirage-mpk`
- 上游仓库：<https://github.com/mirage-project/mirage/tree/mpk>
- 对应仓库：<https://github.com/mirage-project/mirage>
- 使用分支：`mpk`
- 项目简介：Mirage MPK 的 README 明确写的是 “Mirage Persistent Kernel: Compiling LLMs into a MegaKernel”，定位是 compiler and runtime。
- 仓库创建时间：主仓库创建于 2024-05-08，`mpk` 分支对应的 MPK 说明在 README 中标注为 2025/06 发布。
- 说明：如果你说的 `megakernel` 更偏向“编译器相关的新项目”，那么这个仓库很可能更接近你的目标。

## 为什么拉了两个 megakernel 相关仓库

检索后发现有两个都比较符合描述：

1. `HazyResearch/Megakernels`
   - 名称完全对应
   - 是 2025 年出现的新项目

2. `mirage-project/mirage` 的 `mpk` 分支
   - README 明确写到 “Compiling LLMs into a MegaKernel”
   - 更强调 compiler/runtime 属性

为了避免漏掉你真正想要的项目，两个都已拉取。

## 当前状态

- `nncase`
  - 分支：`master`
  - 最新提交：`99431d9db`
- `megakernels`
  - 分支：`main`
  - 最新提交：`7309cec`
- `mirage-mpk`
  - 分支：`mpk`
  - 最新提交：`8cc406e`

## 参考来源

- <https://github.com/kendryte/nncase>
- <https://github.com/HazyResearch/Megakernels>
- <https://github.com/mirage-project/mirage/tree/mpk>
- <https://raw.githubusercontent.com/mirage-project/mirage/mpk/README.md>
