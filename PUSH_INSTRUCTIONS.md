# 推送到 GitHub 的步骤

由于 GitHub CLI 未安装，请手动创建仓库：

## 方法 1：在 GitHub 网站创建（推荐）

1. 打开 https://github.com/new
2. 仓库名：`openclaw-skills`
3. 选择 Public
4. **不要**勾选 "Add a README file"（我们已经有了）
5. 点击 "Create repository"

然后在终端运行：

\`\`\`bash
cd /Users/blue/github/openclaw-skills
git remote add origin https://github.com/kulakeepor/openclaw-skills.git
git branch -M main
git push -u origin main
\`\`\`

## 方法 2：安装 GitHub CLI（可选）

如果想用命令行创建：

\`\`\`bash
# macOS
brew install gh

# 登录
gh auth login

# 创建并推送
cd /Users/blue/github/openclaw-skills
gh repo create openclaw-skills --public --source=. --remote=origin --push
\`\`\`
