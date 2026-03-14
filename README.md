# Otherwise — Vercel 部署指南

## 项目结构
```
otherwise-vercel/
├── api/
│   └── generate.js      # Edge Function，藏着豆包 API Key
├── public/
│   └── index.html       # 前端，不含任何 Key
├── vercel.json          # 路由配置
└── README.md
```

## 部署步骤

### 1. 上传到 GitHub
- 新建一个 GitHub 仓库（私有即可）
- 把这个文件夹里的所有文件上传上去

### 2. 部署到 Vercel
- 登录 vercel.com（用 GitHub 账号）
- New Project → 选择你的仓库 → Deploy

### 3. 设置环境变量（关键步骤）
部署完成后：
- 进入项目 Settings → Environment Variables
- 添加以下两个变量：
  - Name: `DOUBAO_API_KEY`   Value: 你的豆包 API Key
  - Name: `DOUBAO_MODEL`     Value: 你的模型ID（如 ep-xxxxxxxx 或 doubao-pro-32k）
- 保存后点 Redeploy

### 4. 完成
访问 Vercel 给你的域名，用户直接使用，看不到任何 Key。

## 费用
- Vercel 托管：免费
- 豆包 API：约 ¥0.01-0.02元/次完整体验
