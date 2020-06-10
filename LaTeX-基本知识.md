## 什么是 LaTeX
LaTeX，是一种基于 TeX 的排版系统，所谓“排版系统”，简单理解就是和 Word 差不多，按照某种预定规则排列文字的功能，例如处理断词（多出现于英文中，即一个单词出现在一行的末尾并且写不下的时候，是将其从中断开写在两行，还是把前面的文字挤挤写在同一行）、标点（例如句号不能出现在一行的开头等），最常用并且比较流行的就是微软的 Word、金山的 WPS 和苹果的 Pages，以及商业上使用比较多的 Adobe InDesign。   

与上述软件不同的是 LaTeX 更类似于“极客风”，它没有自带的界面，你不能在编辑文本的时候就看到最终的效果，需要在编辑好之后“编译”才能看到结果（但这也是一个优点，可以让你将更多的注意集中在内容上而不是形式上）。它的基本功能都是在命令行中实现的，你可以使用包括记事本在内的任何编辑器编辑，然后使用命令行编译；也可以使用专属的一些编辑器，例如 TeXstudio、WinEdit 等，这些编辑器都附带预览界面，可以在需要的时候看到输出的效果，并且带有一键编译的功能。我使用的是 [Visual Studio Code](https://code.visualstudio.com/) （简称 VSCode）加 `LaTeX Workshop` 插件的组合。本教程使用的 `xelatex` 引擎由于对中文支持很好，中文排版默认情况下都选择它作为编译引擎。

## 安装和配置
关于 LaTeX 背景就介绍这么多，本教程就基于 TeXLive 和 VSCode 来介绍如何使用 LaTeX 和 `usstthesis` 完成一篇毕业论文。关于 TeXLive 的下载和安装，建议参阅[一份（不太）简短的 LaTeX 2e 介绍](http://mirrors.ctan.org/info/lshort/chinese/lshort-zh-cn.pdf)的**附录 A**，推荐下载地址：清华大学开源镜像站：[texlive.iso](https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/texlive/Images/) ，华中科技大学开源镜像站：[texlive.iso](http://mirrors.hust.edu.cn/CTAN/systems/texlive/Images/)。

安装的同时可以从 [VSCode 官网](https://code.visualstudio.com/#alt-downloads) 下载 VSCode，建议下载 System Installer 版本，安装并打开，然后在左侧导航栏中点击“插件”，在 Search 栏中搜索 Chinese 并且点击 ![Install](https://img.shields.io/badge/-Install-brightgreen.svg) 下载简体中文语言包，然后搜索 latex workshop 并点击 ![Install](https://img.shields.io/badge/-Install-brightgreen.svg) 安装 LaTeX 语言支持。安装之后可能需要重启 VSCode，之后点击左下角的齿轮，选择 Settings，在上面的搜索栏中输入 Auto Build 搜索，找到 LaTeX-workshop > LaTeX > Auto Build: Run，将其改为 never，防止自动编译，这是我的习惯，一般不让它自动编译，但是可以设置为保存时编译，同时将周期设置得长一些，也很方便。

还可以安装一个 PDF 阅读器，**注意：福昕、Adobe Acrobat 等软件（通常是支持标注的软件）在阅读 PDF 时会将其锁定，导致我们编译的时候无法写入，报“Cannot write into pdf”的错误，只能在阅读的时候关闭文件，所以安装一个不会锁定的阅读器很有必要。**这里推荐 [Sumatra PDF](https://www.sumatrapdfreader.org/free-pdf-reader.html)，虽然功能简单，但是它体量小，并且支持反向查找（双击 PDF 页面上的某一部分可以跳转到源文件的对应位置，需要额外进行配置，可以自行搜索）。

至此我们的环境就配置好了，接下来编译一个简单的文档测试是否可用。

## Hello, LaTeX
LaTeX 对文件路径要求很高，最好将要编译的文件放在纯英文路径中，例如 `C:\LaTeXPrj\hellolatex\hello.tex`，并且文件名中不要出现中文以及下划线等特殊字符，否则编译器可能会报错。

首先新建一个文件夹，因为 LaTeX 编译时会生成很多辅助文件，所以一个项目文件夹可以保证每个文档的有序和整洁。我们这里命名为“hellolatex”，之后打开 Visual Studio Code，选择“File”->“Open Folder”，打开项目文件夹。点击下图所示的“New File”，然后输入文件名“hello.tex”，就建好了我们所需的主文件。
![New File](https://one.frank.xin/newfile.png)


## LaTeX 中的一些概念
### 如何
### 文档类（模板）
首先我们类比 Word 来入门 LaTeX，新建一个 Word 文档的时候，我们可以选择一个模板来开始，比如有“空白文档”、“简历”、“求职信”等模板，根据模板打开之后，相应的版面会有所不同，例如默认的“空白文档”，打开之后我们就得到了一个 A4 大小、纵向排版、页边距 2.54/3.18 的页面，我们不需要任何额外的工作就可以直接开始写作。LaTeX 的文档类也类似，用 LaTeX 排版首先需要我们对文档的版面进行详细的定义，但是这一步重复性很高，所以就有“文档类”的存在，它规定了一些基本的属性，比如说页面大小可以选择 [A4/B5] 等等，它也规定了一些命令让我们直接使用，比如 `\section{标题}` 输入之后可以直接按照文档类规定的格式输出一个章节标题。`usstthesis.cls` 就是一个“文档类”，也可以把它叫做模板，因为它规定了页面格式等内容，`cls` 是 `class` 的缩写，一般在一个 `tex` 文件

下一篇：[Hello, LaTeX](https://github.com/FrankSFLYS/usstthesis/wiki/Hello,-LaTeX)