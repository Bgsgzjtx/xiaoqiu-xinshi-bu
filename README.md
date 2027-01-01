# 小球心事簿 · 网页版

操作系统实训课程项目「小球心事簿」的网页端：一个把情绪日记、拼贴手账、专注模式、探险模式、桌宠陪伴和 AI 倾诉放在一起的心情记录小应用。

纯前端实现（HTML / CSS / 原生 JavaScript），无框架、无后端、无构建步骤，数据保存在浏览器本地（localStorage）。

## 在线体验

- **GitHub Pages（已上线）**：<https://bgsgzjtx.github.io/xiaoqiu-xinshi-bu/>
- **Render 静态站点**：<https://xiaoqiu-xinshi-bu.onrender.com>（在 Render 创建服务后生效；若创建时改了服务名，以 Render 控制台显示的地址为准）

两个地址打开的都是本仓库 `main` 分支的同一份文件：

- 打开后会自动跳转到 `心理应用/桌宠.html` 首页
- 演示账号：小满 / 阿禾 / 小鹿，密码均为 `1234`（也可以自己注册新账号）
- AI 大模型为可选功能：默认使用本地离线回复；如需接入，在应用内「接入大模型」设置里填写自己的 OpenAI 兼容接口地址、模型名称和 API Key（只保存在本机浏览器）

## 本地预览

直接双击根目录的 `index.html` 即可（会跳转到 `心理应用/桌宠.html`）。

或者在本目录启动一个本地静态服务器：

```powershell
python -m http.server 8770
```

然后访问 <http://127.0.0.1:8770/>。

## 目录结构

```
index.html                  入口页，自动跳转到 心理应用/桌宠.html
render.yaml                 Render Blueprint 部署配置（纯静态站点）
心理应用/                    网页版主程序
  ├─ 桌宠.html               首页（桌宠陪伴 + 各功能入口）
  ├─ 写日记.html             日记、社区、账号、日历、AI 设置
  ├─ 拼贴手账.html           拼贴手账
  ├─ 专注模式.html           专注模式
  ├─ 探险模式.html           探险模式（含地球任务簿进度联动）
  ├─ *.js / *.css           各功能脚本与样式
  └─ assets/                图片、桌宠帧动画、场景视频（cinema/）
only地球任务簿-环游谜境/     《地球任务簿》小游戏（探险模式里点击进入）
```

## 部署到 Render

仓库已包含 `render.yaml`，两种方式任选：

1. **Blueprint**：Render 控制台 New + → Blueprint → 选择本仓库 → Apply，自动按 `render.yaml` 创建静态站点。
2. **手动**：New + → Static Site → 选择本仓库（或粘贴公开仓库地址）→ Build Command 留空或填 `true` → Publish Directory 填 `.` → Create Static Site。

## 说明

- 这是纯静态站点：没有服务器端账户，每个访客的日记、账号都只存在自己浏览器的 localStorage 里，换设备/换浏览器看不到旧记录。
- 桌面宠物 `小球桌宠.exe` 是 Windows 本地程序，不在本仓库中。
- 首次打开 `写日记.html` 时会自动生成演示账号和示例日记（保存在浏览器 localStorage 中，清除浏览器站点数据即可重置）。
