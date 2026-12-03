# 固定输出格式补充说明

唯一规范模板已直接写在 [SKILL.md](../SKILL.md) 的“必须遵守的输出格式”中。该模板优先于本文件；本文件用于解释不可变格式，不提供替代模板。

## 不可变结构

- 每次输出两份提示词：`PART 1 of 2` 对应成片0–15秒，`PART 2 of 2` 对应15–30秒。
- 每段按固定顺序包含：`subject_definitions:`、`summary:`、`retention_analysis:`、`detailed_description:`、`overall_soundscape:`、`non_diegetic_music:`。
- 两段间恰好一行 `---------`，不表示画面转场。
- Shot 标题必须使用 `[Shot N] At 00:00.000:` 的起始时间格式，不写时间范围。时间属于每段的局部时钟，第二段从零开始。
- 两段都须独立定义主体、参考图职责、`PART RULE:`、`Speaker mapping:`、`SET LOCK -`、相关的大写独立 LOCK、`STYLE TAIL:` 和声音字段。
- 结构标签保持样例拼写和大小写；自然语言镜头内容、旁白和字幕依用户原稿语言填写。无口播仍保留 `Speaker mapping:` 并写明无对白。
- 仅适用的 LOCK 内容随题材变化；不得把汽车、人物、手部限制等示例内容复制到无关任务。

`N/A` 只表示对应声音或参考素材字段没有适用内容。不得把分隔线、字段名或标签解释成 MiniMax API 参数。
