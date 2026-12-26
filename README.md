<img src="./assets/banner-scifi.svg" alt="SIQYKA · 初号机紫绿配色未来 HUD 环形仪表盘横幅" width="1200" />

# STELLAR TERMINAL // SIQYKA

**我是 shiqyka——DSH 插件作者、桌面小工具制造者，一个在深空里做效率工具与摸鱼工程实践的人。**

`shiqyka@stellar-bridge` · SIGNAL LOCKED · 2018-02-24 入港 · 一切工具皆可自造。

## 舰桥概览 // BRIDGE OVERVIEW

| 舰桥席位 | 当前载荷 | 状态 |
| :--- | :--- | :--- |
| 呼号 | `siqyka` / `shiqyka` | 2018-02-24 起航 |
| 主炮 | DSH 插件 | [dsh-ssh-workspace](https://github.com/siqyka/dsh-ssh-workspace) · [dsh-stock-leek](https://github.com/siqyka/dsh-stock-leek) |
| 副炮 | 桌面小工具 | [FNote](https://github.com/siqyka/FNote) |
| 领航日志 | Agent Skills | [skills](https://github.com/siqyka/skills) |
| 通用语言 | JavaScript · TypeScript · Python · React · Tauri 2 · Node.js | 随时待命 |
| 信号口径 | 中文为主，英文只作术语与点睛 | 清晰可读 |

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Tauri 2](https://img.shields.io/badge/Tauri%202-FFC131?style=flat-square&logo=tauri&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

> 为什么这样做：工具得先让自己舒服，才配叫效率工具。

## 舰载系统 // SYSTEMS ONLINE

### 跨星系折跃门 · [dsh-ssh-workspace](https://github.com/siqyka/dsh-ssh-workspace)

![DSH Plugin](https://img.shields.io/badge/DSH-plugin-6b46c1?style=flat-square) ![Node](https://img.shields.io/badge/Node-%E2%89%A520-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Stars](https://img.shields.io/github/stars/siqyka/dsh-ssh-workspace?style=flat-square)

**把 SSH 主机目录直接当 DSH 工作区——用 SSH 的距离，换来本地的手感。**

- SFTP 直通：不手动同步、不挂载驱动、不装第三方文件系统。
- 远端 `ripgrep` / `git` 原生执行，11 个 `ssh_workspace_*` 工具随叫随到。
- 主机密钥指纹确认；凭据 AES-256-GCM 加密；原子写入、CRLF 保真。

> 为什么这样做：远端文件就该留在远端，但手感必须像本地。折跃门只缩短距离，不改写现实。

### 资源雷达与补给舱 · [dsh-stock-leek](https://github.com/siqyka/dsh-stock-leek)

![DSH Plugin](https://img.shields.io/badge/DSH-plugin-6b46c1?style=flat-square) ![Market](https://img.shields.io/badge/market-A%20%2F%20HK%20%2F%20US%20%2F%20ETF-0ea5e9?style=flat-square)

**一个韭菜的自我修养——在会话左下角盯盘，也在悬浮窗里认清自己。**

- 会话左下角大盘指数栏 + 行情悬浮窗；自绘 SVG、零 CDN；npm 包 `@shiqyka/dsh-stock-leek`。
- A股 / 北交所 / 港股 / 美股 / ETF / 指数，分时、K 线、五档盘口、持仓盈亏，红涨绿跌。
- 悬浮窗标题随盈亏变脸：盈利 🍗 加鸡腿（≥3% 🚀 起飞了）；亏损 🍜 关灯吃面（≤−3% 🧘 天台吹风）。

> 为什么这样做：摸鱼也要有仪表盘。行情不走 CDN、不添依赖，信号才够稳。

### 舰载快捷记录仪 · [FNote](https://github.com/siqyka/FNote)

![Tauri 2](https://img.shields.io/badge/Tauri%202-FFC131?style=flat-square&logo=tauri&logoColor=black) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)

**常驻托盘的 Windows 便签——按一下 `Alt + Space`，记录舱即刻开启。**

- 不可见时显示、被遮挡时置前、已在最前时隐藏——一个热键三态切换。
- 内容以 TXT 原子自动保存本机，简单、直接、不打扰。
- TypeScript + Tauri 2 + React。

### 意识上传舱 · [skills](https://github.com/siqyka/skills)

**把这一任领航员的记忆压缩成文档，交给下一任。**

- 一个目录一个 skill。当前挂牌：`session-handoff`——生成 handoff，让新会话读完即接手。
- 特色玩法：把仓库地址原样丢给能执行命令的 AI，让它自己装。
- 换会话不再从零探索，领航日志全程连续。

## 舰桥拓扑 // BRIDGE TOPOLOGY

```text
 ╔══════════════════════════════════════════════════════════════════════╗
 ║                 舰 桥 通 信 拓 扑 // BRIDGE TOPOLOGY                  ║
 ╚══════════════════════════════════════════════════════════════════════╝

   远端星系   ◀── SSH / SFTP ──▶   dsh-ssh-workspace  [折跃门]
   市场行情   ─── 行情信号 ────▶   dsh-stock-leek     [资源雷达]
   本机便签   ◀── TXT 原子写入 ─   FNote              [快捷记录仪]
   下一任     ◀── session-handoff  skills             [意识上传舱]

              ┌──────────────────────────────┐
              │   siqyka@stellar-bridge      │
              │   SIGNAL LOCKED · NOW ONLINE │
              └──────────────────────────────┘
```

## 航行日志 // FLIGHT LOG

- `2018-02-24` — 舰体入港，GitHub 账号建立。
- `2026` — 主力舰装转向 DSH 生态：SSH 折跃门与资源雷达相继入列。
- `现在` — 舰载系统矩阵运行中：SSH 折跃门、资源雷达、快捷记录仪、意识上传舱。

## 当前航线 // NOW

- 把 SSH 主机变成 DSH 的原生工作区——折跃门继续打磨中。
- 让摸鱼界面更轻、更有趣：自绘 SVG，零 CDN。
- 把终端手感从云端收回本机：FNote 只留一个热键。
- 把经验沉淀成 skill，让下一任领航员不用重新探索。

## 通信频道 // COMMS

**信号走公开仓库——用着顺手，或者哪里硌手，都欢迎来聊。**

- 想跟进某个系统：去对应仓库读 README、开个 Issue。
- 有更好的用法：带上你的场景来，好用的点子往往会变成下一个工具。

---

**星海无垠，先把终端调成自己喜欢的样子——然后，折跃。**

`SIGNAL LOCKED` · see you among the stars
