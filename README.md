# Resume · 中文简历模板

适合中国宝宝体质的单页 LaTeX 简历模板。教育、实习、工作和项目经历都在一个文件里，照片和科研经历按需保留。

**[在 Overleaf 中打开](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fraw.githubusercontent.com%2Fchrysanthemum-boy%2FResume%2Fmain%2Fexample.tex&engine=pdflatex)** · [使用教程](#overleaf-使用教程) · [查看源码](example.tex) · [编译依赖](#编译依赖)

## 模板预览

<p align="center">
  <a href="assets/preview.png">
    <img src="assets/preview.png" width="720" alt="单页中文简历预览，右上角为照片占位框，下方依次为个人总结、教育经历、实习与工作经历、项目经历、科研经历、荣誉奖项、技术栈、相关课程和兴趣爱好">
  </a>
</p>

## Overleaf 使用教程

1. 登录 Overleaf，点击 **[在 Overleaf 中打开](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fraw.githubusercontent.com%2Fchrysanthemum-boy%2FResume%2Fmain%2Fexample.tex&engine=pdflatex)**。Overleaf 会把仓库中的 `example.tex` 导入新项目，自动命名为 `main.tex`。下次从[项目列表](https://www.overleaf.com/project)打开已保存的副本即可。
2. 在左侧打开 **`main.tex`**，搜索 `\begin{document}`。从这里往下替换姓名、联系方式和各段经历，保留命令和花括号。
3. 点击 **Recompile**，在右侧检查中文排版和页数。如果内容超过一页，可以先删去与岗位无关的课程或兴趣爱好。
4. 点击预览区上方的 **Download PDF**。打开下载的文件，分别点击邮箱和项目链接，确认目标地址无误。

<details>
<summary>如果无法一键导入，可以手动复制源码或上传 ZIP</summary>

- 打开 [example.tex](example.tex)，点击 **Copy raw file**。在 Overleaf 选择 **New project → Blank project**，用复制的全部源码替换 `main.tex` 的内容。
- 也可以在 GitHub 选择 **Code → Download ZIP**，然后在 Overleaf 选择 **New project → Upload project**，[上传压缩包](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project)。用这种方式导入时，主文件仍叫 `example.tex`。

</details>

如果预览内容不对，打开左下角的 **Settings → Compiler**，将 **Main document** 设为对应的 `.tex` 文件，**Compiler** 设为 **pdfLaTeX**，再点 **Recompile**。参见 Overleaf 的[主文件设置](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)和[编译器设置](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler)。

### 常用修改

| 想修改的内容 | 操作 |
| --- | --- |
| 电话、邮箱和主页 | `\href{目标地址}{显示文字}` 的两部分都要检查。邮箱可写成 `\href{mailto:me@example.com}{me@example.com}`。 |
| 新增一段实习 | 在“实习/工作经历”中，复制从 `\resumeSubheading` 到 `\resumeItemListEnd` 的整段内容，粘贴到下一行，再修改公司、岗位、日期和要点。 |
| 删去可选栏目 | 从该栏的 `\section{...}` 删到对应的 `\resumeSubHeadingListEnd`，保留文件末尾的 `\end{CJK*}` 和 `\end{document}`。 |
| 隐藏照片框 | 找到以 `\fbox` 开头的行，在行首加 `%`。 |
| 放入照片 | 先隐藏照片框，再把 `photo.jpg` 上传到主文件所在目录，去掉 `\includegraphics[width=2.6cm]{photo.jpg}` 前的 `%`。 |

正文里的 `%`、`_` 和 `&` 要分别写成 `\%`、`\_` 和 `\&`。例如，输入 `延迟降低 30\%`，PDF 中会显示“延迟降低 30%”。

## 编译依赖

**Overleaf 已提供所需的字体和宏包，只上传 [example.tex](example.tex) 就能编译。** 上方预览图来自 Overleaf 用 **pdfLaTeX（TeX Live 2026）** 生成的 PDF。默认的照片框由 LaTeX 绘制，无需 `photo.jpg`。

| 用途 | TeX Live 提供的组件 |
| --- | --- |
| 中文排版 | [`CJKutf8`](https://www.overleaf.com/learn/latex/Chinese_) 和 [`arphic`](https://ctan.org/tex-archive/fonts/arphic) 中的 `gkai` 楷体 |
| 联系方式和项目图标 | [`fontawesome`](https://ctan.org/tex-archive/fonts/fontawesome) |
| 页面、标题和列表 | `article` 文档类、`fullpage`、`titlesec`、`enumitem`、`fancyhdr`、`tabularx` |
| 链接、图片和文字处理 | `hyperref`、`graphicx`、`color`、`babel`、`hyphenat`、`verbatim`、`latexsym`、`marvosym` 和 `glyphtounicode.tex` |

如果想在**本地编译**，可安装完整版 TeX Live，在仓库根目录运行 `pdflatex -halt-on-error example.tex`，生成 `example.pdf`。精简安装若提示缺少 `CJKutf8.sty`、`gkai` 字体或 `fullpage.sty`，对应的 TeX Live 包分别是 `cjk`、`arphic` 和 `preprint`。

如果日志中出现 `Font shape ... undefined` 或 `\footskip is too small`，分别表示字体样式被替代、页脚间距偏小。示例在这些警告下仍能生成一页 PDF。
