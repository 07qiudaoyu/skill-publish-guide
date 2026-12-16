# 技能发布指南

给 agent 用的一个指南技能：教它按 Skill Market 的规范生成 skill 包，并把包提交上去。

## 它替用户做什么

- 按市场要求生成 `skill.json`、`SKILL.md`、`README.md` 三件套
- 附上当前分类表和标签表，生成时直接选
- 优先走 GitHub 上传，连不上就换成上传本地 zip
- 提交之前问用户要不要保留 zip 或仓库

## 装完怎么用

把这个技能装给你的 agent（例如 `skillctl skill install skill-publish-guide --target dsh`），然后直接对它说：

> 帮我做一个 skill，功能是……，然后提交到 Skill Market。

agent 会引导你补包、上传，并提醒你版本还要等管理员审核。

## 适合谁

自己写 skill、想发布到这个市场的人。不需要懂后端，照着技能里的规则填就行。
