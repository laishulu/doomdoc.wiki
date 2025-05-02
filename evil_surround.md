
# Table of Contents

-   [Normal mode 中](#orgd3364d9)
    -   [添加 surround](#org2debc12)
    -   [修改 surround](#org39739c3)
    -   [删除 surround](#org547afd4)
-   [Visual mode 中](#org3fe6f1e)
-   [重复操作](#org049c874)
-   [分行模式](#orgbef6972)

快速操作 [text range](evil_text_range.md) 周围的字符（如括号、引号、标签等）


<a id="orgd3364d9"></a>

# Normal mode 中


<a id="org2debc12"></a>

## 添加 surround

-   命令： `ys{text range}{char}` ，在指定 **text range** 的文本周围添加{char} 表示的
    包围字符, `y` 是指 `you` 。
-   示例：输入 `ysiw"` ：将光标所在单词（如 `word` ）变为 `"word"` 。


<a id="org39739c3"></a>

## 修改 surround

-   命令： `cs{old-char}{new-char}` ，将文本周围的 {old-char} 替换为 {new-char},
    `c` 是指 `change` 。
-   示例：输入 `cs"'` ：将 `"word"` 改为 `'word'`
-   说明： `cs` 命令会查找距离最近的 surround 对。


<a id="org547afd4"></a>

## 删除 surround

-   命令： `ds{char}` ，删除文本周围的 {char} 表示的 surround ， `d` 是指 `delete` 。
-   示例：输入 `ds"'` ：将 `"word"` 改为 `word` 。
-   说明： `ds` 命令会查找距离最近的 surround 对。


<a id="org3fe6f1e"></a>

# Visual mode 中

-   选中文本后按 ~s{char}~：为选中文本添加 {char} 表示的 surround 。
-   示例：
    -   选中 `word~，输入 ~S"~，结果为 ~"word"`


<a id="org049c874"></a>

# 重复操作

支持按键 `.` 的重复功能。例如，执行 `ysiw"` 后，移动光标到另一个单词，按 `.` 可重复添
加引号。


<a id="orgbef6972"></a>

# 分行模式

将左右 surround 和 text range 分行，方法：

-   Normal mode 中， `s` 改为 `S` 。
-   Visual mode 中， `S` 改为 `gS` 。

