# `sht-thesis` Wiki

## FAQ
1. 关于`sht-thesis`新增的字体配置

   由于[`ctex`](http://mirrors.ctan.org/language/chinese/ctex/ctex.pdf)宏包默认在不同系统及 TeX 引擎下使用不同字库，同一项目在 Windows、MacOS 和 Linux 下生成的 PDF 文档字形会有些许不同，并有可能出现[字符无法拷贝等 bug](https://github.com/mohuangrui/ucasthesis/wiki/%E5%AD%97%E4%BD%93%E9%85%8D%E7%BD%AE)。`sht-thesis`增加了`fontset=noto`选项，确保全平台字形一致。具体地，主要字体替换为：
   - [思源宋体](https://github.com/adobe-fonts/source-han-serif/tree/release)（中文衬线字体）
   - [思源黑体](https://github.com/adobe-fonts/source-han-sans/tree/release)（中文无衬线字体）
   - 方正楷体_GBK（中文斜体）
   - 方正新楷体（中文粗斜体）
   - 方正仿宋_GBK（中文等宽体）
   - 汉仪粗仿宋简（中文粗等宽体）

   其中，思源系列字体开源免费，所用方正字体对个人非商用免费，可前往[方正字库官网](https://www.foundertype.com/)申请下载使用。以上字体也可在作者分享的[OneDrive](https://1drv.ms/u/s!Aucomy63mN0inG_1xroLLwX_QKzE?e=w2D7Mh)中获取，将解压所得的字体文件（文件后缀为 *.TTF 和 *.otf）放置在 `Fonts` 文件夹内即可。

   在字体安装完成后，可在`Thesis.tex`中设置
   ```LaTeX
   \documentclass[twoside, fontset=source]{Style/ucasthesis}
   ```
   使用上述字体。