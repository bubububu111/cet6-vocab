# AGENTS.md

## 项目简介

六级单词默写系统 —— 纯前端单文件网页应用，用于 CET-6 单词背诵、默写、常用短语、同义词归类与学习统计。无需服务器，浏览器双击即可运行，所有数据保存在浏览器 localStorage。

## 关键文件

- `index.html` —— 唯一交付物（应用本体，同时作为 GitHub Pages 根页面，无跳转）。所有功能、样式、内置词库数据都在此文件内，**必须保持自包含**：不得引入外部 JS/CSS/字体/图片/CDN 依赖，否则在 file:// 协议下打开会失效。

## 运行方式

- 本地：直接双击 `index.html`，或在浏览器中打开。无需构建、无需安装依赖。注意：数据存于 localStorage，不同浏览器 / 无痕模式之间互不相通；更换浏览器前请先「单词本 → 导出备份」。
- 在线：已部署至 GitHub Pages —— https://bubububu111.github.io/cet6-vocab/ （应用本体即根页面，直接打开，无跳转无乱码；线上与本地数据不互通，各设备独立存储）。
- 源码仓库：https://github.com/bubububu111/cet6-vocab （main 分支，Pages 部署源为该分支根目录；提交到 main 后需等待 1–2 分钟构建生效）。

## 技术栈与约束

- 原生 HTML + CSS + JavaScript（ES6），无框架
- 持久化：localStorage
- 发音：Web Speech API（speechSynthesis），离线时无声音属浏览器正常现象
- 交互全部为原生 DOM 操作 + `onclick` 内联事件，无事件框架

## 数据模型

每个词条对象：

```
{ en, cn, pos, ph, ex, type, cat, wrong, level, streak }
```

- `en` 英文单词（唯一标识，导入去重依据）
- `cn` 中文释义（可含多个义项，用 `；` 分隔，同义词归类依赖它）
- `pos` 词性标注（可空）：`n.` `v.` `adj.` `adv.` `prep.` `conj.` `pron.` `num.` `int.` `art.` `phr.`，兼类用 `v./n.` 等
- `ph` 音标（可空）
- `ex` 例句（可空）
- `type` 词条类型：`word` 单词 / `phrase` 短语；缺省时由 `wordType()` 自动判断（`pos` 含 `phr` 或英文含空格即视为短语）
- `cat` 子分类（可空）：目前仅短语用 `cat:'writing'` 标记「作文短语」，其余为空字符串；老数据在 `loadWords()` 合并时由 `writingSet` 自动补齐
- `wrong` 是否为错题（答错置 true，答对置 false）
- `level` 掌握度：0 未掌握 / 1 学习中 / 2 已掌握
- `streak` 连续答对次数

**掌握度规则**：连续答对 3 次 → level 升为 2（已掌握）；答错 → streak 清零、level 降为 0。

**词性显示规则**：默写卡片「看英文」时显示 音标·词性，「看中文」时只显示词性（避免音标剧透英文拼写）；单词本、选择题（中文选项）、同义词组中均展示词性。

导入 / 导出格式：`英文|释义|音标|例句|词性`（一行一条，| 分隔，词性/音标/例句可省略；旧版 4 字段备份文件依然兼容，词性自动为空）。

## localStorage 键（新增键必须在此登记）

| 键 | 内容 |
| --- | --- |
| `cet6words` | 词库主数据（数组） |
| `cet6stats` | `[{d:'YYYY-MM-DD', total, right, wrong}]` 每日练习统计 |
| `cet6checkin` | `['YYYY-MM-DD', ...]` 打卡日期集合 |
| `cet6presetVer` | 内置词库合并版本号（当前 `'4'`），老用户刷新时一次性补齐新增内置词条/短语并补打 `cat` 标记，不覆盖已有数据 |
| `cet6wrong` | 历史遗留键，不再读写，勿删除（兼容旧版本数据） |

## 核心函数速查

- `loadWords()` 首次访问自动载入 `PRESET_WORDS`（内置 3958 个单词 + 481 条常用短语，其中 218 条为 `cat:'writing'` 作文短语：四级基础词 + 六级核心词去重合并，单词均含词性与音标，精编词条另含例句）；老用户按 `cet6presetVer` 一次性合并新增词条，并给已存在的作文短语补打 `cat:'writing'` 标记（`writingSet`）
- `wordType(w)` / `wordOnly(list)` / `phraseOnly(list)` 词条类型判断与单词/短语分流；`parseLines(text)` 导入时按词性 `phr.` 或英文空格自动识别短语
- `parseLines(text)` 解析导入文本并去重（按 en），支持 2~5 字段（英文|释义|音标|例句|词性）；`importWords()` / `importFile()` / `loadPreset()` 调用它
- `resetPool()` / `pickAll()` / `pickWrong()` / `pickWeak()` 默写池只包含单词；短语练习使用 `practicePhrases(mode, weak)` 或点击短语调用 `practiceOne(i)`
- `renderPhrases()` 短语标签页（搜索 + 掌握度徽章，点击短语直接练习）；`setPhraseCat(c)` / 全局变量 `phraseCat` 切换「全部短语 / 作文短语」筛选（仅保留 `cat==='writing'`），`practicePhrases()` 的练习池也尊重当前筛选；`resetQuizMode()` 进入短语练习前关闭选择题模式
- `renderCard(w)` 渲染默写卡片（共用）；`nextWord()` 进入下一个并循环；`prevWord()` 回看上一个词并在结果区用 `💡` 显示其完整答案（一轮结束 / 循环到末尾后均可使用）；`checkAnswer()` 判题，更新掌握度 + 统计；`quizPick(i)` 选择题判题；全局支持 ← / → 方向键切换上一个 / 下一个（输入框聚焦时不拦截，不影响光标）
- `normalize(s)` 判题比对：去空格标点、忽略大小写
- `markRight(w)` / `markWrong(w)` 掌握度状态机（连对 3 次规则）
- `keysOf()` / `buildClusters()` / `synonymsOf()` 同义词归类：释义按标点拆关键词并去掉“的/地/得”等尾缀，**按每个共同词义独立成组**（倒排索引，不用并查集，避免词义链式传递把全库连成一组）；`buildClusters()` 返回 `{label, words}` 并按词组大小排序，`synonymsOf(w)` 返回与某词共享任一义项的全部词
- `renderClusters()` 词义分类视图（搜索 + 每批 120 组懒加载）；`searchCls()` / `moreCls()` 搜索与加载更多；`showBookSyn(i)` 单词本点击单词查看同义词
- `recordStat(ok)` 记录每日统计与打卡；`streakDays()` 连续打卡天数；`renderHeat()` 30 天热力图（绿≥80% 蓝≥50% 橙≥20% 红<20%）
- `speak(en)` Web Speech 朗读；`speakIdx(i)` 按词库索引朗读
- `renderBook()` 单词本（搜索 + 掌握度徽章；点击任意单词显示同义词；每批 200 条，`moreBook()` 加载更多）
- `esc(s)` 所有插入 innerHTML 的词条字段必须经过它转义

## 修改约定

1. 新增功能必须保持：单文件、纯前端、零外部依赖。
2. 词条新增字段时，须在 `loadWords()` 的 map 中补默认值，保证旧 localStorage 数据兼容。
3. 改动判题逻辑时，同步更新「连对 3 次 → 已掌握」规则说明（含 UI 提示 title）。
4. 新增 localStorage 键时更新上方表格。
5. 内置词库 `PRESET_WORDS` 格式固定为 `{en, cn, pos, ph, ex}`（短语另带 `type:'phrase'`），释义中的共同关键词越统一，词义分类效果越好；词性标注使用标准缩写（n. / v. / adj. / adv. / prep. / conj. / pron. / num. / int. / art. / phr.）。
6. 新增短语请放入 `PRESET_PHRASES`（格式 `{en, cn, pos:'phr.', ph, ex, type:'phrase'}`，作文短语另加 `cat:'writing'`），不要混入单词数组；若新增作文短语与已有短语重复，已存在的那条会在 `loadWords()` 合并时由 `writingSet` 自动补打 `cat` 标记；短语与单词的掌握度、错题、统计共用同一套数据。新增内置词条后须同步把 `cet6presetVer` 加一（比较处与 setItem 处两处都要改），老用户才会自动合并。
7. 不要在 HTML 中插入第三方统计 / CDN 脚本。
