### 本章教程所使用的临时演示服务器规格为
- 阿里云 4 vCPU 8 GiB ecs.sn1ne.xlarge   100Mbps (峰值)
- 系统 CentOS 8.1（Python3.6）
- 可承接理论至多900位用户(未经过压力测试)

------------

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
	
#### 3.安装 Git
    yum install git

#### 4.同步MCSManager项目并运行测试
    #同步 MCSManager 项目(为保证国内下载速度，本链接为码云Gitee托管，源代码未经任何改动并同步更新)
    git clone https://gitee.com/squirrelmedia/MCSManager.git
    
    #进入 MCSManager 目录
    cd MCSManager/
    
    #安装依赖库
    npm install
    
    # 启动面板
    npm start
    

