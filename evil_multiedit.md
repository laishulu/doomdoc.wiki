
# Table of Contents



多光标编辑流程：先标记，后编辑。

1.  标记：
    -   normal/viaul mode 下： `M-d` 标记当前单词，继续按 `M-d` 或 `M-D` 则向前或向后标记
        下一个。
    -   visual mode 下：选好文本之后，按 `R` 标记当前 buffer 所有的匹配项。
2.  跳转： `C-n` 和 `C-p` 跳转到下一个 / 上一个标记
3.  反标记 / 重新标记： `RET`
    -   normal mode 下：翻转当前光标下的标记
    -   visual mode 下：清除选中文本之外的标记

