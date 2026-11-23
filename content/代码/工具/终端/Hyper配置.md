---
title: "Hyper配置"
---

[Hyper官网](https://hyper.is/)

## 基础配置

​ 首先，我们需要配置 Hyper 的字体，shell 等属性，选择 Hyper 的`Preferences`

​ 和其他软件常见的`Preferences`不同，`Hyper`是使用`json`。在这里主要关注3个配置项`fontSize、fontFamily、shell`，macOs设置shell为zsh`shell: "zsh"`

`Hyper` 本身是支持插件系统的，在安装扩展插件前，你需要先安装 `Hyper` 命令行程序。你可以点击菜单，选择 `Plugin` 选项，然后点击 `Install Hyper CLI command in PATH`。

## 主题

`Hyper` 做为一个高颜值终端工具，自然就少不了对主题的支持。官方首页推荐了 4 种不同颜色的主题，你可以在官方主题地址 [Hyper的官方主题地址](https://hyper.is/themes) 直接查看并安装。

## 插件配置

[Hyper的官方插件地址](https://hyper.is/plugins)

[awesome-hyper](https://github.com/bnb/awesome-hyper)

```bash
hyper i 插件名
```

在plugin选项填写。字段中写入需要的插件名称，然后保存配置文件即可，Hyper 会自动完成插件的安装。

- hyper-snazzy：提供终端颜色主题
- hyper-transparent-dynamic：提供终端窗口毛玻璃半透明效果
  - 窗口透明度调整：在`config`中添加如下代码`hyperTransparentDynamic: {    alpha: 0.5 // 默认 50% 透明度 },`
- hyperpower：安装后每次字符输入都会在光标处迸发出一串小水花
- Hyper-letters：安装后每次字符输入都会在光标处迸发出当前字母
- hyper-search：这个插件主要是可以让你在终端里面按ctrl-f的时候可以搜索。
- hyper-pane：这就是一个增强的多多窗口插件，通过快捷键你可以快速切换窗口。在gif里你可以看到创建窗口和切换窗口的快捷键。
  - Mac
    - 新建Panl <kbd>cmd</kbd> + <kbd>D</kbd>
    - 跳转到panl：<kbd>ctrl</kbd> + <kbd>option</kbd> + 数字
    - 删除panl：<kbd>cmd</kbd> + <kbd>w</kbd>
- hyper-launch-menu：从菜单启动多种shell
- hyper-fading-scrollbar：不使用时淡化滚动条
- hyper-quit：关闭最后一个window时退出Hyper
- hyper-opacity：设置不透明度.`config`种新增opacity设置
- hypercwd：cd不同文件夹会新打开基于此文件夹的tab
- hyper-drop-file：支持文件拖入方式输入地址（不用再复制地址了）
- hyperborder： 效果图最外面一圈炫彩（其实就是官方图标的炫彩）就是它弄出来的，甚至还能加动画
- hyper-font-ligatures：支持字体 ligature 显示（前提是你的 fontFamily 自带了 ligature）
- hyper-yes 自动填y
- hyper-tabs-enhanced 增强选项卡插件。匹配任何主题。
- hyper-shellect: 打开新窗口时选择shell（zsh powershell等）

例如`plugins: ["hyper-snazzy", "hyper-transparent-dynamic"]`

## 本机已启用插件

来源：当前 `~/.hyper.js` 的 `plugins` 数组，版本取自 `~/.hyper_plugins/node_modules`。

| 插件 | 版本 | 作用 |
| --- | --- | --- |
| hyperpower | 1.1.1 | 每次按键在光标处迸发粒子特效 |
| hyper-snazzy | 1.3.0 | 高对比的亮色配色主题 |
| hypercwd | 1.4.0 | 新开标签页自动继承当前所在目录 |
| hyper-search | 0.4.0 | 用 `ctrl+f` 搜索终端里的输出内容 |
| hyper-pane | 2.1.5 | 分屏与窗格跳转增强 |
| hyper-fading-scrollbar | 2.0.1 | 滚动条闲置时自动淡出 |
| hyper-drop-file | 1.0.6 | 把文件拖进窗口就直接输入它的路径 |
| hyperborder | 2.0.2 | 窗口四周的炫彩边框 |
| hyper-transparent-dynamic | 1.2.0 | 动态调整窗口透明度和毛玻璃模糊 |
| hyper-yes | 0.1.0 | 遇到 `Y/N` 确认时自动回答 y |
| hyper-quit | 1.0.3 | 关闭最后一个窗口时同时退出 Hyper |
| hyper-sync-settings | 4.0.0 | 把配置同步到 GitHub Gist（见下一节） |
| hyperterm-paste | 1.1.2 | 粘贴前先确认，避免多行命令被直接执行 |
| hyper-statusline | 1.7.6 | 底部状态栏，显示目录、git 分支与改动 |

### hyper-transparent-dynamic（透明度）

当前配置设在 `config` 里，数值越小越透明：

```js
hyperTransparentDynamic: {
  alpha: 0.3 // 默认 0.5，范围 0~1
}
```

### hyper-pane（窗格）

| 操作 | 快捷键 |
| --- | --- |
| 向右分屏 | <kbd>cmd</kbd> + <kbd>D</kbd> |
| 向下分屏 | <kbd>cmd</kbd> + <kbd>shift</kbd> + <kbd>D</kbd> |
| 在窗格间移动 | <kbd>ctrl</kbd> + <kbd>alt</kbd> + 方向键 |
| 跳到第 n 个窗格 | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>1</kbd>~<kbd>9</kbd> |
| 关闭窗格 | <kbd>cmd</kbd> + <kbd>W</kbd> |

> 插件只识别 `ctrl+alt` 或 `cmd+alt` 加方向键 / 数字的组合，其他修饰键组合会失效。

### hyperborder（边框）

可选配置，写在 `config` 里：

```js
hyperBorder: {
  borderWidth: '2px',
  borderRadiusInner: '0',
  borderColors: ['#fc1da7', '#fba506'],
  animate: { duration: '18000' } // 颜色循环动画，单位毫秒，默认 18000
}
```

- `borderColors` 填 `'random'`：每个新开的窗口边框颜色都不一样
- `animate`：开启多色循环动画；`animate.duration` 控制一轮时长
- `borderAngle`：渐变角度，例如 `'180deg'`

### hyper-statusline（状态栏）

在窗口底部显示当前目录、git 分支、未提交改动数。当前配置：

```js
hyperStatusLine: {
  dirtyColor: 'salmon',   // 有未提交改动时分支名的颜色
  aheadColor: 'ivory',    // 领先远程时的颜色
  footerTransparent: false
}
```

> 踩过的坑：`hyper-history` 只读取 `~/.bash_history`（源码里写死了路径），本机 shell 已切到 zsh，历史在 `~/.zsh_history`，它拿不到数据，已移除。zsh 下想要命令联想，直接用 `zsh-autosuggestions` 更合适。

## 设置同步（hyper-sync-settings）

作用：把 `~/.hyper.js` 备份到 GitHub Gist（务必用 secret gist），换电脑或重装后可以一键恢复插件、主题、快捷键等全部配置。

**1. 安装插件**

```bash
hyper i hyper-sync-settings
```

或者直接写进 `~/.hyper.js` 的 `plugins` 数组再重启：

```js
plugins: ['hyper-sync-settings']
```

**2. 创建带 `gist` 权限的 token**

打开 <https://github.com/settings/tokens/new>，只勾选 **`gist`** 一项即可，生成后复制 token（`ghp_` / `github_pat_` 开头）。

**3. 创建一个 secret gist**

打开 <https://gist.github.com/>，随便填一行内容（比如 `hyper settings`），选择 **Create secret gist** 保存。然后从地址栏记下 gist id：

```
https://gist.github.com/<用户名>/<gistId>
```

> Gist 默认是 public，而它里面会存 `~/.hyper.js` 全文。**必须选 secret**，否则插件列表、环境变量等信息会对外可见。

**4. 写入配置**

配置文件路径：`~/.hyper_plugins/.hyper-sync-settings.json`

```json
{
  "personalAccessToken": "ghp_xxxxxxxx",
  "gistId": "0123456789abcdef"
}
```

也可以改用环境变量（写进 `~/.zprofile`，token 就不用躺在明文 json 里）：

```bash
export HYPER_SYNC_SETTINGS_PERSONAL_ACCESS_TOKEN="ghp_xxxxxxxx"
export HYPER_SYNC_SETTINGS_GIST_ID="0123456789abcdef"
```

**5. 重启 Hyper**

菜单里会出现 `Tools → Sync Settings`：

| 菜单项               | 作用                                                     |
| -------------------- | -------------------------------------------------------- |
| Check for Updates    | 检查 Gist 上是否有更新                                   |
| Backup Settings      | 把当前 `~/.hyper.js` 提交并推送到 Gist                   |
| Restore Settings     | 拉取 Gist 上的配置，覆盖本地 `~/.hyper.js`               |
| Open → Gist          | 浏览器打开对应的 Gist                                    |
| Open → Repo          | 打开本地克隆仓库 `~/.hyper_plugins/.hyper-sync-settings` |
| Open → Configuration | 打开上面那个 json 配置文件                               |

> README 里写的是 `Plugins → Sync Settings`，但 v4.0.0 的代码实际把菜单挂在 **Tools** 下，按 Tools 找。

**可选：静音提示 / 自定义快捷键**

在 `~/.hyper.js` 的 `config` 里加：

```js
syncSettings: {
  quiet: false,                       // 改成 true 就不再提示「已是最新」
  accelerators: {
    checkForUpdates: 'CmdOrCtrl+8',
    backupSettings: 'CmdOrCtrl+9',
    restoreSettings: 'CmdOrCtrl+0'
  }
}
```

**已知问题**

`hyper-sync-settings@4.0.0` 的 npm 包里漏掉了 `config.default.json`，所以「配置文件不存在时自动创建」这一步会失败，弹出 `could not check in ... for config file`。必须手动创建 `~/.hyper_plugins/.hyper-sync-settings.json`，内容就是上面那两个字段。

## 默认快捷键

### mac

```json
{
  "window:devtools": "command+alt+i",
  "window:reload": "command+shift+r",
  "window:reloadFull": "command+shift+f5",
  "window:preferences": "command+,",
  "zoom:reset": "command+0",
  "zoom:in": [
    "command+plus",
    "command+="
  ],
  "zoom:out": "command+-",
  "window:new": "command+n",
  "window:minimize": "command+m",
  "window:zoom": "ctrl+alt+command+m",
  "window:toggleFullScreen": "command+ctrl+f",
  "window:close": "command+shift+w",
  "tab:new": "command+t",
  "tab:next": [
    "command+shift+]",
    "command+shift+right",
    "command+alt+right",
    "ctrl+tab"
  ],
  "tab:prev": [
    "command+shift+[",
    "command+shift+left",
    "command+alt+left",
    "ctrl+shift+tab"
  ],
  "tab:jump:prefix": "command",
  "pane:next": "command+]",
  "pane:prev": "command+[",
  "pane:splitRight": "command+d",
  "pane:splitDown": "command+shift+d",
  "pane:close": "command+w",
  "editor:undo": "command+z",
  "editor:redo": "command+y",
  "editor:cut": "command+x",
  "editor:copy": "command+c",
  "editor:paste": "command+v",
  "editor:selectAll": "command+a",
  "editor:search": "command+f",
  "editor:search-close": "esc",
  "editor:movePreviousWord": "alt+left",
  "editor:moveNextWord": "alt+right",
  "editor:moveBeginningLine": "command+left",
  "editor:moveEndLine": "command+right",
  "editor:deletePreviousWord": "alt+backspace",
  "editor:deleteNextWord": "alt+delete",
  "editor:deleteBeginningLine": "command+backspace",
  "editor:deleteEndLine": "command+delete",
  "editor:clearBuffer": "command+k",
  "editor:break": "ctrl+c",
  "plugins:update": "command+shift+u"
}
```

## 其他

### 关闭标签页后终端变空白

**现象**：关掉一个 tab 后，剩下的 tab 区域一片空白；缩放窗口无效、盲打无反应、⌘R 重载也救不回来。

**原因**：`hyper-tab-touchbar@0.0.4` 的 `populateTouchBar()` 里有未做判空的状态取值：

```js
for (let uid of Object.keys(allTabs)) {
  sessionUid: window.store.getState().termGroups.termGroups[uid].sessionUid,
  // 已关闭 tab 的 uid 还在 allTabs 里，但 termGroup 已被移除 → TypeError
}
```

这个函数挂在 `middleware` 的 `SESSION_SET_ACTIVE` 分支上，关标签页必然触发。此时 `termGroups[uid]` 为 `undefined`，取 `.sessionUid` 抛异常，**整个 Redux middleware 链中断**，之后的终端输出和键盘输入 action 都进不去。所以现象是「画不出 + 打不了字」，重载时重放状态会再撞一次，因此 ⌘R 无效。

**修复**：从 `~/.hyper.js` 的 `plugins` 里删掉 `hyper-tab-touchbar` 即可。

> `hyper-statusline@1.7.6` 曾被误判为元凶（它的 middleware 里同样有未判空的 `uids[action.uid].pid`），实测移除后问题仍在，加回来则一切正常，说明它在当前 Hyper 版本下触发不到该分支。留着可用，但属于同类风险代码。

> 排查弯路：先怀疑过 `webGLRenderer`（WebGL 渲染）和 `hyper-transparent-dynamic`（`setVibrancy` 毛玻璃），两者都不是原因。区分方法：如果是渲染/重绘问题，**输入应该仍然有效、重载能恢复**；本例是输入完全失效，说明是 JS 运行时异常打断了状态更新，方向应该查插件 middleware。

### 将文件夹拖进窗口来获取其路径

Hyper 目前无法支持将文件夹拖进窗口来获取其路径，替代解决方案是：在 Finder 中选中文件夹，按下快捷键`command⌘ + option⌥ + C`，即可将该文件夹的路径复制到剪贴板中。在 Hyper 中 `command⌘ + V` 粘贴获取到的路径，回车即可。

### 中文乱码

如果终端里中文显示乱码，在 `~/.zshrc` 末尾加上：

```bash
export LANG=zh_CN.UTF-8
export LC_ALL=zh_CN.UTF-8
```

> 两个变量要和终端编码（UTF-8）一致。原文写的是 `en_US.UTF-8`，也能解决乱码，但会把系统提示语言一并变成英文；中文环境直接用 `zh_CN.UTF-8` 即可。
