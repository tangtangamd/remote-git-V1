---
name: demo-video
description: Use when creating demo/presentation videos for any project. Triggers：生成演示视频、演示视频、demo video、录制演示、项目演示、视频生成。Generates MP4 from markdown script via HTML animation + TTS + Playwright recording + MoviePy compositing.
---

# 演示视频自动生成

## Overview

将演示脚本(md) 通过 **HTML 动效 + TTS 配音 + Playwright 录制 + MoviePy 合成** 生成 MP4 演示视频。

核心流水线：`演示脚本(md) → HTML 动效模板 → generate-video.py → MP4`

<HARD-GATE>
必须先完成环境检测（Step 1），再开始内容创作。不可跳过用户对演示脚本的确认。
</HARD-GATE>

## 流程

```dot
digraph demo_video {
    "Step 1: 环境检测" -> "Step 2: 编写演示脚本(md)";
    "Step 2: 编写演示脚本(md)" -> "Step 3: 生成 HTML 动效";
    "Step 3: 生成 HTML 动效" -> "Step 4: 准备素材";
    "Step 4: 准备素材" -> "Step 5: 生成 generate-video.py";
    "Step 5: 生成 generate-video.py" -> "Step 6: 运行生成视频";
    "Step 6: 运行生成视频" -> "Step 7: 验证与调整";
    "Step 7: 验证与调整" -> "Step 2: 编写演示脚本(md)" [label="需调整旁白"];
    "Step 7: 验证与调整" -> "Step 3: 生成 HTML 动效" [label="需调整动画"];
}
```

## 产物结构

所有视频相关文件统一放在项目的 `docs/video/` 目录：

```
docs/video/
├── 演示脚本.md              # 旁白文案 + 时长（唯一数据源）
├── demo-animation.html      # HTML 动效模板（全屏 1920×1080）
├── generate-video.py        # 主生成脚本（4 步流水线）
├── pic/                     # 素材图片
│   ├── 1.png ~ N.png
│   └── 1.jpg ~ N.jpg
├── _tmp/                    # 临时文件（自动创建）
│   ├── audio_*.mp3          # TTS 音频
│   ├── animation-timed.html # 注入时长的 HTML
│   ├── record.js            # Playwright 录制脚本
│   └── video/*.webm         # 录制视频
└── output-video.mp4         # 最终产出
```

---

## Step 1: 环境检测与依赖安装

运行以下检测，缺失则安装：

```python
# 依赖检测清单
checks = [
    ("Python 3",       "python --version"),
    ("Node.js",        "node --version"),
    ("edge-tts",       "python -c \"import edge_tts\""),
    ("moviepy 1.0.3",  "python -c \"from moviepy.editor import VideoFileClip\""),
    ("playwright",     "node -e \"require('playwright')\""),
    ("ffmpeg",         "python -c \"import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())\""),
]
```

**安装命令**:
```bash
pip install moviepy==1.0.3 edge-tts
npm install playwright
npx playwright install chromium
```

### Playwright ffmpeg 问题（Windows 常见）

`npx playwright install ffmpeg` 可能因网络/代理失败。替代方案：

```bash
# 1. 找到 imageio-ffmpeg 自带的 ffmpeg
python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())"
# → C:\Users\xxx\...\imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v7.1.exe

# 2. 根据 Playwright 报错路径创建目标目录并复制
mkdir -p "$LOCALAPPDATA/ms-playwright/ffmpeg-1011"
cp <源路径> "$LOCALAPPDATA/ms-playwright/ffmpeg-1011/ffmpeg-win64.exe"
```

> ffmpeg 目录名（如 `ffmpeg-1011`）取决于 Playwright 版本，根据报错信息确定。

---

## Step 2: 编写演示脚本 (md)

**格式规范**（generate-video.py 的 `parse_script_md()` 依赖此格式）：

```markdown
# 项目演示脚本

> 总时长约 60 秒，N 个 Slide（开场 + M 个模块）

---

## 模块一：标题（~7s）

**展示素材**：描述需要展示的内容

**旁白**（约 35 字）：

"这里是旁白文案，30~40 字为宜。"

---

### ① 子章节标题（~8s）

**展示素材**：描述需要展示的内容

**旁白**（约 35 字）：

"这里是子章节的旁白文案。"
```

**关键约定**：
- `##` 或 `###` 标题 + `（~Ns）` 标记时长
- `**旁白**` 后跟中文引号 `"..."` 包裹的文案
- 同时有时长标记和旁白标记才算有效 slide
- Slide 0（开场页，无旁白，3~4s）由脚本自动添加，md 中不定义
- 每段旁白 30~40 字（TTS +20% 语速约 7~10s/段）
- 总时长建议 60~90s

---

## Step 3: 生成 HTML 动效模板

### 3.1 通用引擎（直接复用）

以下 CSS + JS 是通用引擎，每个项目直接复用，不需重写。

**CSS 通用部分**（插入 `<style>` 中）：

```css
/* ===== 基础 ===== */
*{margin:0;padding:0;box-sizing:border-box}
body{
  width:1920px;height:1080px;overflow:hidden;
  font-family:'Microsoft YaHei','PingFang SC',sans-serif;
  background:var(--bg, #05081a);color:var(--text, #e2e8f0);
}

/* ===== 背景 ===== */
.bg{position:fixed;inset:0;z-index:0;pointer-events:none}
.bg::before{
  content:'';position:absolute;inset:0;
  background:
    radial-gradient(ellipse 800px 600px at 15% 20%, rgba(59,130,246,.07) 0%, transparent 70%),
    radial-gradient(ellipse 600px 500px at 85% 75%, rgba(16,185,129,.06) 0%, transparent 70%),
    radial-gradient(ellipse 400px 400px at 50% 50%, rgba(139,92,246,.04) 0%, transparent 70%);
}
.bg::after{
  content:'';position:absolute;inset:0;
  background-image:
    linear-gradient(rgba(255,255,255,.015) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,.015) 1px, transparent 1px);
  background-size:80px 80px;
}

/* ===== 顶栏 ===== */
.topbar{
  position:fixed;top:0;left:0;right:0;height:56px;z-index:100;
  display:flex;align-items:center;justify-content:space-between;
  padding:0 40px;
  background:rgba(5,8,26,.7);backdrop-filter:blur(16px);
  border-bottom:1px solid rgba(255,255,255,.06);
}
.topbar-left{display:flex;align-items:center;gap:12px}
.topbar-logo{
  width:36px;height:36px;border-radius:10px;
  background:linear-gradient(135deg,#3b82f6,#10b981);
  display:flex;align-items:center;justify-content:center;
  font-size:16px;font-weight:700;color:#fff;
}
.topbar-title{font-size:15px;color:#94a3b8;font-weight:500}
.topbar-dots{display:flex;gap:6px}
.topbar-dot{
  width:8px;height:8px;border-radius:50%;
  background:rgba(255,255,255,.1);transition:all .4s ease;
}
.topbar-dot.active{width:28px;border-radius:4px;background:linear-gradient(90deg,#3b82f6,#10b981)}
.topbar-dot.done{background:rgba(59,130,246,.35)}
.ctrl-group{display:flex;gap:8px}
.ctrl-btn{
  padding:6px 16px;border-radius:8px;border:1px solid rgba(255,255,255,.1);
  background:rgba(255,255,255,.04);color:#94a3b8;font-size:13px;cursor:pointer;
  transition:all .2s;
}
.ctrl-btn:hover{border-color:#3b82f6;color:#e2e8f0}

/* ===== 进度条 ===== */
.progress{position:fixed;top:56px;left:0;height:2px;z-index:100;background:linear-gradient(90deg,#3b82f6,#10b981);transition:width .3s linear}

/* ===== 幻灯片 ===== */
.slide{
  position:absolute;top:56px;left:0;right:0;bottom:0;z-index:10;
  display:flex;flex-direction:column;align-items:center;
  padding:24px 40px 40px;
  opacity:0;transform:scale(.97) translateY(20px);
  transition:opacity .7s ease,transform .7s ease;pointer-events:none;
}
.slide.active{opacity:1;transform:scale(1) translateY(0);pointer-events:auto}
.slide.vcenter{justify-content:center}

/* ===== 字幕 ===== */
.caption{
  position:fixed;bottom:20px;left:50%;transform:translateX(-50%);z-index:90;
  max-width:1500px;width:85%;
  background:rgba(5,8,26,.88);backdrop-filter:blur(16px);
  border:1px solid rgba(255,255,255,.06);border-radius:14px;
  padding:16px 28px;text-align:center;
  font-size:20px;line-height:1.7;color:#cbd5e1;
  opacity:0;transition:opacity .5s ease;
}
.caption.show{opacity:1}

/* ===== 通用组件 ===== */
.tag{
  display:inline-flex;align-items:center;gap:8px;
  padding:5px 18px;border-radius:20px;margin-bottom:12px;
  font-size:16px;font-weight:500;letter-spacing:1px;
  background:rgba(59,130,246,.1);border:1px solid rgba(59,130,246,.2);color:#93c5fd;
}
.tag .num{
  width:24px;height:24px;border-radius:50%;background:#3b82f6;
  display:flex;align-items:center;justify-content:center;
  font-size:13px;color:#fff;font-weight:700;
}
h1.stitle{
  font-size:52px;font-weight:700;margin-bottom:20px;text-align:center;line-height:1.3;
  background:linear-gradient(135deg,#f1f5f9 0%,#93c5fd 50%,#6ee7b7 100%);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
}
.two-col{display:flex;gap:24px;align-items:flex-start;width:100%;flex:1;min-height:0}
.col-left{flex:1;min-width:0;display:flex;flex-direction:column;gap:12px}
.col-pic{
  width:440px;flex-shrink:0;
  opacity:0;transform:scale(.92);transition:all .7s ease;
}
.col-pic.show{opacity:1;transform:scale(1)}
.col-pic img{width:100%;border-radius:14px;box-shadow:0 8px 32px rgba(0,0,0,.5);border:1px solid rgba(255,255,255,.06)}

/* ===== 数据卡片 ===== */
.metrics{display:flex;gap:18px;width:100%}
.metric{
  flex:1;padding:24px;border-radius:14px;text-align:center;
  background:rgba(255,255,255,.025);border:1px solid rgba(255,255,255,.06);
  opacity:0;transform:translateY(18px);transition:all .5s ease;
}
.metric.show{opacity:1;transform:translateY(0)}
.m-val{
  font-size:48px;font-weight:800;margin-bottom:4px;
  background:linear-gradient(135deg,#3b82f6,#10b981);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;
}
.m-name{font-size:16px;color:#94a3b8}
.m-sub{font-size:13px;color:#4a5568;margin-top:2px}

/* ===== 对比条 ===== */
.cmp{margin-top:14px;width:100%;opacity:0;transition:opacity .6s ease}
.cmp.show{opacity:1}
.cmp-row{display:flex;align-items:center;gap:12px;margin-bottom:8px}
.cmp-lbl{width:90px;font-size:15px;color:#7c8db5;text-align:right}
.cmp-trk{flex:1;height:30px;border-radius:8px;background:rgba(255,255,255,.03);overflow:hidden}
.cmp-bar{
  height:100%;border-radius:8px;width:0;transition:width 1.5s ease;
  display:flex;align-items:center;padding-left:12px;font-size:14px;font-weight:700;color:#fff;
}
.cmp-bar.old{background:linear-gradient(90deg,rgba(239,68,68,.55),rgba(239,68,68,.25))}
.cmp-bar.new{background:linear-gradient(90deg,rgba(16,185,129,.65),rgba(16,185,129,.35))}

/* ===== 工具 ===== */
@keyframes rise{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}
```

**JS 通用引擎**（插入 `<script>` 中）：

```javascript
/* ===== 配置（由 generate-video.py 动态注入） ===== */
// var CFG=[{dur:3000, txt:''}, {dur:7000, txt:'旁白...'}, ...];

var TOTAL=CFG.reduce(function(a,c){return a+c.dur},0);
var cur=0,paused=false,timer=null,t0=0;

/* ===== 通用计数器动画 ===== */
function counter(el,from,to,ms){
  var s=performance.now();
  (function tick(now){
    var p=Math.min((now-s)/ms,1),e=1-Math.pow(1-p,3);
    el.textContent=Math.round(from+(to-from)*e);
    if(p<1)requestAnimationFrame(tick);
  })(s);
}

/* ===== 显示页面 ===== */
function show(i){
  document.querySelectorAll('.slide').forEach(function(s){s.classList.remove('active')});
  document.getElementById('s'+i).classList.add('active');
  document.querySelectorAll('.topbar-dot').forEach(function(d){
    var di=+d.dataset.i;
    d.className='topbar-dot'+(di===i?' active':di<i?' done':'');
  });
  var cap=document.getElementById('cap');
  if(CFG[i].txt){cap.textContent=CFG[i].txt;cap.classList.add('show')}
  else cap.classList.remove('show');
  setTimeout(function(){anim(i)},300);
}

/* ===== 播放控制 ===== */
function schedule(){
  if(paused)return;
  timer=setTimeout(function(){if(cur<CFG.length-1){cur++;show(cur);schedule()}},CFG[cur].dur);
}
function progress(){
  if(paused)return;
  var elapsed=CFG.slice(0,cur).reduce(function(a,c){return a+c.dur},0);
  var inSlide=Date.now()-t0-elapsed;
  var pct=Math.min(((elapsed+Math.min(inSlide,CFG[cur].dur))/TOTAL)*100,100);
  document.getElementById('prog').style.width=pct+'%';
  requestAnimationFrame(progress);
}
function togglePause(){
  paused=!paused;
  document.getElementById('btnPause').innerHTML=paused?'&#9654; 继续':'&#9646;&#9646; 暂停';
  if(!paused){schedule();progress()}else clearTimeout(timer);
}
function go(d){
  clearTimeout(timer);
  var n=cur+d;if(n<0||n>=CFG.length)return;
  cur=n;resetAnims();show(cur);if(!paused)schedule();
}
function restart(){
  clearTimeout(timer);paused=false;cur=0;
  document.getElementById('btnPause').innerHTML='&#9646;&#9646; 暂停';
  resetAnims();t0=Date.now();show(0);schedule();progress();
}

/* ===== 键盘控制 ===== */
document.addEventListener('keydown',function(e){
  if(e.key===' '){e.preventDefault();togglePause()}
  if(e.key==='ArrowRight'||e.key==='ArrowDown')go(1);
  if(e.key==='ArrowLeft'||e.key==='ArrowUp')go(-1);
  if(e.key==='r'||e.key==='R')restart();
});

/* ===== 启动 ===== */
t0=Date.now();show(0);schedule();progress();
```

### 3.2 项目特定部分（每次需编写）

以下部分根据项目演示内容生成：

1. **HTML `<body>` 中的 slide 内容** — 每个 `<div class="slide" id="s0">` ~ `<div class="slide" id="sN">`
2. **顶栏 dots** — `<div class="topbar-dot" data-i="0">` 数量与 slide 数匹配
3. **项目特定 CSS** — 各 slide 内部组件的样式（卡片、列表、图片布局等）
4. **`anim(i)` 分发函数** — 根据 slide 序号调用对应动画函数
5. **`anim0()` ~ `animN()` 函数** — 每页的元素入场动画（使用 `.show` class + `setTimeout` 编排时序）
6. **`resetAnims()` 函数** — 重置所有动画状态（移除 `.show` class、重置计数器文本等）
7. **`CFG` 数组** — 占位即可，由 `generate-video.py` 动态注入实际值

**HTML 骨架模板**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=1920, height=1080">
<title>项目名 演示</title>
<style>
  /* ← 粘贴上方通用 CSS */
  /* ← 添加项目特定 CSS */
</style>
</head>
<body>

<div class="bg"></div>

<!-- 顶栏 -->
<div class="topbar">
  <div class="topbar-left">
    <div class="topbar-logo">CC</div>
    <div class="topbar-title">项目标语</div>
  </div>
  <div class="topbar-dots" id="dots">
    <!-- 根据 slide 数量生成 -->
    <div class="topbar-dot" data-i="0"></div>
    <div class="topbar-dot" data-i="1"></div>
    <!-- ... -->
  </div>
  <div class="ctrl-group">
    <button class="ctrl-btn" onclick="togglePause()" id="btnPause">&#9646;&#9646; 暂停</button>
    <button class="ctrl-btn" onclick="restart()">&#8634; 重播</button>
    <button class="ctrl-btn" onclick="go(-1)">&#9664;</button>
    <button class="ctrl-btn" onclick="go(1)">&#9654;</button>
  </div>
</div>

<div class="progress" id="prog"></div>
<div class="caption" id="cap"></div>

<!-- ===== Slide 0: 开场 ===== -->
<div class="slide vcenter active" id="s0">
  <h1 class="stitle">项目标题</h1>
  <!-- 开场页内容 -->
</div>

<!-- ===== Slide 1~N: 正文 ===== -->
<div class="slide" id="s1">
  <!-- 每个 slide 的内容 -->
</div>

<script>
/* CFG 占位，由 generate-video.py 注入 */
var CFG=[
  {dur:3000, txt:''},
  {dur:7000, txt:'占位旁白...'}
];

/* ← 粘贴上方通用 JS 引擎 */

/* ===== 各页动画（项目特定） ===== */
function anim(i){
  if(i===0) anim0();
  if(i===1) anim1();
  // ...
}

function anim0(){
  // 开场页动画
}
function anim1(){
  // Slide 1 动画
}
// ...

function resetAnims(){
  // 重置所有 .show class
  document.querySelectorAll('.show').forEach(function(e){e.classList.remove('show')});
  // 重置计数器、进度条等
}
</script>
</body>
</html>
```

### 3.3 常用动画模式速查

| 模式 | CSS | JS 触发 |
|------|-----|---------|
| 淡入上移 | `opacity:0;transform:translateY(N);transition:all .5s` | `el.classList.add('show')` |
| 缩放入场 | `opacity:0;transform:scale(.9);transition:all .5s` | `el.classList.add('show')` |
| 左滑入 | `opacity:0;transform:translateX(-20px);transition:all .5s` | `el.classList.add('show')` |
| 数字计数 | `.m-val{font-size:48px}` + `data-to="164"` | `counter(el, 0, 164, 1000)` |
| 进度条 | `.cmp-bar{width:0;transition:width 1.5s}` | `el.style.width='80%'` |
| 逐条弹出 | 列表项 `.fix-row` 带偏移 | `forEach + setTimeout(j*350)` |
| 旋转环 | `animation:spin 1.5s linear infinite` | `el.classList.add('on')` |

**时序编排参考**：
```javascript
// 元素逐个入场（每项间隔 300~400ms）
items.forEach(function(item, j){
  setTimeout(function(){ item.classList.add('show') }, 400 + j * 350);
});
// 汇总信息延迟出现（所有元素入场后 200~500ms）
setTimeout(function(){ summary.classList.add('show') }, 400 + items.length * 350 + 200);
// 截图右栏稍早于文字出现
setTimeout(function(){ pic.classList.add('show') }, 600);
```

---

## Step 4: 准备素材

- 检查演示脚本中引用的图片文件
- 素材放在 `docs/video/pic/` 目录
- 支持 png/jpg，建议 1920×1080 或等比缩放
- 截图可用系统截图工具或 Playwright 自动截取

---

## Step 5: 生成 generate-video.py

以下是完整的通用脚本模板，**仅需修改顶部配置区**：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
演示视频自动生成脚本

流程: edge-tts 配音 → 动态生成定时 HTML → Playwright 录制 → MoviePy 合成

用法: cd docs/video && PYTHONIOENCODING=utf-8 python generate-video.py

依赖:
  pip install moviepy==1.0.3 edge-tts
  npm install playwright  (需 Chromium: npx playwright install chromium)
"""

import asyncio
import os
import re
import subprocess
import sys
from pathlib import Path

# ---------------------------------------------------------------------------
# 配置区（每个项目只需修改此区域）
# ---------------------------------------------------------------------------

WIDTH, HEIGHT = 1920, 1080
TMP_DIR = Path("_tmp")
OUTPUT_VIDEO = Path("output-video.mp4")
HTML_TEMPLATE = Path("demo-animation.html")      # ← 改为你的 HTML 文件名
SCRIPT_MD = Path("演示脚本.md")                    # ← 改为你的演示脚本文件名

TTS_VOICE = "zh-CN-YunjianNeural"  # 男声沉稳；女声可用 zh-CN-XiaoxiaoNeural
TTS_RATE = "+20%"                  # 语速调整

SLIDES = []  # 由 parse_script_md() 填充


# ---------------------------------------------------------------------------
# 解析演示脚本 md
# ---------------------------------------------------------------------------

def parse_script_md():
    """从演示脚本 md 解析旁白文案和默认时长。

    md 格式要求：
      ## 标题（~Ns）  + **旁白**："..." → 有效 slide
      Slide 0（开场，无旁白）由脚本自动添加。
    """
    text = SCRIPT_MD.read_text(encoding="utf-8")

    # Slide 0: 开场（无旁白，默认 3s）
    slides = [{"narration": None, "default_dur": 3000}]

    sections = re.split(r'(?=^#{2,3}\s+)', text, flags=re.MULTILINE)

    for section in sections:
        dur_match = re.search(r'[（(]~(\d+)s[）)]', section)
        if not dur_match:
            continue

        narr_match = re.search(
            r'\*\*旁白\*\*.*?[""\u201c]([^""\u201d]+)[""\u201d]',
            section, re.DOTALL
        )
        if not narr_match:
            continue

        default_dur = int(dur_match.group(1)) * 1000
        narration = narr_match.group(1).strip()
        slides.append({"narration": narration, "default_dur": default_dur})

    return slides


# ---------------------------------------------------------------------------
# Step 1: TTS 配音
# ---------------------------------------------------------------------------

async def generate_tts():
    """用 edge-tts 生成旁白音频"""
    import edge_tts

    TMP_DIR.mkdir(exist_ok=True)
    for f in TMP_DIR.glob("audio_*.mp3"):
        f.unlink()

    audio_files = {}
    for i, slide in enumerate(SLIDES):
        if slide["narration"]:
            out_path = TMP_DIR / f"audio_{i}.mp3"
            print(f"  [TTS] slide {i} 生成中...")
            comm = edge_tts.Communicate(slide["narration"], TTS_VOICE, rate=TTS_RATE)
            await comm.save(str(out_path))
            audio_files[i] = str(out_path)
            print(f"  [TTS] slide {i} -> {out_path}")
    return audio_files


# ---------------------------------------------------------------------------
# Step 2: 动态生成定时 HTML
# ---------------------------------------------------------------------------

def get_audio_duration(audio_path):
    """获取音频文件时长（秒）"""
    from moviepy.editor import AudioFileClip
    clip = AudioFileClip(audio_path)
    dur = clip.duration
    clip.close()
    return dur


def generate_timed_html(audio_files):
    """替换 HTML 模板中的 CFG 时长/字幕，写入 _tmp/"""

    durations = []
    for i, slide in enumerate(SLIDES):
        if i in audio_files:
            audio_ms = int(get_audio_duration(audio_files[i]) * 1000)
            dur = max(audio_ms + 1000, slide["default_dur"])
        else:
            dur = slide["default_dur"]
        durations.append(dur)
        extra = f" (音频 {audio_ms}ms)" if i in audio_files else ""
        print(f"  [时长] slide {i}: {dur}ms{extra}")

    # 构建新 CFG 数组
    cfg_lines = []
    for i, slide in enumerate(SLIDES):
        txt = (slide["narration"] or "").replace("\\", "\\\\").replace("'", "\\'")
        cfg_lines.append(f"  {{dur:{durations[i]}, txt:'{txt}'}}")
    new_cfg = "var CFG=[\n" + ",\n".join(cfg_lines) + "\n];"

    html = HTML_TEMPLATE.read_text(encoding="utf-8")

    # 替换 CFG 数组
    html = re.sub(r"var CFG=\[.*?\];", new_cfg, html, flags=re.DOTALL)

    # 注入 <base href> 解决相对路径
    base_url = "file:///" + Path.cwd().resolve().as_posix() + "/"
    html = html.replace("<head>", f'<head>\n<base href="{base_url}">')

    # 隐藏控制按钮（录制时不需要）
    html = html.replace("</style>", ".ctrl-group{display:none!important}\n</style>")

    out_path = TMP_DIR / "animation-timed.html"
    out_path.write_text(html, encoding="utf-8")
    print(f"  [HTML] -> {out_path}")
    return durations, str(out_path)


# ---------------------------------------------------------------------------
# Step 3: Playwright 录制 HTML 动画
# ---------------------------------------------------------------------------

def record_html(html_path, total_duration_ms):
    """用 Playwright Chromium 录制 HTML 动画为 .webm"""

    html_url = "file:///" + Path(html_path).resolve().as_posix()
    video_dir = TMP_DIR / "video"
    video_dir.mkdir(exist_ok=True)

    for f in video_dir.glob("*.webm"):
        f.unlink()

    vdir_posix = video_dir.resolve().as_posix()
    wait_ms = total_duration_ms + 2000

    record_js = f"""\
let chromium;
try {{ ({{ chromium }} = require('playwright')); }} catch(_) {{
  try {{ ({{ chromium }} = require('playwright-core')); }} catch(_) {{
    console.error('错误: 找不到 playwright 模块');
    console.error('请运行: npm install playwright && npx playwright install chromium');
    process.exit(1);
  }}
}}

(async () => {{
  console.log('启动 Chromium...');
  const browser = await chromium.launch();
  const context = await browser.newContext({{
    viewport: {{ width: {WIDTH}, height: {HEIGHT} }},
    recordVideo: {{ dir: '{vdir_posix}', size: {{ width: {WIDTH}, height: {HEIGHT} }} }}
  }});
  const page = await context.newPage();
  await page.evaluate(() => document.body.style.background = '#05081a');
  console.log('打开 HTML 动画...');
  await page.goto('{html_url}');
  console.log('等待动画播放 ({wait_ms}ms)...');
  await page.waitForTimeout({wait_ms});
  console.log('关闭浏览器，保存视频...');
  await context.close();
  await browser.close();
  console.log('录制完成');
}})();
"""
    script_path = TMP_DIR / "record.js"
    script_path.write_text(record_js, encoding="utf-8")

    # 设置 NODE_PATH 查找 playwright 模块
    env = os.environ.copy()
    node_paths = []
    # 常见 node_modules 位置（根据项目结构调整）
    for candidate in [
        Path("../../node_modules"),
        Path("../node_modules"),
        Path("node_modules"),
    ]:
        resolved = candidate.resolve()
        if resolved.exists():
            node_paths.append(str(resolved))
    if node_paths:
        existing = env.get("NODE_PATH", "")
        env["NODE_PATH"] = os.pathsep.join(node_paths) + (
            os.pathsep + existing if existing else ""
        )

    print(f"  [录制] Playwright 录制中 (~{wait_ms // 1000}s)...")
    timeout_sec = wait_ms // 1000 + 60

    result = subprocess.run(
        ["node", str(script_path)],
        capture_output=True,
        text=True,
        encoding="utf-8",
        errors="replace",
        timeout=timeout_sec,
        env=env,
    )
    if result.stdout:
        for line in result.stdout.strip().split("\n"):
            print(f"  [Playwright] {line}")
    if result.returncode != 0:
        print("  [错误] Playwright 录制失败:")
        print(result.stderr)
        sys.exit(1)

    videos = sorted(video_dir.glob("*.webm"), key=lambda f: f.stat().st_mtime)
    if not videos:
        print("  [错误] 未找到录制的视频文件")
        sys.exit(1)

    video_path = str(videos[-1])
    print(f"  [录制] -> {video_path}")
    return video_path


# ---------------------------------------------------------------------------
# Step 4: MoviePy 合成视频
# ---------------------------------------------------------------------------

def compose_video(video_path, audio_files, durations):
    """将录制视频 + TTS 音频合成为最终 MP4"""
    from moviepy.editor import VideoFileClip, AudioFileClip, CompositeAudioClip

    print(f"  [加载] 视频: {video_path}")
    video = VideoFileClip(video_path)

    audio_clips = []
    cumulative_s = 0.0
    for i in range(len(SLIDES)):
        if i in audio_files:
            ac = AudioFileClip(audio_files[i]).set_start(cumulative_s)
            audio_clips.append(ac)
            print(f"  [音频] slide {i} @ {cumulative_s:.1f}s")
        cumulative_s += durations[i] / 1000

    if audio_clips:
        video = video.set_audio(CompositeAudioClip(audio_clips))

    # 裁剪：跳过 Playwright 加载空白帧
    total_s = sum(durations) / 1000
    LOAD_TRIM = 0.8
    print(f"  [裁剪] 跳过开头 {LOAD_TRIM}s 空白帧")
    video = video.subclip(LOAD_TRIM, min(video.duration, total_s + LOAD_TRIM))

    print(f"  [导出] -> {OUTPUT_VIDEO} ({video.duration:.1f}s)")
    video.write_videofile(
        str(OUTPUT_VIDEO),
        codec="libx264",
        audio_codec="aac",
        bitrate="8000k",
        fps=30,
        threads=4,
        logger="bar",
    )
    dur = video.duration
    video.close()
    print(f"\n✓ 视频已生成: {OUTPUT_VIDEO} ({dur:.1f}s)")

    # 缩略图：从第 3 秒提取帧作为封面
    ffmpeg = None
    try:
        import imageio_ffmpeg
        ffmpeg = imageio_ffmpeg.get_ffmpeg_exe()
    except ImportError:
        import shutil
        ffmpeg = shutil.which("ffmpeg")
    if ffmpeg:
        thumb = str(TMP_DIR / "thumbnail.jpg")
        tmp_out = str(OUTPUT_VIDEO) + ".tmp.mp4"
        print("  [封面] 提取第3秒帧作为缩略图...")
        subprocess.run(
            [ffmpeg, "-y", "-i", str(OUTPUT_VIDEO), "-ss", "3",
             "-vframes", "1", "-q:v", "2", thumb],
            capture_output=True, text=True
        )
        if os.path.exists(thumb):
            print("  [封面] 嵌入缩略图到 MP4...")
            subprocess.run(
                [ffmpeg, "-y", "-i", str(OUTPUT_VIDEO), "-i", thumb,
                 "-map", "0", "-map", "1", "-c", "copy", "-c:v:1", "mjpeg",
                 "-disposition:v:1", "attached_pic", tmp_out],
                capture_output=True, text=True
            )
            if os.path.exists(tmp_out):
                os.replace(tmp_out, str(OUTPUT_VIDEO))
                print("  [封面] ✓ 缩略图已嵌入")
            else:
                print("  [封面] ⚠ 嵌入失败，使用原视频")
        else:
            print("  [封面] ⚠ 帧提取失败，跳过缩略图")
    else:
        print("  [封面] ⚠ 未找到 ffmpeg，跳过缩略图嵌入")


# ---------------------------------------------------------------------------
# main
# ---------------------------------------------------------------------------

def main():
    print("=" * 60)
    print("  演示视频自动生成")
    print("  TTS -> 定时HTML -> Playwright录制 -> 合成")
    print("=" * 60)

    global SLIDES
    if not SCRIPT_MD.exists():
        print(f"错误: 找不到演示脚本 {SCRIPT_MD}")
        sys.exit(1)
    SLIDES = parse_script_md()
    narrated = sum(1 for s in SLIDES if s["narration"])
    print(f"✓ 演示脚本解析完成: {len(SLIDES)} 个 slide（{narrated} 段旁白）")
    for i, s in enumerate(SLIDES):
        tag = s["narration"][:20] + "..." if s["narration"] and len(s["narration"]) > 20 else (s["narration"] or "(无旁白)")
        print(f"    slide {i}: {s['default_dur']}ms | {tag}")

    if not HTML_TEMPLATE.exists():
        print(f"错误: 找不到 HTML 模板 {HTML_TEMPLATE}")
        sys.exit(1)

    # Step 1: TTS 配音
    print("\n[Step 1/4] 生成 TTS 配音...")
    audio_files = asyncio.run(generate_tts())
    print(f"✓ TTS 完成, {len(audio_files)} 段音频")

    # Step 2: 生成定时 HTML
    print("\n[Step 2/4] 生成定时 HTML...")
    durations, html_path = generate_timed_html(audio_files)
    total_ms = sum(durations)
    print(f"✓ 定时 HTML 已生成 (总时长 {total_ms / 1000:.1f}s)")

    # Step 3: Playwright 录制
    print("\n[Step 3/4] Playwright 录制 HTML 动画...")
    video_path = record_html(html_path, total_ms)
    print("✓ 录制完成")

    # Step 4: 合成视频
    print("\n[Step 4/4] 合成视频...")
    compose_video(video_path, audio_files, durations)

    print("\n" + "=" * 60)
    print("  全部完成！")
    print("=" * 60)


if __name__ == "__main__":
    main()
```

---

## Step 6: 运行生成视频

```bash
cd docs/video && PYTHONIOENCODING=utf-8 python generate-video.py
```

> `PYTHONIOENCODING=utf-8` 必须设置（Windows 默认 GBK 会导致中文路径/输出崩溃）。

---

## Step 7: 验证与调整

1. 检查 `_tmp/animation-timed.html` — 打开浏览器预览，确认 CFG 注入正确
2. 播放 `output-video.mp4` — 验证各 slide 时长、字幕、动画
3. 微调路径：
   - **改旁白/时长** → 编辑演示脚本 md → 重新运行
   - **改动画效果** → 编辑 HTML 模板 → 重新运行
   - **改 TTS 语音** → 修改 generate-video.py 配置区

---

## 踩坑速查

| 问题 | 原因 | 解决 |
|------|------|------|
| `UnicodeDecodeError: 'gbk'` | Windows 默认 GBK 编码 | `PYTHONIOENCODING=utf-8` + subprocess 加 `encoding="utf-8", errors="replace"` |
| `Cannot find module 'playwright'` | Node 找不到模块 | 设 `NODE_PATH` 指向 node_modules 目录 |
| `ffmpeg-win64.exe doesn't exist` | Playwright 缺 ffmpeg 组件 | 从 imageio-ffmpeg 复制到 ms-playwright 目录 |
| 图片不显示 | `_tmp/` 子目录相对路径失效 | 注入 `<base href="file:///绝对路径/">` |
| Windows 路径反斜杠 | `file:///` URL 需正斜杠 | `Path.resolve().as_posix()` |
| CSS `!important` 覆盖特殊类 | 注入全量样式时误覆盖子类 | 为特殊类追加更高特异性规则（如 `.a.b` > `.a`） |
| 环境代理干扰 | http_proxy 影响网络请求 | curl 加 `--noproxy localhost`，Playwright 加 `--no-proxy-server` |

## TTS 语音选项

| Voice ID | 性别 | 风格 |
|----------|------|------|
| `zh-CN-YunjianNeural` | 男 | 沉稳专业（推荐演示） |
| `zh-CN-YunxiNeural` | 男 | 年轻活泼 |
| `zh-CN-XiaoxiaoNeural` | 女 | 温柔自然 |
| `zh-CN-XiaoyiNeural` | 女 | 清晰干练 |

## 常用终端模拟动画模式

终端模拟是演示 CLI 工具（如 Claude Code）时的常见需求，以下为已验证的 CSS + JS 模式：

### CSS 终端样式
```css
.term-panel{
  background:rgba(0,0,0,.4);border:1px solid rgba(255,255,255,.08);
  border-radius:10px;padding:14px 16px;font-family:'Cascadia Code','Fira Code',monospace;
  font-size:13px;line-height:1.7;
}
.term-line{opacity:0;transform:translateY(8px);transition:all .4s ease}
.term-line.show{opacity:1;transform:translateY(0)}
.term-prompt{color:#6ee7b7}      /* 绿色 $ 提示符 */
.term-cmd{color:#93c5fd}          /* 蓝色命令 */
.term-success{color:#6ee7b7}      /* 绿色成功 ✓ */
.term-fail{color:#fca5a5}         /* 红色失败 ✗ */
.term-info{color:#94a3b8}         /* 灰色信息 */
.term-warn{color:#fbbf24}         /* 黄色警告 */
```

### JS 逐行出现动画
```javascript
// 终端行逐行出现（间隔 400~600ms）
var ids = ['t1','t2','t3','t4','t5'];
ids.forEach(function(id, j){
  setTimeout(function(){
    document.getElementById(id).classList.add('show');
  }, 3000 + j * 500);
});
```

### 适用场景
- CLI 工具操作实录（命令 → 输出 → 结果）
- 测试执行过程（命令 → 失败 → 修复 → 通过）
- Agent 并行工作过程（创建 → 进度条 → 完成）
- 代码结构树展示（目录逐行出现）

## 已验证案例

| 项目 | Slide 数 | 视频时长 | 备注 |
|------|---------|---------|------|
| unit-photo v2（旧应用重构提效） | 8 | 64.6s | 基础版 |
| unit-photo v5（丰富化动画） | 10 | 128.0s | 终端模拟 + 代码结构树 + 测试实录 |
