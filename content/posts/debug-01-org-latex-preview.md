+++
title = "Debug 01：Org Latex Preview 显示中文与化学式"
draft = true
kicker = "PDFLatex 坏文明，XeLatex 好文明。"
hero = "/ox-hugo/template.png"
+++

{{< sidenote >}} XeLaTeX也即 ![](/ox-hugo/_20260311-100940screenshot.png) 不知为何Hugo的MathJax不让使用这种风格化的版本。这里贴的是XeLaTex产生的PDF的截图。 {{< /sidenote >}}

> 由[Emacs 中文社区](https://emacs-china.org/t/emacs-org-mode-inline-latex/27450/11)的探究， `org-latex-preview` 显示中文的问题，最晚在一两年前就被解决了。
> 然而，因为这是我自己探究出的答案，沾沾自喜，足以记录在此处。
> 相比之下，原帖似乎有人做出了在 Windows 下做 XDV 转 SVG 的方案。
> 本文包括该问题的原理详解。TL;DR： PDFLatex 对中文以及TikZ宏包等新功能的支持差，不再推荐使用。
>
> 本文还给出了一个通过 XeLaTeX + ImageMagick 来渲染公式（PDF转PNG）的替代方案，原生支持中文，并允许调用其他宏包。

这个故事起源于我尝试在我的 org 笔记里编写一个化学方程式。
{{< sidenote >}} 这甚至都不是因为我想处理中文的问题，接触国外老旧程序用多了，只信任 ASCII，在 Latex 里配置中文我想都不敢想。（如果不是中文TeX社区的强大，）简单降低对 Latex 的期望标准，而如果支持了，则是意外之喜(happy accident)。 {{< /sidenote >}}
比如 `chemfig` 这个宏包，它可以处理你给的表达式，然后用 `TikZ` 来绘制出对应的有机化学式。
第一眼知道，这个包需要从外面导入。
[org 文档](https://orgmode.org/manual/LaTeX-header-and-sectioning.html)里边所写的是，你可以在文章开头添加宏包，在该文本范围内生效。

{{< figure src="/ox-hugo/_20260311-100310screenshot.png" caption="<span class=\"figure-number\">Figure 1: </span>如图所示" >}}

然并卵，添加了这玩意，也只能显示出挤在一团的乱码。
为此，不得不打开 VS Code 编写 LaTeX，检查当前的环境是否正确配置。
其结果是，如果是用 PDF 的 \\[\XeLaTeX\\] 是正常的，\\(\LaTeX\\) 则有问题。
