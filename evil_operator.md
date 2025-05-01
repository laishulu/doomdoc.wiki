
# Table of Contents

-   [常见 operator](#orga3b07a5)
-   [补充用法](#org2c8fee4)

用户输入一个 **操作符（ operator ）** 后，再指定一个 **文本范围（text range）** 。


<a id="orga3b07a5"></a>

# 常见 operator

-   `d` ：删除。
-   `c` ：修改（删除并进入插入模式）。
-   `y` ：复制（yank）。
-   `r` ：替换（等待单个字符）。
-   `g` ：某些特殊操作（如 `gU` 转为大写）。
-   `=` ：调整缩进。
-   `!` ：通过外部命令过滤。
-   `>` 、 `<` ：增加/减少缩进。

示例：

-   `diw` ：删除当前单词，其中 `iw` 为 text object 。
-   `dw` ：删除当前位置到词尾，其中 `w` 为 motion 。


<a id="org2c8fee4"></a>

# 补充用法

-   批量操作：在 text range 前加上数字，进行多次添加。示例： `d2j` 删除当前行及下两
    行。
-   等效操作：在 visual mode 下，选择 text range 再输入 operator 。示例： `v ap d`
    等效于 `d ap` 。
-   重复操作：使用 `.` 重复上一次操作。示例： `diw` 删除一个单词后，按 `.` 可继续删除下
    一个单词。

