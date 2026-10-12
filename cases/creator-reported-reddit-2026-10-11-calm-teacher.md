# CR-82｜冷静教师对抗僵尸学生：多角色动作场面

> **证据等级：** `creator-reported`。原作者明确称使用 Seedance 2.5，公开完整 prompt，并将结果发布为 Reddit 托管视频。抓取器读取到帖子封面和视频链接，但无法播放 v.redd.it 文件，因此本条不声称已逐帧验证动作。
>
> **模型/版本：** Seedance 2.5（作者声明）；**模式：** Text-to-video（未披露参考素材，依公开文字 prompt 暂记）；**Prompt 状态：** `full`；**Prompt 时间线：** 30 秒；**发布日期：** 2026-10-11；**验证日期：** 2026-10-12；**证据截止日：** 2026-10-12 01:01 +08:00。

- **作者**：u/Livid_Necessary_Real
- **原帖与效果视频**：[Reddit 原帖（含完整 prompt 与嵌入式视频）](https://www.reddit.com/r/seedance2pro/comments/1x2tsrk/calm_teacher_vs_zombie_students_made_with/)
- **参考素材用途**：作者未报告参考图、视频或音频输入；模型服务入口、生成次数、分辨率和独立画幅设置未公开。

## 原始 Prompt（`full`）

```text
Cinematic live-action Korean action-comedy short, 16:9, realistic photographic look, bright natural daylight pouring through tall school-corridor windows, soft pastel sage-green and cream walls, pale blue classroom doors, polished grey floor with glossy reflections, slight film grain, smooth stabilized camera with quick punch-in cuts.
Main character: A elegant Korean female teacher with a sleek black low bun, thin round gold-rimmed glasses, small pearl earrings, champagne satin sleeveless blouse, black leather pencil skirt, black sheer tights, black stiletto heels, carrying a navy hardcover book. She is always relaxed and gently smiling, never rushed, never out of breath. Attackers: A crowd of zombie-like students in navy tracksuits and dark uniforms, lurching, crawling and charging down the corridor with blank, snarling faces.
0–5s: Teacher steps out of a classroom door, one hand holding the book, the other casually pushing a charging zombie student aside as he stumbles past. Cut to a close-up profile of her calm smile, glasses catching the light, classroom blurred behind. She raises one finger to her ear with a playful, relaxed gesture while students lie collapsed behind her.
5–12s: Wide shot down the long corridor. A horde of dark-clad zombie students runs toward her while a few already crawl on the floor. She stands still, hugging the book at her side. One zombie lunges; she sidesteps and redirects him with a light palm push so he spins away. Another leans against the wall, dazed.
12–20s: Low-angle shot of her stiletto heels: she kicks one zombie into a handstand-style flip, his body toppling in slow motion. Close-up of a zombie screaming, then her open palm gently stopping his face in the frame. Quick, elegant counters: wrist twist, hip toss, heel tap, all effortless.
20–25s: Wide top-down corridor shot. The whole horde now lies sprawled across the floor in heaps, groaning. She walks back through the door, straightens her blouse, picks up her book from the desk and turns to the class with a warm smile. Subtitle-style line in her mouth: “Now, where were we?”
25–30s: Classroom interior. Students in navy blazers sit at wooden desks, stunned and wide-eyed, a girl with a short black bob in front staring at the teacher. Close-up profile of the teacher in front of the green chalkboard, glasses reflecting window light, giving a calm, gentle, slightly mischievous smile. Slow push-in on her face to end.
Style notes: Comedic contrast: calm, graceful teacher vs chaotic zombie horde. Fight moves are clean and light, no heavy contact. Subtle slow-motion on flips and kicks, then snap back to real speed. Sound: running footsteps, heel clicks, soft whooshes, a playful light jazz groove, quiet classroom ambience at the end.
Negative: no text overlay, no watermark, no gore, no blood, no face distortion, no extra limbs, no cartoon look.
```

## 结果与复现

- **原帖可见证据**：Reddit 原帖明确标注 Seedance 2.5，说明了人物一致性、多角色动作与喜剧反差的创作目标，并含托管视频封面和内嵌播放器。Reddit 媒体直链在自动化 HTTP 检查中返回 403，原帖链接可正常打开；封面不能证明完整 30 秒动作是否都按时间线实现。
- **复现级别：** `documented`。在可选择 Seedance 2.5 的入口原样提交 prompt，使用 16:9；作者未公开分辨率、素材输入、seed、平台或重试次数，需在复现记录中补齐。复核角色服装连续性、走廊与教室切换、群体动作、动作接触及结尾对白。

## 限制与风险

- 单条作者自述和封面不足以验证复杂动作的实际成功率；本案例仅能说明创作者公开了该 prompt 与一条视频链接。
- prompt 包含僵尸题材的虚构打斗，虽明确要求无血腥、无伤口，仍应按虚构合成内容传播，不要伪装为校园真实事件。
- Prompt 中“subtitle-style line in her mouth”措辞不清，且与 negative 中的 “no text overlay” 存在张力；这是值得复现时观察的指令冲突。
- 本仓库仅引用原帖和托管视频链接，不下载或镜像视频。
