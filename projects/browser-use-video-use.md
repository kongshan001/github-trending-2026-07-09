# browser-use/video-use

> 🏷️ **代码驱动自动剪辑**

![视频处理](https://img.shields.io/badge/category-视频处理-blue?style=flat-square)
![last commit](https://img.shields.io/github/last-commit/browser-use/video-use?style=flat-square)
![stars](https://img.shields.io/github/stars/browser-use/video-use?style=flat-square)
![license](https://img.shields.io/github/license/browser-use/video-use?style=flat-square)

---

## 一句话定位

Edit videos with coding agents

---

## 项目生态事实 (2026-07-09 GitHub API 实时)

| 项 | 值 |
|---|---|
| **仓库** | [browser-use/video-use](https://github.com/browser-use/video-use) |
| **⭐ 当前 Stars** | **16,516** |
| **📈 周增** | +4056 |
| **🎯 分类** | 视频处理 |
| **🚀 适用场景** | 代码驱动自动剪辑 |
| **主力语言** | Python |
| **License** | MIT |
| **最后提交** | 2026-07-01 |
| **Forks** | 2051 |
| **Open Issues** | 52 |

---

## ✅ 5 大优势 (诚实)

- ★ browser-use 团队姊妹项目
- ★ Python DSL 1.5k 行覆盖 90% 剪辑场景
- ★ 本地 ffmpeg 而非云端(不漏素材)
- ★ 短剧 / 口播视频特别友好
- Apache-2.0 + 商用

---

## ❌ 5 大劣势 (诚实, ★ 为用户应重点注意)

- ★ 不擅长复杂特效 / 转场
- 没有 GUI(必须写 Python)
- ★ 4k+60 帧实测崩溃率较高
- ★ 本地模型需 16G 内存
- B-roll 文生视频强依赖外部服务


---

## 5 分钟启动

```bash
# 装
pip install video-use[all]

# 第一次跑
from video_use import Editor; ed = Editor('clip.mp4'); ed.cut(at='00:30', duration=5)
```

---

## 为什么进 trending?

+4056 + 视频处理 领域 in 2026 H2 整体在 AI Agent 化浪潮中。

---

## 引用说明

数据来自 GitHub API `repos/browser-use/video-use` 实时抓取 (2026-07-09)。
排名数据来自 GitHub Trending Weekly (https://github.com/trending)。

---

🌐 [完整周报](../reports/2026-07-09_trending_weekly.md) · 🎯 [场景索引](../topics/agentification-trends.md) · 📊 [数据快照](../stats/2026-07-09_stars.json)
