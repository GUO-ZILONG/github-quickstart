# github-quickstart

Git 与 GitHub 的个人使用速查。本仓库由 WorkBuddy 根据对话自动初始化。

## 一、三个概念

| 名词 | 说明 |
| --- | --- |
| Git | 安装在本机的版本控制工具，负责记录文件的修改历史 |
| GitHub | 托管 Git 仓库的网站，负责云端备份、展示与多人协作 |
| 仓库（Repository） | 一个被 Git 管理的项目文件夹，可以同步到 GitHub |

## 二、日常四步

```bash
git add .                 # 把改动放入暂存区
git commit -m "说明改动"  # 生成一条提交记录
git push                  # 推送到 GitHub
```

查看状态与历史：

```bash
git status    # 当前有哪些改动
git diff      # 具体改了哪些行
git log       # 提交历史
```

## 三、首次把一个本地项目推上 GitHub

```bash
git init
git add .
git commit -m "init: 首次提交"
git branch -M main
git remote add origin git@github.com:GUO-ZILONG/<仓库名>.git
git push -u origin main
```

如果 GitHub 上的仓库已经带有 README，推送前先执行：

```bash
git pull --rebase origin main
```

## 四、认证方式

- **SSH 密钥**：本机运行 `ssh-keygen -t ed25519 -C "你的邮箱"`，把 `~/.ssh/id_ed25519.pub` 的内容粘贴到 GitHub → Settings → SSH and GPG keys → New SSH key。
- **HTTPS 令牌**：在 GitHub → Settings → Developer settings → Personal access tokens 生成令牌，推送时密码处填写该令牌。
- **浏览器授权**：首次 `git push` 时由 Windows 凭据管理器弹出 GitHub 登录窗口，登录并授权即可。
