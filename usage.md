# 使用说明

因为这是一个 `node.js` 项目，所以需要先安装 `node.js` 环境，推荐版本为 `v16.16.0` 或者更高版本。

此外还需要安装[calibre](https://www.calibre-ebook.com/download)，用于转换 `pdf` 文件，安装成功之后，需要把 `ebook-convert` 程序所在的目录加入系统`PATH`环境变量。

以`windows`为例，如下图所示

![](images/Snipaste_2022-08-12_18-33-24.png)

![](images/Snipaste_2022-08-12_18-35-35.png)

### clone项目到本地

```sh
git clone https://github.com/liuguangw/pdf-builder.git
cd pdf-builder
```

### 安装项目依赖

推荐使用[pnpm](https://pnpm.io/zh/)作为包管理工具，因为它更加节省硬盘空间，还不会出现 `npm` 和 `yarn` 的一些问题。

```sh
# 安装依赖
pnpm install
```

### 运行项目

如果你只需要运行项目，而不需要扩展项目，建议使用以下方法。

```sh
# 构建(修改代码之后，至少需要运行一次才会生效)
pnpm run build
# 预览构建的项目
pnpm run preview
```

如果你需要扩展此项目，并且经常修改代码，建议以dev模式运行，它会监视修改并自动生效。

```sh
# 开发模式
pnpm run dev
```

![Snipaste_2022-08-12_18-46-45](images/Snipaste_2022-08-12_18-46-45.png)

根据提示，打开控制台输出的url即可进入web管理页面。

### 执行抓取脚本

任选一个项目，点击右上角的`查看抓取脚本`即可看到代码。点击`复制代码`可以复制脚本代码，然后点击文档地址。

![Snipaste_2022-08-12_18-49-47](images/Snipaste_2022-08-12_18-49-47.png)

打开页面后按`F12`打开控制台，并将代码复制到控制台按下回车即可执行，如下图所示。

![Snipaste_2022-08-12_18-54-24](images/Snipaste_2022-08-12_18-54-24.png)

等抓取脚本完成抓取后，就可以点击下方的 `构建pdf` 按钮了，pdf文档会输出在项目的 `output` 目录下。

![Snipaste_2022-08-12_18-57-18](images/Snipaste_2022-08-12_18-57-18.png)

![Snipaste_2022-08-12_18-57-55](images/Snipaste_2022-08-12_18-57-55.png)