# 保证 Forked 的仓库与主仓库更新

我们假设译者 fork 了本项目，则与主仓库保持同步的思路为：

git clone 省去

```
cd flutter.cn
git remote add cfug git@github.com:cfug/flutter.cn.git
git fetch cfug
git pull cfug master
git push
```
    
负责与全球文档同步的 maintainers，可以做如下设定：

```
cd flutter.cn
git remote add cfug git@github.com:cfug/flutter.cn.git
git remote add flutter git@github.com:flutter/website.git
git fetch cfug
git pull cfug master
git fetch flutter
git pull flutter master
# 处理冲突之后，git add, commit, push.
git push
```