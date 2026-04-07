##### **git add**

将变更从工作目录更改到暂存区

git add .



##### **git clone**

克隆某个仓库

`git clone <repository-url>`



##### **git status**

1. 显示当前处于的branch
2. 显示staged但是没有committed的文件



##### **git log**

显示提交历史和信息



##### **git branch**

1. 列出分支

   `git branch`	Lists all local branches. The active branch is marked with an asterisk (*).
   `git branch -r`	Lists all remote-tracking branches (e.g., origin/main).
   `git branch -a`	Lists all local and remote branches.

2. 创建新的分支

   `git branch <new-branch-name>`

3. 重命名分支

   `git branch -m <old-name> <new-name>`

4. 删除分支

   `git branch -d <branch-name>`	Safely deletes the specified local branch. Git will refuse to delete it if it contains unmerged changes.
   `git branch -D <branch-name>`	Force deletes the specified local branch, even if it has unmerged changes. Use with caution, as this can lead to lost work.

   

##### **git checkout**

切换到某个分支

`git checkout <branch-name>`



##### **git switch**

切换到某个分支

`git switch <branch-name>`



##### **git diff**

显示代码的区别

`git diff`	显示staging area和working area代码的区别

`git diff <commit1> <commit2>`	显示两次提交之间的区别

`git diff <branch1> <branch2>`	显示两个分支的区别

回退

##### **git revert**

安全且保留git历史记录的回退，在已经push后使用



##### **git reset**

不安全，在commit没有push时使用

`git reset --soft <commit-id>`	**Uncommits** changes; leaves files **staged** ("Changes to be committed").

`git reset --mixed <commit-id>`	**Uncommits and unstages** changes; leaves files in your **working directory**. (This is the default if you omit a flag).

**`git reset --hard <commit-id>`** **Uncommits, unstages, AND deletes** changes from your working directory. **All subsequent work is lost.**



git reset --soft HEAD~1 会退到上一个版本



##### **git checkout**

回退到某次提交的节点进行检查

`git checkout <commit-id>`

`checkout -b`: 创建一个新分支 + 立刻切换过去

```
git checkout -b <分支名> <版本号>
```



##### **git fetch**

获取远程分支最新的内容，本地的远程main指针original/main会得到更新，但不会主动merge

`git fetch`，之后如果要将远程拉取的更新合并到本地使用`git merge origin/main`或`git rebase origin/main`



##### **git pull**

获取远程分支内容，并且和本地合并

`git pull <remote-name> <branch-name>`

使用rebase更新`git pull --rebase`



##### **git rebase**

用于分支的合并

在featrue分支上运行`git rebase main`进行分支合并

from:

```
A -- B -- M1 -- M2 (main, origin/main)
      \
       F1 -- F2 (feature)
```

to:

```
A -- B -- M1 -- M2 (main, origin/main)
                  \
                   F1' -- F2' (feature)
```

```
git checkout feature
git rebase main
```

**不要对已经推送到公共/共享分支上的提交进行 Rebase 操作。**



##### **git merge**

将别的分支上面的代码合并到当前分支

```
git checkout main   # 先切到 main
git merge dev       # 把 dev 合并进来
```

from：

```
A -- B -- M1 -- M2 (main, origin/main)
      \
       F1 -- F2 (feature)
```

to：

```
A -- B -- M1 -- M2 -------- M3 (main)
      \                  /
       F1 -- F2 --------
```



##### **git push**

`git push`

指定要push到的分支

`git push <remote-name> <branch-name>`

当你新创建了一个本地分支，并且希望它也能在远程仓库（例如 GitHub 或 GitLab）上存在时，就需要执行这个命令。

`git push -u origin <branch-name>`

**`-u`**核心选项这是 `--set-upstream` 的缩写。它的意思是：“请在远程仓库上创建一个同名的分支，并**建立关联**。”

Command	Purpose	When to Use
`git push --force`	Force Push (Dangerous!)	Overwrites the remote branch with your local branch, even if the histories diverge. Use this ONLY when you have rebased or rewritten history locally and are certain no one else has pulled the old commits.
`git push --force-with-lease`	Safer Force Push	Overwrites the remote branch only if the remote branch hasn't been updated by someone else since you last pulled. This is the preferred way to force push as it prevents accidentally overwriting a coworker's concurrent changes.
`git push origin --delete <branch>`	Delete Remote Branch	Deletes a branch on the remote repository.
`git push --tags`	Push Tags	By default, Git does not push tags. This command uploads all your local tags to the remote repository.



##### **git remote**

1. 查看远程仓库的url

   `git remote -v`

2. 添加一个新的远程仓库

   `git remote add <name> <url>`

   ```
   git remote add origin http://
   ```




##### **git仓库初始化和连接到远程仓库：**

1. 初始化本地仓库

   ```
   git init
   ```

2. 添加文件并提交

   ```
   git add .
   git commit -m "初始提交"
   ```

3. 连接 GitHub 仓库

   ```
   git remote add origin git@github.com:你的用户名/仓库名.git
   ```

4. 推送到 GitHub

   ```
   git branch -M main
   git push -u origin main
   
   #使用-u命令，让远程仓库的-origin可以和main绑定
   ```

5. push 被拒绝（rejected）

   说明远程有内容，先拉取：

   ```
   git pull origin main --rebase
   git push
   ```



对reset的提交进行恢复：

```
git reflog
```

会看到：

```
abc1234 HEAD@{0}: reset: moving to HEAD~1
def5678 HEAD@{1}: commit: 修复bug
ghi9999 HEAD@{2}: checkout: moving from dev to main
```

使用

```
git reset --hard e4f5g6h
```

或

```
git reset --hard HEAD@{1}
```

`HEAD~1` = 上一个提交
 `HEAD@{1}` = 上一个“你所在的位置”