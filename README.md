# 把游戏特效“拿出来”

### FFXIV 地面特效的分层录制与色彩合成

**Extracting Game Visual Effects: Layered Capture and Color Compositing in FFXIV**

![Version](https://img.shields.io/badge/Version-1.0-blue)
![Language](https://img.shields.io/badge/Language-简体中文-lightgrey)

## 研究简介 | About

本研究探讨如何从《最终幻想 XIV》的游戏渲染过程中提取独立特效素材，并在外部图形软件中重建接近游戏原生观感的合成效果。

通过对游戏渲染、混合模式、色彩映射及视频编码的实验分析，建立了一套基于相乘层与相加层的特效提取和合成方法。

This technical report investigates the extraction of standalone visual effects from the rendering pipeline of FINAL FANTASY XIV, and their reconstruction in external compositing software.

The study explores a two-layer compositing model, draw-call identification, color mapping, and practical video encoding workflows.

## 阅读论文 | Read the Report

**[下载 PDF / Download PDF](./FFXIV-VFX-Research-1.0.pdf)**

- 版本 / Version：1.0
- 日期 / Date：2026-12
- 作者 / Author：佚名 / Anonymous
- 语言 / Language：简体中文 / Simplified Chinese

## 主要研究内容 | Research Topics

- 双层特效混合模型 / Two-layer compositing model
- 黑白灰底板测量与验证 / Multi-background measurement and validation
- 特效绘制识别 / Draw-call identification
- 游戏渲染与色彩映射 / Rendering and color mapping
- 外部软件色彩合成 / External compositing workflows
- 视频编码与素材交付 / Video encoding and asset delivery

## 研究边界 | Scope and Limitations

本文结论基于有限场景、地面预览类特效及特定软件环境下的实验。文中明确区分数学原理、已验证结论、推论和尚未验证的假设。

This report is based on a limited set of experiments. Mathematical principles, verified observations, inferences, and untested hypotheses are explicitly distinguished.

## 勘误与交流 | Feedback

欢迎通过 Issues 提交技术讨论、勘误及研究建议。

Technical discussions, corrections, and research suggestions are welcome through GitHub Issues.

## 声明 | Disclaimer

本文为独立技术研究报告，使用 AI 工具辅助开发、分析、写作及交叉审阅，不代表 SQUARE ENIX 的官方技术文档。

FINAL FANTASY XIV 及相关游戏画面的权利归其权利人所有。

© 2026 Anonymous.
