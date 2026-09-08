# CR-77｜表演指令审计 A：不可见“内心状态”被替换

> **证据等级：** `creator-reported`。FlyAIgh 的公开审计页发布了 Seedance 2.5 单次成片、完整 prompt、帧级判读和运行设置；未由字节或第三方独立复现。
>
> **模型/版本：** Seedance 2.5（作者记录）；**模式：** Text-to-video；**Prompt 状态：** `full`；**运行日期：** 2026-08-29；**发布日期：** 2026-09-01；**验证日期：** 2026-09-08；**证据截止日：** 2026-09-08。

- **作者**：FlyAIgh
- **效果视频与原始来源**：[原始审计页（含未剪辑 Run A 与逐帧样本）](https://www.flyaigh.com/blog/guide-ai-video-acting-directions)
- **参考素材用途**：无参考图；作者记录为 720p、16:9、文生视频、5 秒、第一次也是唯一一次运行。
- **公开生成说明**：作者称 Run A 消耗 77 credits；未重新生成、裁切或调色。两条 prompt 都要求无对白、无音乐，源文件也未携带音轨。

## 公开 prompt（`full`）

```text
Close-up on a woman in her thirties reading a handwritten letter, warm window light from the left, shallow depth of field. She holds a polite smile for someone off-camera. Her eyes drop to one line and the smile stays on her mouth but leaves her eyes; her jaw tightens, she blinks twice, her breath catches. She lifts her gaze past the lens, composed again. Subtle, restrained performance. No dialogue, no music.
```

## 结果与复现

- **可观察结果**：作者的帧级审计记录，0.4 秒仍可见微笑，约 2.0 秒减弱，约 3.4 秒消失，约 4.8 秒抬眼。也就是说，“嘴仍在笑、眼神已失去笑意”这一不可在单帧直接判定的约束没有保留，成片用“笑容消失”近似替代；抬眼则按要求发生。下颚绷紧和呼吸屏住在该分辨率的取样帧中无法可靠判定。
- **复现级别：** `documented`。在可选择 Seedance 2.5 的入口设为 720p、16:9、5 秒、无参考素材；原样提交 prompt；不裁切或调色；至少在 0.4、2.0、3.4、4.8 秒取帧，分别核对笑容与抬眼。记录 seed、实际账单和重试次数（原作者未公开 seed）。

## 限制与风险

- 只有一次运行，不能据此推断成功率或模型的通用表演能力。
- “内心状态”并非可直接从单帧审计的视觉事件；不要把成片近似行为当成对心理状态的验证。
- 成片仅嵌入原审计页；本仓库不下载、镜像或再发布第三方视频。

## 编辑结论

当创作目标需要可验收的表演时，把情绪改写成可见动作比要求“表面与内心相反”更可检查。与 [CR-78](./creator-reported-2026-09-01-acting-audit-visible-actions.md) 配对阅读，可直接比较两种写法的交付边界。
