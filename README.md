# deploy-frontend

一个用于前端项目自动部署的 Claude Code Skill。

在项目里配置好服务器信息，直接说"帮我部署前端项目"，剩下的事情交给它：自动构建、上传到服务器、重载 nginx。

## 前置条件

本地需要安装 sshpass 和 rsync：

```bash
brew install hudochenkov/sshpass/sshpass
brew install rsync
```

## 安装

把 `commands/deploy-frontend.md` 复制到 Claude Code 的全局命令目录：

```bash
cp commands/deploy-frontend.md ~/.claude/commands/deploy-frontend.md
```

## 配置

在前端项目根目录创建 `.deploy.json`，参考 `.deploy.json.example`：

```json
{
  "version": "1.0",
  "default": "production",
  "targets": {
    "production": {
      "server": {
        "host": "your-server-ip",
        "port": 22,
        "user": "root",
        "password": "your-password"
      },
      "local": {
        "distDir": "dist"
      },
      "remote": {
        "nginxRoot": "/var/www/html/your-project"
      }
    }
  }
}
```

多个项目或多台服务器，在 `targets` 里加对应的 key 就行。

`.deploy.json` 包含密码，记得加入 `.gitignore`（skill 会自动检查并追加）。

## 使用

```
帮我部署前端项目
```

或者指定目标：

```
帮我部署到 staging
```

也可以直接用命令：

```
/deploy-frontend
/deploy-frontend staging
```

## 部署流程

1. 检查本地依赖（sshpass / rsync）
2. 读取 `.deploy.json` 配置
3. 检测包管理器（pnpm / yarn / npm）
4. 执行构建
5. 验证构建产物
6. SSH 连接测试
7. rsync 增量上传
8. nginx -t 验证
9. nginx -s reload

任意步骤失败都会终止，不会影响服务器上正在运行的版本。

## 目录结构

```
upload_front_skills/
├── README.md
├── .deploy.json.example
└── commands/
    └── deploy-frontend.md
```
