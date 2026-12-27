# 高并发本地生活服务平台（local-life-platform）

## 1. 项目简介
基于 Spring Boot + Redis 的本地生活服务后端，覆盖商户查询、优惠券秒杀、点赞/关注、签到统计等核心链路。重点解决高并发场景下的缓存一致性、超卖、重复下单与统计类问题。

## 2. 技术栈
- 后端：Java 17、Spring Boot、MyBatis-Plus
- 存储：MySQL、Redis
- 中间件/组件：Redisson、Lua、RabbitMQ（或线程池/Redis Stream，按实际写）
- 测试与工具：JMeter、Postman/Swagger、Git、Maven、Docker Compose（可选）

## 3. 模块与架构
- 商户查询缓存模块
- 优惠券秒杀模块
- 点赞/关注/签到/UV统计模块
- 分布式 ID 生成器

## 4. 核心难点与方案

### 4.1 缓存穿透/击穿/雪崩
- 穿透：空值缓存 + 参数校验 + 短 TTL
- 击穿：热点 Key 互斥锁重建 + 逻辑过期异步重建，避免大量请求打 DB
- 雪崩：TTL 加随机抖动，避免集中失效
- 一致性：更新 DB 后删除缓存，失败重试兜底；对比延时双删的适用边界

### 4.2 秒杀超卖与一人一单
- Redis + Lua 原子校验库存与购买资格
- Redisson 分布式锁（集群场景）
- DB 唯一索引兜底
- 异步落库削峰

### 4.3 统计类数据结构
- SortedSet：点赞排行
- Set 交集：共同关注
- Bitmap：签到/连续签到
- HyperLogLog：UV 统计（12KB，误差 0.81%）

### 4.4 压测结果
- 环境：本地 4C8G，JMeter 500 并发（按实际改）
- 接口：商户查询
- 优化前：QPS 400，平均响应 650ms
- 优化后：QPS 3200，平均响应 85ms
- 说明：压测数据为本地实验环境，结果受机器配置影响

## 5. 本地启动
1. 启动 MySQL/Redis（可 docker-compose）
2. 执行 sql/init.sql
3. 配置 application-dev.yml
4. mvn spring-boot:run

## 6. 目录结构
...
