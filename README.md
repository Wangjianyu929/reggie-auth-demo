# 瑞吉外卖 · 注册登录教学示例

Spring Boot 3 + MyBatis + MySQL + JWT + BCrypt 的注册登录示例，包含：

- 管理端账号密码登录
- 用户端手机号 + 验证码登录，首次登录自动注册
- 验证码使用 `SecureRandom` 生成 6 位随机数，5 分钟有效，只打印到服务端日志
- 登录失败限制：同一账号 5 分钟内失败 5 次锁定 5 分钟
- JWT 管理端 / 用户端双密钥隔离

## 源码

源码打包在 [`reggie-auth-demo.zip`](./reggie-auth-demo.zip)，下载后解压，用 IDEA 打开目录，运行 `AuthApplication`。

## 运行前

1. 启动 MySQL，执行 `sql/auth.sql`
2. 配置环境变量 `DB_USERNAME` / `DB_PASSWORD`（默认 `root / 123456`）
3. 按需配置 `JWT_ADMIN_SECRET` / `JWT_USER_SECRET`
4. 运行后访问 `http://localhost:8090/`

演示账号：`admin / 123456`。

> 验证码不再返回前端，发送后查看服务端控制台或 `logs/auth-demo.log`。
