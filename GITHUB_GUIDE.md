# GitHub 新手操作指南 🚀

> 一份零基础也能看懂的 GitHub 使用指南

---

## 一、GitHub 是什么？

- **GitHub** = 代码托管平台，可以理解为"程序员版本的百度网盘 + 协作工具"
- **Git** = 版本控制工具，记录文件的每一次修改，随时可以回溯历史

简单类比：
| 概念 | 类比 |
|------|------|
| 仓库（Repository） | 一个项目的文件夹 |
| Commit | 一次"保存快照" |
| Push | 上传到 GitHub |
| Pull | 从 GitHub 下载 |
| Clone | 把别人的项目拷贝到本地 |

---

## 二、安装 Git

### Windows
1. 下载：https://git-scm.com/download/win
2. 安装时一路点 "Next"，默认选项即可
3. 安装完成后，右键桌面会出现 **Git Bash Here**

### Mac
```bash
# 在终端里输入：
git --version
# 如果没有，会自动弹出安装提示
```

---

## 三、初次配置（只需做一次）

打开终端（Windows 用 Git Bash），输入：

```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

> ⚠️ 邮箱必须和 GitHub 注册邮箱一致，否则 commit 不会关联到你的账号

---

## 四、创建仓库 & 推送代码

### 方式 A：GitHub 上先创建仓库，再拉到本地

```bash
# 1. 在 GitHub 网页上点 "New repository" 创建仓库
# 2. 克隆到本地
git clone https://github.com/你的用户名/仓库名.git

# 3. 进入文件夹，添加文件，提交
cd 仓库名
echo "# 我的项目" > README.md
git add .
git commit -m "第一次提交"
git push
```

### 方式 B：本地已有代码，推送到 GitHub

```bash
# 1. 进入项目文件夹
cd 你的项目文件夹

# 2. 初始化 Git
git init

# 3. 添加所有文件
git add .

# 4. 提交（保存快照）
git commit -m "初始化项目"

# 5. 关联远程仓库
git remote add origin https://github.com/你的用户名/仓库名.git

# 6. 推送
git push -u origin master   # 或 main
```

---

## 五、常用命令速查表

| 命令 | 作用 |
|------|------|
| `git status` | 查看当前文件状态 |
| `git add .` | 添加所有改动到暂存区 |
| `git add 文件名` | 只添加某个文件 |
| `git commit -m "说明"` | 提交，-m 后面写改动说明 |
| `git push` | 推送到 GitHub |
| `git pull` | 拉取 GitHub 上的最新代码 |
| `git clone 仓库地址` | 下载整个仓库 |
| `git log` | 查看提交历史 |
| `git diff` | 查看具体改了什么 |

---

## 六、认证方式

GitHub 不再支持密码登录 push，需要用以下方式之一：

### Token（推荐新手使用）
1. 登录 GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. 点 **Generate new token (classic)**
3. 勾选 `repo` 权限，生成后**立即复制**
4. 第一次 push 时用户名填 GitHub 用户名，密码填 Token
5. Token 会保存在系统凭据管理器里，以后不用再输

### SSH Key（推荐进阶使用）
```bash
# 生成 SSH 密钥
ssh-keygen -t ed25519 -C "你的邮箱"

# 复制公钥
cat ~/.ssh/id_ed25519.pub

# 粘贴到 GitHub → Settings → SSH and GPG keys → New SSH key
# 然后用 SSH 地址克隆仓库
git clone git@github.com:用户名/仓库名.git
```

---

## 七、.gitignore 文件

有些文件不需要上传（编译产物、密码文件、依赖包等），在项目根目录创建 `.gitignore`：

```
# 示例
node_modules/
*.exe
.env
.vscode/
__pycache__/
```

---

## 八、常见问题

### Q: push 时提示 "Permission denied"？
A: Token 没有 `repo` 权限，重新生成一个并勾选 `repo`

### Q: push 时提示 "Failed to connect"？
A: 网络问题，检查代理或 VPN

### Q: commit 的作者信息不对？
A: 检查 `git config user.name` 和 `git config user.email`

### Q: 想撤销某次 commit？
```bash
git reset --soft HEAD~1   # 撤销最近一次 commit，保留文件修改
```

---

## 九、下一步学什么？

1. **分支（Branch）** — 在不影响主代码的情况下开发新功能
2. **Pull Request** — 提交你的代码修改供他人审核
3. **Issue** — 提交 Bug 或功能建议
4. **GitHub Actions** — 自动化测试和部署

---

> 💡 记住：Git 不会丢数据，几乎所有操作都可以撤销。大胆尝试，别怕犯错！
