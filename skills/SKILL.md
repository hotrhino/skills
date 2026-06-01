---
name: kdtr
description: >
  对 goose 游戏服务器项目的 Go 源代码执行代码审查检查清单。每次编辑代码、实现功能或完成修改后自动运行此技能。
  当用户完成代码编写、提交变更、或主动要求审查时，务必使用此技能。
  触发词：审查、检查、review、check、kdtr、代码检查、代码审查、提审。
---

# 代码审查检查清单 (kdtr)

针对当前变更集中涉及的每个文件逐条执行以下检查。
报告每个发现时需注明：文件名、行号、规则编号（如 R01）和严重级别（必须 / 建议）。
如果所有规则均通过，请明确说明"全部通过"。

## 触发时机

- 每次完成代码编辑或批量修改后自动执行
- 完成功能实现或需求开发后执行
- 用户主动要求审查或检查时执行

## 检查清单

严重级别说明：**必须** = 必须修复后才能提交；**建议** = 给出警告，建议修复。

### 必须项

| 编号 | 检查规则 |
|------|----------|
| R01 | **外部调用参数校验与溢出检测** — 校验所有外部调用参数的范围和合理性。购买类操作必须检测负值和运算溢出（尤其是商城相关）。 |
| R02 | **背包满时邮件兜底** — 开礼包、发放奖励时，若背包已满则通过邮件方式送达。操作顺序为先扣后发，发放失败时记录日志用于人工补发。 |
| R03 | **MongoDB 分片规范** — 分片分库的集合不允许有多个唯一索引；聚合查询不能跨库；多值匹配使用 `$in` 替代 `$or`。 |
| R04 | **MongoDB 字段定义规范** — 对象、map、数组等字段必须带上 `omitempty` 标签；每个 Mongo 模型必须实现 `AfterLoad` 方法进行字段初始化。 |
| R05 | **Redis 集群使用规范** — 集群模式下多指令尽量合批使用 pipeline 执行；多 key 获取使用 `MGetT`；禁止使用 `Keys` 命令（全量扫描）。 |
| R06 | **场景禁止 DB 操作** — world 场景中不允许直接进行 DB 读写操作，所需数据应从 avatar 层带入（参考好友信息模式）。 |
| R07 | **老数据兼容** — 新增或修改的数据格式必须能正确反序列化已有的持久化数据。字段变更时需添加迁移逻辑或默认值处理。 |
| R08 | **结构化日志与上下文** — 日志必须使用结构化接口（如 `Infow`、`Errorw`）；每条日志必须包含 context 上下文信息便于追踪（场景日志使用 scene 日志接口）。 |
| R09 | **nil 和长度检查** — 对 slice、map、struct 指针、interface，无论是业务逻辑还是日志打印，使用前必须判断 nil 或长度，防止 panic。 |
| R12 | **preload 任务注册规范** — preload 事件中触发的任务注册只能使用 `InitRegisterTasks` 接口；preload 事件中尽量避免 DB 操作。 |
| R13 | **DBUserState 指针生命周期** — `DBUserState` 数据指针不允许被其他子系统长期持有，需要持久化时应拷贝值，否则存在数据不一致风险。 |
| R14 | **客户端请求前置校验** — 所有客户端请求的接口必须做前置校验，包括操作合法性和请求参数校验（溢出、合法性）。客户端所有操作都不可信。 |
| R16 | **MongoDB 索引创建规范** — 索引创建禁止用 Indexes().CreateXX() 等底层库函数，必须用 dbx.ITable 的 CreateIndex 避免生产环境自动创建索引。 |

### 建议项

| 编号 | 检查规则 |
|------|----------|
| R10 | **缺失参数安全默认值** — 获取不到配置或参数时，使用无收益的默认值，而非慷慨的默认值。 |
| R11 | **周期任务时间对齐** — 周期任务（日常、周常等）的刷新时间必须严格一致，防止玩家利用时间差获利。 |
| R15 | **关键路径日志** — 重要接口（如充值、支付、兑换等）需要补齐每个决策分支的日志。 |

## 审查流程

1. 识别当前变更集中涉及的所有文件（`git diff --name-only` 或上下文信息）。
2. 对每个 Go 文件，按上述规则逐条扫描：
   - 重点关注新增或修改的代码行，但如果同一函数中存在已有违规也应标注。
3. 整理发现清单，格式如下：
   ```
   [R01][必须] shop/handler.go:42 -- 购买数量参数未校验负值
   [R09][必须] reward/grant.go:88 -- rewardList 可能为 nil 未做判空
   [R15][建议] pay/recharge.go:120 -- 退款分支缺少日志
   ```
4. 如果没有发现问题，输出：**全部检查通过。**

## 代码模式速查

以下为每条规则的正反示例，审查时对照参考。

---

### R01 — 外部调用参数校验与溢出检测

```go
// 错误：没有校验
func BuyItem(count int32, price int64) {
    total := int64(count) * price
    deductGold(total)
}

// 正确：先校验再运算
func BuyItem(count int32, price int64) error {
    if count <= 0 || price <= 0 {
        return ErrInvalidParam
    }
    if int64(count) > math.MaxInt64/price {
        return ErrOverflow
    }
    total := int64(count) * price
    return deductGold(total)
}
```

关注点：`int32 * int64` 溢出、`uint` 减法下溢、客户端传入负数数量。

---

### R02 — 背包满时邮件兜底

```go
// 错误：直接放入背包
func GrantReward(avatar *Avatar, items []Item) {
    avatar.Bag.AddAll(items)
}

// 正确：先扣后发，满包走邮件
func GrantReward(avatar *Avatar, cost Cost, items []Item) error {
    if err := avatar.Bag.Deduct(cost); err != nil {
        return err
    }
    failed := avatar.Bag.TryAddAll(items)
    if len(failed) > 0 {
        if err := SendMail(avatar.ID, failed); err != nil {
            log.Errorw("邮件兜底失败", "avatarID", avatar.ID, "items", failed)
            // 记录日志用于人工补发
        }
    }
    return nil
}
```

---

### R03 — MongoDB 分片规范

```go
// 错误：分片集合上建了两个唯一索引
col.EnsureIndex(mgo.Index{Key: []string{"uid"}, Unique: true})
col.EnsureIndex(mgo.Index{Key: []string{"name"}, Unique: true})

// 错误：多值匹配用了 $or
bson.M{"$or": []bson.M{{"uid": 1}, {"uid": 2}, {"uid": 3}}}

// 正确：使用 $in
bson.M{"uid": bson.M{"$in": []int{1, 2, 3}}}
```

聚合管道：检查 `$lookup` 是否引用了不同数据库的集合（跨库查询）。

---

### R04 — MongoDB 字段定义规范

```go
// 错误：缺少 omitempty
type PlayerData struct {
    Items  map[string]int  `bson:"items"`
    Quests []*Quest        `bson:"quests"`
}

// 正确：带上 omitempty 并实现 AfterLoad
type PlayerData struct {
    Items  map[string]int  `bson:"items,omitempty"`
    Quests []*Quest        `bson:"quests,omitempty"`
}

func (p *PlayerData) AfterLoad() {
    if p.Items == nil {
        p.Items = make(map[string]int)
    }
    // 初始化所有指针/切片/map 字段
}
```

---

### R05 — Redis 集群使用规范

```go
// 错误：逐条执行命令
val1, _ := rdb.Get(ctx, key1).Result()
val2, _ := rdb.Get(ctx, key2).Result()

// 正确：使用 pipeline 合批
pipe := rdb.Pipeline()
cmd1 := pipe.Get(ctx, key1)
cmd2 := pipe.Get(ctx, key2)
pipe.Exec(ctx)

// 错误：使用 Keys 全量扫描
keys, _ := rdb.Keys(ctx, "user:*").Result()

// 正确：多 key 获取使用 MGetT，禁止 Keys
vals, _ := rdb.MGetT(ctx, keys...)
```

---

### R06 — 场景禁止 DB 操作

```go
// 错误：场景中直接查库
func (s *BattleScene) OnEnter(avatar *Avatar) {
    data, _ := mongo.FindOne(ctx, "players", bson.M{"uid": avatar.UID})
}

// 正确：数据从 avatar 层带入
func (s *BattleScene) OnEnter(avatar *Avatar) {
    data := avatar.GetCachedPlayerData()
}
```

---

### R07 — 老数据兼容

新增字段时，必须处理老数据中该字段为零值的情况：

```go
type Config struct {
    NewField int `bson:"new_field,omitempty"`
}

func (c *Config) AfterLoad() {
    if c.NewField == 0 {
        c.NewField = DefaultNewField
    }
}
```

字段重命名或删除时，需要保留迁移路径或双读逻辑。

---

### R08 — 结构化日志与上下文

```go
// 错误：非结构化日志
log.Info("玩家购买物品")
fmt.Printf("error: %v\n", err)

// 正确：结构化日志 + 上下文
log.Infow("玩家购买物品", "avatarID", avatar.ID, "itemID", itemID, "count", count)
// 场景日志使用 scene 日志接口：
scene.Infow("战斗结束", "sceneID", s.ID, "winner", winnerID)
```

---

### R09 — nil 和长度检查

```go
// 错误：未判空直接使用
myMap[key] = val                     // myMap 为 nil 时 panic
fmt.Println(myPtr.Name)             // myPtr 为 nil 时 panic

// 正确：使用前判空
if myMap != nil { myMap[key] = val }
if myPtr != nil { fmt.Println(myPtr.Name) }
if len(mySlice) > 0 { process(mySlice) }
```

---

### R10 — 缺失参数安全默认值

```go
// 错误：用了大方的默认值
rewardMultiplier := configGet("event_mult", 10)

// 正确：使用无收益的默认值
rewardMultiplier := configGet("event_mult", 1)
```

---

### R11 — 周期任务时间对齐

所有周期性重置（日常任务、周常商店等）必须调用同一个 `ResetTime()` 工具函数。
不要混用 `time.Now()` 和缓存的服务器启动时间戳。

---

### R12 — preload 任务注册规范

```go
// 错误：preload 中用了错误的注册接口和 DB 操作
func onPreload() {
    taskMgr.Register(myTask)       // 错误的 API
    db.Find(ctx, ...)              // preload 中有 DB 操作
}

// 正确：使用 InitRegisterTasks
func onPreload() {
    InitRegisterTasks(myTask)      // preload 安全的注册接口
}
```

---

### R13 — DBUserState 指针生命周期

```go
// 错误：长期持有指针
type GuildSystem struct {
    memberState *DBUserState // 下次 DB 加载后就过期了
}

// 正确：拷贝值
type GuildSystem struct {
    memberSnapshot DBUserState
}
func (g *GuildSystem) Refresh(state *DBUserState) {
    g.memberSnapshot = *state
}
```

---

### R14 — 客户端请求前置校验

```go
// 错误：信任客户端
func HandleBuy(req *BuyReq) {
    doBuy(req.ItemID, req.Count)
}

// 正确：全面校验
func HandleBuy(req *BuyReq) error {
    if req.Count <= 0 || req.Count > MaxBuyCount {
        return ErrInvalidParam
    }
    if !IsValidItemID(req.ItemID) {
        return ErrInvalidItem
    }
    return doBuy(req.ItemID, req.Count)
}
```

---

### R15 — 关键路径日志

```go
// 充值流程：每个分支都要有日志
func HandleRecharge(req *RechargeReq) error {
    log.Infow("充值开始", "uid", req.UID, "amount", req.Amount, "orderID", req.OrderID)
    if err := verifyReceipt(req); err != nil {
        log.Errorw("充值验证失败", "uid", req.UID, "orderID", req.OrderID, "err", err)
        return err
    }
    if err := grantCurrency(req); err != nil {
        log.Errorw("充值发放失败", "uid", req.UID, "orderID", req.OrderID, "err", err)
        return err
    }
    log.Infow("充值成功", "uid", req.UID, "orderID", req.OrderID)
    return nil
}
```

---

### R16 — MongoDB 索引创建规范

```go
// 错误：直接使用底层库函数
_, err := c.Indexes().CreateOne(ctx, mongo.IndexModel{
  Keys:    bson.M{"RelationId": 1},
  Options: options.Index().SetUnique(true),
})

// 正确：使用已封装的 CreateIndex
tbl.CreateIndex(ctx, c.Collection, indexes)
```

---

## 更新检查清单

如需添加新规则，在上方检查清单表格和代码模式速查中同步添加，规则编号顺延（R16、R17 ...）。
