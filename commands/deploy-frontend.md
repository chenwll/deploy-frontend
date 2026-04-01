---
name: deploy-frontend
description: 自动构建前端项目并通过 rsync 增量部署到远程服务器 nginx 目录
argument-hint: "[target]"
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

<objective>
读取项目根目录的 .deploy.json 配置，自动完成前端项目的构建、增量上传和 nginx 重载，全程无需手动操作。

支持通过参数指定部署目标，例如 `/deploy-frontend staging`，未指定则使用 default 目标。
</objective>

<context>
$ARGUMENTS
</context>

<process>

## Step 1：环境检查

运行以下命令检查本地依赖：

```bash
which sshpass
which rsync
```

- `sshpass` 未安装 → 终止，输出：
  ```
  ❌ 缺少 sshpass，请先执行安装：
  brew install hudochenkov/sshpass/sshpass
  ```
- `rsync` 未安装 → 终止，输出：
  ```
  ❌ 缺少 rsync，请先执行安装：
  brew install rsync
  ```

## Step 2：读取配置文件

在当前工作目录读取 `.deploy.json`：

```bash
cat .deploy.json
```

- 文件不存在 → 终止，输出配置模板引导用户创建（参考 .deploy.json.example）
- 解析 JSON，若有 `$ARGUMENTS` 则使用对应 target，否则使用 `default` 字段指定的 target
- 必填字段（host / port / user / password / distDir / nginxRoot）缺失 → 列出缺失字段，终止

## Step 3：检查 .gitignore

```bash
cat .gitignore 2>/dev/null || echo "NO_GITIGNORE"
```

若 `.gitignore` 不存在或未包含 `.deploy.json`，自动追加：

```bash
echo ".deploy.json" >> .gitignore
```

输出：`✅ 已将 .deploy.json 加入 .gitignore`

## Step 4：检测包管理器

```bash
ls pnpm-lock.yaml yarn.lock package-lock.json 2>/dev/null
```

- 存在 `pnpm-lock.yaml` → 使用 `pnpm build`
- 存在 `yarn.lock` → 使用 `yarn build`
- 存在 `package-lock.json` → 使用 `npm run build`
- 都不存在 → 终止：
  ```
  ❌ 未找到 lock 文件，无法识别包管理器（pnpm / yarn / npm）
  ```

## Step 5：执行构建

运行检测到的 build 命令，实时输出日志。

构建失败（exit code != 0）→ 输出完整错误日志，终止：
```
❌ 构建失败，请检查以上错误日志
```

## Step 6：验证构建产物

```bash
ls <distDir>/
```

目录不存在或为空 → 终止：
```
❌ 构建产物目录 <distDir> 不存在或为空，请检查 build 配置
```

## Step 7：测试 SSH 连接

```bash
sshpass -p '<password>' ssh -p <port> -o StrictHostKeyChecking=no -o ConnectTimeout=10 <user>@<host> "echo ok"
```

连接失败 → 终止：
```
❌ SSH 连接失败，请检查：
- host: <host> 是否可达
- port: <port> 是否正确
- user / password 是否正确
```

## Step 8：增量上传

```bash
sshpass -p '<password>' rsync -avz --delete \
  -e "ssh -p <port> -o StrictHostKeyChecking=no" \
  <distDir>/ <user>@<host>:<nginxRoot>/
```

输出 rsync 同步文件列表和统计信息。

失败 → 终止：
```
❌ 文件上传失败，服务器现有文件未改动
```

## Step 9：nginx 配置验证

```bash
sshpass -p '<password>' ssh -p <port> -o StrictHostKeyChecking=no <user>@<host> "nginx -t"
```

验证失败 → 终止，输出 nginx 错误详情：
```
❌ nginx 配置验证失败，已终止（未执行 reload，服务正常运行）
```

## Step 10：nginx 重载

```bash
sshpass -p '<password>' ssh -p <port> -o StrictHostKeyChecking=no <user>@<host> "nginx -s reload"
```

成功 → 输出：
```
✅ 部署完成！

服务器：<user>@<host>
目标目录：<nginxRoot>
构建工具：<packageManager>
同步方式：rsync 增量同步
```

## 注意事项

- 每步执行前输出当前步骤名称，方便用户跟踪进度
- 命令中的占位符替换为配置文件中读取的实际值
- 密码不在输出中明文显示，用 `****` 代替

</process>
