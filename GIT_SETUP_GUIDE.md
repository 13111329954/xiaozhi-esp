# Git 仓库初始化与远程推送指南

本文档记录如何将一个本地项目初始化为 Git 仓库并推送到 GitHub 远程仓库。

---

## 一、本地仓库初始化

```bash
# 1. 进入项目根目录
cd /path/to/your-project

# 2. 初始化 Git 仓库
git init

# 3. 添加所有文件到暂存区
git add .

# 4. 创建首次提交
git commit -m "first commit"

# 5. 设置默认分支名为 master（可选）
git branch -M master
```

---

## 二、关联远程仓库

```bash
# 方式一：HTTPS（推荐，简单直接）
git remote add origin https://github.com/用户名/仓库名.git

# 方式二：SSH（需要配置 SSH Key）
git remote add origin git@github.com:用户名/仓库名.git
```

### 查看/修改远程仓库地址

```bash
# 查看当前远程仓库
git remote -v

# 修改远程仓库地址（HTTPS → SSH）
git remote set-url origin git@github.com:用户名/仓库名.git

# 修改远程仓库地址（SSH → HTTPS）
git remote set-url origin https://github.com/用户名/仓库名.git
```

---

## 三、推送到远程仓库

### Https 推送（使用 Token）

```bash
# 方式一：使用 Token 内嵌 URL（适合脚本/CI）
git push https://ghp_xxxxxxxxxxxx@github.com/用户名/仓库名.git 分支名

# 方式二：使用 git 命令，终端输入用户名和 Token
# 用户名填你的 GitHub 用户名，密码填 Token
git push -u origin master
```

### SSH 推送（需先配置 SSH Key）

```bash
git push -u origin master
```

---

## 四、SSH Key 配置（可选但推荐）

```bash
# 1. 生成 SSH Key（如果还没有）
ssh-keygen -t ed25519 -C "your-email@example.com"

# 2. 查看公钥内容
cat ~/.ssh/id_ed25519.pub

# 3. 将公钥添加到 GitHub
#    打开 https://github.com/settings/keys → New SSH Key → 粘贴公钥内容

# 4. 测试连接
ssh -T git@github.com
# 成功会显示: Hi 用户名! You've successfully authenticated...

# 5. 将远程地址改为 SSH
git remote set-url origin git@github.com:用户名/仓库名.git
```

---

## 五、其他常用命令

```bash
# 添加到 .gitignore 的文件不会被追踪
# 如果误添加了，先取消追踪再更新 .gitignore
git rm --cached 文件名

# 查看仓库状态
git status

# 查看提交历史
git log --oneline

# 添加并提交
git add 文件名
git commit -m "提交信息"

# 推送后续提交
git push
```

---

## 六、本项目实际操作记录

```bash
# 1. 初始化仓库
cd /home/lsl/下载/xiaozhi-esp32-2.2.4
git init
git add .
git commit -m "first commit"
git branch -M master

# 2. 添加远程仓库（HTTPS 方式）
git remote add origin https://github.com/13111329954/xiaozhi-esp.git

# 3. 使用 Token 推送
git push https://ghp_xxxx@github.com/13111329954/xiaozhi-esp.git master
# 首次推送完成后，后续可直接使用 git push
```

---

## 七、常见问题

| 问题 | 解决方法 |
|------|---------|
| `fatal: could not read Username` | 使用 Token 内嵌 URL 推送，或配置 SSH Key |
| `Permission denied (publickey)` | SSH 公钥未添加到 GitHub，参考第四步 |
| `failed to push some refs` | 远程有本地不存在的提交，先 `git pull` |
| `Host key verification failed` | 执行 `ssh-keyscan github.com >> ~/.ssh/known_hosts` |
