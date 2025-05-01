
# Table of Contents

-   [左侧 treemacs 树](#org1ab4c49)
-   [Must know](#org731ad04)

**Doom Emacs** 是一个预配置的 [Emacs](emacs.md) 发行版，带有类 Vim 快捷键（通过 [Evil](evil.md) 模式），还
可以通过和前导键（ `SPC/M-SPC` ）快速访问命令。

-   前导键 `<leader>` ： normal mode: `SPC` , insert mode: `M-SPC`
    -   `<leader> w d` ：关闭 window 。
    -   `<leader> b d` ：关闭 buffer 。
    -   `<leader> x` ：打开草稿，用于临时笔记。
    -   `<leader> SPC` ：项目（见 [Must know](#org731ad04) ）文件快速切换，可以模糊过滤选中。
-   `C-M-s-h/l/k/j` ：在 window 之间导航。
-   `M-x` ：打开命令面板，用于搜索并执行任意 Emacs 命令。除了用户用于工作的命令之外，
    还包括一些 `describe-` 开头的自省命令，用于查看对象的详细信息，例如：
    -   describe-function：查看函数定义。
    -   describe-variable：查看变量的文档和当前值。
    -   describe-symbol：查看符号（函数和变量等都是 symbol ），较通用。
    -   describe-key：查看某一个按键序列所绑定的命令。
    -   describe-bindings： 查看当前所有的快捷键。
-   `C-g` ：是命令 `keyboard-quit` 的快捷键，用于取消或中止当前操作或命令。中止复杂的
    操作可能需要连续按 `C-g` 多次。
-   `:messages` ：查看命令的输出或出错信息
-   `SPC m` 专注于当前buffer 的 [major mode](emacs_mode.md) 所定义的特有命令。


<a id="org1ab4c49"></a>

# 左侧 treemacs 树

-   `SPC t t` ：切换树。
-   `?` ：在树中按此键打开帮助菜单。


<a id="org731ad04"></a>

# Must know

-   **项目** ：最常见的是包含 `.git` 文件夹的目录（也有其它判定方法）。命令如 `SPC SPC` 和
    `SPC /` 在此范围内操作。
-   `M-SPC` ：
    -   insert mode: `<leader>` 键。
    -   normal mode: 空格循环命令。重复按此键在下列之间循环：
        -   只保留一个空格
        -   删除所有空格
        -   恢复原有空格

