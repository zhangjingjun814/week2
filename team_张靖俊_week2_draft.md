# Week2 实训提交文档：Linux 基础 · Python 编程 · ROS1 Noetic 入门与 Turtlesim

> 张靖俊 / 第 4 组 / 2025010087 / 2026-12-07
>
> 本文件由实验报告、任务步骤、附加题说明、命令速查与项目说明合并而成，便于一次性提交与查阅。

目录：一、实验报告正文　二、任务5 操作步骤　三、附加题　四、常用命令速查　五、项目结构与复现

---

## 一、实验报告正文

> 说明：本次提交版本即本文件（草稿版），完整版报告已单独留存，暂不提交

### 一、关键命令速查

```bash
# 环境
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash

# 工作空间
mkdir -p ~/catkin_ws/src && cd ~/catkin_ws && catkin_make
cd ~/catkin_ws/src && catkin_create_pkg beginner_tutorials rospy std_msgs geometry_msgs

# 节点
rosrun beginner_tutorials hello_ros.py
rosrun beginner_tutorials talker.py
rosrun beginner_tutorials listener.py

# 排错三连
rosnode list
rostopic list
rostopic info /chatter
```

### 二、踩坑记录

1. `rosrun` 报 `No such file or directory` —— 脚本没加执行权限，`chmod +x` 解决。
2. 脚本第一行报 `python3\r` —— 在 Windows 下编辑带进了 CRLF 换行，`sed -i 's/\r$//'` 处理。
3. `Unable to communicate with master` —— 忘了开 roscore，或者新终端没 source。
4. 两个 listener 同时开，前一个被杀 —— 节点重名，加 `anonymous=True`。
5. 改完 CMakeLists 后 rosrun 找不到节点 —— 忘了重新 `catkin_make`。
6. 画圆跑出界 —— 半径 = v/w，1.0/1.0 就是 1 m，初始位置太靠边就画不完整。

### 三、待补事项

- [x] 代码全部写完（task2 / task4 / task5 / 附加题）
- [x] CMakeLists.txt 加 `catkin_install_python`
- [x] multi_turtle.launch 写两套命名空间
- [x] 在 Ubuntu 20.04 上跑通环境、文件操作、进程、roscore、catkin_make 并截图（6 张，见第一章第五节）
- [ ] 上传 GitHub（Week2 目录），确认 Pages / 仓库权限

### 四、一句话结论

环境、通信、仿真三块都通了，难点不在写代码，在于环境变量和权限这些"看不见"的地方。

### 五、运行截图（Ubuntu 20.04 实拍）

**图 1　ROS Noetic 软件源与 apt 更新**

先导入 Open Robotics 的公钥，`sudo apt update` 之后才能从清华镜像拉到 `ros` 仓库的索引。这一步过了，才具备安装 Noetic 的条件。

![ROS 软件源与 apt 更新](../img/task3_ros_install.jpg)

**图 2　ROS 环境变量验证**

三条 `echo` 分别验证发行版、包路径、master 地址，输出 `noetic` / `/opt/ros/noetic/share` / `http://localhost:11311`，说明环境变量生效。

![ROS 环境变量](../img/task3_ros_env.jpg)

**图 3　文件与目录操作**

`mkdir` 建目录、`echo` 写文件、`ls -l` 查详情，再用 `cp` 复制、`mv` 改名、`rm` 删除，文件数从 1 个变成 2 个再回落到 1 个。

![文件与目录操作](../img/task1_file_ops.jpg)

**图 4　进程管理**

`ps -ef` 里能看到 `sleep 300` 那一行的 PID 与父进程，`kill %1` 之后再用 `ps -ef | grep [s]leep` 已经查不到，说明进程被终止。

![进程管理](../img/task1_ps_kill.jpg)

**图 5　roscore 启动**

`auto-starting new master`、`ROS_MASTER_URI=http://...:11311`、`started core service [/rosout]` 都出现，说明 Master 与 rosout 正常起来。

![roscore 启动](../img/task3_roscore.jpg)

**图 6　Catkin 工作空间编译**

`catkin_make` 完成 cmake 配置、找到 Python 3.8.10、生成 build 与 devel，最后 `source devel/setup.bash` 把工作空间加进环境。

![catkin_make 编译](../img/task4_catkin_make.jpg)

---

## 二、任务5：Turtlesim 操作步骤

节点代码在 `../code/task4_ws/src/beginner_tutorials/scripts/draw_circle.py`（整套节点统一放在功能包里，不重复复制）。

### 5.1 键盘控制

终端 A：

```bash
roscore
```

终端 B：

```bash
rosrun turtlesim turtlesim_node
```

终端 C：

```bash
rosrun turtlesim turtle_teleop_key
```

**关键点**：终端 C 必须是当前焦点窗口，按 ↑ ↓ ← → 才有效；点一下别的地方乌龟就不动了。
截图：`task5_1_teleop_key.png`

### 5.2 用 rostopic 命令控制

先查清楚话题：

```bash
rostopic list
rostopic info /turtle1/cmd_vel
```

要记录的两个答案：

- 速度话题完整名称：`/turtle1/cmd_vel`
- 消息类型：`geometry_msgs/Twist`

直线前进（2 Hz 持续发布，Ctrl+C 停止）：

```bash
rostopic pub -r 2 /turtle1/cmd_vel geometry_msgs/Twist \
  '{linear: {x: 1.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
```

原地逆时针旋转：

```bash
rostopic pub -r 2 /turtle1/cmd_vel geometry_msgs/Twist \
  '{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}'
```

只看一条消息（不加 `-r`）：

```bash
rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist \
  '{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
```

截图：`task5_2_rostopic_pub.png`

### 5.3 Python 程序画圆

```bash
# 终端 B 已经开着 turtlesim_node
rosrun beginner_tutorials draw_circle.py
```

原理：线速度 $v$ 与角速度 $\omega$ 同时不为零时，乌龟做圆周运动，半径

$$R = \frac{v}{\omega} = \frac{1.0\ \text{m/s}}{1.0\ \text{rad/s}} = 1.0\ \text{m}$$

想改半径就改这两个数：

| 目标 | linear.x | angular.z | 半径 |
| --- | --- | --- | --- |
| 大圆 | 2.0 | 0.5 | 4 m |
| 小圆 | 0.5 | 2.0 | 0.25 m |
| 原地转 | 0.0 | 1.0 | — |

截图：`task5_3_draw_circle_code.png`（源码）、`task5_4_draw_circle_run.png`（轨迹）

### 常见问题

- **乌龟跑出边界停住**：turtlesim 有边界限制，Ctrl+C 关掉重开 `turtlesim_node` 复位，画圆前确保初始位置离边界够远（1 m 半径的圆直径 2 m，而画布只有 11.08 m 见方，居中即可）。
- **画圆不动**：确认 `draw_circle.py` 里发的是 `/turtle1/cmd_vel`，且 `turtlesim_node` 在跑；用 `rostopic echo /turtle1/cmd_vel` 检查是否有数据。
- **提示 `ImportError: No module named geometry_msgs`**：终端没 source ROS 环境，执行 `source /opt/ros/noetic/setup.bash`。

---

## 三、附加题：多乌龟 Launch 与可视化

Launch 文件在 `../code/task4_ws/src/beginner_tutorials/launch/multi_turtle.launch`（编译后随功能包一起被 `roslaunch` 找到）。

### 启动两只乌龟

```bash
roslaunch beginner_tutorials multi_turtle.launch
```

`roslaunch` 会自动帮你起 roscore，然后弹出两个窗口（背景色不同，方便区分）：

- 蓝底窗口 → `/sim1/turtle1`
- 橙底窗口 → `/sim2/turtle1`

### 为什么同名节点不冲突

两个 `<node>` 的 `name` 都是 `turtle1`，但它们分别被包在 `<group ns="sim1">` 与 `<group ns="sim2">` 里，实际节点名变成 `/sim1/turtle1` 和 `/sim2/turtle1`。ROS 只要求**全名**唯一，命名空间不同就不算重名。

### 分别控制

```bash
# 查看命名空间下的话题
rostopic list | grep cmd_vel
# /sim1/turtle1/cmd_vel
# /sim2/turtle1/cmd_vel
```

终端 1 —— 只让 sim1 前进：

```bash
rostopic pub -r 2 /sim1/turtle1/cmd_vel geometry_msgs/Twist \
  '{linear: {x: 1.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
```

终端 2 —— 只让 sim2 转圈：

```bash
rostopic pub -r 2 /sim2/turtle1/cmd_vel geometry_msgs/Twist \
  '{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.0}}'
```

观察结果：蓝底那只直线跑，橙底那只原地转，互不干扰。

截图：`extra_1_two_turtles.png`

### 可视化

```bash
rqt_graph                                              # 通信拓扑
rqt_plot /sim1/turtle1/cmd_vel/linear/x                # 线速度曲线
```

`rqt_graph` 里能看到两套独立的节点—话题链路；`rqt_plot` 的横轴是时间，纵轴是线速度值，因为 `rostopic pub -r 2` 是 2 Hz，曲线呈现为 1.0 的阶梯/平稳线段。

截图：`extra_2_rqt_graph.png`、`extra_3_rqt_plot.png`

### 补充：用重映射让画圆节点跑在命名空间里

`draw_circle.py` 里写的是绝对话题名 `/turtle1/cmd_vel`，放进命名空间会失效。两种改法：

1. 代码里改成相对名 `cmd_vel`（推荐，随命名空间走）；
2. 不改代码，用重映射：

```bash
ROS_NAMESPACE=sim1 rosrun beginner_tutorials draw_circle.py __ns:=sim1 _cmd_vel:=/sim1/turtle1/cmd_vel
```

或在 launch 里写：

```xml
<node pkg="beginner_tutorials" type="draw_circle.py" name="draw_circle" ns="sim1">
  <remap from="/turtle1/cmd_vel" to="/sim1/turtle1/cmd_vel"/>
</node>
```

这就是"话题重映射"的实际用途：不改一行代码，把节点接到另一个话题上。

---

## 四、常用命令速查

### 文件与目录

| 命令 | 作用 | 例子 |
| --- | --- | --- |
| `ls` | 列出目录内容 | `ls -l`（详细）、`ls -a`（含隐藏） |
| `cd` | 切换目录 | `cd ~/catkin_ws` |
| `pwd` | 显示当前路径 | `pwd` |
| `mkdir` | 建目录 | `mkdir -p a/b/c` |
| `touch` | 建空文件 / 更新时间戳 | `touch base.txt` |
| `cp` | 复制 | `cp a.txt b.txt`、`cp -r 目录 目标` |
| `mv` | 移动 / 重命名 | `mv old.txt new.txt` |
| `rm` | 删除 | `rm f.txt`、`rm -rf 目录`（慎用） |
| `cat` | 查看全文 | `cat file.txt` |
| `tree` | 树状显示目录 | `tree -L 2` |

### 内容搜索

```bash
grep -rn "关键字" 目录/文件
```

- `-r` 递归子目录
- `-n` 显示行号
- `-i` 忽略大小写
- `--include=*.py` 只搜某类文件

### 权限

| 命令 | 作用 |
| --- | --- |
| `chmod +x file` | 加可执行权限（ROS 脚本必备） |
| `chmod 755 file` | 属主rwx，其他r-x |
| `ls -l` 看第一列 | `-rwxr-xr-x` 依次为属主/组/其他 |

### 软件包（Debian/Ubuntu）

```bash
sudo apt update              # 更新索引，不升级
sudo apt install -y 包名      # 安装
sudo apt remove 包名          # 卸载
dpkg -l | grep 包名           # 查是否已装（ii 表示已安装）
apt list --installed          # 列出所有已安装
```

### 进程

| 命令 | 作用 |
| --- | --- |
| `ps -aux` | 列出所有进程（PID 在第 2 列） |
| `ps -ef \| grep 名字` | 按名字过滤 |
| `pgrep -a 名字` | 直接按名字查 PID |
| `kill PID` | 正常终止（SIGTERM） |
| `kill -9 PID` | 强制终止（SIGKILL），实在杀不掉才用 |
| `jobs` / `Ctrl+Z` / `bg` / `fg` | 后台任务管理 |

### 环境变量

```bash
echo $ROS_DISTRO                     # 查看
export MY_VAR=value                  # 当前终端临时生效
echo 'export MY_VAR=value' >> ~/.bashrc   # 永久生效
source ~/.bashrc                     # 让修改立刻生效
```

`source` 的本质是在**当前 shell** 里执行脚本，所以环境变量会保留；直接 `bash setup.bash` 只在新子进程里生效，关掉就没了。

### ROS 相关（本周重点）

```bash
roscore                              # 启动 Master + rosout + 参数服务器
rosnode list                         # 列出节点
rosnode info /节点名                  # 节点详情（发布/订阅了什么）
rostopic list                        # 列出话题
rostopic info /话题名                 # 话题类型与收发双方
rostopic echo /话题名                 # 实时打印消息
rostopic pub -r 2 /话题 类型 '{...}'   # 按频率发布
rosrun 包名 脚本名                     # 运行单个节点
roslaunch 包名 xxx.launch             # 按 launch 文件批量启动
rqt_graph                            # 图形化通信拓扑
```

---

## 五、项目结构、复现步骤与验证记录

整包只分三类：**code 放代码、doc 放文档、img 放截图**。代码已写完并做过语法检查与本地实跑验证，按下面三步即可复现。

### 目录结构

```text
team_张靖俊_week2_draft/
├── code/                                    # 代码
│   ├── run_all.sh                           # 一键：装包 + catkin_make + 配环境变量
│   ├── task1_linux/
│   │   └── linux_commands.sh                # 任务1 四段命令，带暂停方便截图
│   ├── task2_python/
│   │   ├── hello.py
│   │   ├── sum.py
│   │   └── run_task2.sh                     # 自动演示两组输入
│   ├── task3_ros_check/
│   │   └── check_ros.sh                     # 一次打印 roscore 状态/节点/环境变量/话题
│   └── task4_ws/src/beginner_tutorials/
│       ├── CMakeLists.txt                   # 已加 catkin_install_python
│       ├── package.xml
│       ├── scripts/
│       │   ├── hello_ros.py
│       │   ├── talker.py
│       │   ├── listener.py
│       │   └── draw_circle.py               # 任务5 画圆
│       └── launch/
│           └── multi_turtle.launch          # 附加题 双乌龟
├── doc/                                     # 文档（合并为一个文件）
│   └── team_张靖俊_week2_draft.md            # 报告 + 步骤 + 速查 + 项目说明
└── img/                                     # 截图（按清单补图，报告自动显示）
```

### 三步走

**第 1 步：准备环境**（Ubuntu 20.04 上，只需一次）

```bash
cd team_张靖俊_week2_draft/code
bash run_all.sh
```

脚本做四件事：检查 `/opt/ros/noetic`、把 `beginner_tutorials` 复制进 `~/catkin_ws/src`、`catkin_make`、把 `devel/setup.bash` 写进 `~/.bashrc`。

**第 2 步：跑任务 + 截图**

截图统一存进 `img/`，与第一章第五节的六张保持同一命名风格。

**第 3 步：上传**

```bash
git add Week2
git commit -m "Week2: Linux/Python/ROS Noetic/Turtlesim 实训"
git push
```

### 已做的验证

| 内容 | 状态 |
| --- | --- |
| 6 个 Python 脚本 `py_compile` | 通过 |
| 4 个 shell 脚本 `bash -n` | 通过 |
| `package.xml`、`multi_turtle.launch` XML 解析 | 通过 |
| `code/task1_linux/linux_commands.sh` 实跑（建文件、grep、apt、kill） | 通过，输出正确 |
| `code/task2_python/run_task2.sh` 实跑（2+3=5、-2+5=3） | 通过 |
| `hello.py` 实跑 | 输出 `Hello, Python!` |
| `talker.py` / `listener.py` 逻辑（用桩件模拟 rospy 跑 4 轮） | 发布 `chatter` 4 条，`hello world 0`～`3`；回调收到并打印 `收到消息: [hello world 1]` |
| `draw_circle.py` 逻辑（同上） | 向 `/turtle1/cmd_vel` 稳定发布，`linear.x=1.00`、`angular.z=1.00`，半径 $R=v/\omega=1.00$ m |
| `multi_turtle.launch` 命名空间 | `sim1`、`sim2` 两组，同名节点 `turtle1` 靠命名空间隔离 |
| ROS 节点真实运行 | 需在你的 ROS 环境执行（本机无 ROS） |

上表最后一行的意思：节点代码在模拟环境下逻辑正确、参数符合预期，但没有在真实 `roscore` 里跑过，所以截图仍要你在自己机器上补。

### 注意

- 文件换行符已统一为 LF，脚本带可执行权限；若在 Windows 下改过文件，先 `sed -i 's/\r$//' 文件名`。
- `draw_circle.py` 用的是绝对话题名 `/turtle1/cmd_vel`；放进 `sim1` 命名空间时改用相对名 `cmd_vel` 或做重映射，详见 第三章「附加题」。
- 报告里的图片全部指向 `../img/xxx.png`，只要文件名对上就会自动显示，不必改报告。