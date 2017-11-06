### 显示标签
	git tag

### 新建标签
```
git tag v1.0 [sha_id]   #创建名称为v1.0的标签，默认sha_id为当前节点
git tag -a v1.1 -m "version 1.1"   #创建含附注类型的标签
git tag -s v1.5 -m 'my signed 1.5 tag'  #创建GPG签名的标签
```

### 查询和验证标签
```
git show v1.1  #查询1.1标签的内容
git tag -v v1.1  #验证签名的标签
```


### 删除标签
```
git tag -d v1.1
git tag -d `git tag`  #删除本地所有标签
git push origin -d tag v1.1  #删除远程分支的tag
```

### 推送标签
> 默认push不会推送tags，但是pull会获取远程的标签
```
git push origin v1.5     #推送名称为v1.5的标签
git push origin --tags   #推送所有标签
```


### 获取指定标签的代码
	git checkout v1.5