## 终端命令

| 命令            | 作用                           |
| --------------- | ------------------------------ |
| cd 文件（夹）名 | 进入该文件（夹）               |
| mkdir 文件夹名  | 创建文件夹                     |
| touch 文件名    | 创建文件                       |
| ls              | 查看当前目录下的文件和文件夹   |
| ls -a           | 同上，且包括隐藏的文件和文件夹 |
| ls -al          | 同上，且包括读写权限等信息     |
| cd ../或cd ..   | 返回到上一级目录               |

## SSH配置

公钥：

`"C:\Users\你的用户名\.ssh\id_ed25519.pub"`

`ssh-ed25519 AAAA...此处替换为你自己的公钥... your_email@example.com`

私钥：

`"C:\Users\你的用户名\.ssh\id_ed25519"`

```
常用命令
# 测试连接
ssh -T git@github.com

# 修改仓库远程地址为 SSH(如果之前通过httpsk)
git remote set-url origin git@github.com:用户名/仓库名.git

#克隆
git clone git@github.com:用户名/仓库名.git
```



## 配置用户和邮箱

**第一次配置：**

`git config --global user.name "用户"`

`git config --global user.email "邮箱"`

global：这台设备上做的所有git操作都是用该用户和邮箱

local：只针对特定项目生效

**更改全局配置：**

`git config --global user.name "用户"`

`git config --global user.email "邮箱"`

**更改本地配置（只影响当前仓库）：**

```
# 首先，进入你的项目文件夹
cd /你的项目路径

# 为当前这个仓库单独设置用户名和邮箱
git config user.name "项目专用名字"
git config user.email "项目专用邮箱@example.com"
```

**查看是否生效：**

```
# 查看当前生效的用户名
git config user.name

# 查看当前生效的邮箱
git config user.email
```

**注意：**

上述命令修改的配置，**只会影响未来新提交的 Commit**。它们不会追溯性地修改你过去已经提交的 Commit 记录里的作者信息。



## 初始流程

### 安装并配置git

```
git --version
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

### 配置 SSH

做一次长期有效

```
# 生成密钥
ssh-keygen -t ed25519 -C "你的邮箱@example.com"
# 一路回车

# 复制公钥
# Windows (Git Bash):
cat ~/.ssh/id_ed25519.pub | clip
# Mac:
pbcopy < ~/.ssh/id_ed25519.pub
# Linux:
cat ~/.ssh/id_ed25519.pub
```

把公钥粘贴到 GitHub → Settings → SSH and GPG keys → New SSH key

```
验证
ssh -T git@github.com
# 看到 "Hi 用户名!" 就成功
```

### github创建仓库

1. 右上角 **+** → **New repository**
2. 填写 **Repository name**（英文，如 `WanAndroid`）
3. 选择可见性：Public / Private（不影响推送）
4. **不要勾选** README / .gitignore / License（本地已有项目时）
5. 点 **Create repository**
6. 复制 SSH 地址：`git@github.com:用户名/仓库名.git`

### 在本地配置 .gitignore（推送前必做）

```
# 编译产物与缓存
*.iml
.gradle/
build/
captures/
.externalNativeBuild/
.cxx/
*.apk
*.aab
*.aar

# 本地配置（含 SDK 路径，绝不能提交）
/local.properties

# 签名文件（绝不能提交）
*.jks
*.keystore
keystore.properties

# IDE 配置（此为个人项目；若是多人，保持默认配置）
.idea/

# 系统文件
.DS_Store
Thumbs.db

# 日志
*.log
```

**先改好 .gitignore，再 git init**，可以避免事后清理缓存

### 本地初始化并首次提交

在项目根目录打开终端：

```
# 1. 初始化仓库，主分支命名为 main
git init -b main

# 2. 添加所有文件（.gitignore 规则会自动生效）
git add .

# 3. 查看待提交清单，确认没有 build/、.idea/、local.properties 等
git status

# 4. 首次提交
git commit -m "Initial commit"
```

### 关联远程仓库并推送

```
# 1. 关联 SSH 地址
git remote add origin git@github.com:用户名/仓库名.git

# 2. 验证关联
git remote -v

# 3. 推送并建立追踪关系
git push -u origin main
```



## 工作流程

### 个人

```
简化版：
git pull           # 拉取最新
# 修改代码...
git add .
git commit -m "修复xxx"
git push           # 推送

推荐工作流：
# 1. 开始新功能前，确保 main 是最新的
git checkout main
git pull

# 2. 创建并切换到功能分支
git checkout -b feature/新功能名

# 3. 写代码... 写完后提交
git add .
git commit -m "完成新功能开发"

# 4. 切回 main，合并功能分支
git checkout main
git merge feature/新功能名

# 5. 推送到远程仓库
git push origin main

# 6. 删除本地功能分支（保持仓库整洁）
git branch -d feature/新功能名
```

### 团队

```
# ====== 第一步：开始工作前，同步最新代码 ======
git checkout main
git pull origin main              # 拉取团队最新代码

# ====== 第二步：创建功能分支 ======
git checkout -b feature/你的任务名

# ====== 第三步：开发和提交 ======
# 写代码...
git add .
git commit -m "完成某个子任务"

# 继续写...
git add .
git commit -m "完成另一个子任务"

# 推送功能分支到远程（让别人能看到你的进度）
git push -u origin feature/你的任务名

# ====== 第四步：准备合并到 main ======
# 先去 GitHub/GitLab 上创建 Pull Request / Merge Request
# 让团队成员 Code Review

# ====== 第五步：Review 通过后，在网页上点击合并 ======
# （而不是在本地手动合并）
```
## 起步：初始化与克隆

### git init · 把当前目录变成 Git 仓库

对当前目录用git进行管理

### git clone · 把远程仓库克隆到本地

远程克隆仓库到本地

## 查看：状态、历史与差异

### git status · 查看工作区有哪些改动

查看工作录目发生了哪些改动

### git log · 查看本地提交历史

查看本地提交历史

`git log -- oneline`：每个提交的精简摘要

退出日志界面：q

### 版本切换 · 切到指定提交，或切回最新分支

**查看之前版本：**

确保执行该操作前，分支上的所有修改都已经被追踪并提交

1. `git log` 或 `git log --oneline` 获取到每次提交的id
2. `git checkout (id)`

**切回最新版本：**

`git checkout/switch 分支名`

### git diff · 比较两次提交的差异

查看两次提交之间的差异，更新的id（通过`git log( --oneline)`获取）放在前面，即得到 和旧提交相比的差异

`git diff id1 id2`

## 入库：暂存与提交

### git add … · 把改动放进暂存区

将工作目录的变动添加到暂存区

**一次性保存所有暂存的內容**：在根录目`git add .`

```
暂存项目里的所有变更（当前在哪层），二者等效
git add --all
git add -A

暂存当前目录以及里面所有变更的內容
git add .

只会暂存新增或者修改的文件（不包含被删除的文件）
git add *

暂存某个特定文件
git add 文件名.后缀名

暂存当前录目（不包含子层的）里同一后缀的所有变更文件，被删除的文件除外
git add *.txt
```

### git rm 文件名.后缀名 · 删除文件，并把删除记入暂存区

删除该文件并将这次变更移到暂存区（删除+add操作）

深入了解：

1. 执行该操作前如果该文件进行了修改，会执行失败，确定要删除该文件，执行`git rm -f 文件名.后缀名`

2. 只将文件从暂存区移除，保留工作录目里的实际文件不受影响（让git不再跟踪该文件）：`git rm --cached 文件名.后缀名`
3. `git rm -r <folder>`：如果这个文件夹里包含其他子文件夹或文件，所有內容都会被递归删除。如果不加`-r`参数，只会删除文件夹本身，不会删除它里面的內容。自动进入暂存状态。

### git commit -m “” · 把暂存区提交到本地仓库

将暂存区的內容提交到本地仓库

`git commit -m "这次提交的一些描述"`

## 撤销：恢复与回退

### git reset · 把暂存区改动退回工作区

将暂存区的所有內容移除，放回工作目录

被删除的文件即使之前在暂存区，`git reset	` 后，被删除的文件也不会出现在工作区，`git status` 能查看到文件被删除的记录

> 需要恢复暂存区的变更以及被删除的文件到工作目录，使用`git reset --hard`

### git reset --hard · 丢弃改动，退回上次提交

恢复暂存区的变更以及被删除的文件到工作目录

### git reset HEAD(head)~ · 撤销最后一次提交，改动退回工作区

撤销最后一次提交，把所有变更都放回到工作目录

### git restore · 把文件恢复到上次提交的状态

把任意文件或录目恢复到之前的状态（上一次提交的状态），主要用于撤销未提交的本地变更或者移除已经通过 `git add` 添加到暂存区的变更

`git restore 文件名.后缀名`

`git resotre 目录名` ：把该文件夹下的所有內容都恢复到上一次提交的版本

`git restore .`  ：把所有文件都恢复到上一次提交的状态



如果已经通过 `git add` 把一些改动加入到暂存区

`git restore --staged fileName`

`git restore --staged .`

把文件从暂存区移除，但工作目录的內容保持不变

### git revert · 新建一个提交，抵消某次提交

用于撤销之前某次提交引入的变更，但不会删除旧的提交，而是会创建一个新的提交来撤销这些改动，即会抵消之前某次提交的影响，同时保证项目历史完全清晰，可追溯

`git revert 要撤销的提交的id`

`:wq` ：退出查看界面

## 分支：创建、切换与合并

### git branch · 查看、创建、删除分支

`git branch -a` — 查看所有（本地、远程）分支，当前分支会用*****标记

`git branch development(分支名)`：创建一条分支，叫development。会完全复制当时所在分支的状态，即 会继承当前所在分支的最新状态

创建并切换到该分支：

`git checkout -b dev`

`git switch -c dev`

### git checkout/switch · 切换分支

切换分支

`git checkout/switch development`：切换到development分支

### git merge · 把某分支合并到当前分支

`git merge development`：将development分支合并到当前分支

合并冲突：

1. 手动解决冲突
2. `git add .`
3. `git commit -m ""` 

同步：

> 合并冲突后被合并的分支可能还没有 同步 合并后的內容

当执行 `git merge` 并解决了冲突后，那个解决好的文件**只存在于当时所在的分支**。另一条分支对此**一无所知**。

**本质上是因为 Git 的合并操作（`git merge`）是单向的，且只影响“当前所在”的分支。**

```
git checkout feature-B   # 切换到还没同步的分支
git merge feature-A      # 把包含修复的 feature-A 合并进来
```

#### 实操

第一次从独立分支合入主分支，对合并冲突感到未知是很正常的。可以放心，Android Studio 自带的可视化工具其实对新手非常友好，只要按部就班操作，完全能够从容应对。

下面我帮你梳理一下合并冲突在 Android Studio 中到底长什么样，以及具体该怎么处理。

**🚨第一步：冲突发生时，界面会怎么提示你？**

当你执行 `git merge` 或通过 Android Studio 菜单合并分支时，如果出现冲突，界面会有两个明显提示：

1.  **右下角弹窗**：屏幕右下角会弹出一个提示框，告诉你 **`Merge Failed`**（合并失败）。
2.  **冲突文件列表**：点击这个提示，或者在 Android Studio 中选择菜单 `VCS` > `Git` > `Resolve Conflicts...`，会打开一个对话框，里面列出了所有存在冲突的文件。双击其中任意一个文件，就会进入核心的解决界面。

**🖥️ 核心界面：三窗格合并工具**

打开冲突文件后，你会看到一个**三窗格**的界面，这是解决冲突的主要工作区：

*   **左侧窗格 (Local Changes / Yours)**：显示你**当前所在分支**（比如你的优化分支）上的代码。
*   **右侧窗格 (Changes from Server / Theirs)**：显示你要**合并进来的分支**（比如主分支）上的代码。
*   **中间窗格 (Result)**：这是一个功能完整的编辑器，用来展示合并后的**最终结果**。所有对冲突的解决操作，最终都会体现在这里。

整个界面的操作逻辑很直观：**对比左右两侧的代码差异，在中间的“结果”窗格里拼装出你最终想要保留的代码。**

**🎨 颜色与箭头：看懂界面的“语言”**

在三窗格中，颜色和图标是非常重要的辅助信息，能帮你快速识别状况：

**颜色含义**（左右两侧窗格及中间结果区通用）：

*   🔴 **红色区域**：**真正的冲突**。表示左右两个分支都修改了同一处代码，需要你手动决策保留哪边或如何合并。
*   🔵 **蓝色区域**：**单方面修改**。表示只有一侧修改了代码，另一侧没动。这通常不需要你手动解决，工具可以自动应用。
*   🟢 **绿色区域**：**新增内容**。表示某一侧添加了新的代码行。
*   ⚪ **灰色区域**：**删除内容**。表示某一侧删除了代码行。

**核心操作按钮**（通常位于每个变更块的旁边或顶部工具栏）：

*   **`>>` 或 `<<` 箭头**：点击某个变更块旁的箭头，可以将该侧（左或右）的更改**应用到中间的结果窗格**。
*   **`X` 图标**：点击它可以**忽略**当前变更块，不将其应用到结果中。
*   **“接受所有非冲突更改” (Apply All Non-Conflicting Changes)**：一个非常实用的一键操作按钮。点击后，所有**蓝色、绿色、灰色**区域（即所有非红色冲突的变更）会自动应用到中间的结果窗格，你只需要专心处理剩下的红色冲突块。

**📝 代码里的“冲突标记”是什么？**

除了图形界面，如果你直接打开冲突文件（或者在编辑器里没启用可视化工具），会看到一些特殊的符号，它们就是“冲突标记”：

```text
<<<<<<< HEAD
// 这里是你当前分支（Local）的代码
=======
// 这里是合并进来的分支（Theirs）的代码
>>>>>>> 分支名
```

*   `<<<<<<< HEAD`：冲突开始，下方是**当前分支**的代码。
*   `=======`：分隔线，上下是两边的不同版本。
*   `>>>>>>> 分支名`：冲突结束，上方是**被合并分支**的代码。

在可视化工具中，你通常**不需要手动删除这些标记**，工具的接受/忽略操作会自动处理好它们。

**🛠️ 实操建议：分步处理，不怕冲突**

知道了界面长什么样，操作起来就清晰了：

1.  **优先处理非冲突变更**：进入三窗格界面后，先点击 **“接受所有非冲突更改”**。这样就能自动应用所有蓝色、绿色、灰色的改动，缩小战场，让你只专注在红色的冲突块上。
2.  **逐个解决红色冲突**：对于每个红色冲突块，分析左右两侧的代码意图。你可以：
    *   点击左侧的 `>>` 箭头，完全采用**你的优化分支**的代码。
    *   点击右侧的 `<<` 箭头，完全采用**主分支**的代码。
    *   **（最常用）** 将需要的代码行从左右两侧点击箭头，**手动拼装到中间的“结果”窗格**，组合成最终的代码。
    *   如果对某处更改不确定，可以右键点击冲突块，选择 `Resolve using Left` 或 `Resolve using Right` 来完全采用某一侧的版本。
3.  **手动修正**：如果合并后的代码有语法错误（比如括号不匹配），可以直接在中间的“结果”窗格编辑器中手动修改。编辑器是完全可用的。
4.  **完成并提交**：处理完所有红色冲突后，点击界面上的 **`Apply`** 按钮保存结果。然后回到项目主界面，像平常一样 **`Commit`** 并 **`Push`** 即可完成这次合并。

**💡 如何减少冲突的烦恼？**

最后分享几个小技巧，能帮你从根源上减少冲突：
*   **保持分支短小精悍**：功能分支的寿命越短，它与主分支的差异就越小，合并时冲突就越少、越简单。业界建议功能分支的生命周期最好控制在 **1-3天** 内。
*   **频繁同步主分支**：在你的优化分支上开发时，可以定期（比如每天）将最新的主分支代码合并到你的分支中（`git merge main`）。这样冲突会在小范围内被频繁解决，而不是在最后合并时一次性爆发。
*   **小步提交，功能聚焦**：尽量让每个提交只完成一件事，避免一个巨大的提交包含多个不相关的修改，这样在解决冲突时也更容易判断代码的意图。

总结一下，核心就是：**先一键接受非冲突更改，然后聚焦红色冲突块，在中间结果窗格中做出最终决策。**

第一次实操时，建议在合并前先在本地做好备份，或者在一个测试分支上先演练一下。

### git stash · 临时收起没写完的改动，方便切分支

可以把未完成的工作暂时放到一边，切换到其他分支处理别的任务

`git stash` 

`git stash list` ：查看暂存列表

`git stash pop (stash@{0})` ：恢复最近一次暂存的工作，同时把它从暂存列表里删除。取出标记为stash@{0}的暂存內容（可不写）

`git stash apply (stash{0})` ：恢复最近一次暂存的工作，但不从暂存列表里删除。取得标记为stash@{0}的暂存內容（可不写）

`git stash drop` ：删除通过 `git stash` 暂存的內容

### git rebase · 变基，把提交历史理顺

为了解决合并时的提交看起来可能比较乱的问题

**注意：**不建议在公共仓库或是多个开发人员共同协作的分支上使用。因为变基会重写现有的提交历史，连提交id都会改变。在只有自己使用的本地分支或是个人分支上使用变基是完全安全的。只要避免重写已经存在于共享远程分支上的提交就可以了。

先切换到要执行变基的分支上，然后指定要拉取改动的目标分支

`git rebase main` ：当前分支会同步main分支新的提交

实现原理：

1. 找到当前所在的分支（如feature分支）和要变基的目标分支（如main分支）二者最近的共同提交
2. 在这个共同提交之后，feature分支里的所有提交都会暂时搁置
3. main分支里的所有新提交会应用到feature分支
4. 把之前暂存搁置的feature分支提交续到main分支新提交的后面

![image-20260721113818400](Git使用指南.assets/image-20260721113818400.png)

## 远程：拉取、推送与 PR

### git push · 把本地提交推送到远程

把本地变更发送到远程端

想推送哪条分支，先用`git switch/checkout ` 切换到那条分支

`git push origin 想要推送的分支名`

origin指代远程仓库

```
git push -u origin 要推送的分支名
```

**`-u` 是 `--set-upstream` 的缩写，它的作用是把你本地的分支和远程仓库（比如 GitHub/GitLab）上的同名分支“绑定”起来。**

**后续的好处：**

- **以后可以直接敲 `git push`**：不用再带一大堆参数，Git 知道你推到哪。
- **以后可以直接敲 `git pull`**：不需要写 `git pull origin 你的分支名`。
- **`git status` 会告诉你领先/落后情况**：当你执行 `git status` 时，如果本地和远程有差异，Git 会明确提示你（比如：“你的分支比远程分支领先 2 个提交”或“落后 1 个提交”），这对于你随时掌握当前分支与主分支的同步状态极其重要。

**不加 `-u` 的效果**

当你执行 `git push origin 你的分支名` 时，代码照样会被推送到远程仓库。但是，本地和远程没有建立“绑定关系”。

**后续的麻烦：**

- 下次你修改完代码想推送，不能直接敲 `git push`，必须完整敲出 `git push origin 你的分支名`。
- 敲 `git pull` 也会报错（通常提示你未指定远程分支），每次都要老老实实写全参数。
- `git status` 不会提示你当前分支领先/落后远程多少，你只能自己肉眼去对比。

**总结**

**第一次**把新分支推送到远程：用 `git push -u origin 分支名`（一劳永逸）。

- **以后**再推送这个分支：直接 `git push` 即可。
- 如果你不小心忘记了加 `-u` 就推上去了，也没关系，下次执行 `git push -u origin 分支名` 补上即可，以后就可以轻松用 `git push` 了。

### git fetch · 只拉取远程更新，先不合并

把远程变更导入到本地仓库，但暂时不合并，暂时不会出现在本地文件系统中。

`远程main分支`对应`本地main分支`

### git pull · 拉取并合并（fetch + merge）

拉取+合并，工作目录会立刻同步远程的变更。`pull = fetch + merge`

`远程main分支`对应`本地main分支`

`git pull` ：从当前分支关联的远程仓库（默认 origin）拉取并合并。如果当前分支已经设置了追踪关系（通常 `git checkout` 分支时自动设置），直接写 `git pull` 就够了。

`git pull origin main` ：从远程仓库 origin 的 main 分支拉取并合并到当前分支

`git pull origin` ：从远程仓库 origin 拉取当前分支对应的远程分支

报错信息

```
$ git pull
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> <branch>
```

### pull request 拉取请求 · 在 GitHub 上发起合并请求（PR）

在github上操作

本质：自己发起的一个请求，目的是将自己做的变更合并到另一个分支（通常是main分支）

出现冲突时的解决流程：

假设你的 PR 是从 `feature/your-branch` 合并到 `main`

1. **切换到你的功能分支**

	打开终端，切换到 PR 对应的分支。

```
git checkout feature/your-branch
```

2. **拉取主分支的最新代码**（这是关键）

	把团队最新的 `main` 代码拉到你的本地。

```
git pull origin main
```

3. **解决冲突**

- Git 会提示 `CONFLICT`，并列出冲突文件。
- 用 VS Code 或 IDE 打开这些文件，你会看到 `<<<<<<<`、`=======`、`>>>>>>>` 标记。
- **手动编辑**：删掉所有标记，保留你希望最终存在的代码。如果需要，可以和同事沟通确认保留哪部分。

4. **标记为已解决并提交**

```
git add .
git commit -m "merge main and resolve conflicts"
```

5. **推送到远程**

	将解决好的代码推送到远程的 PR 分支

```
git push origin feature/your-branch
```

6. **PR 自动更新**

	当你 push 完后，回到 GitHub PR 页面刷新，**冲突提示会自动消失**，绿色按钮会亮起，显示“Ready to merge”。
