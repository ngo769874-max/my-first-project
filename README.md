# FDE × OPC × 黑客松 名词抽认卡

一个纯前端的单页抽认卡工具，用来快速掌握 FDE、OPC 和黑客松相关的 18 个高频名词。正面看"黑话"和它要解决的真实痛点，翻面看人话翻译、苏格拉底三问、思路提示，以及两道闭卷填空自测。

## 功能

- 18 张卡片，按「FDE 必修 / OPC 一人公司 / 黑客松生存词」三类分组筛选
- 抽卡模式：优先抽取还未掌握的卡片
- 苏格拉底三问：澄清边界、探究假设、寻找证据
- 闭卷填空自测，两题全对即标记为「已吃透」
- 学习进度保存在本机浏览器 localStorage，不上传任何数据
- 支持空格翻面、左右方向键切换，移动端可用

## 技术栈

单文件 HTML，内联 CSS 与原生 JavaScript，无构建步骤、无外部依赖、无后端。直接双击 `index.html` 即可运行，也可以部署到 GitHub Pages。

## 本地运行

```bash
# 直接打开 index.html，或在本目录启动一个静态服务器
python -m http.server 8000
```

然后访问 http://localhost:8000 。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `fde-opc-flashcards`），不要勾选初始化 README。
2. 把本目录的 `index.html`、`README.md`、`.nojekyll` 推到仓库的 `main` 分支。
3. 进入仓库 Settings → Pages，Source 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
4. 几分钟后访问 `https://<用户名>.github.io/fde-opc-flashcards/`。

## 数据说明

所有卡片内容与学习进度都只存在于页面和本机浏览器中，不涉及任何真实企业数据。
