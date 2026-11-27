# lit-clinical-summary 文献临床数据汇总 Skill

给定医学/临床研究的主题，或用户已提取的数据，产出「逐篇文献临床数据汇总（纵向长表）」——每篇文献一行、含可点击信源链接列，并写入腾讯文档在线表格，方便逐条溯源核对。

## 功能

- **模式 A（整理已有数据）**：用户提供 Excel/Markdown 数据 → 规范化 → 补信源链接 → 腾讯文档
- **模式 B（端到端调研）**：给定主题 → 联网检索文献 → 提取疗效/诊断指标 → 填表 + 链接 → 腾讯文档

## 输出格式

纵向长表（一行 = 一篇文献），默认写入腾讯文档在线表格（Excel 类型），「信源链接」列为原生可点击超链接，并自动开启分享权限。

- 肿瘤治疗类文献：`ID / 原表队列 / 第一作者·申办方 / 年份 / 期刊·注册库 / 适应症·场景 / 干预(对比) / 患者例数 / 研究设计·分期 / 主要终点 / CR / PR / SD / PD / ORR / DCR / PFS / OS / 安全性 / 信源链接 / 备注`
- 诊断类（造影剂/影像等）：自动适配为诊断性能字段（灵敏度 / 特异度 / 准确率 / 廓清数据等）

## 安装（WorkBuddy）

将本目录复制到：

```
~/.workbuddy/skills/lit-clinical-summary/     # 用户级
# 或
{工作区}/.workbuddy/skills/lit-clinical-summary/  # 项目级
```

## 文件结构

```
lit-clinical-summary/
├── SKILL.md            # Skill 主指令
└── references/
    └── schema.md       # 纵向长表字段 schema（含诊断型适配）
```

## 依赖

- 腾讯文档 Connector（tencent-docs，需在 WorkBuddy 中连接）
- 联网检索（WebSearch / WebFetch）

## 示例

```
/lit-clinical-summary 示卓安造影剂的廓清提升诊断效果的具体数据，要求是权威来源
```
