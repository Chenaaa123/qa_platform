# Flask 问答平台项目

本项目是基于 Flask 的简易问答平台示例，涵盖账号注册登录、邮件验证码、问题发布、回答发布与列表/搜索等核心功能

## 技术栈
- 后端框架：Flask
- ORM/数据库：Flask‑SQLAlchemy → MySQL（PyMySQL 驱动）
- 数据迁移：Flask‑Migrate（Alembic）
- 表单校验：WTForms
- 邮件发送：Flask‑Mail（QQ 邮箱 SMTP）
- 前端：Jinja2 模板 + Bootstrap 4 + jQuery


## 目录结构
```text
zhiliaooa/
  app.py                    # 应用入口，注册配置、蓝图、扩展与请求钩子
  config.py                 # 配置（数据库、邮箱、SECRET_KEY 等）
  exts.py                   # 扩展单例（db、mail），解决循环引用
  models.py                 # 数据模型：User/EmailCaptcha/Question/Answer
  decorators.py             # 自定义装饰器，如 login_required
  blueprints/
    __init__.py
    auth.py                 # 认证相关：注册、登录、退出、邮件验证码
    qa.py                   # 问答相关：首页、发布问题、详情、回答、搜索
    forms.py                # WTForms 表单与自定义校验
  migrations/               # 数据库迁移（Flask-Migrate/Alembic）
  static/                   # 静态资源（Bootstrap、jQuery、样式、图片、JS）
  templates/                # Jinja2 模板（base/index/detail/login/register 等）
```

## 项目部分展示

我的博客: https://blog.csdn.net/weixin_57467129/article/details/140471549?spm=1001.2014.3001.5501

### 登录

![img](https://i-blog.csdnimg.cn/direct/46c6177051b34706b904e28efd2d159b.png)

### 注册

![img](https://i-blog.csdnimg.cn/direct/97a2a3ef3a3d4880a47b7fe6390652f3.png)

### 首页

![img](https://i-blog.csdnimg.cn/direct/aa6af28d4ae946f9baa219eb69c9a37b.png)

### 评论

![img](https://i-blog.csdnimg.cn/direct/ec598a90ff93401f98c40f2c8c7cdc50.png)

### 搜索

![img](https://i-blog.csdnimg.cn/direct/372a525279e94a5281daac4bfe979931.png)

### 发布问答

![img](https://i-blog.csdnimg.cn/direct/0f77563dda3b48948a2d01d423055e52.png)

