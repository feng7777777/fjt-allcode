# 美化ubuntu

1.安装Gnome桌面配置软件以及firacode字体

`sudo apt install gnome-shell-extension-prefs gnome-tweaks plank fonts-firacode`

出现版本依赖不匹配问题，需要接着安装aptitude

`sudo apt install aptitude`

`y`

再执行上面的并把apt换成aptitude执行

`sudo aptitude install gnome-shell-extension-prefs gnome-tweaks plank fonts-firacode`

依次执行`n`；`y`；`y`

完成安装；

查看应用图标多出优化（Tweaks）,扩展(Extensions)和Plank三个应用

2.Plank美化下面状态条

先打开终端，再打开Plank-->出现下方悬浮

输入`plank --preferences`配置plank

配置下方菜单的属性，包括隐藏时间，位置放置，小组件等（自行探索）

3.打开优化(Tweaks)图标光标设置

- startup application中设置Plank启动项
- 打开本机设置ubuntu deskop 打开auto-hide the Dock--->隐藏系统左边的悬浮框

  4.在下面三个的文件夹内部右键终端打开并输入./install.sh安装图标包，光标包
  ![alt text](image-2.png)

  5.命令行设置--preferences

# 安装shell 和legacy applications

1.打开终端，复制并运行以下命令。这一步会安装 gnome-tweaks（优化）、git（下载工具）、Extension Manager（扩展管理器）以及 Ubuntu 默认的 Shell 主题（作为备用）。

```
sudo apt update

sudo apt install -y gnome-tweaks git gnome-shell-extension-manager gnome-shell-extensions yaru-theme-gnome-shell
```

2.安装 ocs-url (处理一键安装链接的工具)
注意：ocs-url 不在 Ubuntu 默认软件源中，需要手动下载并安装。
wget https://gitlab.opencode.xyz/bscnt/ocs-url/uploads/6f655f6c54836b3c25d4e80eb464a6c4/ocs-url_0.1.2-0ubuntu1_amd64.deb -O /tmp/ocs-url.deb
或者https://www.opendesktop.org/p/1136805/ 手动下载

安装
sudo dpkg -i /tmp/ocs-url.deb

# 图标主题

1. 安装 Reversal-icon-theme (图标主题)
   这个主题是用来改变你的应用图标和文件夹图标的。

下载主题：
打开终端，输入以下命令：

`git clone https://github.com/yeyushengfan258/Reversal-icon-theme.git`

进入目录：

`cd Reversal-icon-theme`

执行安装脚本：
运行以下命令进行安装。默认情况下，它会将图标安装到 /usr/share/icons 目录：

`./install.sh`

# shell主题

安装 Orchis-theme (GTK/GNOME Shell 主题)
这个主题是用来改变窗口外观、按钮样式和系统顶栏样式的。
下载主题：
打开终端，输入以下命令：

`git clone https://github.com/vinceliuice/Orchis-theme
cd Orchis-theme`

`./install.sh`

注意：因为通常安装到系统目录，脚本运行时可能会提示输入密码。

# 鼠标主题

`git clone https://github.com/vinceliuice/Layan-cursors
cd Layan-cursors`

`./install.sh`

# 扩展插件GNOME Shell Extensions

扩展下载网站
https://extensions.gnome.org/

shell
模糊玻璃效果
https://extensions.gnome.org/extension/3193/blur-my-shell/

caffeine
防止屏幕保护程序启动，用于屏幕常亮
https://extensions.gnome.org/extension/517/caffeine/

Clipboard Indicator
剪贴板复制粘贴功能，历史记录功能
https://extensions.gnome.org/extension/779/clipboard-indicator/

RebootToUEFI
快捷重启到UFFI
https://extensions.gnome.org/extension/5105/reboottouefi/

Vitals
性能监控组件
https://extensions.gnome.org/extension/1460/vitals/

## **本参考来自https://blog.xn--rpv331d.com/%E6%9C%9B%E8%88%92/blog/55**
