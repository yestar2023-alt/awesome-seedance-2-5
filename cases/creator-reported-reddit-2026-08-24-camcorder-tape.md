# CR-76｜早期数码摄像机家常录像：30 秒拟真瑕疵测试

> **证据等级：** `creator-reported`。u/Few-Profession421 在公开 Reddit 原帖嵌入成片，并在同帖评论完整公开 prompt，明确称使用 Seedance 2.5；这不是字节官方发布，也没有独立复现。
>
> **模型/版本：** Seedance 2.5（作者声明）；**模式：** Text-to-video（prompt 未引用上传素材）；**Prompt 状态：** `full`；**发布日期：** 原帖页面仅显示相对时间，未给出可稳定引用的绝对日期；**验证日期：** 2026-08-24；**证据截止日：** 2026-08-24。

- **作者**：u/Few-Profession421
- **效果视频与原始来源**：[Reddit 原帖（含嵌入成片与完整 prompt）](https://www.reddit.com/r/generativeAI/comments/1vlact6/i_asked_seedance_25_to_fake_a_lost_early2000s/)
- **参考素材用途**：未披露，且 prompt 中没有 `@image` / `@video` 标记；不能据此推定使用了参考资产。
- **公开生成说明**：作者称此条以描述“相机行为”而非逐镜头电影化语言来测试 30 秒人物身份与衣着持续性，并称没有手工关键帧或动画。原帖未公开 seed、比例、分辨率、生成次数、项目文件或可下载母版。

## 公开 prompt（`full`）

```text
Create a 30-second ultra-realistic candid home-video sequence of a young Korean woman in her early 20s living an ordinary late morning in a quiet Korean residential neighborhood.
SUBJECT:
Young Korean woman, natural everyday appearance, realistic skin texture, minimal makeup, black wavy hair in a messy side ponytail with wispy bangs. Faded charcoal-grey sleeveless crop top, loose high-waisted light-wash jeans, black canvas sneakers, simple black cord necklace. Warm, relaxed personality. Keep her face, body, hairstyle, clothing, and appearance perfectly consistent throughout.
SETTING:
Authentic Korean residential neighborhood — narrow concrete alleys, low-rise homes, small terraces, potted plants, laundry lines, bicycles, utility poles, overhead wires and mature trees. Quiet, lived-in atmosphere. No shops, advertisements, crowds, cafés, or commercial activity.
VISUAL STYLE:
Ultra-realistic documentary home-video footage from an early-2000s consumer DV camcorder. Imperfect handheld operation, natural camera shake, awkward framing, occasional reframing, autofocus hunting, slight lens breathing, exposure pumping between sunlight and shade, subtle motion blur, mild rolling shutter, faded colors, soft contrast, slight digital compression and sensor noise. No stabilization, no cinematic camera moves, no modern color grading.
Everything must feel genuinely captured, not AI-generated.
TIMELINE:
00:00–00:05 — Outside her small house, she sits on a low concrete wall adjusting her messy ponytail. Wind moves loose strands of hair. She casually smiles while the camera struggles to lock focus.
00:05–00:10 — She walks into a narrow residential alley. A stray cat approaches. She crouches naturally, pets it and gently feeds it. Autofocus shifts imperfectly between her face and the cat.
00:10–00:15 — In a small front yard, she hangs laundry on a clothesline. Fabric moves naturally in the breeze while sunlight and cloud shadows subtly change the exposure.
00:15–00:20 — She sits on a quiet terrace with a simple ceramic coffee cup, casually watching the neighborhood and brushing loose hair behind her ear. Handheld side angle with natural camera drift.
00:20–00:25 — Close side profile. Someone off-camera casually greets her. She turns, smiles warmly, raises her hand and naturally says, “Annyeong.” The camera reacts slightly late.
00:25–00:30 — She walks slowly down a tree-lined residential lane holding her coffee. She notices the camera, gives a small genuine smile, then looks away and continues walking. The recording abruptly cuts to black mid-motion like an old camcorder being switched off.
AUDIO:
Only authentic location sound: birds, distant motorcycles, light wind, rustling leaves, faint neighborhood chatter, cat sounds, footsteps on concrete, laundry moving on the clothesline and subtle residential ambience. Natural Korean speech only. No music, narration, cinematic sound effects, or artificial sound design.
GOAL:
Make it feel like a forgotten personal home video from the early 2000s — intimate, spontaneous, imperfect, warm, mundane and deeply believable. Prioritize realistic human motion, natural facial expressions, physical interaction, environmental detail and consistent identity over cinematic beauty.
```

## 可观察结果与复现步骤

- **可观察结果**：原帖的嵌入视频是本案例唯一的公开成片证据。作者称其观察到 30 秒内人物身份、发型和服装保持稳定，并特别评价自动对焦迟滞、曝光呼吸和随手构图；这些均为作者主张，尚未独立复现或量化。
- **复现级别：** `documented`。准备一名明确成年的原创虚构人物与非私密、可合法使用的街区设定；将完整 prompt 提交到可明确选择 Seedance 2.5 的入口；保留原有 30 秒时间线和“仅环境声”限制；逐段检查人物身份、猫与咖啡杯的连续性、韩语口型、镜头瑕疵是否变成不可控失真，并记录实际入口、比例、seed、生成次数和失败片段。

## 限制与风险

- 原帖没有公开参数、输入日志或原始视频文件，不能确认平台包装层、采样设置或结果是否可稳定复现。
- 拟真“家常录像”可能被误认为真实私人记录。不得使用真实人物肖像、真实住址/邻里或未经许可的声音；发布时应明确标注合成媒体。
- 成片仅在原 Reddit 帖播放；本仓库不下载、镜像或再发布第三方视频。

## 编辑结论

该案例的价值在于把“相机故障感”拆成对焦、曝光、滚动快门和临时构图等可测试约束，而不是把这些词当作泛化滤镜。适合用来检查长时长拟真素材的持续性与合成媒体披露边界。
