# Case 页面复用指南

这份文档把当前 `Cobo` 案例页的制作过程沉淀成可复用流程，后续你只要替换新的 `docx`、logo 和客户文案，就可以快速产出新的 case 页面。

当前基准文件：
- 页面模板：[cobo-case.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case.html)
- 乐高头像素材目录：[assets/avatars](/c:/Users/dell/Documents/chainfircapital/build/assets/avatars)
- 候选人原始提取素材目录：[assets/profiles](/c:/Users/dell/Documents/chainfircapital/build/assets/profiles)

## 1. 适用场景

适用于以下页面结构：
- 左侧 2 张候选人卡片
- 右侧 1 张客户公司概览卡
- 参考 `chainfir-capital-cases` 的主版式
- 候选人信息来源于 Word `docx`
- logo、头像、小图标来自本地素材或 `docx` 内嵌图片

如果后面要做 `1 个客户 + 2 个候选人` 的同类案例页，直接沿用这个模板最省时间。

## 2. 需要准备的素材

每次做新 case，先准备这几类输入：

### 客户侧
- 客户 logo，优先 `svg` 或高清 `png`
- 客户中文名 / 英文名
- 客户一句话介绍
- 搜索方向文案
- 匹配逻辑文案

### 候选人侧
- 每位候选人的 `docx`
- 候选人头像来源
- 候选人的代表性 logo 3 到 4 个
- 中文履历摘要 4 条左右
- 教育信息
- 地区信息
- 头衔摘要

## 3. 目录约定

推荐每个新案例继续沿用下面的结构：

```text
build/
  new-client-case.html
  assets/
    avatars/
      candidate-a-lego.svg
      candidate-b-lego.svg
    profiles/
      candidate-a/
        image1.jpeg
        image2.jpeg
      candidate-b/
        image1.jpeg
        image2.jpeg
素材/
  client-logo.svg
```

说明：
- `assets/profiles/<候选人>/` 存原始头像和小 logo
- `assets/avatars/` 存最终上页面的“乐高头像”或其他统一风格头像
- 客户品牌 logo 建议仍放在 `素材/`

## 4. 从 docx 提取图片

`docx` 本质上是 zip 包，可以直接把内嵌图片解出来。

在 PowerShell 中进入 `docx` 所在目录后，可用下面的 Python 脚本提取：

```powershell
@'
import zipfile
from pathlib import Path

pairs = [
    ("candidate-a.docx", "candidate-a"),
    ("candidate-b.docx", "candidate-b"),
]

for docx_name, slug in pairs:
    docx = Path(docx_name)
    out_dir = Path("..") / "build" / "assets" / "profiles" / slug
    out_dir.mkdir(parents=True, exist_ok=True)
    with zipfile.ZipFile(docx) as z:
        for name in z.namelist():
            if name.startswith("word/media/"):
                target = out_dir / Path(name).name
                target.write_bytes(z.read(name))
                print(target)
'@ | python -
```

提取后需要人工确认：
- 哪张是头像
- 哪几张是公司 logo
- 哪些图标不需要

## 5. 从 docx 提取文字

简历内容不要整段照搬到页面，要先压缩成“适合卡片展示”的中文摘要。

推荐提炼规则：
- 当前或最代表性的头衔 1 条
- 最相关的前司标签 1 条
- 教育信息 1 条
- 工作亮点 4 条
- 地区 1 条

可用下面脚本读取 `docx` 文本：

```powershell
@'
import zipfile
from pathlib import Path
from xml.etree import ElementTree as ET

ns = {"w": "http://schemas.openxmlformats.org/wordprocessingml/2006/main"}

for path in [Path("candidate-a.docx"), Path("candidate-b.docx")]:
    print("FILE:", path.name)
    with zipfile.ZipFile(path) as z:
        root = ET.fromstring(z.read("word/document.xml"))
    for p in root.findall(".//w:p", ns):
        texts = [t.text for t in p.findall(".//w:t", ns) if t.text]
        line = "".join(texts).strip()
        if line:
            print(line)
'@ | python -
```

提炼中文卡片文案时建议：
- 每条 bullet 控制在 28 到 42 个中文字符左右
- 同一张卡片总共 4 条，避免文字过多压缩布局
- 保留“牌照 / 监管 / 风险 / 合规 / 交易结构 / 机构业务”这些高价值关键词

## 6. 生成乐高头像

当前项目里乐高头像是直接做成 `svg` 插画资源，优点是：
- 风格统一
- 不会糊
- 缩放稳定
- 不依赖外部图片服务

当前示例：
- [andrew-lego.svg](/c:/Users/dell/Documents/chainfircapital/build/assets/avatars/andrew-lego.svg)
- [roland-lego.svg](/c:/Users/dell/Documents/chainfircapital/build/assets/avatars/roland-lego.svg)

后续新候选人有两种方式：

### 方式 A：继续手工画简化 SVG
- 保持乐高头、圆眼、微笑、纯色西装这套视觉语言
- 每个人只换发型、肤色、服装色
- 适合追求统一感

### 方式 B：先生成图片，再转成页面素材
- 先根据真实头像生成“乐高风友好头像”
- 最终导出为透明背景 PNG 或 SVG 风格图
- 放进 `build/assets/avatars/`

无论用哪种方式，页面里统一替换这里：

```html
<img src="./assets/avatars/andrew-lego.svg" alt="Andrew Bogusz Grotowski 乐高头像">
```

## 7. 模板里需要替换的内容

复制 [cobo-case.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case.html) 为新文件，例如：

```text
build/hashkey-case.html
```

然后按下面顺序替换。

### A. 页面基础信息

需要改的字段：
- `<title>`
- 左上角客户名
- 右上角客户小卡片
- 右侧客户大 logo

关键位置：

```html
<title>Cobo 案例页 | Chainfir Capital</title>
...
<p>Cobo</p>
...
<img src="../素材/cobo-logo.svg" alt="Cobo logo">
...
<img src="../素材/cobo-logo.svg" alt="Cobo">
```

### B. 候选人头像

每张卡的 hero 区里替换：

```html
<img src="./assets/avatars/andrew-lego.svg" alt="Andrew Bogusz Grotowski 乐高头像">
```

如果不用乐高头像，也可以替换为真实照片或其他插画。

### C. 候选人卡片文案

每张卡主要替换这些字段：

```html
<div class="info-strip">
  <span>首席法务与合规负责人</span>
  <strong>前 Coinbase / Airwallex / 德意志银行</strong>
</div>

<div class="info-strip">
  <span>伦敦政治经济学院</span>
  <strong>常驻新加坡的 Web3 监管型高管</strong>
</div>

<ul class="bullet-list">
  <li>...</li>
  <li>...</li>
  <li>...</li>
  <li>...</li>
</ul>

<span>新加坡</span>
```

替换原则：
- `span` 放职位 / 学校这类基础信息
- `strong` 放一句更强的标签总结
- `bullet-list` 放 4 条最有说服力的经历
- 底部地点只放一个城市或国家，不要过长

### D. 候选人 logo

每张卡的 logo 行在这里：

```html
<div class="logo-row">
  <img src="./assets/profiles/andrew/image5.jpeg" alt="Coinbase">
  <img src="./assets/profiles/andrew/image4.jpeg" alt="Libeara">
  <img src="./assets/profiles/andrew/image3.jpeg" alt="Singapore FinTech Association">
  <img src="./assets/profiles/andrew/image6.jpeg" alt="LSE">
</div>
```

建议：
- 只保留最能代表候选人的 3 到 4 个 logo
- logo 数量不要超过 4 个
- 尽量选择横平竖直、识别度高的小图

### E. 右侧客户概览

右侧卡片需要替换这几段：

```html
<span>客户概览</span>
<p>...</p>

<span>搜索方向</span>
<strong>法务 / 风险 / 合规负责人</strong>
<ul>
  <li>...</li>
  <li>...</li>
</ul>

<span>匹配人才</span>
<strong>两类互补型高管画像</strong>
<ul>
  <li>...</li>
  <li>...</li>
</ul>

<strong class="section-head">匹配逻辑</strong>
<p>...</p>
```

建议字数：
- 客户概览：50 到 80 字
- 搜索方向：2 条 bullet
- 匹配人才：2 条 bullet
- 匹配逻辑：45 到 80 字

## 8. 样式层怎么复用

当前模板已经把主要样式写在同一个 HTML 的 `<style>` 中，后续直接复用即可。

你一般只需要微调下面几个值：

### 标题大小

```css
.title-block h1 {
  font-size: 72px;
}
```

如果标题太长，比如客户名更长，可适当减到 `64px`。

### 卡片高度

```css
.talent-card {
  min-height: 700px;
}

.overview-card {
  min-height: 700px;
}
```

如果中文太多，可以增大到 `720px` 或 `740px`。

### 中文正文密度

```css
.bullet-list {
  font-size: 13px;
  line-height: 1.52;
}

.overview-copy p,
.overview-copy ul {
  font-size: 13px;
  line-height: 1.58;
}
```

如果文案偏长，优先：
- 先删字
- 再微调字号
- 最后再加卡片高度

不要一开始就把字号压得过小。

## 9. 推荐生产流程

每次做新 case，建议按这个顺序走：

1. 收集客户 logo、候选人 `docx`、参考 PDF 页面。
2. 从 `docx` 提取图片到 `build/assets/profiles/`。
3. 确认头像、小 logo 和核心履历。
4. 生成统一风格头像，放到 `build/assets/avatars/`。
5. 复制 `cobo-case.html` 为新 case 文件。
6. 替换客户 logo、客户文案、候选人文案、头像和 logo。
7. 打开页面截图。
8. 先调文案长度，再调字号和留白。
9. 再截图核验，直到视觉接近参考页。

## 10. 截图校验标准

每次成品都要自己截图检查，重点看：

### 结构
- 是否仍然是“左 2 卡 + 右概览”
- 顶部标题和右上角品牌卡是否平衡
- 底部蓝色横条是否完整

### 文案
- 中文是否乱码
- 信息条是否溢出
- bullet 是否挤成过密的块

### 头像
- 风格是否统一
- 人物是否足够友好
- 头像是否和卡片背景撞色

### 品牌
- 客户 logo 是否清晰
- 右侧概览是否足够像参考页的 company overview 模块

## 11. 快速复用清单

做新 case 时，可以直接照着下面替换：

- 复制 `build/cobo-case.html` 为新文件
- 替换客户 logo 路径
- 替换客户名
- 替换右侧 4 段客户文案
- 替换左侧 2 张卡的头像
- 替换左侧 2 张卡的职位 / 学校 / 标签
- 替换左侧 2 张卡的 4 条 bullet
- 替换左侧 2 张卡的 logo
- 截图检查
- 调整字号和文案长度

## 12. 当前模板的最佳实践

基于这次 `Cobo` 页面，后续建议保持这些原则：

- 优先用中文，不要中英混杂太多
- 一张卡片最多 4 条经历
- 每位候选人最多 4 个 logo
- 客户概览右栏尽量短而准，不要写成长篇介绍
- 先保证结构像参考页，再追求细节
- 每次都用截图回看，不要只看代码

如果你后面要，我也可以继续把这套流程再升级成：
- 一个可填写的 case 模板文档
- 一个可替换数据的 HTML 模板
- 一个自动从 `docx` 抽图和生成 case 初稿的脚本
