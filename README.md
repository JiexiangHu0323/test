# 开源项目学习工作区

## 工具配置

| 工具 | 用途 | 状态 |
|------|------|------|
| Git | 版本控制，克隆/追踪项目 | ✅ 已配置 |
| VSCode | 代码阅读与编辑 | 安装后配置 |
| Claude Code | AI 辅助理解代码 | ✅ 当前使用 |
| GitHub | 浏览项目、提 Issue/PR | ✅ 已连接 |

## 学习流程

### 1. 克隆目标项目
```bash
git clone https://github.com/<用户名>/<项目名>.git
cd <项目名>
```

### 2. 了解项目结构
```bash
# 查看目录结构
ls -la

# 查看提交历史
git log --oneline -20

# 查看贡献者
git shortlog -s -n | head -10
```

### 3. 用 Claude Code 辅助理解
- 选中不理解的代码，直接问 Claude
- 让 Claude 解释某个函数/模块的作用
- 让 Claude 帮你运行和调试代码

### 4. VSCode 推荐插件
- **GitLens** — 查看每行代码的 git 历史
- **GitHub Copilot** — AI 代码补全（可选）
- **Error Lens** — 行内显示错误提示
- 对应语言的插件（Python / JS / Go 等）

### 5. 参与开源项目
```bash
# Fork 项目后克隆自己的 fork
git clone https://github.com/<你的用户名>/<项目名>.git

# 创建功能分支
git checkout -b fix/my-first-contribution

# 提交修改
git add .
git commit -m "fix: 描述你的修改"
git push origin fix/my-first-contribution

# 然后在 GitHub 上发起 Pull Request
```

## 常用 Git 命令速查

```bash
git status          # 查看当前状态
git diff            # 查看未暂存的修改
git log --oneline   # 简洁查看提交历史
git branch -a       # 查看所有分支
git stash           # 临时保存未提交的修改
git blame <文件>    # 查看每行代码的作者
```
