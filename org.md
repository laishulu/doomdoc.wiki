
# Table of Contents

-   [必会快捷键](#org99941f6)
-   [插图和附件](#orgd4f5d4f)
    -   [来源](#org400b4a4)
    -   [插入方式](#org6b70cda)
    -   [预览](#orgec170dc)
    -   [文件保存位置](#org2be226b)
-   [自动补全](#org7253133)

**Org 格式** ：一种结构化的笔记标记格式，类似 Markdown，但功能更强大，是 [Emacs](emacs.md) 的主
 导文档格式。在使用 [Org-roam](org_roam.md) 和 [Org-noter](org_noter.md) 时，文件格式都是 Org （见：[示例文件](example.md)）。
 下文是 [Doom Emacs](doom_emacs.md) 下的高效编辑方式。


<a id="org99941f6"></a>

# 必会快捷键

-   `C-Enter` ：创建与当前项目（章节，列表项等）同级的新项目
-   `tab` / `shift-tab` ：
    -   insert mode ：（降低/提升）项目等级，当然也可以通过直接编辑标记来实现。
        若在表格中，则跳转列并自动对齐列。
    -   normal mode : `tab` 切换当前 section 展开 / 折叠。 `shift-tab` 切换 buffer 中所
        有的 section 展开 / 折叠。
-   `SPC n` ：笔记命令集合
    -   `SPC n l` ：在当前章节下创建可被链接的目标。
-   `SPC m` ： Org-mode 这个 [major mode](emacs_mode.md) 所定义的特有命令。


<a id="orgd4f5d4f"></a>

# 插图和附件


<a id="org400b4a4"></a>

## 来源

-   剪贴板是图片内容，比如通过截屏自动保存在剪贴板。
-   剪贴板是图片或者文件的网址（ url ）。
-   在文件管理器（比如 MacOS 的 Finder ）中拷贝文件。


<a id="org6b70cda"></a>

## 插入方式

-   在 normal 模式下，按 `SPC m a p` ，从剪贴板插入。
-   在 insert 模式下，按 `C-s-v` , MacOS 上即（ `Control-Command-v` ），从剪贴板插入。


<a id="orgec170dc"></a>

## 预览

-   在插入的图片附件上，按 `ENTER` 切换显示。


<a id="org2be226b"></a>

## 文件保存位置

`./.attach/id1/id2` ，其中 `id1`  是 Org 文件的 ID 的前两位， `id2` 是 ID 的其余部分。


<a id="org7253133"></a>

# 自动补全

-   `<s TAB` ：补全 `src` block。
-   `<q TAB` ：补全 `quote` block。
-   `<c TAB` ：补全 `comment` block。
-   `<e TAB` ：补全 `example` block。
-   `<v TAB` ：补全 `verse` block。

更多补全见： `M-x consult-yasnippet-visit-snippet-file` 。

