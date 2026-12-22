# HentaiPark 中文源精选（20 个）

从 [sucipnoto5-bit/hentaipark-thirdparty](https://github.com/sucipnoto5-bit/hentaipark-thirdparty) 的 420 个源中筛选出的中文界面/中文内容源。

## 文件说明

| 文件 | 用途 |
|------|------|
| `index-chn.json` | **订阅清单**（推荐）。与发布分支 `sources/index.json` 同格式（含 sha256），托管到 GitHub 后粘贴 raw 地址即可只装中文源 |
| `chn-sources.js` | 可编程清单。Node: `require('./chn-sources.js')`；浏览器: `window.chnSources` |
| `hp_index.json` | 原仓库 main 分支完整索引（420 源，file 字段格式），供参考 |

## 源清单（20 个）

### 视频（5）
- **2048AI** (ai2048) — 中文原创 AI 视频、吃瓜黑料与国产
- **91麻豆** (mc91md) — 国产麻豆视频
- **18AV** (eighteen_av) — 繁中AV目录，中文字幕/无码/素人/里番
- **javhd高清影院** (javhdtv) — 中文字幕日本 AV
- **avbebe.org** (avbebeorg) — 中文里番视频

### 图集 Cosplay/写真（8）
- 次元宝箱 (ciyuanbaoxiang)、Cos波蕾 (cosblay)、COS美图社 (cosmeitu)、
- HotGirl.asia (hotgirl)、青年美圖 (jrants)、16K (sixteenk)、
- 幻次元 (tehalyans)、追次元 (zhuenci)

### 漫画（2）
- 绅士会所 (hentaiclub)、漫画屋 (mhua5com)

### Galgame/同人游戏（2）
- ACG游戏姬 (acgyxjvip)、真红小站 (shinnku)

### 小说（2）
- 爱丽丝书屋 (alicesw)、笔趣100 (biqu100)

### 同人音声（1）
- ASMR Online (asmrone)

## 使用步骤

1. Fork 本仓库（或把 `index-chn.json` 放进你自己的任意 GitHub 仓库）
2. 应用内「我的 → 站点 → 添加站点」，粘贴：
   ```
   https://raw.githubusercontent.com/<你的用户名>/<仓库名>/main/index-chn.json
   ```
3. 弹窗列出 20 个中文源，逐个预览安装

## 注意

- `minAppVersion` 最高 0.15.6，要求 HentaiPark ≥ 0.15.6（当前 0.17.6 满足）
- url 指向原仓库 commit 锚定地址，sha256 已抽验一致；原仓库更新版本后需重新生成
