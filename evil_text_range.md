
# Table of Contents



[Evil](evil.md) 的文本范围（ text range ），用途是作为 [operator](evil_operator.md) 的参数，分两种：

-   **文本对象（ [text object](evil_text_object.md) ）**
-   **移动 （ [motion](evil_motion.md) ）** 命令覆盖的文本。

用法：

-   normal mode ： {operator}{text range}，例如： `diw` ，删除当前单词
-   visual mode ： {text range}{operator}，例如： `viwd` ，删除当前单词

