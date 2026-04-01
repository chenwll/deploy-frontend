# PRD：前端自动部署 Skill

## 一、概述

| 项目 | 说明 |
|------|------|
| Skill 名称 | `deploy-frontend` |
| 触发方式 | 用户说"帮我部署前端项目"或输入 `/deploy-frontend` |
| 目标 | 一条指令完成 构建 → 连接服务器 → 增量上传 → nginx 验证重载 全流程 |

---

## 二、技术选型

| 项目 | 决策 | 原因 |
|------|------|------|
| 认证方式 | 用户名 + 密码 | 当前服务器配置 |
| SSH 工具 | sshpass + rsync | 支持非交互式密码传入，rsync 原生增量同步 |
| 同步方式 | rsync 增量同步 | 只传变化文件，速度快 |
| 包管理器 | 自动检测 | 兼容 pnpm / yarn / npm |
| 多项目支持 | targets 结构 | 当前单项目，未来可扩展多项目多服务器 |
| 安全 | .gitignore | .deploy.json 自动加入 .gitignore，防止密码提交 |
| nginx 权限 | root 直接执行 | 无需 sudo |

---

## 三、文件结构

```
项目根目录/
├── .deploy.json        # 部署配置文件（加入 .gitignore）
├── .gitignore          # 需包含 .deploy.json
└── dist/               # 构建产物目录（由 build 命令生成）

~/.claude/commands/
└── deploy-frontend.md  # Skill 文件
```

---

## 四、配置文件设计（.deploy.json）

```json
{
  "version": "1.0",
  "default": "production",
  "targets": {
    "production": {
      "server": {
        "host": "192.168.1.100",
        "port": 22,
        "user": "root",
        "password": "your-password"
      },
      "local": {
        "distDir": "dist"
      },
      "remote": {
        "nginxRoot": "/var/www/html/my-project"
      }
    }
  }
}
```

**扩展多项目示例：**

```json
{
  "version": "1.0",
  "default": "production",
  "targets": {
    "production": { "..." },
    "staging": {
      "server": {
        "host": "staging-server-ip",
        "port": 22,
        "user": "root",
        "password": "staging-password"
      },
      "local": {
        "distDir": "dist"
      },
      "remote": {
        "nginxRoot": "/var/www/html/staging"
      }
    }
  }
}
```

用户可通过 `/deploy-frontend staging` 指定目标，默认使用 `default` 字段。

---

## 五、完整执行流程

```
Step 1  环境检查
        ├─ 检查本地是否安装 sshpass
        │   └─ 未安装 → 提示执行：brew install hudochenkov/sshpass/sshpass → 终止
        └─ 检查本地是否安装 rsync
            └─ 未安装 → 提示执行：brew install rsync → 终止

Step 2  读取配置
        ├─ 查找项目根目录的 .deploy.json
        ├─ 文件不存在 → 引导用户创建，输出模板内容 → 终止
        ├─ 读取 default target（或用户指定 target）
        └─ 必填字段缺失 → 输出缺失字段提示 → 终止

Step 3  检测包管理器
        ├─ 存在 pnpm-lock.yaml   → 使用 pnpm build
        ├─ 存在 yarn.lock        → 使用 yarn build
        ├─ 存在 package-lock.json → 使用 npm run build
        └─ 都不存在 → 提示无法识别包管理器 → 终止

Step 4  执行构建
        ├─ 运行对应 build 命令
        └─ 构建失败（exit code != 0）→ 输出错误日志 → 终止

Step 5  验证构建产物
        ├─ 检查 distDir 目录是否存在
        ├─ 检查目录是否为空
        └─ 异常 → 提示构建产物不存在或为空 → 终止

Step 6  SSH 连接测试
        ├─ 使用 sshpass 测试 SSH 连通性
        ├─ 连接失败 → 输出具体错误（密码错误 / 网络不通 / 端口问题）→ 终止
        └─ 连接成功 → 继续

Step 7  增量上传
        ├─ 执行命令：
        │   sshpass -p <password> rsync -avz --delete \
        │     -e "ssh -p <port> -o StrictHostKeyChecking=no" \
        │     <distDir>/ <user>@<host>:<nginxRoot>/
        ├─ 输出同步文件列表和统计信息
        └─ 上传失败 → 终止，服务器现有文件保持不变

Step 8  nginx 配置验证
        ├─ SSH 执行：nginx -t
        ├─ 验证失败 → 输出错误详情 → 终止（不执行 reload，避免服务中断）
        └─ 验证通过 → 继续

Step 9  nginx 重载
        ├─ SSH 执行：nginx -s reload
        └─ 成功 → 输出部署完成提示
```

---

## 六、错误处理策略

| 阶段 | 错误场景 | 处理方式 |
|------|----------|----------|
| 环境检查 | sshpass / rsync 未安装 | 输出安装命令，终止 |
| 读取配置 | .deploy.json 不存在 | 输出配置模板，引导创建，终止 |
| 读取配置 | 必填字段缺失 | 列出缺失字段，终止 |
| 包管理器检测 | 无 lock 文件 | 提示无法识别，终止 |
| 构建 | 命令执行失败 | 打印完整错误日志，终止 |
| 构建产物 | dist 目录为空 | 提示异常，终止 |
| SSH 连接 | 认证失败 | 提示检查密码和 host，终止 |
| 增量上传 | rsync 失败 | 终止，服务器文件不变 |
| nginx -t | 配置有误 | 输出错误，不执行 reload，终止 |
| nginx reload | 重载失败 | 输出错误日志 |

---

## 七、安全说明

- `.deploy.json` 包含明文密码，**必须加入 `.gitignore`**
- Skill 在首次运行时检查 `.gitignore` 是否包含 `.deploy.json`，若未包含则自动追加
- 建议服务器单独创建部署用户并限制权限（当前使用 root，后续可优化）

---

## 八、本地依赖

| 工具 | 用途 | 安装命令 |
|------|------|----------|
| sshpass | 非交互式 SSH 密码传入 | `brew install hudochenkov/sshpass/sshpass` |
| rsync | 增量文件同步 | `brew install rsync`（macOS 自带旧版，建议更新） |

---

## 九、Skill 文件位置

```
~/.claude/commands/deploy-frontend.md
```

用户触发方式：
- 输入 `/deploy-frontend`
- 说"帮我部署前端项目"
- 说"帮我部署到 staging"（指定 target）

---

## 十、后续可扩展方向

- 支持 SSH 密钥认证（替代密码，更安全）
- 部署前自动备份服务器现有文件
- 部署完成后发送通知（钉钉 / 企业微信 / Slack）
- 支持多目标并行部署
- 部署历史记录
