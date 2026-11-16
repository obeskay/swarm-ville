<div align="center">

<img src="assets/banner-zh.jpg" alt="SwarmVille — 一个可以走进去的智能体工作流" width="100%">

五个智能体，五间工作室，一座小镇。工作流正在发生的时候就看得见，而不是事后翻日志。

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Node](https://img.shields.io/badge/Node-22%2B-black)](https://nodejs.org)
[![无需 API key](https://img.shields.io/badge/API%20key-可选-black)](#模型提供方)

[English](README.md) · [Español](README.es.md) · 中文

</div>

<div align="center">

<img src="docs/media/town.gif" alt="SwarmVille 运行一个目标：规划、构建，审查退回一次，随后通过并验证" width="100%">

<sub>使用离线 <code>mock</code> 提供方运行一个目标，录制自正在运行的应用：规划、构建、审查要求修改、再次构建、通过、验证。</sub>

</div>

---

## 问题在哪

一轮智能体工作流就是一面文字墙。规划、构建、评审、返工、验证——五次模型调用滚动的速度比你读的速度还快；等到它出错，你只能往回翻，猜是哪一步坏了。

信息从来不是问题，**形式**才是。一个日志窗口，用来表达五个角色、一次交接和一个循环，本来就不称职。

所以 SwarmVille 把这个循环画成了一个地方。Atlas 站在规划室的书桌前，脚下亮着一圈光：那是一次正在进行的模型调用。Neo 和 Socrates 之间划过一道弧线：那是交接。Socrates 又走回 Neo 那边：评审给了返工。你不是在读状态，你是在看状态。

## 快速开始

需要 Node 22+。

```bash
npm install
npm run dev
```

打开 <http://127.0.0.1:5173>。这会同时启动 5173 端口的 Vite 和 8765 端口的中继服务；Vite 会把 `/api` 和 `/ws` 代理过去，所以浏览器只和一个源通信。

不需要任何 API key。默认的提供方 `agy` 需要 Antigravity CLI；没有它时，中继会回退到离线的 `mock` 模拟器，完整跑完整个循环，包括返工，所以第一次启动小镇就是活的。

用 **WASD** 走路，或者直接点地面。在底部的输入框里写下一个目标，然后看五个智能体去完成它。

## 循环

```
plan ──▶ build ──▶ review ──┬── PASS ──▶ verify ──▶ archive
            ▲               │
            └─── REVISE ────┘   （由 MAX_REVISIONS 限制次数）
```

每个阶段都是某一个智能体的一次模型调用。真正闭合循环的是评审的结论：`VERDICT: REVISE` 会把控制权交回给构建者。

不管目标多大，每次都是同样的五次调用。设置 `DECOMPOSE=1` 会改变构建阶段：既然规划者本来就被要求输出有序步骤，那份计划就被当作任务清单来读，构建者一次只做一步——每步一次模型调用，在运行面板里标成 `Build 2/4`。代价是每一步多一次调用，所以它默认关闭，也因此循环里的其他部分一概不变。

| 智能体 | 阶段 | 工作室 |
|---|---|---|
| Atlas | 规划 | Plan |
| Neo | 构建 | Build |
| Socrates | 评审 | Review |
| Vanguard | 验证 | Review |
| Alexandria | 归档 | Memory |

## 屏幕上没有一处是编造的

每次模型调用都会记录成一个**步骤**，每个步骤都带着真实耗时、输入与输出 token 数、第几次尝试、完整输出，以及失败时的原因。智能体站在哪里、脚下的光圈亮不亮，都是从这些记录推导出来的，不是一个靠猜的进度动画。

产品经验值和奖励属于花园的游戏状态。它们绝不会被包装成模型置信度，或者某个编造出来的质量分。

## 归档

运行记录存在一个容量为 25 的环形缓冲区里，随进程一起消失——这让 Alexandria 的那一步成了整个循环中唯一没人能再读第二遍的环节。现在，每完成一次运行她都会往 `.data/archive.jsonl` 追加一行 JSON：目标、她写的那条笔记、结果，以及花了多少。Memory 工作室就是你回头读它们的地方。点开 Alexandria，打开归档，在目标和笔记里搜索。

用 JSONL 而不是数据库，是因为一行就是一条完整记录，`tail -f` 直接可用，而且一行损坏只损失一次运行，不会毁掉整个归档。用 `ARCHIVE_FILE` 可以改存放位置。

## 花园

包在智能体循环外面的那层可玩循环。种下一个产品，把它交给蜂群，地块就会随着真实步骤的产生，依次走过规划、设计、构建、评审、验证和交付。两次运行之间可以用能量照料它，在市集买肥料，完成村庄任务，最后收获成品换取金币、宝石和经验。

已交付的地块会打开 **产品工作室**：编辑生成的 HTML、CSS、JavaScript 或 README，发布修订版，在 iframe 里预览，或者下载一个可直接运行的单文件应用。个人档案和地块保存在浏览器本地存储里。

## 给交付物一个地址

产品工作室一直能打包出单文件应用，只是这个循环最后停在了你的下载文件夹里。点 **Publish**，这份文档会被写进 `.data/releases/`，由中继服务在 `/r/<id>` 提供访问——于是一块已交付的地块变成了你可以在新标签页打开、或者直接发给同一网络里某个人的东西。

刻意不接 Vercel，也不接 GitHub。一个绑定在 `127.0.0.1`、完全没有鉴权的工具，不该保管任何部署令牌。文档带着 `Content-Security-Policy: sandbox` 返回，所以交付物能运行，却读不到这个应用的存储——见 [SECURITY.md](SECURITY.md)。

## 广场

走进广场就等于加入房间：中继服务会把已经在场的人告诉你，你的浏览器随即和每个人建立 WebRTC 连接。音视频是点对点的——中继只转发 SDP 和 ICE。

拒绝摄像头授权也没关系，你会以旁听者的身份加入。公共 STUN 足够覆盖同一台机器和同一个局域网；要穿越对称型 NAT 需要 TURN 服务器（见 `.env.example`）。

## 模型提供方

在顶栏里选，或者在 `.env` 里设置 `PROVIDER`。

| id | 是什么 | 需要 |
|---|---|---|
| `agy` | 通过 Antigravity CLI 使用 Gemini 3.6 Flash，默认选项 | PATH 上有 `agy` |
| `agy-pro` | 通过 Antigravity CLI 使用 Gemini 2.5 Pro | PATH 上有 `agy` |
| `crosstalk` | crosstalk 桥接（`crosstalk.sh ask`） | PATH 上有 `agy`，并设置 `CROSSTALK_SCRIPT` |
| `claude` | 无界面模式的 Claude Code（`claude -p`） | PATH 上有 `claude` |
| `ollama` | 通过 Ollama 跑本地模型 | 本地运行中的 Ollama |
| `anthropic` | 通过 Anthropic API 使用 Claude | `ANTHROPIC_API_KEY` |
| `mock` | 离线模拟器，回退选项 | 无 |

密钥由中继服务从环境变量读取，永远不会到达浏览器。如果某个提供方无法初始化，中继会回退到 `mock` 并在选择器上做出标记，而不是悄悄失败。

## 美术

每一块地砖、每一件道具、每一个角色都由 `gpt-image-2` 生成，再压回像素网格。`art/manifest.json` 为每个素材保存一条提示词，`tools/genart.mjs` 负责生成，`tools/pixelize.py` 负责裁剪、缩小、硬化 alpha 通道、量化到 64 色，并打包成单张图集。角色表是一张包含四个朝向的图，靠姿势之间的空列切分。

```bash
export RELAY_URL=https://host/openai RELAY_KEY=…  # 任意兼容 OpenAI 的图像 API
npm run art                        # 补齐缺失的素材并重新打包
python3 tools/pixelize.py --selftest
```

仓库里只提交 `public/art/atlas.png` 和 `atlas.json`。那 29 MB 的原始帧只是中间产物；全部重新生成大约花费 1.40 美元。

渲染器先把世界画到一张按美术分辨率大小的离屏画布上，再按整数倍放大，所以屏幕上每个像素都一样大，不会出现半个插值出来的像素。文字标签是之后按设备分辨率绘制的——在那里，看得清比像素纯粹更重要。

## HTTP 接口

不用界面也能使用中继服务。

```bash
curl localhost:8765/api/health
curl localhost:8765/api/state
curl -X POST localhost:8765/api/runs \
  -H 'content-type: application/json' \
  -d '{"goal":"给公开的 REST API 加上限流"}'
curl -X POST localhost:8765/api/runs/stop
curl 'localhost:8765/api/archive?q=rate%20limiting'
curl -X POST localhost:8765/api/releases -d '{"html":"<!doctype html><h1>hi</h1>"}'
```

`/ws` 上的 WebSocket 会推送 `snapshot`、`run`、`step`、`event`、`agent`、`handoff`、`provider`，以及在线状态和 WebRTC 信令消息。

## 目录结构

```
server/
  index.js          HTTP + WebSocket，安全中间件
  orchestrator.js   智能体循环
  archive.js        每完成一次运行写一行 JSON
  releases.js       发布并提供单文件交付物
  security.js       限流、来源校验、请求体上限、内容清洗
  rooms.js          在线状态 + WebRTC 信令
  providers/        agy、claude、crosstalk、ollama、anthropic、mock
src/
  world/
    World.ts        2D 渲染器
    map.ts          村庄布局
    theme.ts        调色板、地砖网格、房间矩形
    atlas.ts        图集加载器
  ui/               各类面板，含归档
  lib/              WebSocket 客户端、WebRTC 网状连接
art/manifest.json   每个精灵及其提示词
tools/              生成美术资源、打包图集
assets/             横幅与品牌资源
```

## 脚本

```bash
npm run dev        # 中继 + 前端
npm run relay      # 只启动中继
npm run typecheck  # tsc --noEmit
npm run build      # 类型检查 + 生产构建
npm run art        # 重新生成图集
```

## 安全

默认只在本地运行：绑定 `127.0.0.1`，按白名单校验来源，并且**没有任何鉴权**。把它放到网络上之前，请先读 [SECURITY.md](SECURITY.md)。

## 许可证

MIT —— 见 [LICENSE](LICENSE)。
