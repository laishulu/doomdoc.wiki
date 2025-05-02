
# Table of Contents

-   [必会快捷键](#org1a27050)
-   [插图和附件](#orgfe9e539)
    -   [来源](#org92e6112)
    -   [插入方式](#orgb827369)
    -   [预览](#orgd5867b4)
    -   [文件保存位置](#org91d7d16)
-   [自动补全](#orgfc58949)

**Org 格式** ：一种结构化的笔记标记格式，类似 Markdown，但功能更强大，是 [Emacs](emacs.md) 的主
 导文档格式。在使用 [Org-roam](org_roam.md) 和 [Org-noter](org_noter.md) 时，文件格式都是 Org （见：[示例文件](org_example.md)）。
 下文是 [Doom Emacs](doom_emacs.md) 下的高效编辑方式。


<a id="org1a27050"></a>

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


<a id="orgfe9e539"></a>

# 插图和附件


<a id="org92e6112"></a>

## 来源

-   剪贴板是图片内容，比如通过截屏自动保存在剪贴板。
-   剪贴板是图片或者文件的网址（ url ）。
-   在文件管理器（比如 MacOS 的 Finder ）中拷贝文件。


<a id="orgb827369"></a>

## 插入方式

-   在 normal 模式下，按 `SPC m a p` ，从剪贴板插入。
-   在 insert 模式下，按 `C-s-v` , MacOS 上即（ `Control-Command-v` ），从剪贴板插入。


<a id="orgd5867b4"></a>

## 预览

-   在插入的图片附件上，按 `ENTER` 切换显示。


<a id="org91d7d16"></a>

## 文件保存位置

`./.attach/id1/id2` ，其中 `id1`  是 Org 文件的 ID 的前两位， `id2` 是 ID 的其余部分。


<a id="orgfc58949"></a>

# 自动补全

-   `<s TAB` ：补全 `src` block。
-   `<q TAB` ：补全 `quote` block。
-   `<c TAB` ：补全 `comment` block。
-   `<e TAB` ：补全 `example` block。
-   `<v TAB` ：补全 `verse` block。

更多补全见： `M-x consult-yasnippet-visit-snippet-file` 。

