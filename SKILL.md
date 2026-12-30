---
name: learn-taste
description: "把你在这次会话里的设计纠正沉淀成规则（带原因）写进 DESIGN.md、项目技能或 lint 检查，下次不再犯同一个错。用户说「把刚才的纠正记下来」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Edit, Write"
---

# learn-taste（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：刚被纠正了「这个不该这样」想记下来
- **用**：攒设计规范
- **用**：把审美偏好变成可执行规则
- **不用**：直接改组件代码
- **不用**：泛泛的写作风格指南

## 怎么做

1. 找出这次会话里的纠正（哪个地方、被改成什么）。
2. 每条提炼成一条规则 + 原因（为什么）。
3. 选落点：DESIGN.md / 项目技能 / lint 检查。
4. 写入并回读确认，说明下次怎么生效。

## 规则

- 每条规则必须带原因。
- 只记有纠正事实的，不编偏好。
- 不动组件代码。
