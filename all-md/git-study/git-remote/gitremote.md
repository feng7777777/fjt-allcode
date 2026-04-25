# git远程（第二大关）

## git创建远程仓库

1. **创建远程仓库**

`git clone `

命令在真实的环境下的作用是在本地创建一个远程仓库的拷贝（比如从 github.com）

2. **远程分支o/main**

远程分支反映了远程仓库(在你上次和它通信时)的状态 o为origin

3.  **远程仓库获取数据**

`git fetch`

- 从远程仓库下载本地仓库中缺失的提交记录
- 更新远程分支指针（如 o/main）-并不会改变你本地仓库的状态。它不会更新你的 main 分支，也不会修改你磁盘上的文件。(只是从远程下载到本地，不是修改)

4.  **将远程下载到本地并合并**

`git pull`

- git pull 就是 git fetch 和 git merge 的缩写！ 把远程的分支下载到本地并且和新创建的分支合并

```

**git pull和git fetch的区别**

而pull是把远程的下载到本地并且把o/mian和main合并放在一起,main跟着走；

fetch是把远程仓库的下载到本地即单独为o/main创建一个分支,main不变；

```

5. **模拟团队合作**

`git fakeTeamwork`

- fakeTeamwork 默认操作就是在远程仓库的 main 分支上做一次提交

`git fakeTeamwork foo 3`意思是在远程仓库中的foo后面提交三次

6. **上传本地到远程**

`git push`

- 负责将你的变更上传到指定的远程仓库，并在远程仓库上合并你的新提交记录并且本地和远程的main和o/main变成一致

7.  假设你周一克隆了一个仓库，然后开始研发某个新功能。到周五时，你新功能开发测试完毕，可以发布了。但是 —— 天啊！你的同事这周写了一堆代码，还改了许多你的功能中使用的 API，这些变动会导致你新开发的功能变得不可用。但是他们已经将那些提交推送到远程仓库了，因此你的工作就变成了基于项目旧版的代码，与远程仓库最新的代码不匹配了。

这种情况下, git push 就不知道该如何操作了。如果你执行 git push，Git 应该让远程仓库回到星期一那天的状态吗？还是直接在新代码的基础上添加你的代码，亦或由于你的提交已经过时而直接忽略你的提交？

因为这情况（历史偏离）有许多的不确定性，Git 是不会允许你 push 变更的。实际上它会强制你先合并远程最新的代码，然后才能分享你的工作。
![](./image/image1.png)
解决方法：1.`git pull --rebase`(下载远程的c2后，复制之前的c3到c2下再变成c3')
![](./image/image2.png)
_这样c2和c3会放到一条分支上_

2.`git merge`（下载远程的c2后和c3合并，不是放在一条线上）

8.远程服务器拒绝!(Remote Rejected)
如果你是在一个大的合作团队中工作, 很可能是main被锁定了, 需要一些Pull Request流程来合并修改。如果你直接提交(commit)到本地main, 然后试图推送(push)修改, 你将会收到这样类似的信息:

! [远程服务器拒绝] main -> main (TF402455: 不允许推送(push)这个分支; 你必须使用pull request来更新这个分支.)
![alt text](./image/image3.png)

解决方法：
新建一个分支feature, 推送到远程服务器. 然后reset你的main分支和远程服务器保持一致, 否则下次你pull并且他人的提交和你冲突的时候就会有问题.（自我理解：就是用feature新分支顶替现在的main，然后让main时光重塑）

---

## 合并远程仓库

1.  `git rabase side1 side2`：就是把side2复制到side1下面

`git rebase side3 main`若main在side3直系分支上面则这句话直接就是把main放到side3下面并切换到main\*
![alt text](./image/image5.png)

2.`git merge side1`:就是把当前的main\*和side1合并（有分支）
![alt text](./image/image4.png)

```

**git pull和git merge两个区别（两个使用人因而已）**

如上面两图所示：
rebase简洁明了直接在一个分支上修改最后push（想用rebase前面要先用git fetch）-->一条直线分支

git fetch:只创建一个o/main分支最后在改变main

merge连接所有的side，可以看清main和side的关系(想用merge前面要先换到main\*，再用git pull)-->很多合并分支

git pull：直接创建main和o/main一起的分支,后面main跟着走

```

3.**远程跟踪分支**

- 可以在分支 totallyNotMain 上执行 git push，将工作推送到远程仓库的 main 分支上

有两种方法设置这个属性：

1.第一种就是通过远程分支切换到一个新的分支，执行:

`git checkout -b totallyNotMain o/main`

就可以创建一个名为 totallyNotMain 的分支，它跟踪远程分支 o/main。(把o/main隐藏的放在totallyNotmain里，后续的pull和push都从totallyNotmain开始)

2.第二种方法
另一种设置远程追踪分支的方法就是使用：git branch -u 命令，执行：

`git branch -u o/main foo`

这样 foo 就会跟踪 o/main 了。如果当前就在 foo 分支上, （把o/main 放在现有的foo里）还可以省略 foo：

`git branch -u o/main`

**git pull; git rebase和git pull --rebase没区别**

4.**git push远程提交**

`git push origin main`

把这个命令翻译过来就是：

切到本地仓库中的“main”分支，获取所有的提交，再到远程仓库“origin”中找到“main”分支，将远程仓库中没有的提交记录都添加上去，搞定之后告诉我。
![alt text](./image/image6.png)

5.**place参数详解**
将mian提交到远程的其他分支(例foo)中
要同时为源和目的地指定place的话，只需要用冒号 : 将二者连起来就可以了：

`git push origin source:destination` （：的左右没有空格）source还可以加^表示上一级,  
若desination不存在,远程仓库还会单独创建这个新分支desination

6.**Git fetch 的参数**
`git fetch origin foo`

Git 会到远程仓库的 foo 分支上，然后获取所有本地不存在的提交，放到本地的 o/foo 上。

`git fetch origin foo:bar` 把远程分支的foo下载到到本地的bar下

若本地没有bar,这跟 git push 一样。Git 会在 fetch 前自动创建本地分支，就像是 git push 时，如果远程仓库中不存在目标分支，git 也会自动在远程创建一样。

7.**古怪的 source**

`git push origin:foo`

我们通过给 push 传空值 source，成功删除了远程仓库中的 foo 分支

`git fetch origin :bar`

如果 fetch 空 到本地，会在本地创建一个新分支。

![alt text](./image/image7.png)

8.  以下命令在 Git 中是等效的:

`git pull origin foo `相当于：

`git fetch origin foo; git merge o/foo`

而……

`git pull origin bar:bugFix `相当于：

`git fetch origin bar:bugFix; git merge bugFix`

看到了? git pull 实际上就是 fetch + merge 的缩写, git pull 唯一会自动帮人留意的，就是提交被下载到了哪里（也就是为 git fetch 提供的 destination 参数）
![alt text](./image/image8.png)
