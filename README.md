# 赛博影分身之术 🥷

用微信聊天记录召唤朋友的数字分身，内置语言解码器。

## 项目结构

```
cyber-shadow/
├── api/
│   └── chat.js          # Vercel Serverless Function，转发 DeepSeek 请求
├── public/
│   └── index.html       # 前端页面
├── vercel.json          # Vercel 路由配置
├── package.json
└── .env.example         # 环境变量示例
```

## 部署到 Vercel（5步）

### 第一步：上传代码到 GitHub

1. 在 GitHub 新建一个仓库（空的就行）
2. 把这个文件夹上传上去：
   ```bash
   cd cyber-shadow
   git init
   git add .
   git commit -m "init"
   git remote add origin https://github.com/你的用户名/仓库名.git
   git push -u origin main
   ```

### 第二步：导入到 Vercel

1. 打开 [vercel.com](https://vercel.com)，登录（用 GitHub 账号登录最方便）
2. 点击 **Add New Project**
3. 选择你刚才创建的 GitHub 仓库，点 **Import**
4. Framework Preset 选 **Other**，其他不用改
5. 点 **Deploy**

### 第三步：设置环境变量（关键！）

部署完成后：
1. 进入项目 → **Settings** → **Environment Variables**
2. 添加一条：
   - Name: `DEEPSEEK_API_KEY`
   - Value: `sk-你的DeepSeek Key`
3. 点 **Save**

### 第四步：重新部署

设置环境变量后需要重新部署一次：
- 进入 **Deployments** → 最新那条 → **Redeploy**

### 第五步：访问

Vercel 会给你一个 `xxx.vercel.app` 的域名，直接访问就好了。

## 本地开发

```bash
# 安装 Vercel CLI
npm i -g vercel

# 复制环境变量文件
cp .env.example .env
# 然后编辑 .env 填入你的 Key

# 本地启动（会模拟 Vercel 环境，包括 /api/ 路由）
vercel dev
```

访问 http://localhost:3000 即可。

## API 说明

`POST /api/chat`

```json
{
  "messages": [{ "role": "user", "content": "..." }],
  "system": "可选的 system prompt",
  "max_tokens": 800
}
```

Key 存在 Vercel 环境变量里，前端完全看不到。
