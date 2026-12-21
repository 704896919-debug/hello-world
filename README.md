# hello-world

我的第一个 GitHub 仓库。

## 内容

- `README.md` — 本说明文件
- `index.html` — 零依赖的极简欢迎页，深浅色自适应

## 本地预览

直接双击 `index.html`，用浏览器打开即可，不需要安装任何东西。

## 发布成网页（GitHub Pages）

1. 打开仓库页面，点右上角 **Settings**
2. 左侧菜单找到 **Pages**
3. **Source** 选 `Deploy from a branch`
4. **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**
5. 等 1–2 分钟，页面顶部会显示访问地址

发布后的地址是：

```
https://704896919-debug.github.io/hello-world/
```

之后每次往 `main` 合并改动，站点会自动重新发布（通常需要 1 分钟左右生效）。

## 协作流程

这个仓库走过的标准流程：

1. 从 `main` 拉出分支 `add-demo-page`
2. 在分支上提交 `index.html`
3. 发起 Pull Request #1
4. 合并进 `main`

以后要改东西，同样建议先建分支、提 PR 再合并，而不是直接改 `main`。
