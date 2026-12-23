# Linux入门笔记

> 只记录对于我有用的东西，有的东西我之前知道或记过就不记了，很多具体的参数其实没必要记，知道指令是干嘛的，然后需要参数时tldr启动即可
>
> Reference: [零基础最小入门教程](https://www.zouht.com/4399.html)
>
> [tmux基础教程](https://www.zouht.com/3846.html)

## 001 shell & command

Shell(命令解释器)不是 CLI(命令行界面)，一切用命令行做事的都是CLI，而Shell作为一种CLI程序，有很多不同的Shell程序，常见的有**bash**

![bash结构简说](https://assets.zouht.com/img/blog/4399-03.webp)

### 典型的命令参数语法

> 原则上程序可以设计任意的命令参数语法,以下是在实践中比较规范的语法

| 类型	| 作用	| 语法结构	| 示例 |
| --- | --- | --- | --- |
| 不带值的短参数(很多时候短的可以合并) | 一般作为开关使用	| `-[参数名]` | `-a` |
| 带值的短参数 | 用来传递具体的参数值 | `-[参数名] [参数值]`	| `-n 10` |
| 不带值的长参数 | 一般作为开关使用 | `--[参数名]` | `--all` |
| 带值的长参数(有时可以不用等号而是空格隔开) | 用来传递具体的参数值 | `--[参数名]=[参数值]` | `--size=10MB` |
| 位置参数 | 用于传递具体的操作对象 | `[操作对象]…` | `sample.txt` |

`ls -al --block-size KB /home/chriskim` 等价于 `ls -a -l --block-size=KB /home/chriskim`

### 光标导航

面对超长命令

- `Home`：光标移动到命令头
- `End`：光标移动到命令尾
- `Ctrl` + `←` ：光标向左移动一个单词，是否可用取决于终端是否支持
- `Ctrl` + `→` ：光标向右移动一个单词，是否可用取决于终端是否支持

## 002 目录、文件和路径

Linux里目录分割符`/` 和 win里 `\`;Linux的根节点即为`/`,用`~`可以快捷指定home目录

!!! example "ll"

    ![ll示例](https://assets.zouht.com/img/blog/4399-12.webp)
    `total *` 代表的是当前列出的内容占用的磁盘块数量，通常 1 磁盘块代表 1 KiB
    后面顺序是 `所有者 所属组 文件大小(一般单位为字节)`

冷知识，Ubuntu系统中默认配置`l`为`ls -CF`别名

关于vim的暖心提示: 在**Normal mode**下用`/`进行搜索，然后`:`的命令模式可以`:行号`可以跳转到指定行号

## 003 特殊符号

1. 通配符
    - `*`：匹配任意数量的任意字符，包括零个字符
    - `?`：匹配任意一个字符
    - `[...]`：匹配方括号中指定的任意一个字符
    通配符会被shell展开为具体的内容,默认情况下如果文件名以 `.` 开头，匹配模式也需要显式写出开头的`.`

2. 重定向
    - 输入：
        - `<`：从文件中读取标准输入 (**stdin**)
    - 输出：
        - `>`：将标准输出 (**stdout**) 写入文件，覆盖
        - `>>`：追加到末尾
        - `2>`：将标准错误 (**stderr**) 写入文件，覆盖
        - `2>>`: 追加到末尾

3. **命令连接**
    - 连续执行：
        - `;`：依次执行多个命令
        - `&&`：前一个命令执行成功时，才执行后一个命令
        - `||`：前一个命令执行失败时，才执行后一个命令
    - 管道符号：
        - `|` ：将前一个命令的标准输出（stdout）连接到后一个命令的标准输入（stdin）
        管道符号并不是前面一个命令全部处理完后下一个命令才开始处理。相反的，所有命令同时启动，只要上一个命令有了输出就会交给下一个命令，像流水线一样。因此，管道符号若中间的命令报错退出，也不会停止后续的命令，只是后续命令再也收不到输入了。

4. 变量
    - `=`: 赋值，两边不能随便添加空格
    - `$变量名`/`${变量名}`: 读取变量的值,后者用来和其他字符串连在一起时区分
    - `unset xx`:删除变量

5. 引号
    - `''`：把里面所有字符处理为普通字符
    - `""`: 差不多，但变量等可以展开
    ```bash
    test=fuck
    hubery@example:~$ echo "what the ${test}"
    what the fuck
    hubery@example:~$ echo 'what the ${test}'
    what the ${test}
    path="/home/chriskim/project data/test project"
    rm -rf $path
    # 执行上一行命令后，Shell 将会展开变量，变成
    rm -rf /home/chriskim/project data/test project
    # 此时路径已经被空格裂开了，rm 会尝试删除掉 /home/chriskim/project 和 ./data/test 和 ./project，假如正好有这些文件，那就是非常恐怖的误删失误了
    # 如果将变量双引号扩起，就能避免该问题
    rm -rf "$path"
    # 此时路径仍然作为一个整体来执行
    rm -rf "/home/chriskim/project data/test project"
    ```

6. 转义: `\`，有趣的地方在于可以用来转义空格: `mkdir My\ File`

## 004 用户

- `passwd`: 修改用户密码，位置参数留空就默认修改自己密码
- `su`: 切换用户
- `sudo -i`: 切换到root的shell,`exit`退出
- `chown`: 修改对象的所有者/用户组
- `chmod`: 修改对象的权限

## 005 软件包管理

- 以`apt`为例,[软件包仓库和配置镜像](https://www.zouht.com/4399.html#:~:text=1.9.1-,%E8%BD%AF%E4%BB%B6%E5%8C%85%E4%BB%93%E5%BA%93%E5%92%8C%E9%85%8D%E7%BD%AE%E9%95%9C%E5%83%8F,-Ubuntu%20%E7%9A%84%E8%BD%AF%E4%BB%B6)

- `sudo apt update`: 更新仓库索引；`sudo apt upgrade`: 升级已安装的软件包
- `sudo apt install`
- `apt list --installed`
- `sudo apt remove xx`: 移除
- `sudo apt purge xx`: 移除的同时清除配置，如果要卸载无用依赖:`sudo apt autoremove`
- `sudo apt search xx`: 搜索

## 006 remote

`ssh 用户名@主机地址 -p ..`: 若为默认端口22时可省略`-p`
`scp 原始对象路径 目标对象路径`(secure copy): `-r`递归传输目录，远端的路径:`用户名@主机地址:路径`

## 007 [目录结构](https://www.zouht.com/4399.html#:~:text=1.11-,%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84,-%E5%9C%A8%201.3%20%E8%8A%82)

- 系统/软件配置: `/etc`
- 系统包管理器安装的软件:`/usr`
- 日志和程序数据: `/var`
    - `/var/log` 日志; `/var/cache` 缓存; `/var/lib` 程序数据

## 008 文件下载和管理

- `wget`: 下载文件，`-O`指定保存文件名，`-P`下载到指定路径,`-c`断点续传
- `curl`
- `aria2c`: 专业的下载工具

- `tar`,`7z`: 压缩工具
- `wc`: word count, 可以统计文本的长度和行数/单词数等文本信息
- `grep`： 在文本内寻找pattern
- `sed`: 文本替换

## 009 符号链接

`ln -s 原对象 链接名字`: `ln -s original.txt link.txt`，`ln -s /data/project ~/project`,符号链接就相当于一个快捷方式

`ln 原对象 链接名字`: 直接创建硬链接，与符号链接不同处在于可以删除原文件后链接仍然可用。

![符号链接](https://assets.zouht.com/img/blog/4399-27.webp)
![硬链接](https://assets.zouht.com/img/blog/4399-28.webp)

## 010 后台任务

### 传统派

- `Ctrl + Z`: 把任务挂到后台，一开始会自动暂停，如果需要继续运行要用`bg`
- `xx &`: 如果在运行前就决定挂到后台直接加`&`
- `fg`: 把后台任务取回前台，有多个后台任务时默认取回最近一个，也可以用序号指定 `fg %序号`,序号查询可以用`jobs`
- 想让非交互任务在 SSH 断开后继续运行，可以用 `nohup 命令 > run.log 2>&1 &`。`nohup` 让命令忽略挂断信号，末尾的 `&` 让它在后台运行

### 维新派——终端复用器`tmux`


- 每个Session 创建后，环境变量、当前目录等状态是独立的
    - 一个 Session 是一个浏览器窗口，而一个 Window 是当前浏览器窗口的一个标签页。一旦关闭session，session下的window也就关闭了，而所有window操作都必须在某个具体session内执行
    - Pane是在window中启动的，所有pane操作都必须在某个window中执行
- `tmux` 创建默认名称的 session，用 `tmux new -s name` 创建指定名称的 session
- `tmux ls` 列出已启动的session
- `tmux attach` 连接一个已创建的session,默认最近使用的，加入`-t`参数符可连接指定名称的session
- `exit` 退出当前 shell。默认情况下，pane 里最外层的 shell 退出后，当前 pane 会关闭。最后一个 pane 关闭时，所在的 window 也会关闭；最后一个 window 关闭时，session 才会结束。如果要指定关闭某个session: `tmux kill-session -t [名称]`
- `Ctrl + B` 作为prefix表明该命令是输给tmux的，所有tmux快捷键都会以该prefix开头，按完后松手再按具体指令
    - `D`: 脱离(*Detach*)一个启动的session
    - `C`: 新建window
    - `&`: 关闭当前window
    - `P/N/[数字]/w`: 切换到前一个/下一个/对应序号的window，以及最后一个用**列表切换**，可以上下键选择,其中可以直接跨session切换
    - `%/"`: 竖直/水平切分当前pane
    - `X`: 关闭Pane
    - `方向键`: 切换当前Pane
    - `Ctrl+方向键`: 1个单位微调当前Pane
    - `Alt+方向键`: 5个单位调整
    - `[`: 进入滚动模式，现在又能用滚轮滚动，按q退出
- 若在配置文件`~/.tmux.conf`里填写 `set -g mouse on`可以启用鼠标支持，上述的滚动模式就是自动支持，还有更多特性

## 011 系统资源查询

- 任务管理器（CPU、内存和进程）：`top`, `htop`
    - top中信息:
    ```
    top - 10:26:56 up 5 min,  1 user,  load average: 0.03, 0.01, 0.00
    当前时间；系统已运行时间；当前登录用户数；过去 1、5、15 分钟的平均负载
    Tasks: 129 total,  1 running,  128 sleeping,  0 stopped,  0 zombie
    进程总数；正在运行的进程数；休眠进程数；已停止进程数；僵尸进程数
    %Cpu(s): 0.0 us,  0.0 sy,  0.0 ni, 100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
    用户进程占用；内核占用；调整过 nice 的进程占用；CPU 空闲；等待 I/O；硬件中断；软件中断；被虚拟机宿主机占用
    MiB Mem : 3915.2 total,  3462.5 free,  392.9 used,  277.7 buff/cache
    物理内存总量；空闲内存；已使用内存；缓冲区和缓存
    MiB Swap: 3915.0 total,  3915.0 free,  0.0 used,  3522.3 avail Mem
    Swap 总量；Swap 空闲；Swap 已使用；预计可用物理内存
    ```
    用`P`可以以CPU占用排序，`M`可以用内存占用排序
- 进程中止：`kill`, `pkill`
    - `kill pid`即可杀死对应id进程,默认是发送**SIGTERM**请求中止进程，如果进程完全卡死不响应要强制中止进程时`kill -9 pid`
    - `pkill 正则`
- 磁盘状态查看：`du`, `df`, `lsblk`, `iotop`
    - `du`(disk usage)查询对象磁盘占用，`-sh`可以只显示汇总结果而不每行列出所有对象大小(s)，且让容量使用易读单位
    - `df -h`(disk free)查看可用空间
    - `lsblk` 查看计算机中的磁盘、分区和挂载关系
    - `iotop`: 查看各进程的磁盘读写情况
- 网络状态查看：`ip`, `iftop`, `nload`

## 012 [磁盘挂载](https://www.zouht.com/4399.html#:~:text=2.7-,%E7%A3%81%E7%9B%98%E6%8C%82%E8%BD%BD,-2.7.1%20%E6%8C%82%E8%BD%BD)

> 对于 Linux，没有盘符这个概念，整个系统只有唯一的一棵树，每个磁盘相当于挂在整个树的某个节点下，这就是为什么我们需要挂载磁盘。下图示例，假如一台计算机有两块磁盘分别为 A 和 B，我们可以让 A 磁盘储存根目录，称为系统盘，可以让 B 磁盘仅储存用户的用户文件，成为用户盘。那么，就可以将 B 磁盘的文件系统挂载到 /home 目录下，这样，所有储存在 /home 目录里面的内容，实际写入的磁盘是 B，而其他的目录均写入磁盘 A。

![示例](https://assets.zouht.com/img/blog/4399-32.webp)

`mount`,`umount`

## 013 环境变量

> 普通 Shell 变量默认只属于当前 Shell。从当前 Shell 启动其他程序时，这些程序并不会自动获得普通变量。如果希望变量能够传递给当前 Shell 启动的程序，可以使用 `export` 将其导出为环境变量：

`PATH`是重要的环境变量，决定了shell去哪些目录寻找命令

`env`: 查看当前环境中所有环境变量
`which`: 查看某个命令实际对应的位置

## 014 `.bashrc`

1. 长期保存环境变量: 如果在终端直接执行export xx,只能在当前shell及其子进程中成立，如果把这一行命令加入到`~/.bashrc`中可以每次打开bash时自动执行
    - 因此注意到，各种指令如果每次打开bash时都要执行，都可以写到rc中，本质上是shell脚本
    > 不过一般建议 .bashrc 主要用于 Shell 配置，不要在里面加入耗时很长、需要用户输入或者会产生大量输出的命令，否则每次打开 Shell 都会受到影响。

2. 设置别名如:`alias ll='ls -alF'`

3. 可以关闭并重新打开终端完成bashrc的重新加载，当然也可以`. ~/.bashrc`或`source ~/.bashrc`完成加载。

> 接下来内容是常见的[进阶需求](https://www.zouht.com/4399.html#:~:text=3%20%E5%B8%B8%E8%A7%81-,%E9%9C%80%E6%B1%82%E4%B8%8E%E5%B7%A5%E5%85%B7,-%E5%89%8D%E4%B8%A4%E7%AB%A0)，仅选择我可能要用到的记录学习

## 015 系统服务与日志

> 如果希望一个程序长期在后台运行、开机自动启动，或者程序崩溃后自动重新启动，通常需要将它配置成一个系统服务。现代 Linux 发行版主要使用 `systemd` 管理系统服务，最常用的工具是：

- `systemctl`：启动、停止、重启和查看服务
- `systemd service`：定义一个系统服务
- `systemctl enable`：设置开机自动启动
- `systemd timer`：systemd 提供的定时任务机制
- `journalctl`: 查看systemd收集的系统和服务日志
- `/var/log`: 传统日志文件目录

## 016 ssh与密钥认证

...待学习

## Linux指令

- `echo`: 将后面内容输出到终端
- `cd -`: 回退到上一次目录，历史记录只存储一次。
- `ll` :  即`ls -alF`的别名, F是用来在文件名后显示类别指示符(比如目录可以在文件后加一个`/`),还可以加`-h`以更直观的方式显示文件大小
- `mkdir -p`: 在父目录不存在时一并创建
- `touch a b c`: 在路径下同时新建三个空文件
- `head -n x`: 只看头部的x行
- `tail -n x`: 只看尾部x行
- `less`: 分页看文件，`+行号`从制定行开始，`+/字符串`从第一次匹配的位置开始显示,`-N`显示行号
    - `space`下一屏,`enter/↓`下一行,`q`退出
- `watch`: 每隔一段时间(default: 2s)重复执行某个命令并不断刷新终端的显示结果,用`-n`可以指定时间
- `tee`: 同时输出到终端和文件,`ls | tee files.txt`
- `diff -u old.txt new.txt`
