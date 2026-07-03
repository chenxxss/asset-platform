# 设计院数据资产保护平台

## 简介
鼎筑建筑设计研究院数据资产保护平台 —— L1 Web 管理端

## 技术栈
- Nginx + PHP 8.3 (FPM)
- Laravel 11
- MySQL 8.0 MGR
- Samba 文件共享

## 目录结构
```
asset-platform/
├── app/                # 应用核心代码（Controllers、Providers 等）
├── bootstrap/          # 框架引导文件
├── config/             # 配置文件
├── database/           # 数据库迁移与填充
├── public/             # Web 入口和静态资源
├── resources/          # 视图、语言文件、前端资源
├── routes/             # 路由定义
├── storage/            # 日志、缓存、编译后的 Blade 模板
├── .env.example        # 环境配置模板
├── composer.json       # PHP 依赖定义
└── package.json        # Node.js 依赖定义
```

## 开发环境要求
- PHP >= 8.2
- Composer
- Node.js + NPM
- MySQL 8.0

## 本地启动
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install && npm run dev
```
