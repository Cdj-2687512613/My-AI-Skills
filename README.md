# 个人 AI 技能库

在 Codex 输入 $ 选择已安装的技能。建议从以下三个入口开始。

| 入口 | 用途 |
| --- | --- |
| $grill-me | 讨论方案，逐轮追问。依赖 grilling |
| $grill-with-docs | 在访谈中维护术语表和重要架构决策。依赖 grilling 和 domain-modeling |
| $grill-business | 中文业务访谈，比较成本、风险和验收条件，整理需求草案。可单独使用 |

例如「$grill-business 帮我设计店铺利润日报，先确认退款和广告费口径，暂不编码」。

## 从私库同步到 Codex

在每台电脑上用有仓库读取权限的账号授权 Git。无需 GitHub Desktop。把下面这段发给 Codex。

> 请用 skill-installer 从 Cdj-2687512613/My-AI-Skills 的 main 分支安装 skills/grill-me、skills/grilling、skills/grill-with-docs、skills/domain-modeling 和 skills/grill-business 到个人技能目录。先看文件，如有同名技能先比较并备份，只更新本仓库管理的版本，保留本地修改。检查五项是否能识别。

以后更新时再发送同一指令。仓库更新不会自动改写本机。安装器默认跳过或拒绝已存在的目录，更新时应先下载到临时目录再比较。若客户端没有 Skill 工具，可要求 Codex 直接读取对应依赖的 SKILL.md，按其流程执行。若技能列表未刷新，重新打开 Codex。

## 来源

除 grill-business 为中文定制外，四项原版技能取自 [Matt Pocock 的仓库](https://github.com/mattpocock/skills/tree/349eb107553f051004ac8fb48323ba4e0e804193/skills)，保留 MIT 授权，见 LICENSE-Matt-Pocock。原版 grilling 会要求用子代理查证事实，请按当前环境权限使用。请勿提交账号密钥或业务原始数据。
Codex 适配说明：grill-me 与 grill-with-docs 两个入口去掉了不兼容的元数据字段，改为读取依赖指令，保留原有手动触发策略。首个提交保存了原始入口。
