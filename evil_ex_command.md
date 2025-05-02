
# Table of Contents

-   [文件与缓冲区管理](#orgd0f925f)
-   [窗口与标签管理](#org1293c02)
-   [文本编辑与操作](#org760b339)
-   [搜索与替换](#orgb811f20)
-   [导航与跳转](#orgc892b15)
-   [版本控制与 Git](#org3734263)
-   [调试与编译](#orgf8ff7a6)
-   [会话与工作区管理](#orga39a0f2)
-   [其他工具与功能](#org031d869)
-   [退出与关闭](#org42bcd87)

在 Emacs 的 Evil 模式中，以 `:` 开头的命令（称为 Ex 命令）是从 Vim 继承而来的，这
些命令通常在 `normal` 模式下通过输入 `:` 进入命令行模式（ Ex 模式）来触发。可以通过
插件或自定义配置扩展 Ex 命令。 输入 `M-x describe-variable` ，然后输入
`evil-ex-commands` 可以查看所有的 Ex 命令。


<a id="orgd0f925f"></a>

# 文件与缓冲区管理

这些命令用于管理文件、缓冲区和窗口的操作。

-   `e` / `edit` : 编辑文件，打开或重新加载指定文件。
-   `w` / `write` : 保存当前缓冲区到文件。
-   `wa` / `wall` : 保存所有修改过的缓冲区。
-   `save` / `saveas` : 保存文件或另存为。
-   `update` / `up` : 更新文件（仅在修改时保存）。
-   `b` / `buffer` : 切换到指定缓冲区。
-   `bn` / `bnext` : 切换到下一个缓冲区。
-   `bp` / `bprevious` : 切换到上一个缓冲区。
-   `bd` / `bdelete` : 删除缓冲区。
-   `bw` / `bwipeout` : 完全擦除缓冲区（包括未保存的更改）。
-   `badd` : 添加文件到缓冲区列表。
-   `ls` / `buffers` : 列出所有缓冲区（调用 `ibuffer` ）。
-   `files` : 显示文件列表。
-   `enew` : 创建一个新的空缓冲区。
-   `vnew` : 在垂直分割窗口中创建新缓冲区。
-   `new` : 在水平分割窗口中创建新缓冲区。


<a id="org1293c02"></a>

# 窗口与标签管理

这些命令用于管理窗口分割和标签（工作区）。

-   `split` / `sp` : 水平分割当前窗口。
-   `vsplit` / `vs` : 垂直分割当前窗口。
-   `sview` / `sv` : 以只读模式水平分割窗口。
-   `close` : 关闭当前窗口。
-   `only` : 关闭其他所有窗口，仅保留当前窗口。
-   `tabnew` : 创建一个新的工作区（标签）。
-   `tabnext` : 切换到下一个工作区。
-   `tabprevious` / `tabprev` : 切换到上一个工作区。
-   `tabclose` / `tabc` : 关闭当前工作区。
-   `tabonly` : 关闭其他所有工作区。
-   `tabrename` : 重命名当前工作区。
-   `tabload` : 加载保存的工作区。
-   `tabsave` : 保存当前工作区。
-   `tabs` : 显示工作区列表。
-   `tablast` : 切换到上一个使用的工作区。


<a id="org760b339"></a>

# 文本编辑与操作

这些命令用于文本的编辑、移动和格式化。

-   `d` / `delete` : 删除指定范围的文本。
-   `c` / `change` : 更改指定范围的文本。
-   `y` / `yank` : 复制指定范围的文本。
-   `p` / `put` : 粘贴文本。
-   `m` / `move` : 移动文本到指定位置。
-   `co` / `copy` / `t` : 复制文本到指定位置。
-   `j` / `join` : 合并指定范围的行。
-   `<` : 向左缩进文本。
-   `>` : 向右缩进文本。
-   `center` / `ce` : 居中对齐文本。
-   `left` / `le` : 左对齐文本。
-   `right` / `ri` : 右对齐文本。
-   `align` / `al` : 对齐文本（自定义对齐方式）。
-   `ralign` / `ral` : 右对齐文本（自定义）。
-   `sort` / `sor` : 对指定范围的文本进行排序。
-   `reverse` / `rev` : 反转指定范围的行序。
-   `narrow` / `na` : 缩小编辑范围到指定区域。


<a id="orgb811f20"></a>

# 搜索与替换

这些命令用于文本的搜索和替换操作。

-   `s` / `substitute` : 替换文本。
-   `&` : 重复上一次替换操作。
-   `&&` : 重复上一次替换并应用标志。
-   `@` : 重复上一次 Ex 命令。
-   `pg` / `pgrep` : 在项目中搜索文本。
-   `pggrep` : 从当前目录开始在项目中搜索。
-   `swiper` / `sw` : 使用 Swiper 进行增量搜索。
-   `nohl` / `nohlsearch` : 清除搜索高亮。


<a id="orgc892b15"></a>

# 导航与跳转

这些命令用于在代码或文件中快速导航。

-   `go` / `goto` : 跳转到指定字符位置。
-   `cn` / `cnext` : 跳转到下一个错误。
-   `cp` / `cprevious` : 跳转到上一个错误。
-   `cfirst` / `cr` : 跳转到第一个错误。
-   `cc` : 跳转到当前错误。
-   `marks` : 显示标记列表。
-   `mark` / `ma` : 设置标记。
-   `delmarks` / `delm` : 删除标记。
-   `jumps` / `jump` : 显示跳转列表。
-   `line` / `li` : 快速比较行差异。


<a id="org3734263"></a>

# 版本控制与 Git

这些命令与版本控制系统（如 Git）相关。

-   `git` : 打开 Magit 状态窗口。
-   `gblame` : 显示当前文件的 Git 责备信息。
-   `gstage` : 暂存当前文件或更改。
-   `gunstage` : 取消暂存当前文件或更改。
-   `grevert` : 撤销当前块的更改。
-   `gbrowse` : 浏览远程仓库的当前文件。
-   `gissues` : 浏览仓库的 Issues。
-   `gist` : 发送代码片段到 Gist。
-   `gistl` : 列出 Gist。


<a id="orgf8ff7a6"></a>

# 调试与编译

这些命令用于代码的编译和调试。

-   `make` / `mk` : 运行 Make 命令。
-   `compile` / `com` : 编译项目。
-   `debug` : 启动调试器。
-   `errors` / `err` : 显示诊断信息（错误列表）。


<a id="orga39a0f2"></a>

# 会话与工作区管理

这些命令用于管理会话和工作区。

-   `ssave` / `ss` : 快速保存当前会话。
-   `sload` / `sl` : 快速加载保存的会话。
-   `sclear` : 清除当前会话。
-   `kill` / `k` : 关闭所有埋藏的缓冲区。
-   `popup` / `pop` : 显示弹出缓冲区。
-   `last` / `la` : 恢复上一个弹出窗口。


<a id="org031d869"></a>

# 其他工具与功能

这些命令提供额外的工具和功能。

-   `help` / `h` : 显示帮助信息。
-   `shell` / `sh` : 运行 Eshell。
-   `repl` : 启动 REPL。
-   `http` : 启动 HTTP 服务器。
-   `dash` : 使用 Dash 查找文档。
-   `lookup` / `lo` : 在线查找信息。
-   `messages` : 查看消息缓冲区。
-   `pwd` : 显示当前工作目录。
-   `cd` : 更改工作目录。
-   `rm` : 删除当前文件。
-   `mv` : 移动当前文件。
-   `cp` : 复制当前文件。
-   `pad` : 打开临时缓冲区。
-   `iedit` : 使用 Evil 多重编辑。
-   `mc` : 使用 Evil 多光标。
-   `dehtml` : 解码 HTML 实体。
-   `enhtml` : 编码 HTML 实体。


<a id="org42bcd87"></a>

# 退出与关闭

这些命令用于退出或关闭 Emacs。

-   `q` / `quit` : 退出当前窗口或 Emacs。
-   `qa` / `qall` : 退出所有窗口。
-   `cq` / `cquit` : 以错误代码退出。
-   `x` / `xit` : 保存并退出当前窗口。
-   `wq` : 保存并关闭当前窗口。
-   `wqa` / `wqall` : 保存并退出所有窗口。

