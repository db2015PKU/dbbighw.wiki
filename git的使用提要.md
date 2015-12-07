# git的使用提要
- **git clone https://github.com/db2015PKU/dbbighw.git**  
完成把项目复制到本地。
- **git pull origin master:master**  
把远程（origin作为host的代号，clone时默认创建）的master分支拉到本地作为本地的master分支。
- **git checkout -b branchname**  
创建并转到以branchname（不用加引号）为分支名称的分支。建议每次实现新功能时先本地创建新分支B，然后在完成功能开发后，先再pull一次master分支，然后再将分支B merge到本地master分支上，再push master分支。这样可以尽可能避免因为本地master分支过时造成的push失败。
- **git add .**  
从当前目录（.）开始递归添加所有修改（**注意用好.gitignore文件将不必要追踪的文件（如编译生成的文件、IDE创建的文件）过滤掉，可以网上搜一份做参考**）。
- **git commit -m 'info'**  
提交变更
- **git checkout master**  
转到master分支。
- **git merge branchname**  
将branchname分支合并到当期所处分支上。（当期所处分支可以通过git branch命令查看（带星号高亮的就是））
- **git reset --hard**  
将当期分支代码强制恢复到上一次commit或pull的状态。需要回退到指定版本可以自行百度一下。
- **git push origin master:master**  
将本地master分支push到远程master分支上。
- **冲突处理**  
如果是push的时候失败（一般就是过期问题，即继你上次pull后已有别人做了push），先把远程的master分支拉到本地一个非master分支，如  
git pull origin master:orimaster  
然后再将orimaster合并回本地的master分支即可。（明显这样比较麻烦。。所以还是建议大家每次开发先创建分支，合并前先pull再push，这几秒应该也没其他人会push导致你过期）  
以上这种方式只能应对没有本质冲突（即别人的提交的修改没有和你在同一文件的同一行存在不同），如果存在，merge的时候会告诉你conflict，此时，直接修改报错所示的那个文件，将它改成你觉得是对的状态，然后重新add和commmit，再push即可。

