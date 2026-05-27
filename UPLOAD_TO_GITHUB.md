# 上传到 GitHub（本机无 Git 时）

仓库文件已准备在：`d:\GOOGLE\TRAE SOLO\ai-project-governance-playbook\`

## 方式 A：网页上传（推荐）

1. 打开 https://github.com/new  
2. Repository name：`ai-project-governance-playbook`  
3. Description：`Governance playbook for solo dev + AI agents`  
4. Public → **不要**勾选 “Add a README”（本地已有）  
5. Create repository  
6. 点 **uploading an existing file**  
7. 将本文件夹内**所有文件和子文件夹**拖入（保持 `docs/`、`templates/` 结构）  
8. Commit message：`Initial release: AI project governance playbook`  
9. Commit changes  

## 方式 B：安装 Git 后命令行

```powershell
cd "d:\GOOGLE\TRAE SOLO\ai-project-governance-playbook"
git init
git add .
git commit -m "Initial release: AI project governance playbook"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-project-governance-playbook.git
git push -u origin main
```

将 `YOUR_USERNAME` 换成你的 GitHub 用户名。

## 建议仓库设置

- About：加 topics `ai`, `cursor`, `governance`, `documentation`, `frontend`  
- 可选：Settings → 勾选 “Template repository” 供他人 Fork  
