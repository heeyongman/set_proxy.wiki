
**本页面将详细演示如何在一台全新的Windows10电脑上架设起Chrome+GetProxy的上网渠道。**

本文包含以下部分：

1. [下载和安装Chrome浏览器](https://github.com/heeyongman/set_proxy/wiki/使用Chrome浏览器详细配置#下载和安装chrome浏览器)
2. [获取和运行GetProxy](https://github.com/heeyongman/set_proxy/wiki/使用Chrome浏览器详细配置#获取和运行getproxy)
3. [设置代理](https://github.com/heeyongman/set_proxy/wiki/使用Chrome浏览器详细配置#设置代理)

---

# 下载和安装Chrome浏览器
## 下载
* Chrome官网下载地址：[https://www.google.cn/intl/zh-CN/chrome/browser/desktop/index.html](https://www.google.cn/intl/zh-CN/chrome/browser/desktop/index.html)

* 虽然是CN网站，但是挂了"google"这个敏感词，所以会经常抽风。那么下面就多提供几个下载地址。

  * chrome离线包：[https://api.shuax.com/tools/getchrome](https://api.shuax.com/tools/getchrome)
  * 蓝点网：[https://dl.lancdn.com/landian/software/chrome/m/index/Win64.html](https://dl.lancdn.com/landian/software/chrome/m/index/Win64.html)
* 上面几个网站搜索或者点击chrome浏览器下载，建议用“Stable（稳定版）”

## 安装
* 略

---

# 获取和运行GetProxy
* 打开[https://github.com/heeyongman/set_proxy](https://github.com/heeyongman/set_proxy) 点击Download ZIP下载本工具

 ![下载](https://github.com/heeyongman/-/blob/master/set_proxy_source/2.png)

* 下载完毕后解压缩文件夹，运行文件夹中`start.vbs`或`start`文件

 ![运行](https://github.com/heeyongman/-/blob/master/set_proxy_source/3.png)

---

# 设置代理
## 方案一：简单方法
* 启动GetProxy后，右下角会出现托盘图标。右键单击托盘图标，点击“全局PAC智能代理”即可。 使用方案一到这里就结束了，不用往下看了。。

 ![设置全局代理](https://github.com/heeyongman/-/blob/master/set_proxy_source/1.png)
## 方案二：安装和使用代理切换插件
* 打开set_proxy/SwitchyOmega文件夹；打开浏览器的扩展程序页面(浏览器地址栏输入：) chrome://extensions ，打开开发者模式，之后重启浏览器。
 ![开发者模式](https://github.com/heeyongman/-/blob/master/set_proxy_source/7.png)
* 把SwitchyOmega.crx文件拖放到刚才的浏览器扩展程序页面安装。如图 ：

 ![安装扩展程序](https://github.com/heeyongman/-/blob/master/set_proxy_source/4.png)

* 点击继续

 ![继续](https://github.com/heeyongman/-/blob/master/set_proxy_source/6.png)
* 添加扩展程序

 ![添加扩展程序](https://github.com/heeyongman/-/blob/master/set_proxy_source/8.png)
* 跳过教程

 ![跳过](https://github.com/heeyongman/-/blob/master/set_proxy_source/9.png)
* 导入bak文件

 ![添加代理模式](https://github.com/heeyongman/-/blob/master/set_proxy_source/10.png)
* 点击从备份文件中恢复后，找到GetProxy/SwitchyOmega/OmegaOptions.bak文件，点击打开 

 ![添加代理模式](https://github.com/heeyongman/-/blob/master/set_proxy_source/11.png)
* 应用选项

 ![保存](https://github.com/heeyongman/-/blob/master/set_proxy_source/13.png)
* 点击SwitchyOmega，切换成“GetProxy自动切换”

 ![切换](https://github.com/heeyongman/-/blob/master/set_proxy_source/14.png)

 ![切换代理模式](https://github.com/heeyongman/-/blob/master/set_proxy_source/15.png)
* 到此，浏览器端设置代理也就完成了，还需最后一步，把GetProxy切换为“取消全局代理”，就可以畅游网络了。

 ![取消全局代理](https://github.com/heeyongman/-/blob/master/set_proxy_source/16.png)
* 最后感谢XX-NET,Brook,doub.io项目的支持，偷了部分代码（逃ε=ε=ε=┏(゜ロ゜;)┛）。
