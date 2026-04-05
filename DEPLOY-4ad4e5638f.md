# Cpk 过程能力指数计算器

## 一键部署到 Streamlit Cloud

### 部署步骤

**第1步：创建GitHub仓库**
1. 访问 https://github.com/new
2. 仓库名称：`cpk-calculator`
3. 选择 Public（公开）
4. 不要勾选任何初始化选项
5. 点击 Create repository

**第2步：上传文件到GitHub**

方法A：使用Git命令行
```bash
cd cpk-deploy
git init
git add .
git commit -m "初始化Cpk计算器"
git branch -M main
git remote add origin https://github.com/你的用户名/cpk-calculator.git
git push -u origin main
```

方法B：直接上传（推荐新手）
1. 在GitHub仓库页面点击 "uploading an existing file"
2. 将以下文件拖拽上传：
   - cpk_app.py
   - requirements.txt
   - README.md
   - .gitignore
   - .streamlit/ 文件夹
3. 点击 Commit changes

**第3步：部署到Streamlit Cloud**
1. 访问 https://share.streamlit.io
2. 使用GitHub账号登录
3. 点击 "New app"
4. 选择：
   - Repository: 你的用户名/cpk-calculator
   - Branch: main
   - Main file path: cpk_app.py
5. 点击 "Deploy!"

**第4步：获取访问链接**
部署完成后（约1-2分钟），你会获得永久访问链接：
```
https://cpk-calculator-你的用户名.streamlit.app
```

---

## 功能特点

- Cpk/Cp/Cpu/Cpl 计算
- 数据分布可视化
- 测量值控制图
- Cpk等级评价

## 公式

```
Cpk = min(Cpu, Cpl)
Cpu = (USL - μ) / (3σ)
Cpl = (μ - LSL) / (3σ)
```
