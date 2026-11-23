---
title: "brew（Homebrew 包管理器）"
---

> macOS / Linux 上的包管理器。官网下载走外网很慢，国内一般用 gitee 上的自动安装脚本。

## 安装

- 官网：<https://brew.sh/index_zh-cn>（外网，慢）
- 国内脚本：<https://gitee.com/cunkai/HomebrewCN>

**常规安装（完全体，几分钟）：**

```bash
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```

**极速安装（精简版，几秒钟）：**

```bash
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)" speed
```

**卸载：**

```bash
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/HomebrewUninstall.sh)"
```

> M1 芯片上 Homebrew 的安装路径是 `/opt/homebrew/`。
>
> 打不开终端？`command + 空格` → 输入 `terminal` → 回车（[官方说明](https://support.apple.com/zh-cn/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac)）。

**常见错误**：<https://gitee.com/cunkai/HomebrewCN/blob/master/error.md>

## Linux 安装 / 卸载

```bash
# 安装
rm Homebrew.sh ; wget https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh ; bash Homebrew.sh

# 卸载
rm HomebrewUninstall.sh ; wget https://gitee.com/cunkai/HomebrewCN/raw/master/HomebrewUninstall.sh ; bash HomebrewUninstall.sh
```

> 参考：Homebrew 国内如何自动安装（Mac & Linux）<https://zhuanlan.zhihu.com/p/111014448>

## 切换国内源（已装好 brew 之后）

brew 的「源」分三层，换源是分别改这三处，**不需要重装**：

| 层 | 作用 | 改哪里 |
| --- | --- | --- |
| brew 本体仓库 | `brew update` 更新 brew 自身 | git remote |
| formula / cask 元数据 API | 查包名、版本、依赖 | `HOMEBREW_API_DOMAIN` |
| bottle 预编译包 | `brew install` 下载的二进制 | `HOMEBREW_BOTTLE_DOMAIN` |

> Homebrew 4.0 起默认走 API 模式，不再克隆 `homebrew-core` / `homebrew-cask`，所以新机器通常只需要配 API 和 bottle 两个变量。

**1. 先看现在用的是哪的源**

```bash
brew config | grep -E "HOMEBREW_(API|BOTTLE)_DOMAIN"
git -C "$(brew --repo)" remote -v
```

输出里出现 `tuna` / `ustc` / `aliyun` 就说明已经是国内源。

**2. 换 brew 本体仓库**

```bash
git -C "$(brew --repo)" remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git
```

**3. 换 API 和 bottle**

把下面几行追加到 `~/.zprofile`：

```bash
# Homebrew 国内源
export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.ustc.edu.cn/homebrew-bottles"
export HOMEBREW_PIP_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"
```

> 放 `~/.zprofile` 而不是 `~/.zshrc`：非交互 shell（脚本、CI）也需要这套变量。

**4. 生效并验证**

```bash
source ~/.zprofile
brew update
```

能正常列出可升级的包、且没有报错，就说明整条链路通了。

**切回官方源**

```bash
git -C "$(brew --repo)" remote set-url origin https://github.com/Homebrew/brew.git
```

再把 `~/.zprofile` 里那三个 `HOMEBREW_*` 变量删掉即可。

**老式 git tap 才需要的一步**

如果当初用 `brew tap homebrew/core` 克隆过核心仓库，要单独换：

```bash
git -C "$(brew --repo homebrew/core)" remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git
```

判断方法：`ls "$(brew --repo)/Library/Taps/homebrew"`，里面没有 `homebrew-core`、`homebrew-cask` 就是 API 模式，跳过这步。

> 镜像使用说明：<https://mirrors.tuna.tsinghua.edu.cn/help/homebrew/>

## brew services（后台服务管理）

`brew services` 来自 `homebrew-services` 这个 tap，作用是把 brew 安装的包（mysql、redis、nginx 等）注册成系统服务，交给 macOS 的 `launchctl` 托管，实现开机 / 登录自启。

```bash
brew services list            # 查看所有服务及状态
brew services start mysql     # 启动，并设为登录自启
brew services run mysql       # 只启动本次，不开机自启
brew services restart mysql
brew services stop mysql
```

`start` 会写一个 plist 到 `~/Library/LaunchAgents/homebrew.mxcl.mysql.plist`；命令前加 `sudo` 则写到 `/Library/LaunchDaemons`，属于开机就启动、不用登录的那种。

这个 tap 本身也在 GitHub 上，可以顺手换成国内镜像：

```bash
git -C "$(brew --repo homebrew/services)" remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-services.git
```

## brew 有用工具

### fcrackzip（暴力破解 zip）

```bash
brew install fcrackzip
```

`fcrackzip -h` 查看参数，常用：

```bash
fcrackzip -b -c 'aA1!' -l 1-16 -u <文件本地地址>
```

### John The Ripper

```bash
brew install john-jumbo
```

安装后先确认工具目录（注意路径随版本变化）：

```bash
ls -1 /opt/homebrew/Cellar/john-jumbo/1.9.0_1/share/john/ | head -n 10
```

`share/john/` 之前的路径取决于 brew 把包装在哪。这里只列了前 10 个，John 提供的工具集很丰富。

以 rar 举例，先用 `rar2john` 导出哈希：

```bash
/opt/homebrew/Cellar/john-jumbo/1.9.0_1/share/john/rar2john /path/to/file.rar > a.txt
```

再破解。macOS 上要显式指定 `-opencl` 后缀才会调用 GPU（比 CPU 快很多），对象是 dmg 就用 `dmg-opencl`：

```bash
john --format=RAR5-opencl a.txt
```
