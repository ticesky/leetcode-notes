# CLAUDE.md

LeetCode 刷题笔记仓库。纯 Markdown 文档项目：无构建、无测试、无 package.json，题解代码全部以代码块形式嵌在笔记中。

## 语言与内容

- 正文一律中文；代码、技术术语、标识符用英文
- 题目链接统一使用 leetcode.cn（如 `https://leetcode.cn/problems/merge-intervals/description/`）
- 严禁编造题目描述、示例、数据范围或图片链接；信息不足时向用户询问
- 对已有内容只做增量修改，不重排、不重新格式化

## 文件结构

- 每个算法专题一个文件：`树.md`、`递归.md`、`二分查找.md`、`广度优先遍历.md`、`深度优先遍历.md`、`数组和字符串.md`、`排序.md`；单专题单文件，禁止拆分
- 每个专题文件以 `## 目录` 开头（手写锚点列表）；README.md 是全站索引
- 新增题目时必须同步两处目录：所在专题文件的 `## 目录` + README.md 对应专题条目；新增专题时在 README.md 增加 `## 专题名` 小节
- 锚点遵循 GitHub 中文标题规则：英文字母转小写、空格转连字符。示例：`杨辉三角 II` → `#杨辉三角-ii`；`二叉树中所有距离为 K 的结点` → `#二叉树中所有距离为-k-的结点`

## 题目格式

每道题按以下模板写入对应小节末尾（章节用 `##`，题目用 `###`）：

````markdown
### [题目名](https://leetcode.cn/problems/<slug>/description/)
题目描述（中文，保留要点列表与进阶要求）。

#### 示例 1：
```
输入：...
输出：...
解释：...
```

#### 提示
- 数据范围约束

```ts
// 题解代码
```
````

## 代码约定

- 题解代码统一 TypeScript，代码块必须标注语言 `ts`
- 保留 LeetCode 平台的类型定义注释（TreeNode / ListNode 等）
- 存量 `js` 代码块与无语言标注的「输入/输出」示例块保持原样，不做批量迁移或重标注

## Git 约定

- 提交信息用英文，conventional commits 格式：`feat(<scope>): add <slug或描述>`
- scope 与专题文件对应：树→tree，深度优先遍历→dfs，广度优先遍历→bfs，二分查找→binary-search，递归→recursion，数组和字符串→array-and-string，排序→sorting
- 可以 commit，但不要 push；push 由用户决定

## 工作流

- 添加题解优先使用 `/add-note` 命令
