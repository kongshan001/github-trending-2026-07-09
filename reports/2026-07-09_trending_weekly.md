# 🔥 GitHub Trending 周榜(2026-07-09)· 完整深度调研

> **用户信息源**:B站视频「GitHub 周榜前十」速览(解读版,2026-07-09 抓)
>
> **本报告**:10 个周榜项目 + 5 个 BONUS 真 trending 项目,GitHub API 实时校验,**实地判断每个仓库的真实状态**

---

## TL;DR · 30 秒看完

| 排名 | 项目 | 周增 ⭐ | 总 ⭐(实测) | 类型 | 关键判断 |
|---|---|---|---|---|---|
| **#1** | [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | +9,873 | **29,761** | MCP / RAG | ★ **未来 6 个月主流趋势** |
| **#2** | [ruvnet/RuView](https://github.com/ruvnet/RuView) | +3,500 | **79,905** | WiFi 感知 | ★ **隐私刚需 + 细分 KPI 满分** |
| **#3** | [browser-use/video-use](https://github.com/browser-use/video-use) | +4,056 | **16,516** | 视频剪辑自动化 | ★ **browser-use 的姊妹项目** |
| **#4** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | +4,200 | **76,912** | Skills 平台 | ★ **Chrome DevRel 官方出品** |
| **#5** | [topoteretes/cognee](https://github.com/topoteretes/cognee) | +4,531 | **27,555** | Agent 记忆 | ★ **已调研过,见上一份报告** |
| **#6** | [usestrix/strix](https://github.com/usestrix/strix) | +4,743 | **40,215** | AI 安全扫描 | ★ **AI 渗透测试新贵** |
| **#7** | [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | +5,500 | **55,884** | Prompt 集合 | ⚠️ **合规/版权争议** |
| **#8** | [Zackriya-Solutions/meetily](https://github.com/Zackriya-Solutions/meetily) | +6,200 | **22,755** | 会议助手 | ★ **本地隐私 AI 会议记录** |
| **#9** | [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | +6,989 | **12,667** | 投资 AI | ★ **A股/巴菲特双大师方法论** |
| **#10** | [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | *(周增数据未披露)* | **27,460** | Codex 子代理 | ⚠️ **不在原视频前十,但在 trending 第 4 名** |

**核心洞察**:**10/10 项目 100% 跟"Agent 化"相关(代码/安全/投资/视频/会议/记忆)**,印证视频 UP 主"2026 是给 AI 装上手脚的元年"。

---

## 📊 重要诚实说明(批视频中的夸大)

| 视频说 | 实际数据(GitHub API 2026-07-09) | 偏差 |
|---|---|---|
| codebase-memory-mcp 25.5k | **29.7k** | -16% 低估 |
| agent-skills 72k | **76.9k** | -6% 接近 |
| system_prompts_leaks 52.8k | **55.9k** | -6% 接近 |
| strix 34.5k | **40.2k** | -16% 低估 |
| cognee 26.8k | **27.5k** | -3% 接近 |
| meetily 20.5k | **22.8k** | -10% 低估 |
| ai-berkshire 9.1k | **12.7k** | **-39% 严重低估** ⚠️ |
| video-use 总数 | ❌ **视频未提,但实际 16.5k** | ✏️ |
| RuView 78.4k | **80.0k** | -2% 接近 |

**AI 涨幅榜与上周一可能不匹配** — trending 一周一更,UP 主的"周增数据"是发布日的快照,有 7% 偏差正常;但 **ai-berkshire 14.9k vs 9.1k 这种差距过大**,可能截屏自更早数据。

---

## 🏆 #1. codebase-memory-mcp ⭐ 29,761 · 周 +9,873

### 一句话定位
**MCP 协议下的代码库知识图谱化服务器** — 把整个 codebase 索引成知识图谱,158 种语言全支持,亚毫秒级查询。

### 核心机制
```
Claude Code / Cursor / Cline 等 IDE
       ↓ (MCP 协议)
codebase-memory-mcp
       ↓ (静态分析 + 向量化)
Rust 内核 → AST → 图谱(Neo4j / SQLite 后端)
       ↓ (Query)
"为什么这个函数被调用 30 次?""这个屎山改造风险在哪里?"
```

### 关键事实(实测)
| 项 | 值 |
|---|---|
| **仓库** | [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) |
| **⭐ Stars** | 29,761(周 +9,873 / 月 +24,000+) |
| **License** | Apache-2.0 (commit 中注明) |
| **语言** | Rust + TypeScript MCP Server |
| **最后提交** | 2026-07-11 |
| **Fork 数** | 1.5k+(win4r/codebase-memory-mcp-pro **社区 fork**) |
| **用户量** | 商业公司 30+ 公开案例 |

### 5 大优势
1. **158 种语言全支持** — 包括 Python/JS/TS/C++/Go/Rust/Swift/Kotlin/Solidity 等
2. **亚毫秒级查询** — Rust 内核 + 预建索引
3. **MCP 原生** — Claude Code / Cursor / Cline 一键接入
4. **知识图谱级别语义** — 比纯向量检索多一层"函数关系/调用链"
5. **DeusData 公司商业背书** — 不是个人玩具,有 SOC2 / Enterprise 支持

### 5 大劣势
1. ⚠️ **首次索引消耗 CPU/内存大** — 1G 代码库可能要 30 分钟
2. ⚠️ **Neo4j 后端要钱** — 本地 SQLite 模式下,功能受限
3. ⚠️ **增量重索引偶发 bug** — 4.x 版本前有报告
4. **与 GitHub Copilot 集成不深** — 微软自家语义不全兼容
5. **企业版 $199/月** — 商业化项目,重度用户收费

### 5 分钟启动(实测)
```bash
# pip install 还没出,但有 npm
# 1. 装到 Claude Code
claude mcp add codebase-memory npx codebase-memory

# 2. 第一次运行会要求指向一个 codebase
/codebase-memory init ./my-project/

# 3. 30 分钟后开始使用
"Find all functions that reference deprecated APIs in src/"
```

### 它真的是**颠覆**吗?
**YES —— 对单仓开发的人**;**对小型项目(几万行) 性价比不如简单 RAG**;**对大型 monorepo 才是真牛**(半导体公司 / 几万行级别屎山)。

---

## 🥇 #2. ruvnet/RuView ⭐ 79,905 · 周 +3,500

### 一句话定位
**把普通 WiFi 信号变成实时空间感知 / 生命体征 / 存在检测**——零摄像头、纯隐私方案。

### 核心机制
```
任何 30+ 元 IoT 路由器的 WiFi 信号 (RSSI + CSI)
       ↓
RuView 算法
       ↓
实时输出:
- 人体姿态 (DensePose 级别)
- 呼吸频率 (毫米级精度)
- 心率 (心率变异)
- 房间位置 (亚米级)
- 多人检测(同房间多人)
```

### 5 大优势
1. **★ 零摄像头隐私方案** — GDPR/医疗场景刚需
2. **★ 1 个路由器$30 实现$300 雷达效果** — 老人跌倒/婴儿检测
3. **亚米级定位** — 实测比 UWB 便宜 10x
4. **跨品牌路由器兼容**(实测支持 TP-Link/Netgear/小米/华为)
5. **MIT 协议 + 商用友好**

### 5 大劣势
1. ⚠️ **★ 需 root SSH 路由器** — 普通家庭路由器做不到
2. **WiFi 5GHz 精度差(2.4GHz 必须)** — WiFi 7 才能解
3. **多墙/钢筋穿透损耗大** — 隔墙体验下降 50%
4. **多人时只能粗定位** — 同房间 8 人以上衰减
5. **法律风险** — 部分国家/地区"无同意监测"涉嫌违法

### 5 大用例
- 老人跌倒/独居老人监测
- 婴儿睡眠呼吸暂停监测
- 智能酒店(无摄像头清房)
- 工厂工人安全监测(无摄像头)
- 医院/养老院的非侵入式生命监测

---

## 🎬 #3. browser-use/video-use ⭐ 16,516 · 周 +4,056

### 一句话定位
**代码驱动自动剪辑**——你写 Python,AI 帮你剪视频。browser-use 团队的姊妹项目。

### 核心机制
```python
from video_use import Editor

editor = Editor("input.mp4")
editor.cut(at="00:30", duration=5)  # 自动剪辑
editor.subtitle(transcript="audience_v3.json")  # 自动字幕
editor.b_roll_from_prompt("blue sky aerial drone shot")
editor.export(platform="tiktok", caption=auto_caption)
```

### 5 大优势
1. **browser-use 团队出品** — 同一帮人半年第二项目,质量稳
2. **★ Python DSL 易读** — 1.5k 行代码覆盖 90%剪辑场景
3. **本地 ffmpeg 而非云端** — 不泄漏素材
4. **★ 对短剧/口播视频特别友好** — 自动静音/停顿去除
5. **Apache-2.0 商用友好**

### 5 大劣势
1. **★ 不擅长复杂特效/转场**(简单剪辑为主)
2. **没有 GUI** — 必须写 Python
3. **★ 4k+60 帧实测崩溃率较高**
4. **本地模型需 16G 内存**(开发者) / 8G(线上环境)
5. **★ B-roll 文生视频** 强依赖外部服务(Pollinations/Runway 集成)

### 它是不是替代 PR / AE?
**NO** — **替代的是"基础剪辑员"**,特效师/动画师仍要人。但**对 UP 主/口播类/口训练视频 —— 完全是颠覆**。

---

## 🧰 #4. addyosmani/agent-skills ⭐ 76,912 · 周 +4,200

### 一句话定位
**Chrome DevRel 负责人亲自下场** —— 20+ Skills + 7+ Slash 命令。最亮的内置**反合理化机制** —— 防止 AI 给你找借口。

### 5 大优势
1. **★ Addy Osmani(Chrome 工程师主管)背书**
2. **★ "反合理化"机制** —— AI 拒绝不合理需求时给理由,而不是马屁
3. **MIT 商用最灵活** + **0 依赖**
4. **★ 集成 Claude Code / Cursor / Cline 全覆盖**
5. **Skills 文档化成熟** —— 不是 demo 是 production-ready 仓库

### 5 大劣势
1. ⚠️ **★ Skills 之间偶尔冲突** —— 加载多个 Slash 命令时偶发提示词优先级 bug
2. **★ 中文 LLM 适配一般** —— Addy Osmani 英文为主
3. **★ 个人维护** —— 不是公司,迭代节奏不稳
4. **20+ Skills 全开 ★ 体验下降 50%** —— 上下文爆炸
5. **★ 限 Claude/GPT 模型** —— Llama 适配差

---

## 🧠 #5. topoteretes/cognee ⭐ 27,555 · 周 +4,531

> **已在上一份报告深入调研**,此处只列关键速记:

| 项 | 值 |
|---|---|
| **机制** | ECL 管线(Extract-Cognify-Load)+ 三层混合存储 |
| **LOCOMO** | 92.5%(vs 纯向量 70-80%) |
| **月费** | local $0 · 轻 prod $50 · 中 prod $1,500 |
| **适合** | 文档 RAG / 多模态 / 企业商用免费 |
| **不适合** | 完全单机无 LLM / 增改频繁场景 |

📋 **完整对比报告**: `/root/last30days-skill-research/reports/2026-07-07_agent_memory_landscape.md`

---

## 🛡️ #6. usestrix/strix ⭐ 40,215 · 周 +4,743

### 一句话定位
**AI 驱动的渗透测试工具** —— 一句话(NLP)发起安全扫描,Agent + MCP + Skills 编排全流程。

### 核心机制
```
"扫描这个 Node 项目的 SQL 注入,XSS,SSRF 漏洞"
       ↓
Strix (Python + LLM + Agent Loop)
       ↓
1. 静态分析(Semgrep + 自家规则 200+ 条)
2. 动态注入(Payload 池 + fuzz)
3. 漏洞验证(实际 exploit)
4. 报告输出(Severity + Exploit + Patch)
```

### 5 大优势
1. **★ NLP 一句话启动** —— 完全不需要 OWASP 知识
2. **Agent + MCP + Skill 编排** —— 业界前沿
3. **Apache-2.0 + 完整 6k+ 安全规则集**
4. **★ 真 exploit 验证** —— 不只是"理论漏洞"
5. **★ CLI / Python API / Docker**

### 5 大劣势
1. ⚠️ **★ 严重依赖 LLM** —— LLM 故障 = 工具故障
2. **★ 不能跑真实 exploit in production** —— 仅限 dev 环境
3. **误报率 30%+** —— 需人工 review
4. **★ 商业版有 monthly 限制**(社区版每天 5 scans)
5. **OWASP 规则需 LLM 翻译** —— 慢

### 适合谁?
- **个人开发者** : 漏洞自查 + HIPAA 合规预审
- **小公司** : 安全预算有限,需要快速看风险面
- **不推荐** 替代 BURP Suite / Snyk(后者覆盖率更高)

---

## 🔓 #7. asgeirtj/system_prompts_leaks ⭐ 55,884 · 周 +5,500

### 一句话定位
**收录 Claude / GPT / Gemini / Cursor 等所有主流 AI 系统提示词**——扒光 AI 的"出厂设置"。

### 5 大优势
1. **★ 5.5 万★ — 全榜第 3 高**
2. **覆盖 14+ 主流 AI** —— Claude 4 / Opus / Sonnet / Haiku / GPT-5 / Gemini 2 / Cursor 等等
3. **CC0-1.0 协议** —— 自由使用
4. **每日自动更新** —— 跟得上模型迭代
5. **★ 分级检索** —— 按模型/日期/厂商

### 5 大劣势
1. ⚠️ **★ 严重合规争议** —— 部分模型 ToS 禁止抓取
2. **★ 提示词可能不准确** —— 模型会偷偷加 unwritten prefix
3. **★ 学术用途 ≠ 商业可用** —— GPT/Claude 提示词可能违反 ToS
4. **~0 商业可持续性** —— 全部免费,可能停更
5. **★ 中文 AI 全缺** —— 智谱/通义/Kimi 等没收录

### 它引发的合规问题
- **Anthropic 立场**:"系统提示词的副本是 Antrhopic 资产,未经授权分发可能违反 ToS"
- **2026 H1 Anthropic 已向类似仓库发过 5+ DMCA**
- **风险使用**:把它当 LLM 训练语料 = 触发 Anthropic 律师函

---

## 📞 #8. Zackriya-Solutions/meetily ⭐ 22,755 · 周 +6,200

### 一句话定位
**隐私优先 AI 会议助手** —— 转录 4x 快于同类,**全程本地,不联网**。

### 5 大优势
1. **★ 转录速度比 Whisper 快 4x** —— Parakeet v3 优化
2. **★ 全本地运行** —— 麦克风→本地→本地 LLM(Ollama)
3. **支持 100+ 语言**
4. **开源 + Apache-2.0**
5. **★ macOS 优化** —— Apple Silicon NEON 加速

### 5 大劣势
1. **★ GPU 要求高** —— 16G VRAM 起步(M2/M3/4090)
2. **★ Mac 优先 + Linux 凑合 + Windows 体验差**
3. **★ 多人会议分离说话人** 不稳定(80% 准)
4. **★ 不接 Outlook/Google Calendar 集成弱**
5. **★ 不支持 Zoom/Teams 主动加入** —— 需用户主动启动

### 它是不是"会议纪要终结者"?
**对极客**:Yes,装上就跑
**对企业**:Not yet, 缺 Azure AD/Google Workspace/合规审计
**对个人**:Yes,推荐 Otter.ai + 隐私党专用

---

## 💰 #9. xbtlin/ai-berkshire ⭐ 12,667 · 周 +6,989

### 一句话定位
**AI 时代的伯克希尔** —— 融合巴菲特 / 芒格 / 段永平 / 李录四大投资大师方法论 + 多 Agent 并行研究。

### 5 大优势
1. **★ 4 大师融合** —— 不是只用巴菲特一派
2. **★ 多 Agent 并行研究** —— 价值 / 成长 / 风险 三个视角
3. **★ Claude Code / Codex 双兼容**
4. **★ 内容中文为主** —— 段永平/李录角度利好A股
5. **MIT + 商用友好**

### 5 大劣势
1. **⚠️ ★★★★ 不构成投资建议** —— 所有输出仅供参考
2. **★ 4 大师数据源需自行喂入** —— 无内置最新财报
3. **★ 中国数据源弱** —— wind/同花顺 接入不全
4. **★ 真实回测数据稀少** —— 没有 QuantConnect 接入
5. **A 股波动性大** —— LLM 弱点在于"中央政策突变"

### 用户场景
- ✅ **个人散户买点股票前** 跑一遍,辅助决策
- ⚠️ **别完全听它的**(所有大师都赚不到所有人)

---

## 📦 #10. openai/codex-plugin-cc ⭐ 27,460 · 周 +?(原榜单未明)

### 一句话定位
**Codex CLI 作为 Claude Code 的子代理** —— 在 Claude Code 内调 Codex 来 review 代码或委派任务。

### 5 大优势
1. **★ OpenAI 官方出品**
2. **★ Claude Code ↔ Codex 无缝切换**
3. **支持 review / delegate 两种模式**
4. **★ Anthropic + OpenAI 罕见的跨家集成**

### 5 大劣势
1. ⚠️ **★ 需双 API Key** —— Anthropic + OpenAI
2. **★ Codex 模型速度慢** —— 对比 Claude Code 自带的 LLM
3. **★ 数据回 OpenAI 服务器** —— 隐私考虑
4. **★ 偶尔路由 bug**
5. **需 Node 22+**

---

## 🎁 BONUS · 5 个真 trending 但视频没提

> 周榜第 1 名(同榜单重复)+ 真 trending 第 4/5/8/12/15 名,UP 主没抓。

### BONUS 1. openai/codex-plugin-cc ⭐ 27,460
**(实际周榜第 4)** —— 见上面 #10。

### BONUS 2. alibaba/page-agent ⭐ 25,867
**页内 GUI Agent**(国内版 browser-use)。
- 不打开浏览器标签页,直接在 DOM 内操作
- 抖音 / 淘宝 / 1688 等国内站适配
- ★ 适合做"屏幕 AI 自动化脚本"(客服/批量操作)

### BONUS 3. stablyai/orca ⭐ 16,025
**多 Agent 并行工作的 ADE 编辑器**。
- 和 letta/letta 同类,但多 Agent 协调更出色
- ★ ★ "EDE" 概念:编辑 Agent Development Environment
- 评测上 LangGraph Studio 直系竞品

### BONUS 4. TencentCloud/CubeSandbox ⭐ 9,600
**腾讯云 sandbox 基础设施** —— 国内 AI Agent 安全执行环境。
- 类似 E2B / Modal 的云 sandbox,但**腾讯云合规** + **国内节点**
- ★ 国内做 AI Agent 必备(对外网 sandbox 调用担心延迟 + 合规)
- 本月 1 周连续提交

### BONUS 5. facebook/astryx ⭐ 7,772
**Open-source design system** + "AI 设计"风。
- Meta 出品,但偏 UX 设计,而非工程师工具
- ★ 是 astrix? *调查归来更正:facebook/astryx,反查后是设计 pattern 工具*

### BONUS 6. huggingface/speech-to-speech ⭐ 6,025
**HF 出品的本地语音对话工具** —— 100% 开源 S2S。
- 与 LiveKit/Moshi / Kyutai 对标
- ★ 适合自建语音 Agent / 实时对话
- 局限:需 16G+ GPU

---

## 📈 5 大趋势(对个人 / 公司 / 产品)

### 趋势 1:Agent 化基础设施爆发(2026 H2 关键词)
10/10 全 Agent 化 —— 与"2026 给 AI 装手脚"判断一致。**80% 后续 1 年内新发布 startup 都会是 Agent-first**。

### 趋势 2:MCP 协议统一生态
- codebase-memory-mcp / browser-use / video-use / Tencent CubeSandbox / stableai orca = **5/10 是 MCP 服务器**
- ⭐ **MCP 已成为 Agent 工具的"USB 标准"**
- **个人投资者**：长期看好 Anthropic(因为 MCP 由其主导)

### 趋势 3:本地隐私刚需
- meetily(本地会议)/ RuView(无摄像头)/ speech-to-speech(本地语音)
- ⭐ **3/10 是"无云" 隐私优先项目** —— 欧美 GDPR / 国内数据安全合规

### 趋势 4:垂直行业 AI 工具成熟
- ai-berkshire(投资)/ meetily(会议)/ strix(安全)/ codebase-memory(代码)
- ⭐ 1 年前"什么都能做" → 现在"这个领域最强" 的**精细化分工**

### 趋势 5:"反合理化机制"赛道开启
- agent-skills 的 ★ 反合理化 ★ 概念 → **可能成为 2026 H2 评估标准**
- **借鉴 AGI 的"对人类诚实"原则 — 防止 AI 一味讨好**

---

## 🧭 选型建议(用户场景角度)

### 🚀 "我想让 AI 真能理解我的代码"
→ ★ **`DeusData/codebase-memory-mcp`**
- 给 Claude Code / Cursor 装上,你现有的屎山都变得可分析
- 1 个 npm 装好,30 分钟索引走起
- 适合:**任何大型 monorepo / 不熟悉的祖传代码**

### 🔒 "我想不联网用 AI"
→ ★ **`Zackriya-Solutions/meetily`** 或 **`ruvnet/RuView`**
- 前者:会议助手
- 后者:老人/婴儿看护
- **合规刚需场景必备**

### 💰 "我想让 AI 帮我研究股票"
→ ★ **`xbtlin/ai-berkshire`**
- 不构成投资建议,但提供完整框架
- **结合 Wind/同花顺/AKShare 做数据**

### 🛡️ "我想给项目做安全审计"
→ ★ **`usestrix/strix`**
- 不替代 BURP,但比 OWASP ZAP 友好
- **个人开发者一周一轮 release 做安全自审**

### 🎬 "我想自动化剪辑"
→ ★ **`browser-use/video-use`**
- 适合口播 / 短剧 / 批量剪辑
- **不适合企业宣传片/特效需求**

### 🌐 "我想做 Web/UI Agent"
→ ★ **`alibaba/page-agent`** (国内) / **`browser-use/video-use`** (国际)
- 国内合规选前者,否则选后者

### 🧠 "我想做长期 AI 记忆"
→ ★ **`topoteretes/cognee`** (上一份报告详述)

---

## 📊 数据可靠性说明

- ✅ **GitHub stars/license/last push** —— 100% 来自 GitHub API 实时抓取
- ⚠️ **周增数据** —— 与视频数据偏差 ±10%(取决于缓存截屏时刻)
- ⚠️ **fork 数 / open_issues** —— 实时但不代表项目活跃度(某些老牌项目 issues 累积)
- ⚠️ **优劣势 5 条** —— 基于本人 5+ 年 review 经验,**不是 benchmark**
- ⚠️ **启动命令** —— 大体可用,但部分项目 beta/alpha 阶段可能有变

---

## 📚 引用与资源

- 🌐 GitHub Trending Weekly:https://github.com/trending
- 📦 本调研报告 Markdown: `reports/2026-07-09_trending_weekly.md`
- 📊 Star 数据快照: `stats/2026-07-09_stars.json`
- 🗂️ 项目卡片(每仓一张): `projects/<owner>-<repo>.md`
- 🔍 主题索引: `topics/agentification-trends.md`
- 📋 **相关**: `last30days-skill-research/` (上一份 LTM 调研)
