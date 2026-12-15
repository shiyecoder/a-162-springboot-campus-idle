# 基于SpringBoot+Vue的校园闲置交易系统的设计与实现

**项目编号** `A-162`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-162，基于SpringBoot+Vue的校园闲置交易系统的设计与实现」。具体材料以回复为准。

## 项目简介

**管理员（admin）**　系统管理、用户审核、商品审核、菜单/角色权限管理。

**普通用户（user）**　注册登录、发布闲置商品、浏览购买、收藏、留言等。

**可扩展角色**　通过角色管理 + 菜单分配实现动态权限菜单。

为管理员提供用户、商品、消息、订单、角色、轮播图等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　闲置发布、宿舍区品类筛选、议价与预约交易点、校内配送、交易评价、信用与曝光。

#### 核心功能

**公共模块（前后台共用）**

- **登录**　账号 + 密码登录，登录后区分管理员 / 普通用户跳转。
- **注册**　普通用户自行注册，需用户名唯一性校验。
- **个人信息**　修改基本信息（昵称、手机、邮箱、性别）、修改密码、上传头像（更新后右上角同步显示）。

**系统管理模块（管理员后台）**

- **顶部**　欢迎信息、用户数 / 商品数 / 订单数 / 留言数 4 个统计卡片。
- 列表（含分页、按用户名 / 手机号 / 状态搜索）。
- 新增、编辑、删除、启用/禁用、重置密码。
- 菜单管理（隐藏入口，但功能保留）。
- 树形展示菜单，支持目录 / 菜单 / 按钮三类。
- **字段**　菜单名、父菜单、路径、组件、图标、排序、类型、是否隐藏。
- 为角色分配菜单（树形勾选。隐藏 "菜单管理" 节点）。
- 新增 / 编辑 / 删除公告（标题、内容富文本/文本、发布人、发布时间）。

**业务模块（管理员后台）**

- 新增 / 编辑 / 删除分类（名称、图标图片、排序、状态）。
- 列表（分页 + 标题/分类/状态/审核状态搜索），缩略图。
- **商品审核**　通过 / 驳回（驳回需填写原因）。
- 列表（分页 + 订单号/买家/卖家/状态搜索）。
- 详情、修改订单状态（待付款 / 已付款 / 已发货 / 已完成 / 已取消）。

**用户前台模块**

- 左侧分类树，右侧商品列表（分页 + 关键字搜索 + 排序）。
- 立即购买、加入收藏、留言咨询。
- 发布闲置商品（标题、分类、价格、成色、图片上传、描述）。
- **我买到的（分页 + 状态搜索）**　付款、收货、取消。
- 我卖出的（分页 + 状态搜索）：发货。
- **列表（分页）**　取消收藏、跳转商品。
- 我收到的留言列表（分页）+ 回复。
- 修改资料、修改密码、上传头像。

全局异常处理 + 统一时间序列化（yyyy-MM-dd HH:mm:ss）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　标题 / 分类ID / 价格 / 原价 / 成色 / 封面 / 相册图片，逗号分隔 / 商品描述。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/02.jpg)

[![演示视频 01:35](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/03.jpg)
[![演示视频 01:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/04.jpg)

[![演示视频 02:03](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/05.jpg)
[![演示视频 02:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/06.jpg)

[![演示视频 02:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-162/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-162」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
