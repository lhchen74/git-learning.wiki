## git command

`git remote add origin git@github.com:lhchen74/git-learning.git` 添加远程仓库名字叫 origin, 实际指向的地址是git@github.com:lhchen74/git-learning.git  

`git push origin master` 提交到远程仓库 origin 的 master 分支

### reset

git reset [option] 版本号

- git reset --mixed 688b4a 对归档区和缓存区回滚，工作区的改动还在，是 reset 的默认 option
- git reset --hard 688b4a 对归档区和缓存区以及工作区回滚
- git reset --soft 688b4a 对归档区回滚缓存区和工作区还在

### revert

删除中间的某个版本提交，但保留其后续提交，并且会生成一个新的提交

git revert e6875c

`git reflog` 查看操作的记录，使用 git reset 之后想再撤回时可以使用 git reflog 查看之前的版本号

### merge

master branch: git merge dev 产生冲突

1. git reset --hard dbced3f 回退到 merge 之前的状态
2. git checkout dev 切换到 dev 分支
3. git merge master 合并解决冲突然后 add commit
4. git checkout mater 切换到 master 分支
5. git merge dev 在 master 合并 dev 分支

## Q&A

### 为什么需要缓存区(暂存区)和归档区

归档区是因为我们需要在本地需要一个版本控制，反而是远程仓库可有可无
缓存区是因为多次 git add 可以对应一次 git commit

### 为什么不需要为 git pull, git push 添加远程仓库名称

git pull, git push 默认操作的远程仓库是 origin
git pull, git push 相当于 git pull origin, git push origin

## Other

### 如何修改Git已提交的日志

情况一：最后一次提交且未push
执行以下命令：

git commit --amend
git会打开$EDITOR编辑器，它会加载这次提交的日志，这样我们就可以在上面编辑，编辑后保存即完成此次的修改。

情况二：最后一次提交且已push到服务器
执行以下命令：

git commit --amend
git push origin master --force
和情况一的做法一样。使用push推送到远程服务器是需要加上--force，让服务器更新历史记录。

需要注意的是：把修改后的日志强制push到Git服务器，如果别人本地的副本有修改，很有可能会导致他们同步不了，所以最好和他们核对下。

情况三：旧的提交且未推送
假设commit是倒数第3次提交，这个可以使用git log查看，

$ git log
commit b1b451d218cc23b6c769f373164f2b89cf54d0aa
Author: clcaza <clcaza@sina.cn>
Date:  Sat Mar 10 19:09:08 2018 +0800

  添加内容d

commit 04f0d1809d5d31cc6e930efcba47a5f3f7e93319
Author: clcaza <clcaza@sina.cn>
Date:  Sat Mar 10 19:08:24 2018 +0800

  添加内容c

commit 94fc8feb916442d56b558d5c370f18f057298921
Author: clcaza <clcaza@sina.cn>
Date:  Sat Mar 10 19:07:08 2018 +0800

  添加内容a

commit fd517efa9faf6a5ec71d0eac38fbcfa0cd689f40
Author: clcaza <clcaza@sina.cn>
Date:  Sat Mar 10 19:06:21 2018 +0800

  init
执行rebase

git rebase -i HEAD~3
它会打开一个编辑器，它会把最后前3次的提交显示出来，类似于：

pick 94fc8fe 添加内容a
pick 04f0d18 添加内容c
pick b1b451d 添加内容d
你会看到，它是按提交的顺序显示的，与git log显示的顺序相反。定位到你要编辑日志的那一行，把pick修改为edit，然后保存。

接着就是修改日志内容了

git commit --amend
完成编辑日志后，记得执行：

git rebase --continue
Rebase目的是打开提交的历史记录，让您选择要修改的内容。 Git会让你在一个新的分支修改内容。 git rebase --continue则是让你重新回到之前的分支。

情况四：旧的提交且已push到服务器
前面编辑日志的操作是和情况三是一样的：

git rebase -i HEAD~X
git commit --amend
git rebase --continue
X表示倒数第几次提交。

完成编辑日志后，执行push：

git push origin master --force

