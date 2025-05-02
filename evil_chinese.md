
# Table of Contents

-   [必须确认的配置](#orgf56d299)
    -   [*edit.el* 文件中的输入法 ID](#org3a0e067)
    -   [*Evil.el* 文件中的拼音搜索码表](#org4a173ef)
-   [中文编辑](#org8e1184c)
-   [中文搜索](#org9c65fb1)



<a id="orgf56d299"></a>

# 必须确认的配置


<a id="org3a0e067"></a>

## *edit.el* 文件中的输入法 ID

    (sis-ism-lazyman-config
     ;; 英文输入法 id
     "com.apple.keylayout.US"
     ;; 中文输入法 id
     "org.fcitx.inputmethod.Fcitx5.fcitx5")

在终端里，切换到相应的输入法，运行 *macism* 即可得到输入法的 *id* 。


<a id="org4a173ef"></a>

## *Evil.el* 文件中的拼音搜索码表

    (setq-default Evil-pinyin-scheme
                  ;; 小鹤双拼码表
                  'simplified-xiaohe-all)
    如果用的是全拼，删掉这行配置，使用默认值即可。


<a id="org8e1184c"></a>

# 中文编辑

-   不同的输入法下，光标颜色不同。
-   临时英文输入区（背景颜色不同）
    -   insert mode ：中文输入法下输入空格，则会打开临时区。
    -   下列操作会关闭临时区：
        -   连续两个空格
        -   `RET` 键
        -   光标移出临时区


<a id="org9c65fb1"></a>

# 中文搜索

-   `f` / `F` / `t` / `T` / `s` / `S` ：中文拼音首字母
-   `/` / `%` / ：中文拼音首字母前加上 `:` ，例如： `/:py` 可以匹配 `拼音` 。

