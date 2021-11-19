# 1. 服务划分
## 1.1. pf-auth：认证服务
* 调用pf-system进行用户认证，并颁发token；
* 内置提供oauth、等认证接口（spring-security）；
* 提供单点登录操作，保存springRedisSession；
## 1.2. pf-gateway：网关服务
* 根据token(解析角色编码)进行授权
## 1.3. pf-system：
* 组织架构维护
* 授权矩阵相关
* 在线开发相关
## 1.4. pf-system-provider(未开发)
* 内置api（_给pf-component提供_）
# 2. 开发集成
## 2.1. pom依赖：pf-system-provider

