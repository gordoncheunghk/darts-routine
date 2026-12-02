# Darts Routine

飞镖固定套路练习记录器，单文件 PWA，iPad / 手机浏览器直接用。

打开：https://gordoncheunghk.github.io/darts-routine/

## 练什么

- **Doubles** 21 个：D20 D10 D5 D19 D18 D9 D17 D16 D8 D4 D2 D1 D15 D14 D7 D13 D12 D6 D3 D11 DBULL
- **Triples** 20 个：T20 → T1

每个号 1–6 镖（常用 2 或 3），记命中 / 未命中，算命中率、最长连中、每号用时。

## 功能

- 每镖一个 HIT / MISS 大按钮，拇指盲操
- 撤销（跨号码回退）、跳过当前号
- 选号：点一下取消 / 恢复
- 练完导出 Markdown：复制或下载 `.md`，放进 Obsidian `vault/darts/daily practice/`
- 跨场次趋势图：全场命中率 / 单个号码，可从已有 .md 导入历史
- 进度存本机 localStorage，刷掉页面不丢

## iPad 安装

Safari 打开 → 分享 → 添加到主屏幕。之后全屏运行、无地址栏。

## 记录格式

```md
---
type: darts-practice
date: 2026-12-02
mode: Doubles
darts_per_target: 3
targets: 21
hit_rate: 67%
---

# Doubles 练习 — 2026-12-02 19:05

**总命中率** 67%（42/63 镖）　**最长连中** 2 镖　**总用时** 14:22

| # | 目标 | 镖 | 中 | 命中率 | 最长连中 | 用时 |
|---:|:---:|---:|---:|---:|---:|---:|
| 1 | D20 | 3 | 2 | 67% | 2 | 0:41 |
```

数据只存在设备本地，不上传任何服务器。
