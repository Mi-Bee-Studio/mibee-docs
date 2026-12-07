# 用户与角色

从 v0.15 起支持多用户与三种角色。**没有配置 `auth.users` 时行为与旧版完全一致**：原有 `auth.username / password_hash` 自动视为一个 admin。

## 配置

```yaml
auth:
  # 旧字段可保留（作为兼容入口）；一旦配置 users，以 users 为准
  users:
    - username: admin
      password_hash: "$2a$10$..."   # mibee-nvr hash-password "新密码" 生成
      role: admin
    - username: family
      password_hash: "$2a$10$..."
      role: viewer
    - username: ops
      password_hash: "$2a$10$..."
      role: operator
```

生成 hash：

```bash
mibee-nvr hash-password '你的密码'
```

`auth.users` 中的账号必须使用 `password_hash`（不支持明文 `password`）。

## 角色矩阵

| 能力 | viewer | operator | admin |
|---|---|---|---|
| 直播 / 回放 / 下载（GET） | ✅ | ✅ | ✅ |
| 相机增删改、启停、PTZ、预置点、重发现、门铃应答、通知测试 | ❌ | ✅ | ✅ |
| 删除录像、清理、存储迁移、设置、API key、P2P、许可、备份恢复、审计 | ❌ | ❌ | ✅ |

- 写操作**默认 admin**：新加的路由即使忘了归类，也只会更严，不会默认放行。
- **审计、设置、备份、P2P、许可、诊断包**属于管理面：即使是 GET 也要求 admin，viewer 读同样 403。
- `mbv_` API key（Vision / Home Assistant）保持 **admin 等价**，不受角色影响。
- 分享用的 `mbviewer_` 会话仍是只读、按相机授权。

## 审计

审计日志的 `role` 字段现在记录真实角色；被 RBAC 拒绝的写请求会以 `denied` 落库，actor 为登录用户名（会话请求记为 `session`）。

## Web 管理界面（v0.16.1 起）

「设置 → 用户与权限」面板支持在线增删用户、分配角色与改密——免重启，改动即时生效；修改密码会立即使该账号的全部会话 token 失效。内置保护：不能删除或降级最后一名管理员，不能删除当前登录账号。

YAML 手工编辑同样即时生效（配置热加载，无需重启）。前端按角色隐藏无权入口（非 admin 不渲染用户/审计/备份分区），后端 403 双重兜底。

仍无按相机/分组粒度的内部账号权限——`mbviewer_` 的按相机白名单语义尚未推广到内部账号。
