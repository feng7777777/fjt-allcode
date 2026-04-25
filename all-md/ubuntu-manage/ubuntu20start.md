# ubuntu安装后最重要的20件事

1.**更新系统和补丁**
打开 software&updates
修改成最快镜像

`sudo apt update && sudo apt upgrade -y`

更新全部系统和补丁-->重启

2.更新显卡驱动
software&updates中additional Drivers中更新

3.安装preload

让应用程序加载打开更快，缩短应用启动时间
`sudo apt install preload`

4.win+数字可快速启动左侧软件

5.备份

6.通过优化DNS提升网络速度
减少打开网页缓冲速度
修改ipv4为google的DNS

7.优化firefox性能
网址搜索about:config
浏览器硬件加速layers.acceleration.force-enable 改为true
网页渲染gfx.webrender.all 改为true
