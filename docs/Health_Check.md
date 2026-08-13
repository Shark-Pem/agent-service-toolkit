# 健康检查

服务提供了健康检查接口，运维人员和部署平台可以通过该接口确认 API 服务是否正在正常运行。

## 请求方式

向 `/health` 发送 `GET` 请求：

```bash
curl http://localhost:8080/health
```

## 响应结果

服务正常时，接口返回：

```json
{
  "status": "ok"
}
```

## LangFuse 链路追踪

启用 LangFuse 链路追踪后，响应中还会显示服务是否成功连接到 LangFuse：

```json
{
  "status": "ok",
  "langfuse": "connected"
}
```

如果连接检查失败，`langfuse` 的值将显示为 `disconnected`。

## 身份认证

健康检查接口不需要 Bearer Token 身份认证。
