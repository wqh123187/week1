# Week1 实验报告

## 1. 实验任务

1. 安装 Ubuntu 20.04 并完成基础系统配置。
2. 安装 VSCode 及 C++ 开发环境。
3. 完成 Hello World 程序的编译、运行与调试。
4. 掌握 Git 基础操作及 GitHub 代码上传。
5. 学习使用 Markdown 编写实验报告。

### 实验环境

| 项目 | 配置 |
| --- | --- |
| 宿主系统 | macOS |
| 虚拟机 | UTM |
| 操作系统 | Ubuntu 20.04.6 LTS |
| 系统架构 | ARM64 |
| 内存 | 4 GB |
| VSCode | 1.148.0 |
| G++ | 9.4.0 |
| GDB | 9.2 |
| Python | 3.8.10 |
| Git | 2.25.1 |


## 2. 实现过程

### 2.1 Ubuntu 系统安装

使用 UTM 创建虚拟机，加载 Ubuntu 20.04 ARM64 Server 镜像，完成 EFI、SWAP、EXT4 分区配置、系统安装及图形桌面安装。

通过以下命令验证系统：

```bash
lsb_release -a
uname -m
lsblk -f
swapon --show
```

实验结果：Ubuntu 系统能够正常启动，系统版本、架构及磁盘分区检查正常。

![Ubuntu安装结果](images/01-ubuntu.jpg)

![磁盘分区](images/02-partition.jpg)

![Ubuntu桌面](images/03-desktop.jpg)

### 2.2 Ubuntu 基础配置

通过 SSH 连接 Ubuntu：

```bash
ssh student@192.168.64.2
```

禁用无效的 CDROM 软件源，将系统软件源更换为清华大学 Ubuntu Ports 镜像源。

```bash
sudo apt update
sudo apt upgrade
```

安装 Git、Vim、Curl、Build-essential、GDB、CMake 等基础开发工具，并通过版本查询验证安装结果。

![清华换源](images/04-mirror.jpg)

![开发环境验证](images/05-environment.jpg)

### 2.3 VSCode 安装与配置

获取 Linux ARM64 版本的 VSCode 安装包，并执行：

```bash
sudo apt install ./vscode.deb
```

安装 C/C++、CMake Tools、Python、Pylance 等扩展，将 Python 默认解释器设置为 `/usr/bin/python3`。

通过以下命令检查安装结果：

```bash
code --version
code --list-extensions
```

![VSCode环境配置](images/06-vscode.jpg)

### 2.4 C++ 编译、运行与调试

创建实验目录并打开 VSCode：

```bash
mkdir -p ~/Week1/images
code --new-window ~/Week1
```

创建 hello.cpp 文件，编写以下程序：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!" << std::endl;
    return 0;
}
```

编译并运行：

```bash
g++ -g hello.cpp -o hello
./hello
```

终端成功输出 `Hello World!`。

![程序运行结果](images/07-hello.jpg)

随后使用 GDB 进行断点调试，通过设置断点、F10 单步执行及 F5 继续运行，验证程序调试功能。

![断点调试](images/08-breakpoint.jpg)



### 2.5 Git 与 GitHub 基础操作

配置个人 Git 用户名和邮箱，初始化本地仓库并提交代码。

```bash
git init
git add hello.cpp
git commit -m "Add Hello World program"
git log --oneline
```

![Git提交记录](images/10-git.jpg)

在 GitHub 创建个人私有仓库，关联本地仓库：

```bash
git remote add origin https://github.com/wqh123187/week1.git
git branch -M main
git push -u origin main
```

使用个人访问令牌（Token）完成身份验证，成功将代码上传至 GitHub。

![GitHub上传结果](images/11-push.jpg)

### 2.6 Markdown 实验报告

使用 VSCode 创建 Markdown 文件，学习标题、粗体、列表、代码块、表格及图片插入等语法。

通过 Ctrl + Shift + V 预览报告效果。

## 3. 遇到的问题与解决方法

| 问题 | 原因分析 | 解决方法或结果 |
| --- | --- | --- |
| Ubuntu 安装报错 | 可能与安装后期的软件包配置或更新有关 | 检查软件包状态，完成更新并验证系统 |
| apt update 报错 | 存在无效的 CDROM 软件源 | 禁用 CDROM 源并更换清华镜像源 |
| VSCode 下载失败 | 无法连接下载服务器 | 调整下载方式，获取 ARM64 安装包 |
| 虚拟机卡顿 | 可能与资源占用或图形环境有关 | 通过 SSH 检查系统，后续完成实验 |
| Select Folder 无响应 | 图形文件选择窗口异常，具体原因未确定 | 使用终端命令打开工作目录 |
| VSCode 受限模式 | 工作区尚未被信任 | 将自行创建的工作区设置为可信 |

## 4. 总结与心得

通过本次实验，完成了 Ubuntu 虚拟机安装、开发环境配置、C++ 编译与调试以及 GitHub 代码上传。

主要掌握以下知识：

- **Linux：** 系统安装、磁盘分区、软件包管理及 SSH 远程连接。
- **VSCode：** 代码编辑、扩展配置及集成终端使用。
- **G++ 与 GDB：** 程序编译、断点调试及单步执行。
- **Git 与 GitHub：** 本地版本管理及远程代码上传。
- **Markdown：** 结构化实验报告编写。

本次实验让我认识到稳定的开发环境和规范的代码管理对项目开发的重要性，同时提高了分析终端报错和解决实际问题的能力，为后续机器人开发与自主导航项目奠定了基础。