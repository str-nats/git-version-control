# Git 实战手册 - Python 开发者版

> 边看边练，每一步都在终端敲一遍

---

## 一、首次配置（只需做一次）

```bash
# 设置你的身份（提交代码时会记录是谁提交的）
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

# 查看配置是否生效
git config --list
```

---

## 二、日常开发流程（90%的时间都在用这些）

### 2.1 每天开工第一步：拉最新代码

```bash
# 进入项目目录
cd /c/Users/str/Desktop/git-version-control

# 拉取远程最新代码
git pull origin main
```

### 2.2 写代码，然后提交

```bash
# 第1步：看看改了哪些文件
git status

# 第2步：看看具体改了什么内容
git diff

# 第3步：把改动放进暂存区
git add .                    # 暂存所有改动
git add src/main.py          # 只暂存某个文件
git add *.py                 # 暂存所有 .py 文件

# 第4步：提交（写清楚你做了什么）
git commit -m "添加用户登录功能"

# 第5步：推送到 GitHub
git push origin main
```

### 2.3 提交信息怎么写

```
好：  git commit -m "修复登录时密码校验的bug"
好：  git commit -m "添加数据导出为CSV功能"
坏：  git commit -m "改了一下"
坏：  git commit -m "update"
```

格式建议：动词开头，说清楚做了什么

---

## 三、分支：多人协作的核心

### 3.1 为什么用分支

```
main（主分支）    ──●──────●──────●──────  稳定版本
                      \         /
feature-login  ────────●───●───●────────  你的功能
```

你在自己的分支上随便折腾，不影响主分支。

### 3.2 分支命令

```bash
# 查看所有分支（当前分支前面有 * 号）
git branch

# 创建新分支
git branch feature-login

# 切换到新分支
git switch feature-login

# 上面两步可以合并成一步
git switch -c feature-login

# 在 feature-login 分支上写代码、提交...
# ...

# 切回主分支
git switch main

# 把 feature-login 的改动合并到 main
git merge feature-login

# 推送合并后的 main
git push origin main

# 删除已合并的分支（可选）
git branch -d feature-login
```

### 3.3 实战：创建你的第一个分支

```bash
# 切到新分支
git switch -c feature-readme

# 创建 .gitignore 文件（后面会讲）
# 然后提交、推送...
```

---

## 四、.gitignore：告诉 Git 哪些文件别管

Python 项目必须要有这个文件。

### 4.1 创建 .gitignore

```bash
# 在项目根目录创建
touch .gitignore
```

### 4.2 Python 项目 .gitignore 模板

```gitignore
# Python 字节码
__pycache__/
*.py[cod]
*.pyo

# 虚拟环境（非常重要！不要提交虚拟环境）
venv/
.venv/
env/
.env

# IDE 配置
.vscode/
.idea/
*.swp
*.swo

# 系统文件
.DS_Store
Thumbs.db

# 环境变量（可能含密码）
.env
.env.local

# 打包产物
dist/
build/
*.egg-info/

# 日志
*.log

# 数据库文件
*.db
*.sqlite3
```

### 4.3 提交 .gitignore

```bash
git add .gitignore
git commit -m "添加 .gitignore"
git push origin main
```

---

## 五、查看历史

```bash
# 简洁版
git log --oneline

# 带分支图
git log --oneline --all --graph

# 查看某个文件的修改历史
git log --oneline -- main.py

# 查看某次提交改了什么
git show 提交ID

# 查看最近3次提交
git log --oneline -3
```

---

## 六、撤销操作

### 6.1 改了文件，还没 add，想放弃

```bash
# 放弃某个文件的改动
git checkout -- 文件名.py

# 放弃所有改动
git checkout -- .
```

### 6.2 add 了，还没 commit，想取消暂存

```bash
# 取消暂存
git reset HEAD 文件名.py
```

### 6.3 commit 了，想修改提交信息

```bash
git commit --amend -m "新的提交信息"
```

### 6.4 commit 了，想撤销这次提交（保留改动）

```bash
# 撤销最后一次提交，改动回到暂存区
git reset --soft HEAD~1
```

### 6.5 commit 了，想彻底回退到上个版本（危险！）

```bash
# 会丢失改动，谨慎使用
git reset --hard HEAD~1
```

---

## 七、多人协作实战

### 7.1 你和同事同时开发

```
你：  创建 feature-login 分支 → 写登录功能 → 合并到 main → push
同事：创建 feature-signup 分支 → 写注册功能 → 合并到 main → push
```

### 7.2 推送前先拉取

```bash
# 养成好习惯：push 之前先 pull
git switch main
git pull origin main
git merge feature-login
git push origin main
```

### 7.3 遇到冲突怎么办

```bash
# 拉取时如果出现冲突
git pull origin main
# Git 会提示：CONFLICT (content): Merge conflict in main.py

# 打开冲突文件，你会看到：
# <<<<<<< HEAD
# 你的代码
# =======
# 同事的代码
# >>>>>>> origin/main

# 手动编辑：保留正确的代码，删掉 <<<<<<< ======= >>>>>>> 这些标记

# 然后：
git add main.py
git commit -m "解决合并冲突"
git push origin main
```

### 7.4 Fork + Pull Request（给别人的项目贡献代码）

```bash
# 1. 在 GitHub 上点 Fork（把别人的仓库复制到你的账号下）

# 2. 克隆你 fork 的仓库
git clone https://github.com/你的用户名/仓库名.git
cd 仓库名

# 3. 创建分支
git switch -c fix-typo

# 4. 改代码，提交
git add .
git commit -m "修复 README 中的错别字"

# 5. 推送到你的 fork
git push origin fix-typo

# 6. 在 GitHub 上点击 "New Pull Request"
# 7. 等项目作者审查、合并
```

---

## 八、常用场景速查

| 场景 | 命令 |
|------|------|
| 查看状态 | `git status` |
| 查看改动 | `git diff` |
| 暂存所有 | `git add .` |
| 提交 | `git commit -m "说明"` |
| 推送 | `git push origin 分支名` |
| 拉取 | `git pull origin 分支名` |
| 查看历史 | `git log --oneline` |
| 创建分支 | `git switch -c 分支名` |
| 切换分支 | `git switch 分支名` |
| 合并分支 | `git merge 分支名` |
| 放弃改动 | `git checkout -- 文件名` |
| 取消暂存 | `git reset HEAD 文件名` |
| 撤销提交 | `git reset --soft HEAD~1` |
| 查看远程 | `git remote -v` |

---

## 九、Python 项目推荐目录结构

```
my-project/
├── .gitignore          # Git 忽略规则
├── README.md           # 项目说明
├── requirements.txt    # 依赖列表
├── pyproject.toml      # 现代 Python 项目配置
├── src/                # 源代码
│   ├── __init__.py
│   └── main.py
├── tests/              # 测试代码
│   ├── __init__.py
│   └── test_main.py
└── docs/               # 文档
```

### 生成依赖文件

```bash
# 导出当前环境的所有依赖
pip freeze > requirements.txt

# 提交这个文件
git add requirements.txt
git commit -m "添加依赖列表"
```

---

## 十、练习清单

按顺序完成这些练习，每完成一个就提交一次：

- [ ] 配置 git user.name 和 user.email
- [ ] 在仓库里创建 .gitignore
- [ ] 创建一个 hello.py 文件，写个简单程序，提交
- [ ] 修改 hello.py，查看 diff，再提交
- [ ] 创建 feature 分支，在分支上新建文件，提交
- [ ] 切回 main，合并 feature 分支
- [ ] 推送到 GitHub
- [ ] 在 GitHub 上看到你的代码

---

## 遇到问题？

常见报错和解决：

**"Please tell me who you are"**
```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

**"fatal: not a git repository"**
```bash
# 你不在项目目录里，先 cd 进去
cd /c/Users/str/Desktop/git-version-control
```

**"error: failed to push some refs"**
```bash
# 远程有你本地没有的代码，先拉取
git pull origin main
# 解决可能的冲突后再 push
```

**"merge conflict"**
```bash
# 打开冲突文件，手动解决，然后：
git add .
git commit -m "解决冲突"
```

---

> 有问题随时问，边练边学最快。
