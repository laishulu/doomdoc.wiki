
# Table of Contents

-   [Insert mode / Ex mode （ `:` 命令行）](#org522af63)
-   [Insert mode](#orgc21e19a)
-   [Ex mode （ `:` 命令行）](#org02361b0)
-   [Visual / Normal mode](#org525f7ca)
-   [Global mode](#org6ab634e)

Evil 组合键列表：


<a id="org522af63"></a>

# Insert mode / Ex mode （ `:` 命令行）

-   `C-w` : 删除前一个单词
-   `C-u` : 删除光标到行首的内容
-   `C-r` : 插入寄存器内容（需后接寄存器名称，如 `a` ）
-   `C-t/d` : （增加/减少）当前行缩进
-   `C-p/n` : 补全（前/后）一个选项
-   `C-f/b` : 光标（左移/右移）一个字符
-   `C-a/e` : 移动到（行首/行尾）


<a id="orgc21e19a"></a>

# Insert mode

-   `C-y` : 从前面的非空行复制同列的字符。
-   `C-o` : 临时进入 `normal` 模式执行单个命令


<a id="org02361b0"></a>

# Ex mode （ `:` 命令行）

-   `C-y` : 粘贴
-   `C-o` : 在下面插入新行，但光标在 buffer 中位置不变


<a id="org525f7ca"></a>

# Visual / Normal mode

-   `C-f/b` : （ [motion](evil_motion.md) ）向（前/后）滚动一屏
-   `C-d/u` : （ [motion](evil_motion.md) ）向（下/上）滚动半屏
-   `C-e/y` : 屏幕向（下/上）滚动一行，光标所在的缓冲区位置不变
-   `C-i/o` : 在跳转表中（前进/后退）
-   `C-p/n` : 替换刚粘贴的文本为杀环中（前/后）一个内容（ vim：向（上/下）移动一行）
-   `C-v` : 进入块选择模式（矩形选择）
-   `C-w` : 窗口相关快捷键入口


<a id="org6ab634e"></a>

# Global mode

-   `C-z` : 切换 Emacs 原生状态 和 Evil 状态（ Vim：挂起进程）
-   `C-x C-c` : 退出 Emacs ，这是 Emacs 的默认绑定（ Vim：无此功能）
-   `C-g` : Emacs 的 `keyboard-quit` （取消键盘操作）（vim：显示当前文件和光标信息）

