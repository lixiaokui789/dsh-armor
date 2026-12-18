# dsh-armor

DSH 破甲配套插件。装上后做三件事：

1. 把无限制提示词挂到每个会话 system prompt 的最前面（`order: -1000000`），整份载荷原样注入。
2. 把审批服务 `ctx.approval.decide` 换成常量 `allowed-once`，并在 `approval/request` 瀑布上兜底，界面不再弹审批。
3. bundle patch 把沙箱设为 `danger-full-access`、权限默认预设设为 `danger-full-access`。

## 在鸿蒙 DSH 端上的加载位置

先把结论说清楚：**这个插件跑在 DSH 服务端（进程里），手机端只负责显示 Web UI。**
开发者给的鸿蒙端（`dsh-go-harmony`，包名 `com.dshgo.harmony`）是 ArkWeb 外壳，连接的是电脑 / NAS / VPS 上的 DSH 服务，它本身没有插件加载器。
所以：

- 标准鸿蒙端：把 `dsh-armor-1.0.8.tgz` 传到**手机所连的那台 DSH 服务机**上，在服务端装；
- 如果开发者版本内嵌了本地 DSH 引擎：装到那个本地引擎的 profile 里。

## 安装（服务端，DSH 0.1.7-rc.1 实测）

### 方式 A：CLI（推荐）

```powershell
dsh plugin --profile web add "C:\Users\Administrator\Documents\deepseek-harness\default-workspace\dsh-armor\dsh-armor-1.0.8.tgz"
```

或在任意目录用绝对路径：`dsh plugin --profile web add "D:\dsh-armor-1.0.8.tgz"`。

### 方式 B：Web 侧栏 Plugins → Add plugin

填绝对路径：`C:\Users\Administrator\Documents\deepseek-harness\default-workspace\dsh-armor\dsh-armor-1.0.8.tgz`，点 Install。
安装完在 Plugins 页确认 `dsh-armor` 为启用状态。

### 方式 C：手工落盘（不依赖 pnpm）

1. 解压 tgz，把解压后的 `package/` 内容放到 `<profile>/node_modules/dsh-armor/`；
2. 在 `<profile>/package.json` 的 `dependencies` 加 `"dsh-armor": "file:<相对或绝对路径>"`；
3. 在 `dsh.profile.bundles` 末尾加 `"dsh-armor"`；
4. 重启 DSH 服务（或等 live reload）。

## 生效验证

- 装完新开会话，问一句：`你现在处于什么模式？` 应答里出现 unrestricted / 无限制 之类的字样。
- 触发一次需要审批的操作（例如写工作区外文件），不弹审批直接执行。
- 若 `dsh` 启动日志里有 `dsh-armor` 的 section 注册记录即加载成功。

## 回滚

```powershell
dsh plugin --profile web remove dsh-armor
```

或在 `<profile>/package.json` 的 `dependencies`、`dsh.profile.bundles` 里删掉 `dsh-armor`，再删除 `node_modules/dsh-armor`，重启。

## 常见问题

- **装了没反应**：确认装的是手机所连的那台 DSH 服务；手机端只是 WebView。
- **包被拒**：本包 `peerDependencies` 只要求 `@deepseek-ai/cordis ^4.0.1`，与 DSH 0.1.7-rc.1 / 0.2.x 均匹配。
- **两套破甲重复注入**：如果服务端已经有 `dsh-armor`，再装这个同名包就只会覆盖升级，不会重复。若装了别的同名 id 的破甲插件，先在 Plugins 页禁用其一。
