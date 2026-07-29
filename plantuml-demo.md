# PlantUML 语法 Demo

> 本文件演示 PlantUML 常用图表的写法。PlantUML 需要渲染器支持：VS Code + PlantUML 插件、JetBrains 系列 IDE 插件、[PlantUML Web Server](http://www.plantuml.com/plantuml) 可直接预览。
>
> 与 Mermaid 的关键区别：
> - 每张图必须用 `@startuml` / `@enduml`（甘特图用 `@startgantt`，思维导图用 `@startmindmap`）包裹
> - 基于 Graphviz，布局能力强，但语法更"重"
> - 图表类型比 Mermaid 更全（额外支持用例图、组件图、部署图等）

---

## 1. 时序图（Sequence Diagram）

```plantuml
@startuml
autonumber
skinparam responseMessageBelowArrow true

actor 用户 as U
participant "前端" as F
participant "后端" as B
database "数据库" as DB

U -> F : 点击登录
activate F
F -> B : POST /login
activate B
B -> DB : 查询用户
DB --> B : 用户记录
B -> B : 校验密码
B --> F : 返回 Token
deactivate B
F --> U : 跳转主页
deactivate F

note over B, DB #LightYellow : 密码校验阶段
@enduml
```

**要点：**
- `->` 实线请求，`-->` 虚线返回；`participant` / `actor` / `database` / `queue` / `boundary` 等是不同形状的生命线
- `as` 给参与者起短别名，后续引用别名即可
- `activate` / `deactivate` 控制生命线激活条；`autonumber` 自动编号
- `note over A, B : 文字` 跨参与者备注，`note left of A:` 单侧备注，可加颜色 `#LightYellow`

---

## 2. 用例图（Use Case Diagram）

Mermaid 不支持，这是 PlantUML 的强项。

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor 游客 as Guest
actor 用户 as User
actor 管理员 as Admin

User <|-- Admin   "管理员也是一种用户"

rectangle 电商系统 {
  (注册登录) as login
  (浏览商品) as browse
  (下单支付) as order
  (管理商品) as manage
  (查看订单) as viewOrder
}

Guest --> login
User --> browse
User --> order
User --> viewOrder
Admin --> manage

order ..> login : <<include>>
viewOrder ..> login : <<include>>
@enduml
```

**要点：**
- `(用例名)` 是用例（椭圆），`actor 名字` 是参与者（小人）
- `<|--` 参与者继承；`..> : <<include>>` 包含关系，`..> : <<extend>>` 扩展关系
- `left to right direction` 横向布局，用例图通常更好看

---

## 3. 类图（Class Diagram）

```plantuml
@startuml
abstract class Animal {
  + name: String
  + age: int
  {abstract} + eat(): void
  + sleep(): void
}

class Dog {
  + breed: String
  + bark(): void
}

class Cat {
  + meow(): void
}

class Owner {
  - name: String
  # ownerId: long
  + feed(a: Animal): void
}

interface Footer {
  + print(): void
}

Animal <|-- Dog
Animal <|-- Cat
Owner "1" o-- "0..*" Animal : owns
Animal ..> Footer
@enduml
```

**关系符号：**
- `<|--` 继承（实线空心三角）
- `*--` 组合（实心菱形）
- `o--` 聚合（空心菱形）
- `-->` 关联
- `..>` 依赖（虚线）
- `..|>` 实现（虚线空心三角，接口实现）
- 可见性：`+` public / `-` private / `#` protected / `~` package
- `{abstract}` 标注抽象方法，`{static}` 标注静态

---

## 4. 活动图（Activity Diagram，新 β 语法）

表达流程/算法，等价于 Mermaid 的 flowchart，但支持泳道（swimlane）。

```plantuml
@startuml
start
:接收请求;

if (已登录?) then (是)
  if (库存充足?) then (是)
    :创建订单;
    :扣减库存;
  else (否)
    :提示缺货;
  endif
else (否)
  :跳转登录页;
  stop
endif

:返回结果;
stop
@enduml
```

**带泳道的版本：**

```plantuml
@startuml
|用户|
start
:提交订单;

|系统|
:校验参数;
if (参数合法?) then (否)
  :返回错误;
  stop
else (是)
endif
:写入数据库;

|支付网关|
:发起扣款;
:回调通知;

|系统|
:更新订单状态;
stop
@enduml
```

**要点：**
- `:动作;` 是动作节点（注意末尾分号）
- `if (cond?) then (yes) ... else (no) ... endif`
- `fork` / `fork again` / `end fork` 并行；`while (cond?) is (值) ... endwhile`
- `|泳道名|` 划分参与者列

---

## 5. 状态图（State Diagram）

```plantuml
@startuml
[*] --> 待支付

state 待支付
state 已支付
state 已发货 {
  [*] --> 运输中
  运输中 --> 派送中 : 到达本地
  派送中 --> [*] : 揽收异常
}
state 已签收
state 已取消

待支付 --> 已支付 : 用户付款
待支付 --> 已取消 : 超时/取消
已支付 --> 已发货 : 商家发货
已发货 --> 已签收 : 用户确认
已签收 --> [*]
已取消 --> [*]

note right of 已支付 : 可发起退款
@enduml
```

**要点：**
- `[*]` 表示起始/终止
- `state 名称 { ... }` 定义**复合状态**（嵌套状态机），这是 Mermaid v2 才支持、PlantUML 一直支持的能力
- `状态A --> 状态B : 触发事件`；`note right of X :` 备注注释

---

## 6. 组件图（Component Diagram）

表达模块/服务之间的依赖与接口。

```plantuml
@startuml
interface "HTTP API" as API

[Web 前端] ..> API
[移动端] ..> API

component [API 网关] as GW
GW -up- API

database "MySQL" as DB
cloud "Redis" as Cache

[订单服务] --> DB
[用户服务] --> DB
[订单服务] ..> Cache : 缓存

GW --> [订单服务]
GW --> [用户服务]
@enduml
```

**要点：**
- `[组件]` 矩形组件，`interface "名字"` 或 `()` 接口（棒棒糖）
- `..>` 虚线依赖（使用），`-->` 实线关联
- `database` / `cloud` / `node` / `queue` 等是不同形状的容器节点

---

## 7. 部署图（Deployment Diagram）

表达物理/运行时部署拓扑。

```plantuml
@startuml
node "客户端" as Client {
  [浏览器]
  [App]
}

node "应用服务器" as AppServer {
  [Nginx]
  [API 网关]
  [订单服务]
}

node "数据库服务器" as DBServer {
  database MySQL
}

cloud "公网" as Net

Client --> Net
Net --> AppServer : HTTPS
AppServer --> DBServer : TCP 3306

note bottom of AppServer : Kubernetes 集群
@enduml
```

**要点：**
- `node` 物理机/虚机，可嵌套 `{}`
- `cloud` 云端，`database` 存储，`artifact` 制品（jar/war）
- 用 `: 协议` 给连线加标注

---

## 8. 甘特图（Gantt）

```plantuml
@startgantt
project starts the 1st of august 2026
sprint 需求调研 starts 2026-08-01 and ends 2026-08-05
sprint 需求评审 starts 2026-08-06 and ends 2026-08-07
sprint 接口设计 starts 2026-08-06 and ends 2026-08-08
sprint 后端开发 starts at 接口设计's end and ends 2026-08-22
sprint 前端开发 starts at 接口设计's end and ends 2026-08-22
sprint 联调测试 starts at 后端开发's end and ends 2026-08-27
@endgantt
```

**要点：**
- 用 `@startgantt` / `@endgantt` 包裹（不是 `@startuml`）
- `任务 starts 日期 and ends 日期`
- `starts at X's end` 依赖前置任务的结束时间

---

## 全局样式（skinparam / theme）

PlantUML 可通过 `skinparam` 或内置主题统一外观：

```plantuml
@startuml
!theme cerulean-outline
skinparam monochrome false
skinparam shadowing true
skinparam ClassBackgroundColor #F5F5F5
skinparam ArrowColor #666666

class Foo
class Bar
Foo --> Bar
@enduml
```

> 主题列表：`_plain`、`cerulean`、`cerulean-outline`、`materia`、`minty`、`sandstone` 等，用 `!theme 名字` 引入。

---

## 小结

| 图表 | 适用场景 | 包裹标记 |
|------|---------|---------|
| 时序图 | 对象交互 | `@startuml` |
| 用例图 | 需求/角色 | `@startuml` |
| 类图 | 类与关系 | `@startuml` |
| 活动图 | 流程/算法 | `@startuml` |
| 状态图 | 状态机（支持嵌套） | `@startuml` |
| 组件图 | 模块依赖 | `@startuml` |
| 部署图 | 部署拓扑 | `@startuml` |
| 甘特图 | 排期 | `@startgantt` |

> 在线预览与编辑：[PlantUML Web Server](http://www.plantuml.com/plantuml/uml/)、[PlantText](https://www.planttext.com/)
