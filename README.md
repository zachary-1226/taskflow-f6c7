# Taskflow

一款极简、高效且功能完备的个人任务管理与规划系统。基于 React 前端与 Django 后端构建，支持用户认证、待办事项 CRUD 交互以及暗黑/明亮主题切换，帮助你高效管理日常工作与生活事务。

## 如何运行

### 后端运行方式

1. 确保已安装 Python 环境，进入 `backend` 目录，安装相关依赖：
   ```bash
   pip install -r requirements.txt
   ```
2. 运行数据库迁移：
   ```bash
   python todo_service.py migrate
   ```
3. 启动本地服务：
   ```bash
   python todo_service.py runserver 8000
   ```

### 前端运行方式

1. 进入 `frontend` 目录，安装依赖：
   ```bash
   npm install
   ```
2. 启动前端开发服务器：
   ```bash
   npm start
   ```
