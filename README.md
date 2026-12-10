# 纪文昊

软件工程本科在读 · Java 后端方向

做 B/S 系统，主栈是 Spring Boot + MyBatis-Plus + Vue 3 + MySQL。相比堆功能，我更在意三件事：业务流程能不能用状态机管住、权限是不是落在接口上、外部服务（比如大模型）不可靠时系统会不会崩。

## 项目

### [中宁县三下乡社会实践管理系统](https://github.com/jiwenhao0606/sanxia-practice-management)

毕业设计。把大学生"三下乡"的报备、基地匹配、审批、打卡、物资、考评、归档报送做成一条闭环。

`Spring Boot 2.7` `MyBatis-Plus` `Vue 3` `Element Plus` `MySQL` · 13 张表 · 5 类角色 · 5 大业务模块

- JWT + RBAC 接口级鉴权，`@RequireRole` 注解按角色拦截
- 用状态机管控"报备→核验→审批→考评→归档"，非法流转在服务层直接拒绝
- 操作日志全链路留痕，关键动作可追溯

### [环保公众监督系统](https://github.com/jiwenhao0606/nepm-public-supervision)

三端分离的环境监督平台：公众监督员上报、网格员处置、管理员指派与统计。

`Spring Boot` `Vue 3` `Element Plus` `ECharts` `MySQL` · 8 张表 · 3 个前端

- 接入豆包大模型，把公众的口语化描述转成结构化 AQI 反馈
- ECharts 实现 AQI 分布、趋势、省份维度统计看板

## 技术亮点：让大模型稳定输出结构化数据

公众上报时写的是"楼下工地扬尘特别大，能见度很低"这种口语，系统需要把它变成可入库的 AQI 等级和规范反馈文案。难点不在调通接口，而在**让输出可被程序消费**。

做法分四层：

- **约束输出格式**：system 提示词强制"只返回 JSON，不要 Markdown"，user 提示词里直接给出字段 schema（`suggestedAqiId` 1–6、`feedbackText` 120 字内、`answer` 180 字内）
- **喂够上下文**：把 AQI 六级字典、"当前页面已选等级"、地点一并塞进提示词，减少模型自由发挥
- **解析容错**：模型偶尔仍会包一层 ```json，代码截取第一个 `{` 到最后一个 `}` 再解析，失败就降级成纯文本答案返回，不让整个上报流程挂掉
- **结果校验**：`suggestedAqiId` 必须落在 1–6，越界丢弃；配置缺失时返回明确错误码而不是空指针

参数上把 `temperature` 压到 0.2，牺牲一点多样性换稳定性。

## 技术栈

```
语言      Java / SQL / JavaScript
后端      Spring Boot、MyBatis-Plus、JWT、RESTful
前端      Vue 3、Element Plus、Pinia、Vue Router、ECharts
数据库    MySQL（建表、索引、多表查询）
工具      Git、Maven、Docker、Postman / Apifox
```

## 学习参考

- [校园课程运营管理平台](https://github.com/jiwenhao0606/campus-course-platform) —— Spring Boot 3 + Vue 3 + 微信小程序的课程分销与佣金结算系统（工程由学长提供，用于学习与代码阅读）

## 联系

- GitHub：[@jiwenhao0606](https://github.com/jiwenhao0606)
- 求职方向：Java 后端开发（实习 / 校招）
