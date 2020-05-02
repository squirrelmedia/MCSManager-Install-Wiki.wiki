### 本章教程所使用的临时演示服务器规格为
- 阿里云 4 vCPU 8 GiB ecs.sn1ne.xlarge   100Mbps (峰值)
- 系统 CentOS 8.1（Python3.6.8）
- 可承接理论至多900位用户(未经过压力测试)

### 本章教程操作略显繁琐，因为MCSManager的文件管理功能并不是很好用，所以利用宝塔面板的功能，文件较好管理，适合Linux基础略差但追求管理可视化的用户，可以实现重启机器后MCSManager面板自动运行。并且利用宝塔面板的功能也可以更便捷的搭建网站。
------------

## ※在服务器控制面板将安全组设置为所有端口全部打开

## SSH连接至服务器

## 开始安装环境

#### 1.安装宝塔面板

输入命令：

    yum install -y wget && wget -O install.sh http://download.bt.cn/install/install_6.0.sh && sh install.sh

##### # 显示类似如下信息则表明安装成功
    ==================================================================
    Congratulations! Installed successfully!
    ==================================================================
    Bt-Panel: http://您的服务器IP:8888/
    username: dgaqtjra
    password: a16884b8
    Warning:
    If you cannot access the panel, 
    release the following port (8888|888|80|443|20|21) in the security group
    ==================================================================
    Time consumed: 1 Minute!
    
##### # 安装好后输入`bt`选择对应选项，修改成自己的账号密码，以便记忆。

#### 2.安装LNMP环境

- 打开宝塔面板管理链接
- 输入账号密码
- 进入宝塔面板后会自动弹出LNMP套件安装面板
- 选择如下配置：
	- Nginx 1.17
	- MySQL 5.7
	- Pure-Ftpd 1.0.49
	- PHP 7.4
	- phpMyAdmin 4.7
- 为保证环境稳定，请务必选择“**编译安装**”，安装时间会比较长（30分钟到2小时）视配置而定

##### # 有其他环境需求的，也可以在 “软件管理” 页面中自动选择，推荐安装LNMP

#### 3.下载并配置Node 12.16.2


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
    #即为安装成功
	
#### 4.安装 Git及Java
    #安装Git 2.18.2
	yum install git
	
	#安装Java 1.8.0
	yum install java

#### 5.安装 PM2管理器

- 打开宝塔管理面板
- 进入“**软件商店**”
- 搜索应用“**PM2管理器**”并安装

## 开始安装 MCSManager 管理面板

#### 1.同步MCSManager项目并运行测试
    
	#进入安装目录
    cd /www/wwwroot
    #此目录为宝塔面板默认网站目录，选择此目录考虑到方便管理及映射，也更好记忆
    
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
	
#### 2.按Ctrl+C 结束控制面板进程

#### 3.配置Node项目并映射
- 进入宝塔面板
- 点击“**软件商店**”-->**已安装**-->**PM2管理器**-->**设置**
- 在 "**项目所在根目录**" 中粘贴MCSManager安装目录`/www/wwwroot/MCSManager/`
- 在 "**项目启动名称**" 中输入`app.js`
- "**项目名称**" 输入自己起的名称
- 类似如下显示便是配置正确并成功启动MCSManager面板

| 名称 | 模式 | 端口 | 状态 | 重启 | 时间 | CPU | 内存 | 目录 | 操作                    |
| ---- | ---- | ----- | ---- | ---- | ---- | --- | ------ | ---- | ------------------------- |
| MSCM | fork | 23333 |      | 0    | 1s   | 0   | 60.1mb | 打开 | 停止、重启、映射、删除 |

- 点击映射--> 输入打算绑定面板的域名-->提交（如不需要域名访问则可以跳过以下步骤，打开 服务器IP:23333 即可访问管理面板）
#### # 去域名管理面板，将绑定的域名解析到服务器IP地址

#### 4.编写配置文件完成映射

- 进入宝塔面板
- 点击“**网站**”-->点击映射好的域名-->反向代理-->配置文件
- 添加如下两行代码


    	proxy_set_header Upgrade $http_upgrade;
    	proxy_set_header Connection "upgrade";
    
#### #添加好后配置文件应为如下显示
    
    #PROXY-START/
    location  ~* \.(php|jsp|cgi|asp|aspx)$
    {
        proxy_pass http://127.0.0.1:23333;
        proxy_set_header Host 127.0.0.1;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header REMOTE-HOST $remote_addr;
    }
    location /
    {
        proxy_pass http://127.0.0.1:23333;
        proxy_set_header Host 127.0.0.1;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header REMOTE-HOST $remote_addr;
        proxy_set_header Upgrade $http_upgrade;    //两行代码添加到这里
    	proxy_set_header Connection "upgrade";     //两行代码添加到这里
        
        add_header X-Cache $upstream_cache_status;
        
        #Set Nginx Cache
        
        	add_header Cache-Control no-cache;
        expires 12h;
    }
    
    #PROXY-END/


##### #点击保存即可完成配置

#### 5.打开对应端口

- 进入“**宝塔面板**”-->**安全**-->**防火墙**模块
- 选择“**放行端口**”
- 在“**端口**”处填写`1:65535`（如没有其他特殊安全要求，建议放开全部65535个端口）
- 在“**备注/说明**”处填写`全部放行`
- 点击“**放行**”按钮即可

#### # 此时打开域名便可直接访问MCSManager管理面板
`默认用户名为：#master`

`默认密码为：123456`

##### 登录后请立即更改用户名及密码，防止风险的发生

------------

## #此教程至此结束
