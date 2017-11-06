
### 查看操作记录
	git reflog [-15]  


### 查询提交记录
```
git log --pretty=oneline		#按一行显示
git log --graph                 #查看分支合并图。

git log --pretty=oneline <branch 1>..<branch 2>  #显示分支2比与分支1公共节点多的commit
git log --pretty=oneline ..<branch 2>            #显示分支2比当前分支的公共节点多的commit
git log --pretty=oneline <branch 1>..            #显示当前分支比与分支1的公共节点多的commit
git log --pretty=oneline <branch 1>...<branch 2>  --left-right   #三个点，'<'表示分支1的提交，'>'表示分支2的

```

### 查询文件修改记录
```
git diff                     #工作区 VS 暂存区，查询工作目录的文件修改状态（不包括已经add的记录）
git diff --cached            #暂存区 VS HEAD
git diff <commit> [commit2]           #工作区[或者commit2] VS commit
git diff  [--cached]  <commitid> [filename]   #查询暂存区[或者工作区]与指定commit[指定文件]的修改记录

git diff <branch>         #工作区  VS 指定分支
git diff <branch old>  <branch new>     #新分支  VS 老分支
git diff <branch old>..<branch new>    #两个点，新分支  VS 老分支，与上一条命令相同
git diff <branch old>...<branch new>   #三个点，新分支  VS 两个分支的公共节点
```
> --stat 参数，显示概要统计