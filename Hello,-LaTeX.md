LaTeX 对文件路径要求很高，最好将要编译的文件放在纯英文路径中，例如 `C:\LaTeXPrj\hellolatex\hello.tex`，并且文件名中不要出现中文以及下划线等特殊字符，否则编译器可能会报错。

首先新建一个项目文件夹，因为 LaTeX 编译时会生成很多辅助文件，所以一个项目文件夹可以保证每个文档的有序和整洁，之后打开 Visual Studio Code，选择“File”->“Open Folder”，打开项目文件夹。点击下图所示的“New File”，然后输入文件名“hello.tex”，就建好了我们所需的主文件。
![New File](https://one.frank.xin/newfile.png)

在 hello.tex 的编辑器中输入以下内容：
```latex
\documentclass{ctexart}
\begin{document}
Hello, \LaTeX{}。你好，\LaTeX{}。
\end{document}
```

保存之后，按 `Ctrl`+`~` 打开终端，在终端中输入 `xelatex hello`，编译此文件。
编译可能需要几秒至几十秒的时间，最后会在路径中生成很多 hello 开头的文件，在终端中输入 ./hello.pdf 即可打开查看生成的 pdf 文件，如果正常编译并且生成了可读的 pdf 文件，说明编译成功。

---
**注意** 如果使用 Adobe Acrobat 或者福昕 Foxit Reader 等支持标注的软件打开 PDF 查看，修改内容编译之后可能会提示“Cannot write into pdf”等错误，这是因为此类软件会锁定 PDF 文件，导致无法写入，你可以在编译的时候关闭 PDF 软件，或者使用 [Sumatra PDF](https://www.sumatrapdfreader.org/free-pdf-reader.html) 这一软件作为 PDF 的默认查看器，它不会锁定 PDF 文件，但是功能较少。

下一篇：[开始毕业论文](开始毕业论文)