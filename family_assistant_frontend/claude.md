# 若依管理系统前端项目 (RuoYi-Vue3)

## 项目概述

若依管理系统前端项目是一个基于现代前端技术栈构建的企业级后台管理系统前端框架。本项目采用Vue3 + Element Plus + Vite的技术组合，为开发者提供了一个功能完善、易于扩展的后台管理解决方案。

## 技术栈

### 核心技术
- **Vue 3.5.16** - 渐进式JavaScript框架
- **Element Plus 2.10.7** - Vue3 UI组件库
- **Vite 6.3.5** - 下一代前端构建工具
- **Pinia 3.0.2** - Vue状态管理库

### 主要依赖
- **@element-plus/icons-vue 2.3.1** - Element Plus图标库
- **Vue Router 4.5.1** - Vue官方路由管理器
- **Axios 1.9.0** - HTTP客户端
- **ECharts 5.6.0** - 数据可视化图表库
- **js-cookie 3.0.5** - Cookie操作库
- **JSEncrypt 3.3.2** - RSA加密库
- **VueUse 13.3.0** - Vue组合式API工具集

### 开发工具
- **Sass-embedded 1.89.1** - CSS预处理器
- **Vite-plugin-compression 0.5.1** - Gzip压缩插件
- **Vite-plugin-svg-icons 2.0.1** - SVG图标插件

## 项目结构

```
RuoYi-Vue3/
├── public/              # 静态资源
├── src/                 # 源代码
│   ├── api/            # API接口
│   ├── assets/          # 资源文件
│   ├── components/     # 公共组件
│   ├── hooks/          # 组合式API
│   ├── layout/         # 布局组件
│   ├── router/         # 路由配置
│   ├── stores/         # Pinia状态管理
│   ├── utils/          # 工具函数
│   ├── views/          # 页面组件
│   ├── App.vue         # 根组件
│   └── main.js         # 入口文件
├── vite/               # Vite配置目录
├── vite.config.js      # Vite配置文件
├── package.json        # 项目依赖配置
└── README.md           # 项目说明文档
```

## 内置功能模块

### 1. 用户管理
- 用户信息维护
- 用户角色分配
- 用户状态管理
- 用户导入导出

### 2. 部门管理
- 组织架构树形展示
- 部门层级管理
- 部门数据权限

### 3. 岗位管理
- 岗位信息配置
- 岗位权限设置
- 岗位状态管理

### 4. 菜单管理
- 菜单动态配置
- 按钮权限标识
- 菜单图标管理
- 菜单排序调整

### 5. 角色管理
- 角色权限分配
- 数据范围控制
- 角色菜单关联

### 6. 字典管理
- 系统字典维护
- 字典类型管理
- 字典数据配置

### 7. 参数管理
- 系统参数配置
- 动态参数调整
- 参数分组管理

### 8. 通知公告
- 公告信息发布
- 公告状态管理
- 公告定时发布

### 9. 操作日志
- 用户操作记录
- 异常日志捕获
- 日志查询分析

### 10. 登录日志
- 登录成功记录
- 登录失败记录
- 异常登录监控

### 11. 在线用户
- 在线用户监控
- 用户踢下线
- 会话管理

### 12. 定时任务
- 任务调度管理
- 任务执行日志
- Cron表达式配置

### 13. 代码生成
- 前端代码生成
- 后端代码生成
- 数据库脚本生成
- CRUD一键生成

### 14. 系统监控
- 服务状态监控
- 性能指标监控
- 系统资源监控

### 15. 缓存监控
- 缓存状态查看
- 缓存命令统计
- 缓存清理管理

## 快速开始

### 环境要求
- Node.js >= 16
- npm >= 8 或 yarn >= 1.22

### 安装步骤
```bash
# 克隆项目
git clone https://gitee.com/y_project/RuoYi-Vue3.git

# 进入项目目录
cd RuoYi-Vue3

# 安装依赖
npm install --registry=https://registry.npmmirror.com
# 或
yarn --registry=https://registry.npmmirror.com

# 启动开发服务器
npm run dev
# 或
yarn dev

# 构建生产环境
npm run build:prod

# 构建测试环境
npm run build:stage
```

### 开发服务器
启动后访问地址：http://localhost:80

## 配置说明

### 环境配置
项目支持三种环境配置：
- `.env.development` - 开发环境
- `.env.production` - 生产环境
- `.env.staging` - 测试环境

### 代理配置
开发环境下可配置代理到后端API服务。

## 权限设计

### 动态路由
系统支持基于用户角色动态加载路由菜单。

### 权限标识
采用细粒度权限控制，支持按钮级别的权限控制。

### 数据权限
支持按部门、个人、自定义等数据范围权限控制。

## 特色功能

### 1. 响应式设计
- 支持PC端、平板、手机端自适应
- Element Plus组件完全响应式

### 2. 主题定制
- 支持动态切换主题
- 自定义主题色彩
- 暗色主题支持

### 3. 国际化
- 多语言支持
- 动态语言切换
- 按需加载语言包

### 4. 组件封装
- 封装常用业务组件
- 组件化开发模式
- 统一的设计规范

### 5. 开发工具
- Vite热更新
- TypeScript支持（如有配置）
- ESLint代码规范

## 部署说明

### 生产环境构建
```bash
npm run build:prod
```

构建文件输出到 `dist` 目录，可直接部署到Web服务器。

### Nginx配置示例
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/dist;
    index index.html;

    # 处理SPA路由
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API代理
    location /api/ {
        proxy_pass http://backend-server:8080/;
    }
}
```

## 开发规范

### 代码风格
- 使用ESLint + Prettier统一代码风格
- 遵循Vue3组合式API最佳实践
- 组件命名采用PascalCase

### Git提交规范
采用Angular提交规范：
- feat: 新功能
- fix: 修复bug
- docs: 文档更新
- style: 代码格式调整
- refactor: 代码重构
- test: 测试相关
- chore: 构建过程或辅助工具的变动

## 常见问题

### 1. 依赖安装失败
确保网络连接正常，可尝试使用淘宝镜像源：
```bash
npm config set registry https://registry.npmmirror.com
```

### 2. 热更新不生效
检查 `vite.config.js` 配置，确保正确的监听配置。

### 3. 跨域问题
开发环境下可配置代理或使用 CORS 插件。

## 联系方式

- 项目地址：https://gitee.com/y_project/RuoYi-Vue
- 演示地址：http://vue.ruoyi.vip
- 文档地址：http://doc.ruoyi.vip

## 技术支持

若依项目提供完善的技术支持，包括：
- 详细的使用文档
- 示例代码
- 社区支持
- 问题反馈机制

---

**注意：** 本文档基于若依管理系统 v3.9.0 版本编写，随着项目版本更新，部分内容可能会有所调整。建议参考最新版本的官方文档获取准确信息。