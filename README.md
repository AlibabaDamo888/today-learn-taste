# today-learn-taste

```yaml
skill: learn-taste
repo: https://github.com/AlibabaDamo888/today-learn-taste
for: Today (todayai.cn) local skill
category: design
what: "把你在这次会话里的设计纠正沉淀成规则（带原因）写进 DESIGN.md、项目技能或 lint 检查，下次不再犯同一个错。"
use_when:
  - "刚被纠正了「这个不该这样」想记下来"
  - "攒设计规范"
  - "把审美偏好变成可执行规则"
not_for:
  - "直接改组件代码"
  - "泛泛的写作风格指南"
triggers:
  - "把刚才的纠正记下来"
  - "以后都按这个来"
  - "写进设计规范"
  - "记住这个偏好"
skill_path: ~/.today/skills/user/learn-taste/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-learn-taste.git ~/.today/skills/user/learn-taste
commands:
  - "读 references/upstream-skill.md 的完整流程（emilkowalski/skills）"
input: "本次会话里的设计纠正"
output: "带原因的规则条目并写入文件"
runtime: "纯提示词，可写文件"
upstream: https://github.com/emilkowalski/skills
upstream_stars: "68902"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [emilkowalski/skills](https://github.com/emilkowalski/skills)（2026-12-28：68902 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-learn-taste.git ~/.today/skills/user/learn-taste
```

被纠正后说「把这条记到设计规范里」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[emilkowalski/skills](https://github.com/emilkowalski/skills)

## 许可证

MIT，见 `LICENSE`。
