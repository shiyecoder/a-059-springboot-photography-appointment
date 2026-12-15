# 基于SpringBoot+Vue的亲子摄影预约管理系统设计与实现

**项目编号** `A-059`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-059，基于SpringBoot+Vue的亲子摄影预约管理系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统为亲子摄影门店提供预约管理解决方案，基于 Spring Boot + Vue3 + MySQL 开发，采用 B/S 架构。系统涵盖管理员、摄影师、客户、前台接待四类角色，实现从套餐浏览、在线预约、订单管理到评价反馈的完整业务闭环。

**场景列表**　场景名称、场景图片、场景描述、容纳人数、状态。

**功能范围覆盖**　摄影套系管理、摄影师与档期、在线预约下单、档期冲突校验、选片与精修进度、订单与支付。

#### 适用角色

- **管理员**　系统最高权限，管理所有业务数据、用户、基础信息、公告等。
- **摄影师**　查看分配的预约订单、录入拍摄记录、管理个人排班。
- **客户**　浏览套餐、在线预约、提交拍摄需求、查看订单、评价服务。
- **前台接待**　审核订单、协调时段、记录到店确认信息。
- **角色列表展示**　角色名称、角色描述、创建时间。

#### 核心功能

**用户管理**

- 管理系统所有用户（管理员、摄影师、客户、前台接待）。
- **用户列表展示**　用户名、姓名、角色、手机号、状态、头像、创建时间。
- 支持新增、编辑、删除、搜索用户。

**菜单管理**

- **菜单列表展示**　菜单名称、路由路径、图标、排序、状态。
- 隐藏菜单管理和分配菜单中的"菜单管理"选项。

**公告管理**

- **公告列表**　标题、内容、发布时间、状态。
- 支持新增、编辑、删除、发布/撤回公告。

**摄影套餐管理**

- **套餐列表**　套餐名称、套餐图片、价格、包含内容、场景类型、状态。
- 支持新增、编辑、删除、上下架套餐。

- **收费列表**　收费项目、价格、计费方式、说明。

客户选择套餐、拍摄日期、时段进行预约。

- **订单状态流转**　待审核 → 已确认 → 拍摄中 → 已完成 / 已取消。

查看分配给自己的预约订单。

- **录入拍摄记录**　拍摄日期、拍摄内容、照片数量、备注。

选择套餐、日期、时段进行预约。

对已完成订单进行评价评分。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单编号 / 客户ID / 套餐ID / 摄影师ID / 场景ID / 预约日期 / 预约时段 / 总金额。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **索引**　主键与常用查询字段（如 sys_role、sys_menu、sys_role_menu）建立索引，12 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-059/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-059」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
