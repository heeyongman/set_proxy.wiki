Welcome to the set_proxy wiki!
# 使用Chrome浏览器详细配置页面

本页面将详细演示如何在一台全新的Windows10电脑上架设起Chrome+GetProxy的上网渠道。

本文包含以下部分：

1. 下载和安装Chrome浏览器
2. 获取和运行GetProxy
3. 设置代理

---

# 下载和安装Chrome浏览器
## 下载
* Chrome官网下载地址：https://www.google.cn/intl/zh-CN/chrome/browser/desktop/index.html

* 虽然是CN网站，但是挂了"google"这个敏感词，所以会经常抽风。那么下面就多提供几个下载地址。

  * 浏览迷网站：http://liulanmi.com/
  * 新浪软件中心：http://tech.sina.com.cn/down/
  * 卡饭chrome区：http://bbs.kafan.cn/forum-214-1.html
  * chrome离线包：https://api.shuax.com/tools/getchrome
* 上面几个网站搜索或者点击chrome浏览器下载，建议用“Stable（稳定版）”

## 安装
略
# 获取和运行GetProxy
* 打开https://github.com/heeyongman/set_proxy

* 下载完毕后解压缩文件夹，运行文件夹中`start.vbs`或`start`文件

---

# 设置代理
## 方案一：简单方法
* 启动GetProxy后，右下角会出现托盘图标。右键单击托盘图标，点击“全局PAC智能代理”即可。 

## 方案二：安装和使用代理切换插件
* 打开GetProxy/SwitchyOmega文件夹；打开浏览器的扩展程序页面 chrome://extensions 。把SwitchyOmega.crx文件拖放到浏览器扩展程序页面安装。如图 

* 添加扩展程序

* 跳过教程

* 导入bak文件

* 点击从备份文件中恢复后，找到GetProxy/SwitchyOmega/OmegaOptions.bak文件，点击打开 

* 点击情景模式中的 GetProxy自动切换 ,跳过教程

* 下拉点击“立即更新情景模式” 

* 点击SwitchyOmega，切换成“GetProxy自动切换”

* 到此，浏览器端设置代理也就完成了，还需最后一步，把GetProxy切换为“取消全局代理”，就可以畅游网络了。

* 最后感谢XX-NET,Brook,doub项目的支持，偷了部分代码（逃ε=ε=ε=┏(゜ロ゜;)┛）。
