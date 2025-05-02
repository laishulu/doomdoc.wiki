
# Table of Contents

-   [两种打开 session 的方式](#org7ee4590)
    -   [Org -> PDF](#orgb5dde17)
    -   [PDF -> Org](#org61edb42)
-   [关闭 session](#org2d0843f)
-   [推荐的工作流](#org88dacca)
-   [操作使用](#org3e26a91)
    -   [创建笔记](#org480a336)
    -   [同步](#org33dc9d0)
    -   [其他](#org283af2b)

Org-noter 提供了将文档（ doc, 这里以 PDF 举例，实际上也支持 epub 等文档）和笔记
（ note, [Org](org.md) 格式 ）关联的功能，使得他们之间可以同步和交互。打开 doc 和 note ，
并关联起来，叫做 session 。


<a id="org7ee4590"></a>

# 两种打开 session 的方式


<a id="orgb5dde17"></a>

## Org -> PDF

打开 Org 文件，按 `SPC e` 打开 PDF 。首次打开时会让用户指定 PDF 文件。
之后关联信息会记录到 Org 中，以后就不需要指定了。


<a id="org61edb42"></a>

## PDF -> Org

打开 PDF （假设文件名为 foo.PDF ），按 `SPC e` 会打开 foo.org ，如果不存在会自动创
建并记录关联信息。


<a id="org2d0843f"></a>

# 关闭 session

在 PDF 中，按 `q` ，关闭 session 。


<a id="org88dacca"></a>

# 推荐的工作流

在 **~/org/roam/** 下新建一个子目录（例如：noter），将 PDF 文件放到 doc 下，然后通过
**PDF -> Org** 创建笔记就行了。这种方式的好处是 Org 可以和其他 roam 笔记互相引用。


<a id="org3e26a91"></a>

# 操作使用


<a id="org480a336"></a>

## 创建笔记

-   在 PDF 里，
    -   直接按 `i` ，会在 Org 里创建关联到当前页的笔记。
    -   鼠标选中文本，再按 `i` ，会高亮标记文本，并在 Org 里创建关联到文本的笔记：
        -   如果选中的文本比较短，则该文本会被作为笔记的标题。
        -   如果文本比较长，则会在笔记内容里创建对该文本的引用。


<a id="org33dc9d0"></a>

## 同步

-   在 PDF 里，拖动页面，Org 会自动定位到对应的笔记。
-   在 Org 里，按 `SPC e` ，PDF 会自动定位到对应的位置。


<a id="org283af2b"></a>

## 其他

跟 PDF 有关的命令，可以通过 `M-x` 搜索到。比如输入 `PDF fit width` 可以搜到
`PDF-view-fit-width-to-window` ，并且看到对应的快捷键是 `W` 。所以直接按 `W` 就可适应
宽度缩放页面了。

