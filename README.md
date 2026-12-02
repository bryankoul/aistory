# Hello World

纯静态 `index.html`，适合 [GitHub Pages](https://pages.github.com/) 托管。

## 发布步骤（网页操作，无需 Node）

1. 打开 [GitHub 新建仓库](https://github.com/new)，名称例如 `hello-world`，选 **Public**，勾选 **Add a README file** 可取消（本仓库自带文件）。
2. 在仓库页点 **Add file → Upload files**，上传本目录下的 `index.html` 和 `README.md`（或拖进浏览器）。
3. **Settings → Pages**：
   - **Build and deployment → Source**：选 **Deploy from a branch**
   - **Branch**：`main`，文件夹 **`/ (root)`**，保存。
4. 等待约 1～2 分钟，Pages 会显示地址：  
   `https://<你的用户名>.github.io/hello-world/`

## 本地打开

双击 `index.html`，或在终端执行：

```bash
open index.html
```

## 用 Git 推送（需已安装 Xcode Command Line Tools）

```bash
cd ~/Projects/hello-world
git init -b main
git add index.html README.md
git commit -m "Add Hello World static page"
git remote add origin https://github.com/<你的用户名>/hello-world.git
git push -u origin main
```