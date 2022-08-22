## 下载

在 [Releases](https://github.com/YahuiAn/beyond/releases) 页面根据自己的操作系统下载合适的软件版本

| 操作系统         | 软件版本                             |
| ---------------- | ------------------------------------ |
| windows 64位 x64 | beyond-${latest}-windows-amd64.zip   |
| Mac OS 64位 x64  | beyond-${latest}-darwin-amd64.tar.gz |
| Mac OS M1        | beyond-${latest}-darwin-arm64.tar.gz |
| linux 64位 x64   | beyond-${latest}-linux-amd64.tar.gz  |

其中 ${latest} 代表版本号，比如：v0.1.0

windows 电脑可以在“设置-系统-关于”页面查看系统类型

![image](https://user-images.githubusercontent.com/39142491/184158481-7a5b08eb-4792-4221-a4e4-e484235c984f.png)

如上图所示，我的电脑需要选择 beyond-${latest}-windows-amd64.zip 版本

## 运行

强烈建议先[下载 Chrome 浏览器](https://www.google.cn/chrome/?standalone=1)，以获取最佳的使用体验。

### 已安装 Chrome 浏览器

以 windows 电脑为例，下载成功并解压后，直接双击 ``beyond.exe``，在弹出的蓝色框中选择“更多信息”后，点击**任要运行**

<img src="https://user-images.githubusercontent.com/39142491/184160309-5a1e182b-8525-4782-b27b-57ea77bd5688.png" height="50%" width="50%">

成功运行后如下图所示

![image](https://user-images.githubusercontent.com/39142491/185798854-55282096-30ee-4370-ad7c-047b95b4435f.png)

### 未安装 Chrome 浏览器

**友情提示：该方法可能不适用于普通用户**

先修改 ``config.yaml`` 配置文件，将 ``auto_open_browser`` 修改为 ``false``

![image](https://user-images.githubusercontent.com/39142491/185798997-debc93a2-9216-459d-8209-8aa75b859469.png)

然后双击 ``beyond.exe``，此时软件会以后台的形式运行，可以在任务管理器中看到其进程（如果要关闭软件，直接结束进程即可）

![image](https://user-images.githubusercontent.com/39142491/185799491-f7198b4b-19f1-431b-863d-1ac7f8e8fbb2.png)

在任意浏览器打开 "http://localhost:2022/" 标签页，即代表软件运行正常

![image](https://user-images.githubusercontent.com/39142491/185799547-29b9e530-e832-43e6-8ee4-571e42cd8142.png)

如果操作出问题了，可以[寻求帮助](https://github.com/YahuiAn/beyond/discussions)~
