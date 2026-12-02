# Darts practices counter

飞镖固定套路练习记录器，单文件 PWA，iPad / 手机浏览器直接用。

打开：https://gordoncheunghk.github.io/darts-routine/

## 练什么

- **Doubles** 21 个：D20 D10 D5 D19 D18 D9 D17 D16 D8 D4 D2 D1 D15 D14 D7 D13 D12 D6 D3 D11 DBULL
- **Triples** 21 个：T20 → T1 → BULL
- **单倍 · 大格**（外圈大块）21 个：S20 → S1 → BULL（25 外牛）
- **单倍 · 小格**（内圈小块，i = inner）21 个：S20i → S1i → DBULL（50 内牛）

**命中制**：每个号一直投，投到命中 N 次才换下一个号（预设 1/2/3，也可自定义 3–100），MISS 不换号。想提前跳走按「跳过」。
记命中 / 未命中，算命中率、每号平均镖数、最长连中、每号用时。

## 功能

- 每镖一个 HIT / MISS 大按钮，拇指盲操
- 暂停 / 继续计时；暂停中点 HIT 或 MISS 会自动继续计时并记下该镖
- 撤销（跨号码回退）、跳过当前号
- 历史自动存档：每场结束立即写入本机，📚 可回看任何一场、重新导出单场 .md
- 「未归档」提示：练完还没导进 vault 的场次会标黄，一键导出成一个归档 .md
- **Cricket 号快选**：本场号码右上按「Cricket」直接选 20·19·18·17·16·15 + Bull，并按当前练习类型自动换成 D／T／S（三倍的 Bull 用 DBULL）
- 三倍序列末尾多了 DBULL（Cricket 的 Bull），全选是 21 个
- 选号：点一下取消 / 恢复，也能一键全选 / 全撤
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
hits_per_target: 3
targets: 21
avg_darts_per_target: 5.2
duration: 14:22
hit_rate: 67%
---

# Doubles 练习 — 2026-12-02 19:05

**总命中率** 50%（42/84 镖）　**每号平均** 4.0 镖　**最长连中** 2 镖　**总用时** 14:22

| # | 目标 | 镖 | 中 | 命中率 | 最长连中 | 用时 |
|---:|:---:|---:|---:|---:|---:|---:|
| 1 | D20 | 4 | 3 | 75% | 2 | 0:41 |
```

数据只存在设备本地，不上传任何服务器。
