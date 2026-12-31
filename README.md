# Tech Analysis · 技术分析与仿真建模

🌐 **在线交互门户首页**：https://keyi-zz.github.io/tech-analysis/

本仓库沉淀 AI 算力、推理性能优化、并行切分与大模型仿真建模分析报告，所有新增报告均通过 Pull Request 审阅合入并自动发布至 GitHub Pages 首页。

## 报告目录

| 日期 | 分类 | 报告标题 | 核心结论 | 在线阅读 |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-31 | 微架构与核内流水剖析 | **Atlas 850 (Ascend 950PR) · Decode 极致低时延交互式硬件图谱** | 32 章交互式硬件图谱：完整拆解 8 卡 Atlas 850 (Ascend 950PR) Decode 单层 Stage 1–6 计算流程、512 B 分形与离线 NZ 搬运、112 MiB L2 驻留/旁路、跨卡 Direct-UB PULL 通信、片上 CV 直通与 FP8 位平面拆解、40L 持久驻留核与 Markov 5 步融合。 | [在线打开交互报告](https://keyi-zz.github.io/tech-analysis/reports/atlas850-950pr-optimization-atlas.html) · [源文件](reports/atlas850-950pr-optimization-atlas.html) |
| 2026-12-31 | 微架构与核内流水剖析 | **Ascend 950PR 主模型单层 Decode 执行时间流水剖析图 × 100% 闭环 MBU 总账** | 基于 8×Ascend 950PR（TP8 · M=6 · 127k 稳态）无 Profiler 核内周期打点与驻留主核源码微架构推演，升级为 **5 条独立硬件泳道**（AIC MTE2 GM→L1 / AIC Cube / AIV MTE2 GM→UB [`6.65 µs/层`] / AIV Vector / UbMem 握手与同步），计算与搬运 100% 分离、4 类介质视觉语法与片内 `UB→L1` 零 GM 双轨桥接，覆盖 5 类层场景（3波/4波/8队长段首 S1 64-AIV 3 MiB Gather/9段尾/纯SWA）、仅看激活 A 筛选与 T09 (`+2.64 µs`) / 4 波滞入 W2 (`+3.53 µs`) 实锤，并融合 **T01–T15 + 其他部分 100% 闭环耗时 × 逻辑 MBU 联动总账**（4,679.8 µs 全步闭环、73%–76% MBU） | [在线打开交互报告](https://keyi-zz.github.io/tech-analysis/reports/ascend-950pr-single-layer-timeline.html) · [源文件](reports/ascend-950pr-single-layer-timeline.html) |
| 2026-12-29 | 仿真建模与并行架构 | **Prefill Lab · DeepSeek-V4.1-Flash 256K 低时延仿真** | Ascend 950PR 8 卡 TP8 实测，Prefix Cache 命中率从 90% 提到 95%，引擎时延从 2,319 ms 降至 1,356 ms。交互对比 8–96 卡、并行策略与分块大小的理论下界，16–96 卡软件栈时延为预测。 | [在线打开交互报告](https://keyi-zz.github.io/tech-analysis/reports/dsv41-prefill-lab.html) · [预览图](reports/dsv41-prefill-lab-preview.png) · [源文件](reports/dsv41-prefill-lab.html) |
| 2026-12-24 | 仿真建模与并行架构 | **Ascend 950PR 极致低时延仿真分析：Batch 1–8 × 8–128 卡 TPOT 与吞吐帕累托** | DeepSeek-V4.1-Flash (W4A8 · 128k/1k) 统一 **投5验6 · 接受 3.5** 口径，对比**预期交付**（最低 1.08 ms / 峰值 5,649 tok/s）与**硬件天花板**（最低 0.79 ms / 峰值 7,717 tok/s），附实机冷热 L2 标定、交互 SLA 选型器与 48 格单步微秒拆解 | [在线打开交互报告](https://keyi-zz.github.io/tech-analysis/reports/ascend-950pr-low-latency-scaling.html) · [源文件](reports/ascend-950pr-low-latency-scaling.html) |
| 2026-12-22 | Agent 工程方法论 | **Agent 驱动的性能优化（RSI）实战指南与昇腾 950DT 深度实践** | 两阶段分离 × [Clowder AI（猫咖）](https://github.com/zts212653/clowder-ai)多 Agent 协同 × 秒级热切 × 三道门禁 × 活台账证伪，附 950DT 6 天实战全复盘（690→1,282 tok/s、89 核、八大优化、PR #27451） | [在线打开交互报告](https://keyi-zz.github.io/tech-analysis/reports/agent-rsi-perf-guide.html) · [源文件](reports/agent-rsi-perf-guide.html) |
