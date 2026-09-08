# CR-78｜表演指令审计 B：可见动作全部出现但时序漂移

> **证据等级：** `creator-reported`。FlyAIgh 在同一公开审计页发布了第二条 Seedance 2.5 成片、完整 prompt、逐帧判读和运行设置；未由字节或第三方独立复现。
>
> **模型/版本：** Seedance 2.5（作者记录）；**模式：** Text-to-video；**Prompt 状态：** `full`；**运行日期：** 2026-08-29；**发布日期：** 2026-09-01；**验证日期：** 2026-09-08；**证据截止日：** 2026-09-08。

- **作者**：FlyAIgh
- **效果视频与原始来源**：[原始审计页（含未剪辑 Run B 与逐帧样本）](https://www.flyaigh.com/blog/guide-ai-video-acting-directions)
- **参考素材用途**：无参考图；作者记录为 720p、16:9、文生视频、8 秒、第一次也是唯一一次运行。
- **公开生成说明**：作者称 Run B 消耗 122 credits；没有重新生成、裁切或调色。源文件无音轨，prompt 也明确不要对白与音乐。

## 公开 prompt（`full`）

```text
Close-up on a woman in her thirties beside a window, warm afternoon light, shallow depth of field. She is smiling as she reads a letter held below frame. Her eyes move down one line and the smile fades from her face; her mouth settles flat, her gaze goes still. She lowers the letter slowly, breathes out, blinks twice, and turns to look toward the window. Quiet and restrained. No dialogue, no music.
```

## 结果与复现

- **可观察结果**：作者以 0.5、2.2、3.2、3.9、5.2、7.2 秒的样本帧核对六项可见动作：阅读时微笑、笑容消退、嘴角变平、放下信、呼气、眨眼、转向窗边均出现。时序并不完全遵循文本：呼气约在 3.9 秒提前，放下信约在 4.5–5.5 秒出现；“眨两次”表现为约 1.5 秒的长闭眼而非两次分开的眨眼。
- **复现级别：** `documented`。设 Seedance 2.5 为 720p、16:9、8 秒、无参考素材；原样提交 prompt，保留原文件并按作者六个时间点取帧；将“是否出现”与“是否按序且按次数出现”分开记录。原作者未公开 seed，复现需自行记录。

## 限制与风险

- 一次运行不构成可靠性或提示词遵循率的统计证据。
- 审计页以帧取样评估视觉动作，不能据此评价未公开的音频、长时长稳定性或口型表现。
- 成片仅嵌入原审计页；本仓库不下载、镜像或再发布第三方视频。

## 编辑结论

将情绪拆成可见动作可以提升可审计性，但“出现”不等于“按时、按次数出现”。需要节奏、闪烁次数或镜头接点的项目，应把时间顺序列为交付验收项。与 [CR-77](./creator-reported-2026-09-01-acting-audit-inner-state.md) 对照可见，内在描述更难被可靠验收。
