# today-renewal-tracker

```yaml
skill: renewal-tracker
repo: https://github.com/AlibabaDamo888/today-renewal-tracker
for: Today (todayai.cn) local skill
category: legal
what: "订阅续约台账：记下合同名、续约日、取消通知截止日（提前几天、自然日还是工作日），查近 90 天要到期的、有没有错过取消窗口。"
use_when:
  - "问「最近有哪些合同要到期续约」"
  - "怕又漏掉取消窗口"
  - "把新签的 SaaS 记进台账"
not_for:
  - "判断续约好不好"
  - "自动发邮件给供应商"
triggers:
  - "最近什么要续约"
  - "有没有快到期的合同"
  - "提醒我取消窗口"
  - "把这份合同加进续约台账"
skill_path: ~/.today/skills/user/renewal-tracker/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-renewal-tracker.git ~/.today/skills/user/renewal-tracker
commands:
  - "读 references/upstream-skill.md 的完整流程（anthropics/claude-for-legal）"
input: "合同续约条款；或问「最近什么要续约」"
output: "续约台账 + 临期提醒清单"
runtime: "纯提示词；可写文件"
upstream: https://github.com/anthropics/claude-for-legal
upstream_stars: "10348"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)（2026-12-28：10348 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-renewal-tracker.git ~/.today/skills/user/renewal-tracker
```

「把这份合同记进续约台账，提前 30 天通知」，或问「最近 90 天有什么要续」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/renewal-register.yaml
references/upstream-skill.md
```

## 致谢

- 上游：[anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal)

## 许可证

Apache-2.0，见 `LICENSE`。
