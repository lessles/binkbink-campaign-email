# BinkBink 活动邮件 Skill

用 Codex 设计和制作活动营销邮件。适用于创作者挑战、节日活动、产品上线和老用户邀回。方法来自 BinkBink 的圣诞游戏创作挑战，可以按不同活动替换文案、视觉风格和转化目标。

- 从读者要做的动作倒推邮件主题、预览文案、首屏和 CTA。
- 在第一轮设计中试动效，预览它对奖励、玩法和按钮的强调效果。
- 在邮件平台导入时核对布局、链接、UTM 和实际收件效果。

## 安装到 Codex

下载此仓库，解压后把里面的 `binkbink-campaign-email` 文件夹复制到 `~/.agents/skills/`。Windows 上对应 `%USERPROFILE%\.agents\skills\`。安装后的文件结构应为 `~/.agents/skills/binkbink-campaign-email/SKILL.md`。如果技能没有出现在列表里，重启 Codex。

也可以把这个文件夹放到团队仓库的 `.agents/skills/`，供该项目使用。

## 调用示例

> 用 `$binkbink-campaign-email` 为周年庆做一封活动邮件，先给出三个主题与首屏方向，再用动效预览其中一个方案。

把本次活动的受众、目标、规则、素材和链接一并提供给 Codex，方便它形成贴合活动的草稿。

## 文件

- [Skill 主文档](binkbink-campaign-email/SKILL.md)
- [圣诞案例和换主题示例](binkbink-campaign-email/references/christmas-case.md)
- [邮件平台导入和验收](binkbink-campaign-email/references/email-delivery.md)
