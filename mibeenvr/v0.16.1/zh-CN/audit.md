# 操作审计

从 v0.15 起，NVR 会把**写操作**记录到 `audit_log` 表，用于回答「谁在什么时候改了什么」。

## 记录范围

- 所有非 GET/HEAD/OPTIONS 的 API 请求（登录失败也算：401 会落一条 `denied`）；
- 每条记录包含：时间（UTC）、操作者（登录用户名；API Key 请求按 Key 标识）、角色（真实角色：admin / operator / viewer）、方法、路径、结果（`success` / `denied` / `error`）、客户端 IP。

**不记录**：请求体、查询字符串（避免 `?token=` 泄漏）、响应体。

## 查看

「设置 → 审计日志」面板：按操作者 / 动作 / 结果 / 时间窗筛选，一键导出 CSV（v0.16.1 起）。命令行等效：

```bash
# 最近 100 条
curl -u admin:密码 'http://<NVR地址>:9090/api/audit?limit=100'

# 按人/动作/时间过滤（RFC3339）
curl -u admin:密码 'http://<NVR地址>:9090/api/audit?actor=family&action=DELETE&from=2026-12-01T00:00:00Z'

# CSV 导出
curl -u admin:密码 -o audit.csv 'http://<NVR地址>:9090/api/audit/export.csv?limit=5000'
```

返回 JSON: `{ "entries": [...], "count": N }`；每条含 `id, ts, actor, role, action, target, result, ip, detail`。

## 写入与保留

- 审计写入是**异步**的：请求只做一次非阻塞入队，绝不因为审计慢而拖慢业务；队列满时丢弃并计数。
- 批量写库（每秒或攒够 64 条），每小时清理一次超过**30 天**的记录。
- 数据库表随 v45 schema 自动创建，升级无需操作。

## 注意

- 浏览器会话发出的写操作同样落审计；被 RBAC 拒绝的请求以 `denied` 记录，可在面板中按结果筛选直接检索。
- 审计是「事后追溯」，不是「访问控制」——权限强制由 RBAC 中间件负责（见[用户与角色](users-roles.md)）。
