# 纪文昊

软件工程本科在读 · Java 后端方向

做 B/S 系统，熟悉 Spring Boot + MyBatis-Plus + Vue 3 + MySQL 的一套前后端分离开发流程，关注业务建模、状态流转和权限设计，也在项目里试过把大模型接进业务流程。

## 项目

### [中宁县三下乡社会实践管理系统](https://github.com/jiwenhao0606/sanxia-practice-management)

毕业设计。面向大学生"三下乡"社会实践的管理系统，把队伍报备、基地匹配、活动审批、安全打卡、物资调度、成果考评、档案归档报送串成一条闭环。

`Spring Boot 2.7` `MyBatis-Plus` `Vue 3` `Element Plus` `MySQL` · 13 张表 · 5 类角色 · 5 大业务模块

- JWT + RBAC 接口级鉴权，`@RequireRole` 注解控制角色访问
- 状态机管控业务流转，非法状态跳转在服务层拦截
- 操作日志全链路留痕

### [环保公众监督系统](https://github.com/jiwenhao0606/nepm-public-supervision)

三端分离的环境监督平台：公众监督员上报、网格员处置、管理员指派与统计。

`Spring Boot` `Vue 3` `ECharts` `MySQL` · 8 张表 · 3 个前端

- 接入豆包大模型，把公众的口语化描述转成结构化的 AQI 反馈内容
- ECharts 实现 AQI 分布、趋势、省份维度的统计看板

## 技术栈

```
语言      Java / SQL / JavaScript
后端      Spring Boot、MyBatis-Plus、JWT、RESTful
前端      Vue 3、Element Plus、Pinia、Vue Router、ECharts
数据库    MySQL（建表、索引、多表查询）
工具      Git、Maven、Docker、Postman/Apifox
```

## 学习参考

- [校园课程运营管理平台](https://github.com/jiwenhao0606/campus-course-platform) —— Spring Boot 3 + Vue 3 + 微信小程序的课程分销与佣金结算系统（工程由学长提供，用于学习与代码阅读）

## 联系

- GitHub：[@jiwenhao0606](https://github.com/jiwenhao0606)
- 求职方向：Java 后端开发（实习 / 校招）
