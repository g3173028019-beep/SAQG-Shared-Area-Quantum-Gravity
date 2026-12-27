<p align="center"><img src="assets/cover.svg" width="100%" alt="SAQG 共享面积量子引力"></p>

[English](README.md) · [短稿](papers/overview/manuscript.pdf) · [长稿](papers/theory/manuscript.pdf) · [下载第七版](https://github.com/g3173028019-beep/SAQG-Shared-Area-Quantum-Gravity/releases/tag/v2026.12.27.7)

# 共享面积量子引力

**第七版 · 2026 年 12 月 27 日 · 两篇论文，共 281 页**

一次光脉冲穿过两间实验室共享的表面。表面恢复原状以后，第二次脉冲还能测出什么？SAQG 从共享面的量子态出发，研究几何、物质和测量装置如何共同记录这段运动。

| 论文 | 阅读 | 源码 |
|---|---|---|
| **01** · [第二次脉冲能测出什么](papers/overview/) | [短稿，15 页](papers/overview/manuscript.pdf) | [LaTeX](papers/overview/main.tex) |
| **02** · [微观自由度、动力学与重整化](papers/theory/) | [长稿，266 页](papers/theory/manuscript.pdf) | [LaTeX](papers/theory/main.tex) |

## 阅读路线

- **两个引力偏振的来源。** 在给定的中性阵列中，闭合通量使五个无迹形变中三个方向在长波下仍有能量代价，另两个方向保留低频张量响应。[短稿 §6.2](papers/overview/manuscript.pdf#page=9) · [长稿 §65](papers/theory/manuscript.pdf#page=197)
- **局域性与因果性。** 直接读取面积余因子时，远处在固定时间窗内仍有响应。改变标架的配准方式并测量潮汐量后，波前外的响应受到指数抑制。两者的物理操作不同。[长稿 §65.9](papers/theory/manuscript.pdf#page=204) · [结论](papers/theory/manuscript.pdf#page=264)
- **面积时钟与反冲。** 在带电螺旋波模型中，把测量装置的反冲纳入共同膨胀生成元，可恢复面积压力并预言额外剪切力。限定正的开度和接收器荷等条件后，瞬时生成元有有限热迹。允许接收器荷取任意大值时，能量失去统一下界。[长稿 §§72–73](papers/theory/manuscript.pdf#page=231) · [稳定性边界](papers/theory/manuscript.pdf#page=240)

[长稿导读](papers/theory/manuscript.pdf#page=4)和[第 77 节](papers/theory/manuscript.pdf#page=261)分列各项结果的假设。一般局部量子约束、共同物理真空及四维紫外完备性仍有待解决。

## 核验与存档

[技术审阅](docs/REVIEW.md) · [编译与完整性](docs/BUILD.md) · [研究记录与 AI 协作](docs/PROVENANCE.md)

[Lean 4.37.1 工程](formal/v6/)对应第六版的部分命题。[第 9 节记录](formal/v6/checks/SECTION-09.md)和[第 17 节勘误](docs/ERRATUM-17.md)沿用旧版编号。第七版新增推导尚未形式化。

[第六版修订稿](https://github.com/g3173028019-beep/SAQG-Shared-Area-Quantum-Gravity/releases/tag/v2026.12.21.6.1) · [辐射与信息回收专题](papers/return/) · [时钟专题](papers/clock/) · [散射专题](papers/scattering/)。辐射专题也已编入长稿第八部分。
