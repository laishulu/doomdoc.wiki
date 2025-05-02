
# Table of Contents

-   [移动光标： normal / visual mode](#org6205f26)
    -   [首次移动](#org8ca316b)
    -   [连续移动](#org3596ecd)
-   [作为 operator 的 text range： normal mode](#org45bbbb7)

比 search 更方便的光标移动，默认限制在当前行，但可配置为跨行。


<a id="org6205f26"></a>

# 移动光标： normal / visual mode


<a id="org8ca316b"></a>

## 首次移动

-   `f` / `F` : 再输入一个字符，则向前 / 向后搜索该字符，并移动光标到目标位置，即
    inclusive 方式。
-   `t` / `T` : 和 `f` / `F` 类似，但是光标少移动一个字符，即 exclusive 方式。
-   `s` / `S` : 和 `f` / `F` 类似，但是关键词是双字符。


<a id="org3596ecd"></a>

## 连续移动

-   继续输入： `f` / `F` / `t` / `T` / `s` / `S`, 直接输入这些字符就可以了，无需再输入关键词。
-   也可以输入： `;` / `,` 进行同向/反向搜索


<a id="org45bbbb7"></a>

# 作为 operator 的 [text range](evil_text_range.md)： normal mode

-   `f` / `F` / `t` / `T` 行为和移动光标一样。
-   `z` / `Z` / `x` / `X` 行为和 `f` / `F` / `t` / `T` 一一对应，但关键词是两个字符。

