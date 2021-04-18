### 一、集中式版本控制工具SVN与分布式版本控制工具GIT
+ 集中式：注重文件版本的差异，保存更新信息  
  分布式：保存每个版本
+ SVN是集中化的版本控制系统，大家协同工作但是用的是同一个服务器，一旦出了问题所有人都不能提交更新。历史记录存放位置单一，出现问题可能面临版本丢失的问题
+ Git是分布式存储管理 客户端存的是原始代码的完整镜像，存储到本地，也就是说每一个客户端的代码仓库都是一样的，任何部分代码出现问题，可以使用其他客户端代码进行修复
+ 分布式 ：真正的从控制系统克隆。版本库丢了，本地代码还是真实存在的  
集中式：只是一个快照。如果版本库丢了，本地的快照也都没用了
### 二、github
+ github只是一个网站，提供上传代码的功能
+ git是服务器，两者不同
+ 可以把github当作git服务器来用，因此可以向它上传代码
#### 1、在桌面下git
```
$ ssh-Keygen：生成密钥
$ ls
$ cd .ssh
$ ls
在id_rsa里
打开github SSH and GPG keys settings里认证

本地环境配置
git config --global user.name 'xxx'
git config --global user.email example@xx.com
```
#### 2、在工程目录下git进行命令控制
+ 初始化git仓库（这个仓库会存放git对我们项目代码进行备份的文件）：
`git init   //在项目目录里git bash`
+ 设置用户名：//全局设置之后每一次备份都会把当前备份者的信息存储起来
```
git config --global user.name 'xxx'
git config --global user.email example@xx.com

查看用户名和邮箱
git config user.name
git config user.email
```
3. 本地分支与远程分支建立关联
`git remote add origin xxx（github地址）`
4. 工作区是不包含.git目录的
5. 上传或拉取代码的形式：
+ https下：git clone或git push, git pull（第一次上传需要输入目标github账号的用户名密码）
+ ssh下：不用输入目标github账号的用户名密码
```
生成密钥命令：
ssh-Keygen -t rsa -C 邮箱

找密钥文件：
1、打开C盘下的用户目录
2、cmd后看具体的用户名：C:\Users\后的名字即是用户名
3、找到用户目录下的用户名目录，打开后找到.ssh文件夹里即是密钥文件

打开github
进入settings
进入SSH and GPG keys
New SSH key 
把id_rsa.pub里的内容写入Key框内

输入指令：git push ssh地址 远程仓库分支
即可上传代码

这样子github账号拥有者就不用把账号密码告诉上传代码的人了，直接通过ssh地址上传可以了
```
### 三、git指令
#### 1、查看远程仓库    git remote –v
#### 2、把远程仓库与本地仓库建立联系  git remote add <name>(服务端仓库名) <remote>(服务端仓库地址)
+ <name>(服务端仓库名)是自己起的在本地可以使用的服务端仓库地址的别名
+ 即在本地可以用<name>来代替<remote>(服务端仓库地址)
#### 3、远程仓库重命名   git remote rename  old  new (修改远程仓库在本地的命名）
#### 4、查看当前文件的状态 git status
#### 5、提交到暂存区   git add <pathspec>（提交的文件名  .代表当前目录下的所有文件，有修改过的就会add）
#### 6、提交到本地仓库  git commit -m "..."（…是备注信息）
+ 如果没有写-m的话就回车就会出现信息提示输入界面，按esc后输入:q!就可以强制退出
+ `git commit --all -m "..."` add和commit操作一起做，一次性直接放到本地版本库中
#### 7、提交内容到远程仓库  
```
git push <remote>（远程仓库名） <branch>（远程仓库分支）:<branch>（本地仓库分支）
（远程仓库没有相应分支就会自动创建）
远端拉到本地：git pull <remote>（远程仓库名） <branch>（远程仓库分支）:<branch>（本地仓库分支）
master分支一般不允许pull，有权限，只能拉自己的分支
```
#### 8、撤销工作区修改  git checkout -- `<file>`（-- 文件名，中间有空格）
#### 9、暂存区文件撤销(加入暂存区前的工作区还在，会重新回到这个状态，即执行git add之前的状态) git reset HEAD `<file>`(HEAD^1回到file上一次add之前的状态）
直接使用git reset回退的话git add之后，git add之前工作区的内容就被恢复了，会和git add之后的状态合并，想要清除工作区的话就要先git checkout --文件名（要先git checkout -- 文件名后再git reset，不然先git reset，则git add之前和之后的工作区都合并在一起，这时候git checkout -- 文件名就一起清除了）
[参考：https://blog.csdn.net/tbluhongxuan/article/details/107302352](https://blog.csdn.net/tbluhongxuan/article/details/107302352)
[参考：https://blog.csdn.net/kikajack/article/details/79846098](https://blog.csdn.net/kikajack/article/details/79846098)
#### 10、版本回退
+ HEAD指针指向当前最新版本
+ 回退后，指定版本之后的版本并未被删除，仅仅是移动head指针而已
```
git reset --(soft | mixed | hard)  <HEAD~(num)>  | <commit ID>
git reset --hard HEAD~1（回退全部即回退一个版本，回到上一次commit状态，工作区不保留的，暂存区也无内容）
git reset --soft HEAD~1（回退部分到当前版本commit之前，add之后commit之前的状态，因此暂存区中是有内容的）
git reset --mixed HEAD~1（回退部分到当前版本add之前，当前版本回到add之前的工作区的状态，同时add之后的工作区也保存，因此会合并在一起）默认是--mixed

git reset --hard 版本号  //这样就可以前进和后退版本
```
#### 11、查看历史commit的日志  git log <fileName>（可不加文件名）
+ `git log --oneline`  每一条日志仅简单使用一行显示
+ 这仅仅只保存显示本次git命令会话窗口所作的修改，窗口关了就没有了
#### 12、查看历史操作记录  git reflog
+ --oneline
+ 即使命令窗口关闭了也可以通过该命令查看对本地仓库所做的每一次修改内容及其版本号
#### 13、比较工作区与暂存区 git diff
#### 14、比较工作区与本地版本库中最近一次commit的内容  git diff HEAD
#### 15、比较暂存区与本地版本库中最近一次commit的内容  git diff -- cached
#### 16、比较两个commit之间的差异  
```
git diff <commit-id> <commit-id>
git diff master../...demo01 比较master和demo01两个分支的不同
```
#### 17、查看分支 git branch（本地）
#### 18、创建新分支 git branch <name> （该新分支和当前所在分支具有相同的内容）
#### 19、切换分支 git checkout <name> 
#### 20、创建并切换分支 git checkout –b <name>（是在当前分支下创建分支，比如当前在demo01下，则git checkout -b demo02的这个demo02分支是在demo01的基础上创建的（demo02位置是隶属于demo01分支））
#### 21、删除本地分支 git branch –d <name>
+ 当前分支无法删除当前分支
#### 22、删除远程分支 git push -d <origin> <branch>
#### 23、无冲突合并 git merge <branch>（把<branch>分支合并到当前分支） Icode操作
#### 24、有冲突合并 git merge <branch> （选择更改信息）
解决冲突后 git add <pathspec>     git commit -m "...” 
#### 25、克隆仓库拉到本地  git clone <repository>（地址）
（放到堆栈中而不是缓存区）
+ 多次执行会覆盖本地内容，而 git pull 会进行合并
#### 26、添加改动到stash   git stash save -a "message"
#### 27、查看stash列表  git stash list 
#### 28、恢复改动 git stash pop <stash@{id}>
#### 29、删除暂存 git stash drop <stash@{id}>
#### 30、删除全部暂存 git stash clear 
### 四、博客hexo
#### 1、hexo官网初始化指令（在桌面git）
#### 2、hexo文档部分找git的部署
#### 3、部署部分：改yml文件后还得改yml文件的17行的位置
#### 4、上传：
```
hexo g
hexo d
```
#### 5、刷新github该仓库
#### 6、更改该仓库settings里的 GitHub Pages 的Source位置为master branch（相应分支）后save，此时该位置会刷新为你的博客地址，复制地址即可访问
#### 7、写博客：
+ 指令 hexo new post 博客名
+ 根据地址找到位置撰写博客（md语法）
#### 8、再执行 hexo g 和 hexo d 刷新博客地址即可更新
### 五、多人协同开发注意事项
+ pull过程发生冲突同样是需要手动解决
+ 如果push的时候，修改前的版本（即上一次pull的版本）和服务器现在的版本不一致的话（看reflog就可以发现版本是否一致），会报错，此时应该先pull下来，解决后再push
+ 上一条的情况下报错后pull自动合并的情况下出现信息填写界面，输入完成后按esc，后输入:wq（w是保存的意思，q是退出的意思）最后回车就成功pull下来了（此时的版本是基于你修改的最新版本以及服务器的最新版本，就好像你直接在服务器最新版本下修改了，因此可以直接push）
### 六、push和pull的简写
1. 
```
//给地址起别名为origin
git remote add origin git@.....
//把当前分支推送到远程master分支上
git push origin master
//把远程origin仓库的master分支拉到当前分支
git pull origin master
```
2. 
```
git push origin -u master  //在下一次push时只需要写上'git push'就能上传代码
//写上-u git会把当前分支与远程指定的分支进行关联

git pull没有这种写法（即只能通过push来建立联系）

只要写了git push origin -u master，则接下来就可以直接写 git push 或者 git pull 了
```