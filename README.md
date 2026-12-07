# Blog Assets

[Fargolee 博客](https://blog.fargolee.com/)的公开素材仓库，用于存放文章引用的图片和音频。

## 目录约定

```text
images/
└── article-slug/
    ├── 01.webp
    └── 02.jpg
audio/
└── article-slug/
    └── sample.mp3
```

- `article-slug` 使用文章的英文文件名，方便按文章管理素材。
- 文件名建议使用英文小写、数字和短横线，路径大小写保持一致。
- 图片优先使用 WebP、JPG、PNG；音频优先使用 MP3。
- 图片建议压缩至单张 1 MiB 以内；音频建议控制在单个 10 MiB 以内。这些是加载体验建议。
- 仓库为公开仓库，上传的文件可以被任何人访问和下载。

## 在文章中引用

上传文件后，按以下规则构造原始文件链接：

```text
https://raw.githubusercontent.com/Fargolee/blog-assets/main/仓库内的文件路径
```

图片示例：

```markdown
![图片说明](https://raw.githubusercontent.com/Fargolee/blog-assets/main/images/article-slug/01.webp)
```

音频示例：

```html
<audio controls preload="metadata"
  src="https://raw.githubusercontent.com/Fargolee/blog-assets/main/audio/article-slug/sample.mp3">
</audio>
```

以上素材路径为示例，上传对应文件后才会生效。发布文章前检查图片加载、音频播放和进度拖动。

## 上传与维护

- 网页上传的单文件上限为 25 MiB；普通 Git 推送会拒绝超过 100 MiB 的单文件。
- 大批素材可分批提交并推送，单次推送数据量须小于 GitHub 的 2 GB 上限。
- 同一路径的文件可能被缓存。更新素材时建议使用新文件名，并同步修改文章链接。
- 修改仓库名、分支或文件路径后，需要同步修改文章中的引用。
- 删除文件不会自动移除 Git 历史中的旧版本，尽量在上传前完成压缩。

官方说明：[文件大小限制](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) · [仓库与推送限制](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits)。
