# CLAUDE.md

扫地僧 · 藏经阁项目指令。本文件同时为 `.grok/skills/saodi-read/SKILL.md` 的 Claude Code 等价实现。

---

## 0. 数据根目录

本文件所在目录即为 ROOT（含 `index.html`、`notes-data.js` 等）。

---

## 1. 网站结构

| 能力 | 页面 | 数据来源 |
|------|------|----------|
| 首页入口 | `index.html` → 分区「📚 阅读」 | — |
| 阅读库助手说明 | `saodi-read.html` | saodi-read 用法与可复制话术 |
| 在读书单 | `reading.html` | 页面内嵌 `const BOOKS = [...]` |
| 已读书单 | `readed.html` | 同上 |
| 未读书单 | `unread.html` | 同上 |
| 划线与想法（主库） | `notes.html` | `notes-data.js` + `notes-social.js` |
| 书单浮层（社区精选） | reading/readed/unread 点封面 | `notes-social.js` + `social-sheet.js` |

---

## 2. 数据获取

### A. 本地文件（首选）

| 文件 | 全局变量 | 内容 |
|------|----------|------|
| `notes-data.js` | `NOTES_META`, `window.NOTES` | 有笔记的书 + 扫地僧划线/想法全文 |
| `notes-social.js` | `NOTES_SOCIAL_META`, `window.NOTES_SOCIAL` | 全书热门划线 1 条 + 高赞点评 1 条 |
| `reading.html` / `readed.html` / `unread.html` | `const BOOKS` | 书架元数据 |

解析方式：用 Python 或 Node 正则提取 JSON，不整文件肉眼读。参考脚本：`.grok/skills/saodi-read/scripts/query_library.py`

CLI 检索：
```powershell
python .grok/skills/saodi-read/scripts/query_library.py --stats
python .grok/skills/saodi-read/scripts/query_library.py --kw 认知 --limit 20
python .grok/skills/saodi-read/scripts/query_library.py --book 技术与文明
```

### B. 微信读书实时接口（仅同步时）

通过 weread-skills 调用。禁止编造划线/评论；没有数据就说明没有。

---

## 3. 称呼约定

- 个人划线 → **扫地僧划线**
- 个人想法 → **扫地僧想法**
- 公开热门划线 / 高赞点评 → **社区精选**（他人内容）

---

## 4. 能力清单

| 类型 | 做法 |
|------|------|
| 主题划线汇编 | 搜 NOTES → 按书分组 → 学习笔记 |
| 单本深读包 | 划线 + 想法 + 社区热门/高赞 |
| 读后感 | 800–2000 字，带金句，标明素材来源 |
| 深度扩写 | 标明素材来自哪些划线 |
| 阅读周报 | 近 N 天统计 + 洞见 |
| 公众号选题 | 5 个选题（标题+角度+书） |
| 书架盘点 | 在读/已读/未读与分类 |
| 数据刷新 | 说明需重导 notes / social |

---

## 5. 输出约定

- 列表：书名 · 作者 · 日期 · 类型
- 划线引用：`>` 块引用
- 想法：abstract 原文 + content
- 文首注明素材条数与数据截至时间（NOTES_META.generatedAt）
- 社区点评注明「读者评论」
- 不泄露 `WEREAD_API_KEY`
- 不擅自 push / 改站，除非用户要求

---

## 6. 文章库发表

用户说「发表到文章库」时，将文章写入 `saodi-do-data.js`。

### 数据格式

```js
{
  id: 'english-slug',          // 唯一 id，用于 URL #hash
  title: '文章标题',
  subtitle: '',
  date: 'YYYY-MM-DD',
  tags: ['标签1', '标签2'],    // 可用标签见下方
  source: '来源书目或出处',
  meta: '元信息一行',
  summary: '列表摘要（1-2句）',
  bodyHtml: `…`               // 正文 HTML，用 <p><h2><blockquote><strong> 等
}
```

### 标签池（与 saodi-do.html TAG_ORDER 对齐）

`历史` `心理` `财经` `科学` `文学` `商业` `健康` `哲学` `教育` `社会` `人物` `技术` `成长`

`读后感` 标签仅内部标记，不显示在筛选芯片中。

### 发表步骤

1. **生成正文 HTML**：语义标签用 `<p>` `<h2>` `<blockquote>` `<strong>` `<ol>` `<ul>` `<table>` 等
2. **分配 id**：英文 slug，如 `sushi-xiaoyao-you`
3. **选标签**：从标签池选 1-3 个
4. **插入数据**：在 `saodi-do-data.js` 末尾 `  ]\n};` 前插入新条目（前一对象 `}` 后加 `,`）
5. **更新日期**：将 `updatedAt` 改为当天日期
6. **验证**：`tail` 确认文件尾部结构完整

### 注意事项

- `no` 字段只在关联 notes-data.js 书序时填写，其他文章省略由系统自动分配
- `bodyHtml` 用模板字符串反引号包裹，内部 HTML 用单引号
- 插入位置在倒数第二篇文章 `}` 后加逗号再追加新对象
- 不擅自 commit / push

1. 「从阅读库找出关于『认知科学』的所有划线，整理成学习笔记」
2. 「基于最近一个月读的书和评论，策划 5 个公众号选题」
3. 「把《技术与文明》的划线和想法扩成 2000 字」
4. 「生成本周阅读周报」
5. 「对比扫地僧划线与社区热门划线」
6. 「未读书单里财经类挑 3 本」
