# 若依管理系统后端项目 (RuoYi-Vue-SpringBoot3)

## 项目概述

若依管理系统后端项目是一个基于Spring Boot 3构建的企业级后台管理系统后端框架。本项目采用微服务架构设计，提供RESTful API接口，为前端应用提供稳定可靠的后端服务支持。项目使用Spring Security + JWT实现安全认证，支持多终端访问和数据权限控制。

## 技术栈

### 核心框架
- **Spring Boot 3.5.4** - 微服务框架
- **Spring Security 6.x** - 安全框架
- **Spring MVC** - Web框架
- **Spring Data JPA** - 数据持久层

### 数据库相关
- **MySQL 8.2.0** - 关系型数据库
- **MyBatis 3.0.4** - ORM框架
- **PageHelper 2.1.1** - 分页插件
- **Druid 1.2.23** - 数据库连接池

### 认证授权
- **JWT 0.9.1** - JSON Web Token
- **Spring Security** - 安全框架
- **Redis** - 缓存（如需）

### 工具库
- **Apache POI 4.1.2** - Excel处理
- **FastJSON 2.0.58** - JSON处理
- **Velocity 2.3** - 模板引擎
- **Oshi 6.8.3** - 系统信息监控
- **Apache Commons IO 2.19.0** - IO工具

### API文档
- **SpringDoc 2.8.9** - OpenAPI文档生成

## 项目模块结构

```
RuoYi-Vue-SpringBoot3/
├── ruoyi-admin/           # 后台服务启动模块
├── ruoyi-common/          # 通用工具模块
├── ruoyi-framework/      # 框架核心模块
├── ruoyi-system/         # 系统管理模块
├── ruoyi-quartz/         # 定时任务模块
├── ruoyi-generator/      # 代码生成模块
├── sql/                  # 数据库脚本
├── doc/                  # 项目文档
├── pom.xml              # 父级POM配置
├── ry.sh/ry.bat         # 启动脚本
└── README.md            # 项目说明文档
```

## 模块说明

### 1. ruoyi-admin
**后台服务启动模块**
- 应用程序入口类
- 主配置文件
- 启动类配置
- 系统启动初始化

### 2. ruoyi-common
**通用工具模块**
- 通用工具类
- 日期工具
- 字符串工具
- 加密解密工具
- 文件上传下载
- HTTP客户端
- 线程池配置

### 3. ruoyi-framework
**框架核心模块**
- 安全配置
- 认证授权
- 数据权限
- 多租户支持
- 缓存配置
- 日志配置
- 异常处理
- 跨域配置

### 4. ruoyi-system
**系统管理模块**
- 用户管理
- 角色管理
- 菜单管理
- 部门管理
- 岗位管理
- 字典管理
- 参数管理
- 通知公告
- 操作日志
- 登录日志
- 在线用户
- 定时任务
- 服务监控
- 缓存监控

### 5. ruoyi-quartz
**定时任务模块**
- Quartz调度器配置
- 任务执行器
- 任务日志记录
- 动态任务管理

### 6. ruoyi-generator
**代码生成模块**
- 数据库表结构读取
- 代码模板引擎
- 前后端代码生成
- CRUD生成
- 支持多种模板

## 数据库设计

### 核心表结构

#### 1. 用户相关表
- `sys_user` - 用户信息表
- `sys_role` - 角色信息表
- `sys_post` - 岗位信息表
- `sys_dept` - 部门信息表

#### 2. 权限相关表
- `sys_menu` - 菜单权限表
- `sys_role_menu` - 角色菜单关联表
- `sys_user_role` - 用户角色关联表
- `sys_user_dept` - 用户部门关联表

#### 3. 系统配置表
- `sys_config` - 系统参数配置表
- `sys_dict_type` - 字典类型表
- `sys_dict_data` - 字典数据表

#### 4. 日志相关表
- `sys_oper_log` - 操作日志表
- `sys_login_log` - 登录日志表
- `sys_job_log` - 任务日志表

#### 5. 在线用户表
- `sys_user_online` - 在线用户表

## 核心功能

### 1. 用户认证与授权
```java
// JWT Token生成
String token = JwtUtil.generateToken(username);

// 权限验证
PermissionUtils.hasPermission("system:user:list");
```

### 2. 数据权限控制
```java
@DataScope(deptAlias = "d")
public List<User> selectUserList(User user) {
    return userMapper.selectUserList(user);
}
```

### 3. 操作日志记录
```java
@Log(title = "用户管理", businessType = BusinessType.INSERT)
public int insertUser(User user) {
    return userMapper.insertUser(user);
}
```

### 4. 定时任务执行
```java
@Scheduled(cron = "0 0/5 * * * ?")
public void test() {
    // 定时执行任务
}
```

### 5. 代码生成
```java
// 根据表名生成代码
GenTable genTable = genTableService.selectGenTableByName(tableName);
List<GenTableColumn> tableColumns = genTableService.selectDbTableColumnsByName(tableName);
```

## 快速开始

### 环境要求
- JDK 17+
- Maven 3.6+
- MySQL 8.0+
- Redis 6.0+ (可选)

### 数据库初始化
```sql
-- 执行sql目录下的数据库脚本
mysql -u root -p < sql/ruoyi.sql
```

### 项目启动
#### 方式一：使用启动脚本
```bash
# Linux/Mac
./ry.sh start

# Windows
ry.bat
```

#### 方式二：Maven启动
```bash
# 编译项目
mvn clean install -DskipTests

# 启动应用
cd ruoyi-admin
mvn spring-boot:run
```

#### 方式三：IDE启动
1. 导入项目到IDE
2. 运行 `RuoYiApplication` 主类
3. 访问地址：http://localhost:8080

### 默认账户
- 账号：admin
- 密码：admin123

## 配置说明

### application.yml
```yaml
# 服务器配置
server:
  port: 8080
  servlet:
    context-path: /

# 数据源配置
spring:
  datasource:
    type: com.alibaba.druid.pool.DruidDataSource
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/ruoyi?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
    username: root
    password: 123456

# JWT配置
jwt:
  # 密钥
  secret: abcdefghijklmnopqrstuvwxyz
  # 有效期（小时）
  expireTime: 24
```

### 自定义配置
在 `ruoyi-config` 表中添加系统配置项。

## API接口

### 统一响应格式
```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {}
}
```

### 核心接口
```
# 用户管理接口
GET    /system/user/list          # 用户列表
POST   /system/user               # 新增用户
PUT    /system/user/{userId}      # 修改用户
DELETE /system/user/{userId}      # 删除用户

# 角色管理接口
GET    /system/role/list          # 角色列表
POST   /system/role               # 新增角色
PUT    /system/role/{roleId}      # 修改角色
DELETE /system/role/{roleId}      # 删除角色

# 菜单管理接口
GET    /system/menu/list          # 菜单列表
GET    /system/menu/tree          # 菜单树
POST   /system/menu               # 新增菜单
PUT    /system/menu/{menuId}      # 修改菜单
DELETE /system/menu/{menuId}      # 删除菜单

# 部门管理接口
GET    /system/dept/list          # 部门列表
POST   /system/dept               # 新增部门
PUT    /system/dept/{deptId}      # 修改部门
DELETE /system/dept/{deptId}      # 删除部门
```

## 安全机制

### 1. 认证流程
1. 用户登录获取Token
2. 请求头携带Token：`Authorization: Bearer {token}`
3. 服务端验证Token有效性

### 2. 授权机制
- 基于角色的访问控制（RBAC）
- 数据权限控制
- 按钮级权限控制

### 3. 安全配置
- 密码加密存储
- 防止SQL注入
- XSS攻击防护
- CSRF防护
- 请求限流

## 性能优化

### 1. 数据库优化
- 使用Druid连接池监控
- PageHelper分页查询
- 索引优化
- 查询缓存

### 2. 接口优化
- 异步处理
- 缓存机制
- 压缩传输
- 连接池优化

### 3. JVM调优
```bash
# JVM参数配置
-Dname=ruoyi-admin -Xms512m -Xmx1024m -XX:MetaspaceSize=128m -XX:MaxMetaspaceSize=512m
```

## 监控运维

### 1. 系统监控
- CPU使用率监控
- 内存使用监控
- 磁盘空间监控
- JVM堆栈监控

### 2. 接口监控
- 接口调用统计
- 响应时间监控
- 错误率统计
- 接口文档自动生成

### 3. 日志管理
- 操作日志记录
- 错误日志记录
- 访问日志记录
- 日志分级管理

## 部署方案

### 1. 开发环境
```bash
# 直接运行
mvn spring-boot:run
```

### 2. 测试环境
```bash
# 打包部署
mvn clean package
java -jar ruoyi-admin.jar
```

### 3. 生产环境
```bash
# 使用启动脚本
./ry.sh start

# 使用systemd服务
sudo systemctl start ruoyi
```

### Docker部署
```dockerfile
FROM openjdk:17-jre-slim
COPY target/ruoyi-admin.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## 开发规范

### 1. 代码规范
- 遵循阿里巴巴Java开发规范
- 使用统一的代码模板
- 统一的异常处理
- 统一的返回格式

### 2. 命名规范
- 包名：com.ruoyi.xxx
- 类名：PascalCase
- 方法名：camelCase
- 变量名：camelCase
- 常量名：UPPER_CASE

### 3. 数据库规范
- 表名：小写加下划线
- 字段名：小写加下划线
- 主键：id
- 创建时间：create_time
- 更新时间：update_time

### 4. 接口规范
- RESTful API设计
- 统一响应格式
- 接口文档注释
- 参数验证规则

## 常见问题

### 1. 数据库连接失败
检查数据库配置，确保：
- 数据库服务启动
- 用户名密码正确
- 网络连通性
- 驱动版本兼容

### 2. 跨域问题
在 `ruoyi-config` 表中添加：
```
config_name: sys.cors.enabled
config_key: 1
config_type: Y
config_value: 1
```

### 3. Redis连接失败
如需使用Redis，检查：
- Redis服务启动
- 连接配置正确
- 依赖包导入

### 4. 定时任务不执行
检查：
- Quartz配置
- 任务类注解
- 调度器状态
- 线程池配置

## 技术支持

- 项目地址：https://gitee.com/y_project/RuoYi-Vue
- 演示地址：http://vue.ruoyi.vip
- 文档地址：http://doc.ruoyi.vip
- 交流群：QQ群（详见README）

---

**注意：** 本文档基于若依管理系统 v3.9.0 版本编写，基于SpringBoot 3技术栈。随着项目版本更新，部分内容可能会有所调整。建议参考最新版本的官方文档获取准确信息。