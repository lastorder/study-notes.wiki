### 丢弃工作区的修改
让这个文件回到最近一次git commit或git add时的状态
```
git checkout -- readme.txt    命令中的--很重要，没--，就变成了“切换到另一个分支”的命令
git checkout .    #放弃工作区当前目录的修改
```

### 删除Git未管理的文件
```
git clean -n     是一次clean的演习, 告诉你哪些文件会被删除. 记住他不会真正的删除文件, 只是一个提醒.
git clean -f <path>     删除指定目录（默认为当前目录）下所没track过的文件. 不会删除gitignore文件里面指定的文件夹和文件
git clean -df      删除当前目录下没被track过的文件和文件夹.
git clean -xdf      删除包括gitignore文件里面指定的文件夹和文件.
```
> git reset --hard和git clean -f是一对好基友. 结合使用他们能让你的工作目录完全回退到最近一次commit的时候. 


### 添加文件
```
git add App.class
git add -f App.class  #添加gitignore忽略的文件

```
> git check-ignore -v App.class，查看该文件的过滤规则

### 删除git已经管理的文件
```
git rm test.txt
git checkout -- test.txt 未提交前，可以还原文件
git commit -m "remove test.txt"
```


### 本地分支版本回退
```
git reset HEAD readme.txt 把暂存区的修改撤销掉，重新放回工作区
git reset --hard HEAD^       #回退一次
git reset --hard HEAD^^       #回退二次
git reset --hard HEAD~100      #回退100次
git reset --hard 3628164     #commit id是3628164...

--soft – 缓存区和工作目录都不会被改变
--mixed – 默认选项。缓存区和你指定的提交同步，但工作目录不受影响。 （推荐用来修改本地黑历史）
--hard – 缓存区和工作目录都同步到你指定的提交
```


### 私有远程分支回退
```
git reset --hard (sha1id)    #先回退本地分支
git push -f
```

### 针对已经合并到公共分支的回退
**回退单个节点**
```
git revert (sha1 id)    #推荐加上-n 不自动提交
git revert HEAD         #撤销最近的一个提交.
```
**回退到某个节点**
```
git checkout (sha1 id) .    # 最后的.代表当前目录，
然后再反向提交一次
```

  
