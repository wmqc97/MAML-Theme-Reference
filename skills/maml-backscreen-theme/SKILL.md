---
name: maml-backscreen-theme
description: >-
  小米手机背屏（后盖屏）MAML 主题开发技能。覆盖 WebView 加载 HTML 到背屏、摄像头避让、
  MediaSession 媒体信息与歌词、AOD 息屏、MAML↔HTML 双向通信、数据绑定、机型适配、打包安装全流程。
  当用户要创建、修改、排障小米背屏主题（成品统一 .zip，含 HTML/WebView 型与纯 MAML 型）时使用。
  关键词：背屏主题、后盖屏、MAML、manifest.xml、WebView 加载 HTML、歌词、歌名、MusicControl、
  充电动画、AOD 息屏、摄像头避让、doAction、window.maml、description.xml、var_config。
license: MIT
---

# MAML 背屏主题开发

小米背屏（后盖屏 / 小屏）MAML 主题开发技能，基于多主题实战 + 反编译验证。

## 何时使用

- 创建 / 修改 / 排障小米背屏主题
- 把 HTML / WebView 内容加载到背屏
- 在背屏显示系统数据（电量、存储、步数、天气、媒体信息）
- 背屏音乐主题：歌名 / 歌手 / 进度 / 歌词 / 播放控制
- AOD 息屏、摄像头避让、多机型适配
- 打包、校验、装机测试

## 关键常量（先记住）

| 项 | 值 |
|----|----|
| 背屏物理分辨率 | **976×596**（横向） |
| WebView CSS 视口 | **348×212**，dpr **2.8125** |
| 摄像头避让 | 左侧挖孔 **296px**（物理）≈ **31vw**；`SAFE = 0.30W` |
| 四角圆角 | **101px** 物理（贴顶元素内收 ≥38px） |
| 设计基准 | manifest `screenWidth="976"` + `scaleByDensity="false"` |
| 主题包结构 | `manifest.xml` + `var_config.xml` + `description.xml` + `web/` |
| 打包后缀 | **所有背屏主题成品统一 `.zip`**（交付/上架都用 .zip；严禁 `.zip.zip` / `.mrc.mrc`） |
| **web/ 文件数** | **必须 ≤5**，否则重启黑屏（见 12 号 §9.1） |

> 📦 **成品交付硬性规范**：所有背屏主题成品（纯 MAML / WebView / AOD 型）**统一 `.zip` 后缀**。
> 成品仓目录 `/sdcard/MiRoot/themes/`，命名 `主题名_vX.Y.zip`；严禁 `.zip.zip` / `.mrc.mrc` 重复后缀。

## 🚨 铁律 1：var_config 开关不能当默认状态（2026-10-09 用户确认）

> **首次加载 / Hook 直装时，var_config 的设置项读不到值**（返回 null/undefined），
> **必须用户手动重新应用一次主题才生效**。所以它只能当「隐藏开关」，不能当「初始状态」。

```js
/* ✅ 正确：默认值写死，开关只做「事后覆盖」；读不到 ≠ 关闭 */
var CFG = { fx_rain:1, show_music:1, aod_min:1 };   /* 默认全开，硬编码 */
for (var k in CFG){
  var v = gn([k], -1);                       /* -1 = 读不到 */
  if (v >= 0) CFG[k] = (v === 1) ? 1 : 0;    /* 仅真值才覆盖 */
}

/* ❌ 错误：拿设置项当默认状态 → 首次读到 0 → 功能整个消失 */
var showX = gn(['show_x'], 0);
```

| 用途 | 可否做 var_config 项 |
|------|:--:|
| 隐藏开关（开了才隐藏元素） | ✅ 推荐 |
| 省电开关（关了才停动效） | ✅ 可 |
| **默认要开启的功能** | ❌ **禁止** |
| **主视觉 / 配色 / 布局** | ❌ **禁止** |

**血的教训**：赛博矩阵全息时钟 v2.0~v3.4 `fx_rain` 默认值写在 var_config，
Hook 直装后读到 0 → **矩阵雨背景整个消失**，多轮误判为渲染 bug。

详见 [11 号 §六](references/配置规范/11-var-config-配置项完整示例.md) / [14 号 §八](references/实战技巧/14-背屏Web主题-AI创作规范.md) / [07 号 坑13](references/实战技巧/07-踩坑记录.md)。



## 🚨 铁律 2：显隐开关一律用「反向」

**开启 = 隐藏，默认全部关闭（`default="0"`）** —— 这是铁律 1 的首选解法。

```xml
<OnOff name="hide_music" displayTitle="隐藏音乐状态区" default="0"/>
<OnOff name="hide_rain"  displayTitle="隐藏矩阵雨背景(省电)" default="0"/>
```
```js
var CFG = { hide_music:0, hide_rain:0 };
if (CFG.hide_rain !== 1) drawRain();    /* 未开启隐藏 → 显示（!== 1） */
```

| 设计 | 开关名 | 默认 | 读不到时 | 结果 |
|------|--------|:--:|------|:--:|
| ❌ 正向 | `show_x` | 1 | 读到 0 | **功能消失** |
| ✅ 反向 | `hide_x` | 0 | 读到 0 | **正常显示** |

反向是**结构性安全**（异常值落在正确结果上），代码兜底只是第二层保险。


## 🚨 铁律 3：设置项滑块用 `<SeekBar>`，不是 `<Slider>`（2026-10-09 实测）

**背屏系统设置不认 `<Slider>`** —— 写了不渲染，界面看不到任何控件。
**正确控件是 `<SeekBar>`，且必须带 `uiType`。**

```xml
<!-- ✅ uiType="1" 拖动滑条（连续值：字号/透明度/模糊度） -->
<SeekBar name="rain_blur_pct" displayTitle="背景模糊度"
         default="40" from="0" to="100" uiType="1">
  <Language displayTitle="背景模糊度" locale="zh_CN"/>
</SeekBar>

<!-- ✅ uiType="2" 步进选择器（离散档位：粗细/背景图） -->
<SeekBar name="bold" displayTitle="粗细" default="450" from="150" to="700" uiType="2"/>
```

实测：全库 34 个主题用 `SeekBar`（有效），**0 个**用 `Slider`（无效）。

**防呆**：写控件前先统计跑通主题用的标签名
```bash
for f in /sdcard/MiRoot/themes/*.zip; do unzip -p "$f" var_config.xml 2>/dev/null | grep -o '<[A-Z][A-Za-z]*'; done | sort | uniq -c | sort -rn
```
出现 0 次的控件名 → 不要用。



## 🚨 铁律 4：变量必须先声明后引用，且不可重复定义（2026-10-10 血泪实证）

> **背屏黑屏的头号原因。** 两条都会导致 **MAML 解析中断 → 主题完全不加载 → 黑屏**。

### 4.1 引用 var_config 变量前必须先「转发声明」

**错误**（黑屏）：
```xml
<Var name="wakeWant" expression="ifelse((eq(#mctl.music_state,1) ** (! #disable_music_wake)), 1, 0)"/>
<!--                                                      ↑ var_config 变量，但 manifest 里从未声明 → 崩溃 -->
```

**正确**（跑通）：
```xml
<!-- ① 先转发声明到 manifest 作用域 -->
<Var name="wake_dis" type="number" expression="#disable_music_wake"/>
<!-- ② 再在其它表达式里引用已声明的变量 -->
<Var name="wakeWant" expression="ifelse((eq(#wake_play,1) ** (! #wake_dis)), 1, 0)"/>
```

**跑通主题的实证**：
```xml
<!-- 「播放器」主题第 142 行 -->
<Var name="is_pause" type="number" expression="0" const="true"/>
<!-- 「播放器」手势层第 1216 行 -->
<Var name="miroot_gesture_disable" type="number" expression="#miroot_gesture_disable"/>
```
→ **所有 var_config 变量在 manifest 里使用时，都有对应的 `<Var>` 声明。**

### 4.2 同名变量不可重复定义

**错误**（黑屏）：
```xml
<Var name="wakeWant" expression="...A..."/>   <!-- 第 34 行 -->
<Var name="wakeWant" expression="...B..."/>   <!-- 第 93 行  ← 重复！解析中断 -->
```

### 4.3 每次改完 manifest 必跑两项检查

```bash
cd 主题目录

# ① 重复变量检查（输出非空 = 有重复，必须修）
grep -o '<Var name="[a-zA-Z_]*"' manifest.xml | sed 's/<Var name="//; s/"//' | sort | uniq -c | awk '$1>1'

# ② 未声明引用检查：列出 manifest 里引用的所有 #变量，
#    对照 manifest+var_config 里是否有定义
grep -o '#[a-zA-Z_][a-zA-Z0-9_.]*' manifest.xml | sort -u > /tmp/used.txt
grep -o 'name="[a-zA-Z_][a-zA-Z0-9_.]*"' manifest.xml var_config.xml | sed 's/.*name="//; s/"//' | sort -u > /tmp/declared.txt
comm -23 /tmp/used.txt <(sed 's/^/#/' /tmp/declared.txt)   # 仅被引用未声明（系统变量可忽略）
```

### 4.4 黑屏快速定位法（二分法）

```bash
# 症状：WebView 未加载
ls /data/system/theme_magic/maml_web_temp/*.html   # 空 = 没加载

# 判据：安装后是否生成新的 HTML（时间戳）
stat -c '%y %s' /data/system/theme_magic/maml_web_temp/*.html
#   · 生成新 HTML（时间=安装后）→ 正常
#   · 无新 HTML → MAML 解析失败（语法问题）

# 二分定位：把新增的 MAML 段整段注释掉 → 重新安装 → 看是否恢复
#   恢复了 → 问题就在被注释的那段；再逐块加回，精确定位
```


## 工作流程

1. **定位文档**：读 [references/00-索引.md](references/00-索引.md)（关键词 → 文件映射），按需只读 1~3 篇。
2. **确认需求**：机型、效果、配色、功能取舍不明确时**先问用户**，不要猜。
   **先定形态**（主题/小卡片/应用卡）——三者手势与 AOD 要求不同，见 21 号。
3. **写文件**：照抄 [13 号模板](references/实战技巧/13-HTML背屏主题完整示例-星舰矩阵时钟.md) 起步，默认约定见 [14 号规范](references/实战技巧/14-背屏Web主题-AI创作规范.md)。
4. **体检**：HTML 抽 `<script>` 做语法检查（防黑屏）；manifest 做 XML 良构检查。
5. **打包**：`miroot_theme_pack` `format=zip`（**所有背屏主题成品统一 .zip**），`outputName` 写完整名（**不要带 `.zip` 后缀**，工具会自动加）。
6. **装机**：`miroot_theme_test_install` **优先 Hook 直装**（`directApply=true`，需 root + 模块）；失败再走替换流程。
7. **验证**：`md5sum` 比对源包与 `rearScreen/rearscreen_third_*.mrc`；确认 `maml_web_temp` 解压；读日志排查。
8. **改完 HTML 一律重走 4~6 步**，不要用 shell 拼接改代码（曾坏档丢函数）。

## 核心模式速查

### WebView 加载 HTML

```xml
<Widget version="2" frameRate="30" scaleByDensity="false" screenWidth="976" transparentSurface="true">
  <WebView name="wv" x="0" y="0" w="#view_width" h="#view_height"
           local="true" cachePage="true" uri="web/index.html"/>
</Widget>
```
`local="true"` 必须；`transparentSurface="true"` 加在根标签；web/ 里放完整 HTML 项目（相对引用基于 web/）。

### 摄像头 + 圆角避让

```css
html,body{width:100%;height:100%;overflow-x:hidden;overflow-y:auto;margin:0}
body{padding-left:31vw}                 /* 流式布局 */
.safe{position:absolute;left:31vw;top:0;right:0;bottom:0;z-index:10}   /* absolute 布局 */
.wp{position:fixed;left:0;top:0;width:100vw;height:100vh;z-index:0}     /* 背景全屏 */
```

### 三种形态（主题 / 小卡片 / 应用卡）与手势

同一个包三种形态都能装、都能加载 HTML，但系统手势完全不同，而且**页面运行时判断不出形态**
→ 做之前先定形态，按形态设计手势。详见 [21 号](references/实战技巧/21-背屏三形态-手势与安全区.md)。

| 形态 | 定位 | 可用手势 | 禁止（会被系统吃掉） |
|---|---|---|---|
| **背屏主题** | 长久展示（**必须做 AOD**） | 点按、中心打圈/来回拖动 | 长按（主题列表）、双击（息屏）、大行程单向上滑（应用卡列表）/右滑（相机）、顶部下拉（小卡片） |
| **小卡片** | 信息展示（天气/通知，可加载 HTML，动画不必克制） | 点按、长按、**小幅左右滑切列表** | 上下滑（切卡片）、双击（息屏）、底部边缘上滑（收起）、中心大右滑（相机）、边缘手势 |
| **应用卡** | 多功能小工具（3D车控等，可上 WebGL/重资源） | 点按、拖动、长按、右侧边缘上下滑 | 双击（息屏）、底部上滑（回主题）、顶部下拉（小卡片）、右侧边缘左滑（返回） |

> 三条红线：**双击在三种形态都是息屏**；长按在主题是主题列表；不要依赖双指（背屏无多指系统手势）。

### 设计稿画布（976×596 → 视口 347×212）

按 976×596 绝对 px 排版 + 外层「#fit」整体缩放，**不要写响应式**；
head 脚本与模块 fitScreen 写同一张 stylesheet，避免「先大后小」闪跳。
代码与坑见 [22 号](references/实战技巧/22-设计稿缩放画布-976x596.md)。

### MAML → HTML

```xml
<!-- 数据：uriExp 变化自动重载（& 要转义 &amp;） -->
<WebView uri="web/index.html" uriExp="'web/index.html?b='+int(#battery_level)"/>
<!-- 控制：command 小写，params 单引号 -->
<WebViewCommand target="wv" command="runjs" params="'__setAod(1)'" delay="2000"/>
```

### HTML → MAML

```js
window.maml.getDoubleByName('battery_level');   // 读数字变量（可靠）
window.maml.getDoubleByName(...);               // 字符串变量读回常为 undefined（WebView 侧）
window.maml.putInt('flag', 1);                  // 写数字
window.maml.doAction('launch_app');             // 触发 WebView 元素内 <Triggers>
```

⚠️ `doAction` 只触发 **WebView 元素内部** 的 `<Triggers>`，**不是** `<ExternalCommands>`。

### 媒体信息与歌词（易错，详见 [20 号](references/实战技巧/20-媒体信息与歌词.md)）

```xml
<MusicControl name="mctl" x="0" y="0" w="10" h="10"
              autoShow="false" enableLyric="true" updateLyricInterval="50" visibility="false"/>
<Var name="mtTitle"  type="string" expression="@mctl.title"/>
<Var name="mtArtist" type="string" expression="@mctl.artist"/>
<Var name="mtState"  type="number" expression="#mctl.music_state"/>
```
- **HTML 内无 MediaSession**，数据须经 MAML 变量传给 HTML
- **歌名优先 `artist`**（实测 = `歌名(版本)-歌手`）；**别用 `title`** —— 蓝牙歌词场景 `title` 是滚动歌词
- **歌词**：先试广播 `line_text` / `lyric_*`，都空则按 `title` **变化频率**判别（变化 ≥2 次 → 歌词），模式**跨歌曲粘滞**
- `<BroadcastBinder>` **必须包在 `<VariableBinders>` 容器内**，写根级不生效

### 生命周期

```xml
<ExternalCommands>
  <Trigger action="init">    <FrameRateCommand rate="60"/> </Trigger>
  <Trigger action="enterAod"><WebViewCommand target="wv" command="runjs" params="'__setAod(1)'"/> </Trigger>
  <Trigger action="exitAod"> <WebViewCommand target="wv" command="runjs" params="'__setAod(0)'"/> </Trigger>
  <Trigger action="pause">   <WebViewCommand target="wv" command="runjs" params="'__setAod(1)'"/> </Trigger>
  <Trigger action="resume">  <WebViewCommand target="wv" command="runjs" params="'__setAod(0)'"/> </Trigger>
</ExternalCommands>
```

### 变量可被命令修改

```xml
<!-- ✅ 用 const="true"：初始化后不每帧重算，但仍可被 VariableCommand 改写 -->
<Var name="btnIdx" type="number" expression="1" const="true"/>
<!-- ❌ 不带 const 的 expression 每帧覆盖写入 → 按钮失灵 -->
```

## 调试方法（背屏无标准调试通道）

**HTML 的 `console.log` 收不到**（`MamlWebChromeClient` 无 `onConsoleMessage`）。可用方案：

```js
/* HTML：写 localStorage */
try{localStorage.setItem("dbg", JSON.stringify({ts:Date.now(), v:someVar}))}catch(e){}
```
```bash
# shell：读 leveldb（三坑：必须经 /proc/<pid>/root、UTF-16LE、log 轮转）
P=$(pidof com.xiaomi.subscreencenter)
D="/proc/$P/root/data/data/com.xiaomi.subscreencenter/app_webview/Default/Local Storage/leveldb"
for f in "$D"/*.log "$D"/*.ldb; do
  iconv -f UTF-16LE -t UTF-8 -c < "$f" 2>/dev/null | grep -ao '{"ts":[^}]*}'
done | tail -20
```

装机校验（客观证据，不靠肉眼）：
```bash
md5sum <源包> /data/system/theme/rearScreen/rearscreen_third_*.mrc   # 应一致
ls -la /data/system/theme_magic/maml_web_temp/                       # 应解压出页面
ls -la /proc/$(pidof com.xiaomi.subscreencenter)/fd | grep rearscreen_third
```

## 环境注意

- 设备无 `git`，同步 GitHub 走 API（见 [scripts/sync_github.sh](scripts/sync_github.sh)）
- toybox `grep` **不支持 `\|` 交替** → 用 `grep -e A -e B` 或分开查
- toybox `awk` 可用；无 `python3` / `zip` / `iconv`（`iconv` 实际有）
- 文件行尾常为 CRLF，比较前先 `tr -d '\r'`
- `sed -i` 对含中文路径的文件正常，但改多变行用 awk 更稳

## 参考文档

- **[references/00-索引.md](references/00-索引.md)** — 关键词 → 文件映射，**优先读这个定位**
- [references/实战技巧/14-背屏Web主题-AI创作规范.md](references/实战技巧/14-背屏Web主题-AI创作规范.md) — 总纲：创建/修改前必读
- [references/实战技巧/15-精华速览与黄金标准.md](references/实战技巧/15-精华速览与黄金标准.md) — 一页纸黄金 10 条
- [references/实战技巧/13-HTML背屏主题完整示例-星舰矩阵时钟.md](references/实战技巧/13-HTML背屏主题完整示例-星舰矩阵时钟.md) — 完整可抄模板
- [references/实战技巧/12-WebView加载HTML到背屏.md](references/实战技巧/12-WebView加载HTML到背屏.md) — WebView 能力边界（含黑屏根因）
- [references/实战技巧/20-媒体信息与歌词.md](references/实战技巧/20-媒体信息与歌词.md) — 歌名/歌手/歌词字段与判别
- [references/实战技巧/07-踩坑记录.md](references/实战技巧/07-踩坑记录.md) — 血泪教训
- [references/基础语法/](references/基础语法) — 变量 / UI / 命令 / 动画
- [references/进阶主题/](references/进阶主题) — GL / 摄像头 / 日程电池 / 官方主题解析
- [references/配置规范/](references/配置规范) — var_config / description.xml
- [references/官方语法/](references/官方语法) — 小米官方 MAML 语法镜像
