# myweb

这是已整理好的 GitHub Pages 静态网页。

## 仓库目录

```text
myweb/
├── index.html
├── .nojekyll
└── assets/
    └── one-year.jpg
```

## 使用方法

1. 将周年喜报图片重命名为 `one-year.jpg`，放进 `assets` 文件夹。
2. 把本目录中的全部文件上传到 GitHub 仓库 `myweb` 的根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择：
   - Source：`Deploy from a branch`
   - Branch：`main`
   - Folder：`/ (root)`
5. 保存后，网页地址通常为：

```text
https://你的GitHub用户名.github.io/myweb/
```

> 注意：GitHub 文件路径区分大小写。图片名称必须与 `assets/one-year.jpg` 完全一致。
