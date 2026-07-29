# Mermaid 语法 Demo

> 本文件演示 Mermaid 常用图表的写法。在支持 Mermaid 的 Markdown 渲染器（GitHub、VS Code + Mermaid 插件、Typora 等）中可直接预览。

---

## 1. 流程图（Flowchart）

最常用的图，适合表达流程、分支判断。

```mermaid
flowchart TD
    A([开始]) --> B{是否登录?}
    B -- 是 --> C[进入主页]
    B -- 否 --> D[跳转登录页]
    D --> E[输入账号密码]
    E --> F{校验通过?}
    F -- 是 --> C
    F -- 否 --> D
    C --> G([结束])
```

**要点：**
- `TD` / `TB` 自上而下，`LR` 从左到右，`RL` 从右到左
- 节点形状：`[]` 矩形、`()` 圆角、`(())` 圆形、`{}` 菱形（判断）、`[/...\]` 平行四边形（输入输出）
- 连线：`-->` 实线箭头、`---` 实线无箭头、`-.->` 虚线、`==>` 粗线，可用 `-- 文字 -->` 加标注

---

## 2. 时序图（Sequence Diagram）

表达对象之间按时间顺序的交互。

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant F as 前端
    participant B as 后端
    participant DB as 数据库

    U->>F: 点击登录
    F->>B: POST /login
    B->>DB: 查询用户
    DB-->>B: 返回用户记录
    B->>B: 校验密码
    B-->>F: 返回 Token
    F-->>U: 跳转主页

    Note over B,DB: 密码校验阶段
```

**要点：**
- `->>` 实线实心箭头（请求），`-->>` 虚线（响应），`--)` / `--)` 异步
- `autonumber` 自动加序号
- `Note over A,B: 文字` 跨参与者的备注，`Note right of A:` 单侧备注
- `loop` / `alt` / `opt` / `par` 控制组合块

---

## 3. 类图（Class Diagram）

表达类、属性、方法及关系（继承、组合、依赖）。

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +eat() void
        +sleep() void
    }

    class Dog {
        +String breed
        +bark() void
    }

    class Cat {
        +meow() void
    }

    class Owner {
        +String name
        +feed(Animal) void
    }

    Animal <|-- Dog
    Animal <|-- Cat
    Owner "1" o-- "0..*" Animal : owns
```

**关系符号：**
- `<|--` 继承
- `*--` 组合
- `o--` 聚合
- `-->` 关联
- `..>` 依赖
- `+` public / `-` private / `#` protected

---

## 4. 状态图（State Diagram）

表达状态机的流转。

```mermaid
stateDiagram-v2
    [*] --> 待支付
    待支付 --> 已支付: 用户付款
    待支付 --> 已取消: 超时/取消
    已支付 --> 已发货: 商家发货
    已发货 --> 已签收: 用户确认
    已签收 --> [*]
    已取消 --> [*]
```

---

## 5. 实体关系图（ER Diagram）

数据库表结构设计常用。

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in

    USER {
        bigint id PK
        string name
        string email
    }
    ORDER {
        bigint id PK
        bigint user_id FK
        datetime created_at
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
    }
    PRODUCT {
        bigint id PK
        string name
        decimal price
    }
```

**关系基数：**
- `||--||` 一对一
- `||--o{` 一对多（零或多）
- `||--|{` 一对多（一或多）
- `}o--o{` 多对多

---

## 6. 甘特图（Gantt）

项目排期。

```mermaid
gantt
    title 项目开发计划
    dateFormat  YYYY-MM-DD
    axisFormat  %m-%d

    section 需求
    需求调研      :a1, 2026-08-01, 5d
    需求评审      :after a1, 2d

    section 开发
    接口设计      :b1, after a1, 3d
    后端开发      :b2, after b1, 10d
    前端开发      :b3, after b1, 10d

    section 测试
    联调          :c1, after b2, 3d
    测试验收      :c2, after c1, 5d
```

---

## 7. 饼图（Pie Chart）

```mermaid
pie title 技术栈占比
    "Go" : 45
    "Python" : 30
    "Shell" : 15
    "其他" : 10
```

---

## 8. 用户旅程图（User Journey）

描述用户完成任务时的体验与满意度。

```mermaid
journey
    title 网购下单体验
    section 浏览
      打开 App: 5: 用户
      搜索商品: 4: 用户
      查看详情: 4: 用户
    section 下单
      加入购物车: 5: 用户
      提交订单: 3: 用户
      支付: 2: 用户
    section 售后
      等待发货: 3: 用户
      签收: 5: 用户
```

> 数字 1-5 表示满意度（1 最差，5 最好）。

---

## 9. Git 图（GitGraph）

```mermaid
gitGraph
    commit
    commit
    branch develop
    checkout develop
    commit
    checkout main
    merge develop
    commit
    branch feature/login
    checkout feature/login
    commit
    commit
    checkout main
    merge feature/login
```

---

## 小结

| 图表 | 适用场景 | 关键声明 |
|------|---------|---------|
| flowchart | 流程、判断 | `flowchart TD` |
| sequenceDiagram | 时序交互 | `sequenceDiagram` |
| classDiagram | 类与关系 | `classDiagram` |
| stateDiagram-v2 | 状态机 | `stateDiagram-v2` |
| erDiagram | 数据库建模 | `erDiagram` |
| gantt | 排期 | `gantt` |
| pie | 占比 | `pie` |
| journey | 用户体验 | `journey` |
| gitGraph | 分支演进 | `gitGraph` |

> 在线预览与编辑：[Mermaid Live Editor](https://mermaid.live)
