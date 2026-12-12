---
name: how-to-make-ishii-happy
description: Analyze PowerPoint decks authored by Ishii to identify recurring design choices, or polish an existing deck using those findings. Use when the user supplies Ishii reference slides or asks for Ishii-style PowerPoint formatting.
---

# HowToMakeIshiiHappy Skill

## 从样稿提炼风格

- 逐页渲染样稿，结合幻灯片母版、主题和页面对象核对颜色、字号、字体、对齐、边距和留白。按封面、章节页、正文页、图表页和结尾等实际出现的页面角色比较，记录图表标注、图片裁切和页脚的处理方式。
- 每条规律记录适用页型、样稿与页码、出现范围和例外。优先总结跨演示文稿重复出现的做法。只有一份样稿时，将重复特征标为该演示文稿内的观察。把单页做法和母版默认设置分别记录，保留后续核实的空间。
- 将可复用的规律写入 `references/ishii-style.md`。摘取完成设计所需的属性和证据位置即可。样稿原件及截图仅在用户明确要求公开或上传时才纳入仓库。

## 美化目标演示文稿

- 有风格指南时先读取指南。有新样稿时核对它与已有规律的关系。样稿和指南均缺失时，向用户索取样稿，并把已有的通用排版建议明确标为通用建议。
- 用适用页型的规律调整布局和视觉层级。保留原稿的内容、数据、来源、演讲备注和原有可编辑元素，除非用户要求更改。保存一份新的 PPTX。
- 渲染成品逐页核对文字溢出、遮挡、对齐、可读性以及风格规则的应用。对照原稿核查内容、数据和备注，修复可见问题后复查受影响的页面。
