# Mermaid 老版本（Legacy）语法 Demo

> 本文件演示 **Mermaid 早期版本** 的语法。Mermaid 历史上最大的两次关键字更替：
>
> | 用途 | 老版本关键字 | 新版本关键字 | 替代发生在 |
> |------|------------|------------|-----------|
> | 流程图 | `graph TD` | `flowchart TD` | v8.6+（约 2019） |
> | 状态图 | `stateDiagram` | `stateDiagram-v2` | v8.8+（约 2020） |
>
> **为什么还要学老语法？** 一些渲染器停留在老版本，只认老关键字：
> - 自托管且未升级的 GitLab / Gitea
> - 部分 Confluence、Wiki 插件
> - 某些老旧静态站点生成器主题
>
> 在这些环境里写 `flowchart` / `stateDiagram-v2` 会**渲染失败**，必须改回 `graph` / `stateDiagram`。下面给出对应的等价写法与坑。

---

## 1. 流程图：`graph` 而非 `flowchart`

老版本必须用 `graph`。新版 `flowchart` 是它的超集。

### 老版本写法（`graph`）

```mermaid
graph TD
    A[开始] --> B{是否登录?}
    B -->|是| C[进入主页]
    B -->|否| D[跳转登录页]
    D --> E[输入账号密码]
    E --> F{校验通过?}
    F -->|是| C
    F -->|否| D
    C --> G[结束]
```

### 新版本等价写法（`flowchart`）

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

**老版本 `graph` 的限制与坑：**

- **连线标注只能用管道符**：`A -->|文字| B`。新版 `flowchart` 还支持 `A -- 文字 --> B`，但 `graph` 对后者支持不稳定
- **不支持多目标链式**：`graph` 里 `A --> B & C`（一次连多个）在老版本会报错，必须拆成两行 `A --> B` / `A --> C`
- **不支持链式连接**：`A --> B --> C` 在老版本 `graph` 里行为不一致，建议每行只写一段
- **节点形状较少**：新版 `([[双圆]])`、`>折角/]` 等形状老版本没有；基本形状 `[]` `()` `(())` `{}` `[/..\]` 老版本可用
- **标签含括号需转义**：`A["文本(含括号)"]` 用引号包裹才安全，否则老版本会把括号解析成圆角节点
- **方向**：`TD`/`TB` 上→下，`LR` 左→右，`BT` 下→上，`RL` 右→左（老版本同样支持）

---

## 2. 状态图：`stateDiagram` 而非 `stateDiagram-v2`

这是差异最大的一张图，老版本能用的特性比 v2 少得多。

### 老版本写法（`stateDiagram`）

```mermaid
stateDiagram
    [*] --> Pending
    Pending --> Paid : 用户付款
    Pending --> Cancelled : 超时/取消
    Paid --> Shipped : 商家发货
    Shipped --> Received : 用户确认
    Received --> [*]
    Cancelled --> [*]
```

> 注意：老版本 `stateDiagram` 对**带空格/特殊字符的状态名支持很差**。中文连续无空格尚可用，但英文短语带空格时必须用别名：

```mermaid
stateDiagram
    [*] --> s1
    state "待支付" as s1
    state "已支付" as s2
    state "已签收" as s3
    s1 --> s2 : 用户付款
    s2 --> s3 : 确认收货
    s3 --> [*]
```

### 新版本等价写法（`stateDiagram-v2`）

```mermaid
stateDiagram-v2
    [*] --> 待支付
    待支付 --> 已支付 : 用户付款
    待支付 --> 已取消 : 超时/取消
    已支付 --> 已发货 : 商家发货
    已发货 --> 已签收 : 用户确认
    已签收 --> [*]
    已取消 --> [*]
```

**老版本 `stateDiagram` 缺失的能力（v2 才有）：**

- **复合状态（嵌套状态机）**：`state X { ... }` 老版本不支持，v2 支持
- **备注 note**：`note left of X : ...` / `note right of` 老版本不支持或语法不同，v2 才完善
- **并发 fork/join**：老版本不支持 `<<fork>>` / `<<join>>`
- **状态名含空格**：老版本基本不行（见上），v2 直接写中文/带空格的状态名
- **transition 文本**：老版本对 `状态A --> 状态B : 文字` 的文字渲染时常出 bug，v2 修复

> 如果老渲染器必须用 `stateDiagram` 又需要嵌套/备注，基本无解——只能拆成多张图，或升级渲染器。

---

## 3. 时序图 / 类图 / ER 图：语法变化小

这几类新旧差异不大，老版本基本可直接用，但有几个细节：

**时序图（sequenceDiagram）**：关键字相同。
- 老版本不支持 `autonumber` 的部分参数（如 `autonumber 10 2` 设起始号与步长）
- 老版本不支持 `rect rgb(...)` 给消息块加背景色

**类图（classDiagram）**：关键字相同。
- 老版本不支持泛型 `class Foo~T~`（v9.4+）
- 老版本不支持 `direction RL` 在类图内改方向

**ER 图（erDiagram）**：语法基本一致，老版本关系基数标记相同。

```mermaid
classDiagram
    class Repository~T~ {
        +find(id): T
        +save(t: T): void
    }
    class UserRepository {
        +find(id): User
    }
    Repository~User~ <|-- UserRepository
```

> 上面 `~T~` 泛型在老版本会渲染异常，老环境请去掉泛型写成 `class Repository`。

---

## 4. 新老关键字速查

| 场景 | 老版本（兼容旧渲染器） | 新版本（推荐，功能全） |
|------|----------------------|----------------------|
| 流程图 | `graph TD` | `flowchart TD` |
| 状态图 | `stateDiagram` | `stateDiagram-v2` |
| 时序图 | `sequenceDiagram` | `sequenceDiagram`（同名） |
| 类图 | `classDiagram` | `classDiagram`（同名） |
| ER 图 | `erDiagram` | `erDiagram`（同名） |
| 甘特图 | `gantt` | `gantt`（同名） |
| 连线标注 | `A -->\|文字\| B` | `A -- 文字 --> B` 亦可 |

---

## 5. 实战建议

1. **目标环境明确**：先确认渲染器版本。GitHub、mermaid.live、新版 GitLab/VS Code 都支持新语法；老旧环境必须用 `graph` + `stateDiagram`
2. **写兼容性更强的代码**：即便用新版，连线标注优先用 `|文字|` 管道符写法（新老都认），避免 `-- 文字 -->`
3. **状态名避免空格**：无论新老，状态名用连续无空格文本（中文或英文别名 `state "x" as y`），能少踩很多坑
4. **不要在新渲染器里退回老语法**：`graph` 和 `stateDiagram` 在新版仍能渲染，但会缺失新特性、且官方建议迁移

---

## 小结

| 你遇到的限制 | 老语法对策 |
|------------|-----------|
| 渲染器不认 `flowchart` | 改 `graph TD`，连线用 `\|文字\|` |
| 渲染器不认 `stateDiagram-v2` | 改 `stateDiagram`，状态名用英文别名 |
| 状态名含空格报错 | `state "中文名" as s1` 用别名 |
| 链式 `A-->B-->C` 报错 | 拆成两行 |
| 多目标 `A-->B&C` 报错 | 拆成多行 |

> 在线预览（可切换版本测试）：[Mermaid Live Editor](https://mermaid.live)
