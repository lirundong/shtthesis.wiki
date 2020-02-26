# `sht-thesis` Wiki

## FAQ
1. 关于`sht-thesis`新增的字体配置

   由于[`ctex`](http://mirrors.ctan.org/language/chinese/ctex/ctex.pdf)宏包默认在不同系统及 TeX 引擎下使用不同字库，同一项目在 Windows、MacOS 和 Linux 下生成的 PDF 文档字形会有些许不同，并有可能出现[字符无法拷贝等 bug](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%97%E4%BD%93%E9%85%8D%E7%BD%AE)。`sht-thesis`增加了`fontset=source`选项，确保全平台字形一致。具体地，主要字体替换为：
   - [思源宋体](https://github.com/adobe-fonts/source-han-serif/tree/release)（中文衬线字体）
   - [思源黑体](https://github.com/adobe-fonts/source-han-sans/tree/release)（中文无衬线字体）
   - [Fandol 楷体](https://www.ctan.org/pkg/fandol)（中文斜体）
   - [Fandol 仿宋](https://www.ctan.org/pkg/fandol)（中文等宽体）

   其中，思源系列字体以 SIL Open Font License v1.1 授权，Fandol 系列字体以 GNU General Public License v3 授权。以上字体可在[Github Release](https://github.com/CrazyRundong/sht-thesis/releases/download/v0.1.1/sht-fonts-v0.1.1.tar.gz)中获取，将解压所得的字体文件（文件后缀为 \*.otf）放置在 `Fonts` 文件夹内即可。

   在字体安装完成后，可在`Thesis.tex`中设置
   ```LaTeX
   \documentclass[twoside, fontset=source]{Style/ucasthesis}
   ```
   使用上述字体。
