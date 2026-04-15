# Chainfir Capital Case Pages

这个项目用于把参考 PDF 页面复刻成可交付的 HTML case 页面，并沉淀出一套可重复使用的制作流程。当前已经完成多组候选人与客户组合的静态页面，适合继续批量扩展。

## 当前产物

已完成页面：
- [build/cobo-case.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case.html)
- [build/cobo-case-2.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case-2.html)
- [build/hashkey-case-1.html](/c:/Users/dell/Documents/chainfircapital/build/hashkey-case-1.html)

已沉淀文档：
- [build/CASE_GENERATION_GUIDE.md](/c:/Users/dell/Documents/chainfircapital/build/CASE_GENERATION_GUIDE.md)

核心素材目录：
- [素材](/c:/Users/dell/Documents/chainfircapital/素材)
- [web3合规性人才库](/c:/Users/dell/Documents/chainfircapital/web3合规性人才库)
- [build/assets/avatars](/c:/Users/dell/Documents/chainfircapital/build/assets/avatars)
- [build/assets/profiles](/c:/Users/dell/Documents/chainfircapital/build/assets/profiles)

## 项目目标

目标不是简单导出几张静态图，而是建立一套可复用的“案例页生产流程”：
- 从 PDF 参考页中提取版式和视觉节奏
- 从 `docx` 中提取候选人图片和履历信息
- 基于统一模板快速生成新的客户 case 页面
- 通过截图回看不断迭代，尽量贴近参考页面风格

## 本次工作过程

### 1. 参考页分析

首先对两类参考页做了截图观察：
- `chainfir-capital-cases1-2-4_beta04.pdf` 第 1 页
- `Chainfir-Mentors&Talents -工程师(2)(2).pdf` 第 6 页

分析后确定了当前模板的组合策略：
- 主框架沿用 `cases` 页的“左侧双人才卡 + 右侧客户概览”
- 人才形象表达借用 `Mentors&Talents` 页的高信息密度思路
- 最终页面统一为单屏横向 case layout，便于截图交付

### 2. 候选人资料抽取

针对每位候选人：
- 从 `docx` 中提取 `word/media` 内嵌图片
- 判断头像、公司 logo、学校或品牌图标
- 从 `document.xml` 提取文字，压缩成适合卡片的中文摘要

处理后的结果统一放到：
- `build/assets/profiles/<candidate>/`

同时额外生成了便于人工挑图的预览图：
- `build/assets/profiles/*-sheet.png`

### 3. 页面模板搭建

以 `cobo-case.html` 为基础模板，确定了这些稳定结构：
- 顶部主标题 `Talents Pool`
- 左侧两张人才卡
- 右侧公司概览卡
- 底部蓝色横条 `Chainfir Capital`

样式策略：
- 页面样式直接内联在 HTML `<style>` 中
- 中文字体统一切换为 `Noto Sans SC` + Windows 常见中文回退字体
- 保持参考页的蓝白商务感和浅灰信息条

### 4. 人像统一

为了让人物风格统一、友好且不依赖照片质量，后续页面采用了乐高风 SVG 头像：
- 每位候选人一个独立 `svg`
- 保证缩放稳定
- 保证和参考页的插画气质更接近
- 避免不同来源真人照片导致视觉风格不一致

头像资源统一存放在：
- `build/assets/avatars/`

### 5. 内容本地化

为了更适合当前客户场景，页面文案做了这些调整：
- 页面主体改为中文
- 保留少量必要英文品牌或技术关键词
- 重点把履历摘要压缩为 4 条以内
- 右栏控制在“客户概览 / 搜索方向 / 匹配人才 / 匹配逻辑”四段

### 6. 截图驱动迭代

每个页面都不是一次写完，而是经过“生成 -> 截图 -> 调整”的方式迭代：
- 检查是否像参考页
- 检查文案是否拥挤
- 检查右栏蓝色标签是否过长
- 检查头像与背景是否协调
- 检查客户 logo 是否足够清晰

这种方式在当前项目里非常重要，因为目标更偏视觉交付，而不只是 HTML 能运行。

## 已完成的页面说明

### 1. Cobo 页面一

文件：
- [build/cobo-case.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case.html)

候选人：
- Andrew Bogusz Grotowski
- Roland Danielczyk

特点：
- 首次建立模板
- 完成中文化
- 完成乐高头像替换

### 2. Cobo 页面二

文件：
- [build/cobo-case-2.html](/c:/Users/dell/Documents/chainfircapital/build/cobo-case-2.html)

候选人：
- Christina Sidfeldt Welin
- Federico Fabiano

特点：
- 复用了第一版模板
- 替换为新的监管合规 / 法务治理画像
- 对右栏和顶部标签做了二次压缩优化

### 3. HashKey Group 页面一

文件：
- [build/hashkey-case-1.html](/c:/Users/dell/Documents/chainfircapital/build/hashkey-case-1.html)

候选人：
- Naresh Joshi
- Florent U.

特点：
- 首次切换客户品牌
- 引入 `HashKey Group` 的 logo 和背景图
- 将人才画像转向 AI 系统工程与区块链基础设施

## 当前项目结构

```text
chainfircapital/
  README.md
  build/
    CASE_GENERATION_GUIDE.md
    cobo-case.html
    cobo-case-2.html
    hashkey-case-1.html
    assets/
      avatars/
      profiles/
  web3合规性人才库/
    *.docx
  素材/
    cobo-logo.svg
    hashkey-group-logo.avif
    hashkey background picture.png
  *.pdf
```

## 可以继续优化的方向

### 1. 模板层优化

现在每个 HTML 都是独立文件，适合快速交付，但后续可以进一步抽象成模板：
- 把页面结构拆成一个通用模板
- 把客户和候选人数据抽成 JSON 或 JS 对象
- 用一份模板生成多份页面，减少重复改动

优先级很高，因为当前重复页面已经开始增多。

### 2. 自动化脚本

现在图片提取和文案压缩仍然有人工作业成分，后续可补一个脚本：
- 自动从 `docx` 提取 `word/media`
- 自动生成候选人资源目录
- 自动输出候选人摘要初稿
- 自动复制 HTML 模板并替换占位数据

这样可以把“做一页新 case”的时间进一步压缩。

### 3. 数据模板化

建议新增一个统一的数据录入格式，例如：
- `cases/cobo-01.json`
- `cases/hashkey-01.json`

里面只存：
- 客户名
- 客户 logo
- 客户文案
- 候选人姓名
- 头衔
- logo 路径
- bullet 文案

这样后续生成页面、批量修改客户文案、统一语言版本都会更容易。

### 4. 组件化样式

当前每个 HTML 都带完整 CSS，优点是独立，缺点是重复。后续可以：
- 抽出公共 CSS
- 保留少量每页覆写变量
- 用 CSS 变量切客户品牌色、背景图、logo 区风格

这样维护成本会更低。

### 5. 中英双语支持

现在页面已经偏中文交付，但后续客户可能会需要英文版。建议：
- 同一份 case 数据支持中英文两个字段
- 模板支持 `zh` / `en` 切换
- 统一管理标签文案，如“客户概览”“搜索方向”“匹配逻辑”

### 6. 截图与验收流程标准化

目前截图检查是手动进行的，已经有效，但还可以更标准：
- 固定浏览器宽度
- 固定缩放比例
- 固定输出截图命名
- 保留每页最终验收截图

这样以后对比版本变化会更方便。

### 7. 品牌层增强

当前客户品牌切换已经可用，但还能更进一步：
- 为每个客户定义自己的 logo 样式和概览头图
- 引入客户品牌辅助色，而不是只复用蓝白主风格
- 在不破坏参考页结构的前提下，让客户辨识度更高

### 8. 头像策略统一

当前乐高头像已经解决了风格统一问题，但未来可以继续扩展：
- 乐高风
- 扁平插画风
- 真人照片统一裁切风

最好形成一个明确的人像策略，避免不同页面混用。

## 推荐的后续路线

如果要继续把这个项目做成稳定生产工具，推荐顺序是：

1. 保持当前 HTML 产出节奏，先把需要的页面做齐。
2. 把数据结构抽象出来，减少重复改 HTML。
3. 做一个自动生成脚本，把 `docx -> assets -> html` 半自动化。
4. 最后再考虑更完整的组件化或前端框架化。

## 备注

当前项目最有价值的不是某一页单独的 HTML，而是已经建立了这套方法：
- 参考页拆解
- 候选人信息抽取
- 中文压缩改写
- 统一头像风格
- 截图驱动迭代

这套方法已经可以稳定复制到后续新的客户和候选人组合上。
