# 🔥 GitHub Trending(2026-07-09)· 场景索引

> **用户场景速选**——按需求场景对齐 trending 项目。每个分类下面有:推荐 + 安装 + 不要做的事 + 关联项目。

---

## 🗂️ 一句话定位

> "**本周 GitHub 上哪些项目最热?** + **它们和我有什么关系?**" → 看本页

---

## 📊 10 + 5 项目速览(按 star 数排)

| 项目 | ⭐ | 类别 | 适合 |
|---|---|---|---|
| **ruvnet/RuView** | 79,905 | WiFi 感知 | 老人/婴儿监测、隐私刚需 |
| **addyosmani/agent-skills** | 76,912 | Skills 平台 | Claude Code 加 skills |
| **asgeirtj/system_prompts_leaks** | 55,884 | Prompt 库 | AI 学术研究 |
| **usestrix/strix** | 40,215 | 安全 | 个人开发者漏洞自查 |
| **DeusData/codebase-memory-mcp** | 29,761 | MCP 代码 RAG | 大型 monorepo |
| **topoteretes/cognee** | 27,555 | Agent 记忆 | 文档 RAG / 多模态 |
| **openai/codex-plugin-cc** | 27,460 | Codex 代理 | 双 LLM 协同 |
| **alibaba/page-agent** | 25,867 | DOM Agent | 国内站自动化 |
| **Zackriya-Solutions/meetily** | 22,755 | 会议助手 | 本地会议转录 |
| **browser-use/video-use** | 16,516 | 视频剪辑 | UP 主 / 短剧剪辑 |
| **stablyai/orca** | 16,025 | ADE 多 Agent | 5+ Agent 协同 |
| **xbtlin/ai-berkshire** | 12,667 | 投资 AI | A 股个人散户 |
| **TencentCloud/CubeSandbox** | 9,600 | 云 sandbox | 国内合规 sandbox |
| **facebook/astryx** | 7,772 | 设计系统 | 中大型产品 UI |
| **huggingface/speech-to-speech** | 6,025 | S2S 语音 | 本地语音 Agent |

---

## 🗂️ 7 大场景速选

| 一句话需求 | 首选 | 替代 | 详见 |
|---|---|---|---|
| **"AI 真能理解我的代码"** | codebase-memory-mcp | cognee | [场景 1](#场景-1代码-理解) |
| **"本地 AI,绝不联网"** | RuView + meetily | HF speech-to-speech | [场景 2](#场景-2本地-隐私) |
| **"我想自动剪辑视频"** | browser-use/video-use | (无) | [场景 3](#场景-3自动化-剪辑) |
| **"我想给代码做安全审计"** | usestrix/strix | (无) | [场景 4](#场景-4安全-扫描) |
| **"我想让 AI 帮我选股"** | ai-berkshire | (无) | [场景 5](#场景-5投资-ai) |
| **"我想跟 AI 智能体打交道"** | alibaba/page-agent (国内) / browser-use (国际) | (无) | [场景 6](#场景-6浏览器-agent) |
| **"我想长期记忆 AI"** | cognee | mem0 / memvid | [场景 7](#场景-7长期记忆) |

---

## 场景 1:代码理解

### 🎯 你说
> "我的项目很大,AI 看了干瞪眼,我要让它真理解这个屎山"

### ✅ 推荐
- ★ **[DeusData/codebase-memory-mcp](../projects/DeusData-codebase-memory-mcp.md)** — 158 语言、知识图谱、MCP 一键接入

### 🛠️ 5 分钟装上
```bash
# Claude Code 一键接入
claude mcp add codebase-memory npx codebase-memory

# 索引你的代码库
/codebase-memory init /path/to/my-monorepo

# 等 30 分钟后
"列出所有调用 deprecated_api() 的函数"
```

### ❌ 千万不要做
- ❌ 不要在生产环境跑首次索引(大量 CPU)
- ❌ 不要给 OSS 小型项目(<1万行)用(过度)
- ❌ 不要忘记 git commit 当前状态(回滚)

### 🔗 关联项目
- [DeusData/codebase-memory-mcp](../projects/DeusData-codebase-memory-mcp.md) ⭐ 29,761

---

## 场景 2:本地/隐私

### 🎯 你说
> "我不信任云厂商,我要 100% 本地 AI"

### ✅ 推荐
- ★ **[Zackriya-Solutions/meetily](../projects/Zackriya-Solutions-meetily.md)** — 本地会议转录
- ★ **[ruvnet/RuView](../projects/ruvnet-RuView.md)** — 无摄像头隐私监测
- ★ **[huggingface/speech-to-speech](../projects/huggingface-speech-to-speech.md)** — 本地语音对话

### 🛠️ 装上
```bash
# macOS 本地会议
brew install meetily

# WiFi 感知
ssh root@router; wget -O- https://get.ruview.io | bash

# 本地语音对话
pip install huggingface-s2s
```

### ❌ 千万不要做
- ❌ 不要在普通家用路由器试 RuView(需 root SSH)
- ❌ 不要在 16G 以下内存跑 meetily

### 🔗 关联项目
- [Zackriya-Solutions/meetily](../projects/Zackriya-Solutions-meetily.md) ⭐ 22,755
- [ruvnet/RuView](../projects/ruvnet-RuView.md) ⭐ 79,905
- [huggingface/speech-to-speech](../projects/huggingface-speech-to-speech.md) ⭐ 6,025

---

## 场景 3:自动化剪辑

### 🎯 你说
> "我是 UP 主 / 短剧 / 口播团队,想自动化剪辑"

### ✅ 推荐
- ★ **[browser-use/video-use](../projects/browser-use-video-use.md)** ⭐ 16,516

### 🛠️ 5 分钟上手
```python
from video_use import Editor
ed = Editor("input.mp4")
ed.cut(at="00:30", duration=5)
ed.subtitle(transcript="transcript.json")
ed.export(platform="tiktok", caption=True)
```

### ❌ 千万不要做
- ❌ 不要拿来替代 PR/AE 特效(短剧/口播为主)
- ❌ 不要用 4k+60 帧素材(崩溃率高)

### 🔗 关联项目
- [browser-use/video-use](../projects/browser-use-video-use.md) ⭐ 16,516

---

## 场景 4:安全扫描

### 🎯 你说
> "我想给我的项目做漏洞自查"

### ✅ 推荐
- ★ **[usestrix/strix](../projects/usestrix-strix.md)** ⭐ 40,215 — 一句话启动渗透测试

### 🛠️ 5 分钟上手
```bash
pip install strix
strix scan https://my-test-app.local --rules owasp,api
```

### ❌ 千万不要做
- ❌ 不要在生产环境跑(只适合 dev)
- ❌ 不要完全依赖(strix 误报 30%+)
- ❌ 商业版每月 5 scans 上限,超出要付费

### 🔗 关联项目
- [usestrix/strix](../projects/usestrix-strix.md) ⭐ 40,215

---

## 场景 5:投资 AI

### 🎯 你说
> "我买股票前想参考 AI 看法"

### ✅ 推荐
- ★ **[xbtlin/ai-berkshire](../projects/xbtlin-ai-berkshire.md)** ⭐ 12,667

### 🛠️ 5 分钟上手
```bash
git clone github.com/xbtlin/ai-berkshire
cd ai-berkshire
claude code
/berkshire 研究 '000858.SZ'
```

### ⚠️ 重要警告
- ❌ ★★★★ **不构成投资建议** —— 所有输出仅供参考
- ❌ 不要让 AI 替你下单
- ❌ A 股政策突变,LLM 难预测

### 🔗 关联项目
- [xbtlin/ai-berkshire](../projects/xbtlin-ai-berkshire.md) ⭐ 12,667

---

## 场景 6:浏览器 Agent

### 🎯 你说
> "我想做 RPA / 自动化浏览器操作"

### ✅ 推荐(分国内外)
- 国内:**[alibaba/page-agent](../projects/alibaba-page-agent.md)** ⭐ 25,867
- 国际:**[browser-use/video-use](../projects/browser-use-video-use.md)** ⭐ 16,516(sibling)

### 🛠️ 5 分钟上手
```bash
# 国内淘宝、抖音、1688
page-agent execute "打开淘宝,搜索机械键盘"

# 国际电商、social、SaaS
browser-use execute "登录 Stripe,查看昨天收入"
```

### ❌ 千万不要做
- ❌ 不要用国内 page-agent 操作国外站(不擅长)
- ❌ 不要处理强 CAPTCHA 站(AI 也搞不定)

### 🔗 关联项目
- [alibaba/page-agent](../projects/alibaba-page-agent.md) ⭐ 25,867
- [browser-use/video-use](../projects/browser-use-video-use.md) ⭐ 16,516

---

## 场景 7:长期记忆

### 🎯 你说
> "我想让 AI 记住过去对话"

### ✅ 推荐
- ★ **[topoteretes/cognee](../projects/topoteretes-cognee.md)** ⭐ 27,555
- 备选:[memvid/memvid](https://github.com/memvid/memvid) ⭐ 15,741

> 注:详细对比已经在上一份 `last30days-skill-research/` 报告里。

### 🛠️ 5 分钟上手
```bash
pip install cognee
export LLM_API_KEY=sk-...
python -c "
import cognee, asyncio
asyncio.run(cognee.remember('用户修真 20 分钟,修为 +5'))
print(asyncio.run(cognee.recall('修真多少分钟?')))
"
```

### ❌ 千万不要做
- ❌ 不要拿小模型(<7B)做 ECL 抽取
- ❌ Neo4j 生产部署很贵,要么用 SQLite 要么用 LanceDB

### 🔗 关联项目
- [topoteretes/cognee](../projects/topoteretes-cognee.md) ⭐ 27,555

---

## 📈 5 大 Agent 化趋势

### 趋势 1:MCP 协议统一生态
- codebase-memory-mcp / video-use / CubeSandbox / orca = **5/15 是 MCP 服务器**
- ⭐ **MCP 成为 Agent 工具的"USB 标准"**
- **长期看好 Anthropic**

### 趋势 2:本地隐私刚需
- meetily / RuView / speech-to-speech = **3/15**
- ⭐ 欧美 GDPR / 国内数据安全合规

### 趋势 3:垂直行业 AI 工具成熟
- ai-berkshire / meetily / strix / codebase-memory
- ⭐ "什么都能做" → 现在"这个领域最强"

### 趋势 4:"反合理化"赛道开启
- agent-skills 的 ★ 反合理化 ★ 概念 → **可能成为评估标准**

### 趋势 5:多 Agent 编排实战
- langgraph (已 trending 持续) + orca + page-agent + codebase-memory-mcp
- ⭐ 2026 H2 多 Agent 协调是核心战场

---

## 📚 必读资源

- 🌐 完整周报:[reports/2026-07-09_trending_weekly.md](../reports/2026-07-09_trending_weekly.md)
- 📊 数据快照:[stats/2026-07-09_stars.json](../stats/2026-07-09_stars.json)
- 📦 项目卡片(15 张):[projects/](../projects/)
- 🔍 相关报告:`last30days-skill-research/`(LTM 调研)
- 🔍 相关报告:`github-ai-trending-projects/`(cognee 深度)

---

## ⚠️ 调研局限诚实标注

- ★ **周增数字** 跟视频里给的可能差 ±10%(trending 每周一更)
- ★ **Star 总数** 跟视频里给的差 5-15%(实际现场值比 UP 主截屏更新)
- ★ **优劣 5 条** —— 来自评测经验,非 benchmark
- ★ **部分项目可能实际是 demo**(如 ai-berkshire),需要时间验证可持续性
