一、集中式版本控制工具SVN与分布式版本控制工具GIT
集中式：注重文件版本的差异，保存更新信息
分布式：保存每个版本

SVN是集中化的版本控制系统，大家协同工作但是用的是同一个服务器，一旦出了问题所有人都不能提交更新。历史记录存放位置单一，出现问题可能面临版本丢失的问题

Git是分布式存储管理 客户端存的是原始代码的完整镜像，存储到本地，也就是说每一个客户端的代码仓库都是一样的，任何部分代码出现问题，可以使用其他客户端代码进行修复

分布式 ：真正的从控制系统克隆。版本库丢了，本地代码还是真实存在的
集中式：只是一个快照。如果版本库丢了，本地的快照也都没用了

二、github
1、在~目录下
$ ssh-Keygen：生成密钥
$ ls
$ cd .ssh
$ ls
在id_rsa里
打开github SSH and GPG keys settings里认证

本地环境配置
git config --global user.name 'xxx'
git config --global user.email example@xx.com

2、在工程目录下git进行命令控制
1、git init
2、本地分支与远程分支建立关联
git remote add origin xxx（github地址）