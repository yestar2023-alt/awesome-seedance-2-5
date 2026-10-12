# CR-81｜雨夜餐厅情感戏：哭泣、对白与连续性

> **证据等级：** `creator-reported`。原作者在 Reddit 说明使用 Seedance 2.5，公开完整 prompt，并将作品作为托管视频发布。网页检索器只能读取帖文和视频封面，无法播放 v.redd.it 媒体，因此不对完整动作表现作独立判定。
>
> **模型/版本：** Seedance 2.5（作者声明）；**模式：** Text-to-video（帖子未报告参考素材，按公开文字 prompt 暂记）；**Prompt 状态：** `full`；**发布日期：** 2026-10-11；**验证日期：** 2026-10-12；**证据截止日：** 2026-10-12 01:01 +08:00。

- **作者**：u/Livid_Necessary_Real
- **原帖与效果视频**：[Reddit 原帖（含嵌入式视频）](https://www.reddit.com/r/seedance2pro/comments/1x39866/seedance_25_handles_emotional_drama_surprisingly/)
- **参考素材用途**：未报告上传参考图、视频或音频；平台入口和生成次数也未披露。
- **设置**：prompt 写明 30 秒、1080p；画幅比例及是否启用独立音频参数未披露。

## 原始 Prompt（`full`）

```text
Create a 30-second, 1080p ultra-realistic emotional live-action scene inside a rooftop restaurant in Seoul on a rainy evening. A young Korean woman in her early 20s, with long black hair, wearing a fitted pastel-green crop top, blue denim shorts, white sneakers and a delicate silver necklace, arrives to meet her boyfriend. She discovers him kissing another woman beside a rain-covered window. She freezes in disbelief as tears slowly roll down her cheeks.
She approaches him and asks through a trembling voice, “Why would you do this to me?” He nervously tries to explain, but she whispers, “I trusted you.” Overwhelmed by betrayal, she suddenly slaps him once across the cheek. He freezes in shock as she stands there crying, her hand trembling. She looks at him one final time, shakes her head in heartbreak and walks toward the exit. He takes a step after her but stops. She leaves into the rain while the camera remains inside, capturing him standing motionless.
STYLE: Photorealistic live-action, natural handheld camera, realistic skin texture, authentic tears, subtle facial expressions, warm restaurant lights contrasting with cool rainy city lights, shallow depth of field, 24fps. AUDIO: Rain, restaurant ambience, footsteps, trembling dialogue and one sharp slap. No music or narration. NEGATIVE: Fake tears, exaggerated acting, screaming, repeated violence, distorted faces, identity drift, changing outfits, subtitles, logos or watermark.
```

## 结果与复现

- **原帖可见证据**：帖子以托管视频形式发布，页面封面显示雨夜餐厅中哭泣的女性与背景中的亲吻场景。Reddit 媒体直链在自动化 HTTP 检查中返回 403，原帖链接可正常打开并提供内嵌播放器；完整动态表现仍需读者在 Reddit 页面播放核验。
- **作者声称的目标**：克制的面部表情、哭泣、对白、人物一致性，以及暖色餐厅与冷色雨夜的反差。
- **复现级别：** `documented`。在可选择 Seedance 2.5 的入口提交原文；按 prompt 设 30 秒、1080p。由于原作者未公开平台、比例、参考素材、seed 和重试次数，复现时需自行记录这些参数。逐段检查发现、对白、一次耳光和离场是否按 prompt 出现，并单独检查口型与人物一致性。

## 限制与风险

- 使用版本和成片对应关系来自作者自述；没有 API 记录或独立复现。
- 原帖封面能确认题材，不能证明完整视频按时间线执行；不要把作者的目标清单当作已验证的性能结论。
- prompt 包含一次虚构耳光。复用时应明确标注为合成剧情；不得将生成画面冒充真实事件或真实人物。
- 本仓库只保留 prompt 与外链，不下载或镜像视频。
