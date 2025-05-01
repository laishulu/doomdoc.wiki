
# Table of Contents



Emacs 的自定义行为主要通过可以打开和关闭的 **模式（ mode ）** 来实现，分为两种：

-   **Major Mode** ：主要模式，定义缓冲区的编辑行为，与文件类型或任务强相关，一个缓
    冲区只有一个。例如 *.py* 文件关联 *python-mode* ， *.org* 文件关联 *org-mode* .
-   **Minor Mode** ：辅助模式，添加额外功能，可多个同时启用，独立于 major mode 。

