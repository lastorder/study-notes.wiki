### 分支新建与切换
```
git branch dev  #创建分支dev
git checkout dev #切换到分支dev
git checkout -b dev #创建并切换到dev，相当于上面的两条命令
```

### 分支查看
```
git branch  #显示本地分支，当前分支前面会有一个*
git branch -a  #显示所有分支（包括远程分支）
git branch -vv  #查询跟踪分支
```

### 获取远程指定分支
```
git checkout --track origin/远程分支名
git checkout -t origin/远程分支名
```


### 合并dev分支到master
```
git checkout master    #先切换到master分支
git merge dev          #把dev分支合并到master分支
git branch -d dev      #删除已合并的分支
```


### 暂存分支修改
```
git stash     #暂存（仅暂存被Git管理的文件）
git checkout master  #切换到其它分支
git checkout dev   #切回有stash的分支
git stash list    #查询stash
git stash pop  #还原最上一个stash
```


### 远程仓库
```
git remote -v  #查看远程仓库
git remote show origin #查看远程仓库origin的详细信息
git remote add dy http://github.com/... #添加名称为dy的远程仓库
```

### 跟踪分支
```
git branch -t branch-name origin/branch-name    #创建远程跟踪分支，但不切换分支
git checkout -b branch-name origin/branch-name  #创建并切换远程跟踪分支，等于上面的命令，加上git checkout branch-name
git branch --set-upstream-to=origin/branch-name [branch-name]  #设置跟踪分支，默认为当前分支设置
git branch -u origin/branch-name [branch-name]  #与上面的命令相同
git branch --unset-upstream [branch-name]   #取消跟踪分支，默认取消当前分支
```


### 删除远程分支
```
git push origin --delete 
git push origin :    #效果同上
git remote prune origin --dry-run   #检查失效的远程分支
```


