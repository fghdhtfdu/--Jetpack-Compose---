# 新-Jetpack Compose：从上手到进阶再到高手-百度云网盘资源分享 

学编程获课：jzit.top/22562/

Compose 状态选型：remember、StateFlow、ViewModel 使用对比（上）—— 生命周期与配置变更的底层博弈

在 Jetpack Compose 的声明式 UI 范式下，状态是驱动界面更新的唯一核心。然而，面对 remember、StateFlow 与 ViewModel 这三大状态管理工具，开发者往往容易陷入“杀鸡用牛刀”或“小马拉大车”的选型误区。要做出精准的架构决策，首先必须深刻理解它们在生命周期与配置变更处理上的底层差异。

remember 是 Compose 提供的基础状态缓存机制，其生命周期严格绑定于 Composable 函数的组合（Composition）过程。当 Composable 因状态变化发生重组时，remember 能够确保其包裹的值不被重新计算；但一旦该 Composable 离开组合树，或者发生屏幕旋转等配置变更导致 Activity 重建时，remember 缓存的状态便会彻底丢失。因此，它仅适用于管理纯视觉的瞬时状态，如按钮的按下效果、下拉刷新动画的进度等。

相比之下，ViewModel 作为架构组件中的持久状态容器，其生命周期独立于 UI 组件，能够跨越配置变更（Configuration Change）存活。当屏幕旋转导致 Activity 销毁重建时，ViewModel 实例会被系统自动保留，从而确保业务数据和复杂表单状态不丢失。若需进一步应对进程被系统杀死后的极端重建场景，还可结合 SavedStateHandle 将关键状态持久化到 Bundle 中。

而 StateFlow 并非独立的状态容器，它通常作为 ViewModel 内部的状态载体，用于向 Compose 层暴露可观察的数据流。它结合了协程的特性，天然支持异步数据流的处理与状态的去重更新。理解这三者的生命周期边界，是构建高内聚、低耦合 Compose 应用的第一步。
