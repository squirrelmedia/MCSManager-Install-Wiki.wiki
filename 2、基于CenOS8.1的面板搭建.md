### 本章教程所使用的临时演示服务器规格为
- 阿里云 4 vCPU 8 GiB ecs.sn1ne.xlarge   100Mbps (峰值)
- 系统 CentOS 8.1（Python3.6.8）
- 可承接理论至多900位用户(未经过压力测试)

### 本章教程操作最简单，同样也是MCSManager项目的Wiki中默认的安装方案，但文件管理较为困难
------------

## ※在服务器控制面板将安全组设置为所有端口全部打开
## SSH连接至服务器
## 开始安装
#### 1.升级当前系统及软件
输入命令：

    yum update -y
	
#### 2.下载并配置Node 12.16.2

    #下载 Node 12.16.2
    wget https://npm.taobao.org/mirrors/node/v12.16.2/node-v12.16.2-linux-x64.tar.gz
    
    #解压 Node 安装包
    tar -zxvf node-v12.16.2-linux-x64.tar.gz
    
    #将 node 及 npm 软连接到 /usr/bin/node 和 /usr/bin/npm
    ln -s ~/node-v12.16.2-linux-x64/bin/node /usr/bin/node
    ln -s ~/node-v12.16.2-linux-x64/bin/npm /usr/bin/npm
    
    #检查 Node 版本
    node -v
    
    #显示
    [root@user ~]# node -v
    v12.16.2
    #即为安装成功`
	
#### 3.安装 Git及Java
    #安装Git 2.18.2
	yum install git
	
	#安装Java 1.8.0
	yum install java

#### 4.同步MCSManager项目并运行测试
    #同步 MCSManager 项目(为保证国内下载速度，本链接为码云Gitee托管，源代码未经任何改动并同步更新)
    git clone https://gitee.com/squirrelmedia/MCSManager.git
    
    #进入 MCSManager 目录
    cd MCSManager/
    
    #安装依赖库
    npm install
    
    # 启动面板
    npm start
    
##### #显示如下信息则表明启动成功
    
	[root@user MCSManager]# npm start
    
    > minecraft_server_manager@8.6.7 start /root/MCSManager
    > node app.js
    
    -----------------------------------------------------------------------------
    ______  _______________________  ___                                         
    ___   |/  /_  ____/_  ___/__   |/  /_____ _____________ _______ _____________
    __  /|_/ /_  /    _____ \__  /|_/ /_  __ `/_  __ \  __ `/_  __ `/  _ \_  ___/
    _  /  / / / /___  ____/ /_  /  / / / /_/ /_  / / / /_/ /_  /_/ //  __/  /    
    /_/  /_/  \____/  /____/ /_/  /_/  \__,_/ /_/ /_/\__,_/ _\__, / \___//_/     
                                                            /____/             
     + Version 8.6
     + Copyright 2020 Suwings All rights reserved.
    ----------------------------------------------------------------------------
    
    [ 2020-4-20 2:14:57 ] [ Online_Fs ] 初始化 Online_Fs 路由与中间件 
    [ 2020-4-20 2:14:57 ] [ Module ] 正在初始化用户管理模块
    [ 2020-4-20 2:14:57 ] [ INFO ] ======================================================== 
    [ 2020-4-20 2:14:57 ] [ INFO ] 收到命令用户机制初始化 | 创建账号: #master 密码 123456 
    [ 2020-4-20 2:14:57 ] [ INFO ] ======================================================== 
    [ 2020-4-20 2:14:57 ] [ INFO ] 请注意！凡是以 # 符号开头的用户名,均视为管理员账号 
    [ 2020-4-20 2:14:57 ] [ Module ] 正在初始化服务端管理模块
    [ 2020-4-20 2:14:57 ] [ Module ] 正在初始化计划任务模块
    [ 2020-4-20 2:14:57 ] [ HTTP ] HTTP 模块监听: [ http://127.0.0.1:23333 ]
    [ 2020-4-20 2:14:57 ] [ INFO ] 配置文件: property.js 文件
    [ 2020-4-20 2:14:57 ] [ INFO ] 文档参阅: https://github.com/suwings/mcsmanager
    [ 2020-4-20 2:14:57 ] [ INFO ] 控制面板已经启动
	
#### # 测试成功即可按Ctrl+C 结束控制面板进程

#### 5.安装Screen让进程在后台运行


- 输入代码安装Screen

	
        yum install -y screen

- 创建一个window让面板进程在后台运行，不受ssh连接影响

		#进入MSCManager目录
    	cd /MSCManager
    	
    	#创建一个名为mscm的window
    	screen -s mscm
    	
    	#运行MSCManager管理面板
    	npm start

#### # 运行成功后，依次按键盘 `Ctrl+A` `D` 将窗口丢到后台执行，并会回到还没进 screen 时的状态，此时在 screen session 里，每个 window 内运行的 process (无论是前台/后台)都在继续执行，即使断开SSH连接也不影响。


#### 6.访问 服务器IP:23333 即可访问管理面板
`默认用户名为：#master`

`默认密码为：123456`
##### 登录后请立即更改用户名及密码，防止风险的发生


------------

## #此教程至此结束
