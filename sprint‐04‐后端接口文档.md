# 电单车租赁系统后端接口文档 sprint-4.0

> 说明：
>
> 1. 本文档记录 Sprint 4 对后端 API 的新增、修正和迁移说明。
> 2. `sprint‐01‐后端接口文档.md`、`sprint-02-后端接口文档.md`、`sprint-03-后端接口文档.md` 与本文档合起来覆盖当前 `backend/` 的全部 controller API。
> 3. 如果本文档与 Sprint 3 文档冲突，以本文档为准。主要冲突点是：`/booking/renew`、`/booking/modify-period` 已恢复可用；还车接口现在进入 `AWAITING_PAYMENT`，需要再调用 `/payment` 完成支付。

## 1. 通用说明

### 1.1 鉴权规则

默认需要在请求头携带：

```http
Authorization: <JWT>
```

下列接口不需要 JWT：

| 请求路径           | 请求方式 | 说明         |
| ------------------ | -------- | ------------ |
| `/`                | `GET`    | 健康检查     |
| `/healthz`         | `GET`    | 健康检查     |
| `/user/register`   | `POST`   | 用户注册     |
| `/user/login`      | `POST`   | 用户登录     |
| `/admin/login`     | `POST`   | 管理员登录   |
| `/scooter/list`    | `GET`    | 地图散车列表 |
| `/store/list`      | `GET`    | 门店列表     |
| `/store/{storeId}` | `GET`    | 门店详情     |

所有 `/admin/**` 接口除 JWT 外，还要求当前用户角色为 `MANAGER`。否则返回：

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```

### 1.2 通用响应结构

所有接口统一返回 `Result<T>`：

| 字段      | 类型   | 是否必需 | 说明                                 |
| --------- | ------ | -------- | ------------------------------------ |
| `code`    | number | 是       | `0` 表示成功，`1` 表示失败           |
| `message` | string | 是       | 成功默认 `Success`，失败时为错误信息 |
| `data`    | any    | 否       | 具体业务数据                         |

成功响应样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

### 1.3 本文接口记录格式

每个接口按以下格式记录：

1. 请求路径、请求方式、鉴权要求、接口描述。
2. 请求参数表，区分 `QueryString`、`PathVariable`、`application/json`。
3. 成功响应类型和响应样例。
4. 常见失败信息和业务说明。

### 1.4 Sprint 4 新增和变更清单

| 类型 | API / 内容                                 | 说明                                             |
| ---- | ------------------------------------------ | ------------------------------------------------ |
| 新增 | `GET /wallet`                              | 钱包余额和已绑定银行卡摘要                       |
| 新增 | `POST /wallet/cards`                       | 绑定银行卡，后端不再保存完整卡号                 |
| 新增 | `POST /wallet/recharge`                    | 使用已绑定银行卡给钱包充值                       |
| 变更 | `POST /payment`                            | 支持 `CARD` / `WALLET`，记录折扣、原价、实付金额 |
| 变更 | `POST /user/register`                      | 新增必填 `email` 和可选 `customerType`           |
| 新增 | `POST /admin/bookings/unregistered`        | 员工为未注册用户创建门店预约                     |
| 变更 | `POST /booking/renew`                      | 恢复可用，用于当前门店订单续租                   |
| 变更 | `POST /booking/modify-period`              | 恢复可用，用于延长当前门店订单周期               |
| 新增 | `POST /feedback/issues`                    | 用户提交故障/问题反馈                            |
| 新增 | `GET /feedback/issues/my`                  | 用户查看自己的反馈                               |
| 新增 | `GET /admin/feedback/issues`               | 管理员筛选反馈                                   |
| 新增 | `GET /admin/feedback/issues/high-priority` | 管理员查看高优先级反馈                           |
| 新增 | `PUT /admin/feedback/issues/{id}`          | 管理员处理反馈                                   |
| 新增 | `GET /admin/revenue/daily`                 | 最近 7 天每日收入统计                            |
| 新增 | `bank_card_security_migration.sql`         | 银行卡安全升级迁移脚本                           |

## 2. 当前后端 API 覆盖索引

本表用于确认四个 Sprint API 文档合起来覆盖当前所有 controller 路由。

| 模块           | 请求方式 | 请求路径                               | 当前状态                      | 主要文档            |
| -------------- | -------- | -------------------------------------- | ----------------------------- | ------------------- |
| Health         | `GET`    | `/`                                    | 可用                          | Sprint 4            |
| Health         | `GET`    | `/healthz`                             | 可用                          | Sprint 4            |
| User           | `POST`   | `/user/register`                       | 可用，Sprint 4 已更新参数     | Sprint 1 / Sprint 4 |
| User           | `POST`   | `/user/login`                          | 可用                          | Sprint 1 / Sprint 3 |
| User           | `POST`   | `/user/logout`                         | 可用                          | Sprint 3            |
| User           | `GET`    | `/user/my-orders`                      | 可用                          | Sprint 1 / Sprint 3 |
| Wallet         | `GET`    | `/wallet`                              | 可用                          | Sprint 4            |
| Wallet         | `POST`   | `/wallet/cards`                        | 可用                          | Sprint 4            |
| Wallet         | `POST`   | `/wallet/recharge`                     | 可用                          | Sprint 4            |
| Scooter        | `GET`    | `/scooter/list`                        | 可用                          | Sprint 2 / Sprint 3 |
| Scooter        | `GET`    | `/scooter/route`                       | 可用                          | Sprint 3            |
| Store          | `GET`    | `/store/list`                          | 可用                          | Sprint 3            |
| Store          | `GET`    | `/store/{storeId}`                     | 可用                          | Sprint 3            |
| Booking        | `GET`    | `/booking`                             | 可用                          | Sprint 1 / Sprint 3 |
| Booking        | `POST`   | `/booking`                             | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/scan/start`                  | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/{bookingId}/cancel`          | 可用                          | Sprint 3            |
| Booking        | `GET`    | `/booking/{bookingId}/pickup-scooters` | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/{bookingId}/pickup`          | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/{bookingId}/lock`            | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/{bookingId}/unlock`          | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/{bookingId}/return`          | 可用，Sprint 4 已更新支付流程 | Sprint 3 / Sprint 4 |
| Booking        | `POST`   | `/booking/scan/{bookingId}/lock`       | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/scan/{bookingId}/unlock`     | 可用                          | Sprint 3            |
| Booking        | `POST`   | `/booking/scan/{bookingId}/return`     | 可用，Sprint 4 已更新支付流程 | Sprint 3 / Sprint 4 |
| Booking legacy | `POST`   | `/booking/modify-period`               | 可用，Sprint 4 已恢复         | Sprint 4            |
| Booking legacy | `POST`   | `/booking/renew`                       | 可用，Sprint 4 已恢复         | Sprint 4            |
| Booking legacy | `POST`   | `/booking/status`                      | 路由保留，服务层禁用          | Sprint 4            |
| Booking legacy | `POST`   | `/booking/activate`                    | 路由保留，服务层禁用          | Sprint 4            |
| Booking legacy | `POST`   | `/booking/cancel`                      | 路由保留，服务层禁用          | Sprint 4            |
| Booking legacy | `POST`   | `/booking/finish`                      | 路由保留，服务层禁用          | Sprint 4            |
| Payment        | `POST`   | `/payment`                             | 可用，Sprint 4 已更新请求体   | Sprint 1 / Sprint 4 |
| Feedback       | `POST`   | `/feedback/issues`                     | 可用                          | Sprint 4            |
| Feedback       | `GET`    | `/feedback/issues/my`                  | 可用                          | Sprint 4            |
| Admin          | `POST`   | `/admin/login`                         | 可用                          | Sprint 1 / Sprint 3 |
| Admin          | `POST`   | `/admin/logout`                        | 可用                          | Sprint 3            |
| Admin          | `GET`    | `/admin/user/list`                     | 可用                          | Sprint 1 / Sprint 3 |
| Admin Scooter  | `GET`    | `/admin/scooter/list`                  | 可用                          | Sprint 1 / Sprint 3 |
| Admin Scooter  | `GET`    | `/admin/scooter/resolve-location`      | 可用                          | Sprint 2 / Sprint 3 |
| Admin Scooter  | `POST`   | `/admin/scooter/add`                   | 可用                          | Sprint 1 / Sprint 3 |
| Admin Scooter  | `POST`   | `/admin/scooter/update`                | 可用                          | Sprint 1 / Sprint 3 |
| Admin Scooter  | `DELETE` | `/admin/scooter/delete`                | 可用                          | Sprint 1 / Sprint 3 |
| Admin Store    | `GET`    | `/admin/stores`                        | 可用                          | Sprint 3            |
| Admin Store    | `GET`    | `/admin/stores/{id}`                   | 可用                          | Sprint 3            |
| Admin Store    | `POST`   | `/admin/stores`                        | 可用                          | Sprint 3            |
| Admin Store    | `PUT`    | `/admin/stores/{id}`                   | 可用                          | Sprint 3            |
| Admin Store    | `DELETE` | `/admin/stores/{id}`                   | 可用                          | Sprint 3            |
| Admin Pricing  | `GET`    | `/admin/pricing-plans`                 | 可用                          | Sprint 2 / Sprint 3 |
| Admin Pricing  | `GET`    | `/admin/pricing-plans/{id}`            | 可用                          | Sprint 2 / Sprint 3 |
| Admin Pricing  | `POST`   | `/admin/pricing-plans`                 | 可用                          | Sprint 2 / Sprint 3 |
| Admin Pricing  | `PUT`    | `/admin/pricing-plans/{id}`            | 可用                          | Sprint 2 / Sprint 3 |
| Admin Pricing  | `DELETE` | `/admin/pricing-plans/{id}`            | 可用                          | Sprint 2 / Sprint 3 |
| Admin Revenue  | `GET`    | `/admin/revenue/weekly`                | 可用                          | Sprint 3            |
| Admin Revenue  | `GET`    | `/admin/revenue/daily`                 | 可用                          | Sprint 4            |
| Admin Booking  | `POST`   | `/admin/bookings/unregistered`         | 可用                          | Sprint 4            |
| Admin Feedback | `GET`    | `/admin/feedback/issues`               | 可用                          | Sprint 4            |
| Admin Feedback | `GET`    | `/admin/feedback/issues/high-priority` | 可用                          | Sprint 4            |
| Admin Feedback | `PUT`    | `/admin/feedback/issues/{id}`          | 可用                          | Sprint 4            |

## 3. 业务枚举更新

### 3.1 订单状态

| 值                  | 说明                                 |
| ------------------- | ------------------------------------ |
| `RESERVED`          | 已预约，等待到店取车                 |
| `IN_PROGRESS`       | 进行中                               |
| `OVERDUE`           | 已逾期但尚未还车                     |
| `AWAITING_PAYMENT`  | 已还车，等待用户支付                 |
| `COMPLETED`         | 已支付完成                           |
| `CANCELLED`         | 已取消                               |
| `NO_SHOW_CANCELLED` | 超过取车截止时间未到店，系统自动取消 |

### 3.2 支付方式和折扣

| 枚举            | 值              | 说明                                                |
| --------------- | --------------- | --------------------------------------------------- |
| `paymentMethod` | `CARD`          | 使用已绑定银行卡模拟支付                            |
| `paymentMethod` | `WALLET`        | 使用钱包余额支付                                    |
| `customerType`  | `REGULAR`       | 普通用户                                            |
| `customerType`  | `STUDENT`       | 学生，支付时 10% 折扣                               |
| `customerType`  | `SENIOR`        | 老年用户，支付时 10% 折扣                           |
| `discountType`  | `FREQUENT_USER` | 最近 7 天已支付骑行时长达到 8 小时，支付时 10% 折扣 |
| `discountType`  | `NONE`          | 无折扣                                              |

### 3.3 反馈枚举

| 字段       | 值              | 说明          |
| ---------- | --------------- | ------------- |
| `category` | `SCOOTER_FAULT` | 车辆故障      |
| `category` | `BOOKING`       | 预约/订单问题 |
| `category` | `PAYMENT`       | 支付问题      |
| `category` | `OTHER`         | 其他问题      |
| `priority` | `LOW`           | 低优先级      |
| `priority` | `HIGH`          | 高优先级      |
| `status`   | `OPEN`          | 待处理        |
| `status`   | `IN_PROGRESS`   | 处理中        |
| `status`   | `RESOLVED`      | 已解决        |

## 4. 用户注册接口更新

### 4.1 用户注册

> 请求路径：`/user/register`
>
> 请求方式：`POST`
>
> 鉴权要求：否
>
> 接口描述：注册普通用户。Sprint 4 起 `email` 为必填，`customerType` 用于后续折扣判断。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称       | 类型   | 是否必需 | 说明                                             |
| -------------- | ------ | -------- | ------------------------------------------------ |
| `username`     | string | 是       | 用户名                                           |
| `password`     | string | 是       | 密码，新用户后端使用 BCrypt 存储                 |
| `email`        | string | 是       | 合法邮箱，用于订单确认邮件                       |
| `customerType` | string | 否       | `REGULAR` / `STUDENT` / `SENIOR`，默认 `REGULAR` |

请求样例：

```shell
username=testuser&password=123456&email=testuser@example.com&customerType=STUDENT
```

成功响应：`Result<null>`

常见失败信息：

1. `Valid email is required`
2. `Username already exists`
3. `Invalid customer type`

## 5. 钱包与银行卡接口

### 5.1 获取钱包摘要

> 请求路径：`/wallet`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：获取当前用户钱包余额和已绑定银行卡摘要。

请求参数：无

成功响应：`Result<WalletSummary>`

`WalletSummary` 字段：

| 字段      | 类型   | 说明             |
| --------- | ------ | ---------------- |
| `balance` | number | 钱包余额         |
| `cards`   | array  | 已绑定银行卡摘要 |

`cards` 元素字段：

| 字段               | 类型   | 说明                               |
| ------------------ | ------ | ---------------------------------- |
| `id`               | number | 银行卡 ID                          |
| `bankName`         | string | 银行名称                           |
| `holderName`       | string | 持卡人姓名                         |
| `maskedCardNumber` | string | 掩码卡号，如 `**** **** **** 1234` |
| `cardLastFour`     | string | 卡号后四位                         |

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "balance": 80.00,
        "cards": [
            {
                "id": 3,
                "bankName": "ICBC",
                "holderName": "Alice",
                "maskedCardNumber": "**** **** **** 1234",
                "cardLastFour": "1234"
            }
        ]
    }
}
```

### 5.2 绑定银行卡

> 请求路径：`/wallet/cards`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：绑定模拟银行卡。后端只保存后四位、卡号指纹和 BCrypt 卡密码哈希。

请求参数格式：`application/json`

| 字段           | 类型   | 是否必需 | 说明                                |
| -------------- | ------ | -------- | ----------------------------------- |
| `bankName`     | string | 是       | 银行名称                            |
| `holderName`   | string | 是       | 持卡人姓名                          |
| `cardNumber`   | string | 是       | 12 到 19 位数字，可包含空格或短横线 |
| `cardPassword` | string | 是       | 模拟卡密码                          |

请求样例：

```json
{
    "bankName": "ICBC",
    "holderName": "Alice",
    "cardNumber": "6222 0000 0000 1234",
    "cardPassword": "123456"
}
```

成功响应：`Result<BankCardSummary>`

常见失败信息：

1. `Bank card request is missing`
2. `Bank name, holder name, and card number are required`
3. `Card password is required`
4. `This bank card is already bound`
5. `Failed to bind bank card`

### 5.3 钱包充值

> 请求路径：`/wallet/recharge`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：使用已绑定银行卡验证密码后给钱包充值。

请求参数格式：`application/json`

| 字段           | 类型   | 是否必需 | 说明                 |
| -------------- | ------ | -------- | -------------------- |
| `cardId`       | number | 是       | 已绑定银行卡 ID      |
| `cardPassword` | string | 是       | 模拟卡密码           |
| `amount`       | number | 是       | 充值金额，必须大于 0 |

请求样例：

```json
{
    "cardId": 3,
    "cardPassword": "123456",
    "amount": 50.00
}
```

成功响应：`Result<WalletSummary>`

常见失败信息：

1. `Card id and recharge amount are required`
2. `Recharge amount must be greater than zero`
3. `Bank card not found`
4. `Card password is incorrect`
5. `Failed to update wallet balance`

## 6. 支付与折扣接口

### 6.1 订单支付

> 请求路径：`/payment`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：为 `AWAITING_PAYMENT` 订单执行模拟支付，支持银行卡和钱包，并在支付记录中保存折扣信息。

请求参数格式：`application/json`

| 字段            | 类型   | 是否必需 | 说明                          |
| --------------- | ------ | -------- | ----------------------------- |
| `bookingId`     | number | 是       | 订单 ID                       |
| `paymentMethod` | string | 是       | `CARD` 或 `WALLET`            |
| `cardId`        | number | 条件必需 | `paymentMethod = CARD` 时必填 |
| `cardPassword`  | string | 条件必需 | `paymentMethod = CARD` 时必填 |

银行卡支付样例：

```json
{
    "bookingId": 10,
    "paymentMethod": "CARD",
    "cardId": 3,
    "cardPassword": "123456"
}
```

钱包支付样例：

```json
{
    "bookingId": 10,
    "paymentMethod": "WALLET"
}
```

成功响应：`Result<Payment>`

`Payment` 新增/更新字段：

| 字段             | 类型   | 说明                                            |
| ---------------- | ------ | ----------------------------------------------- |
| `originalAmount` | number | 折扣前金额                                      |
| `discountType`   | string | `NONE` / `STUDENT` / `SENIOR` / `FREQUENT_USER` |
| `discountRate`   | number | 折扣率，如 `0.1000`                             |
| `discountAmount` | number | 折扣金额                                        |
| `amount`         | number | 最终实付金额                                    |
| `paymentMethod`  | string | `CARD` / `WALLET`                               |
| `cardLastFour`   | string | 银行卡支付时返回卡号后四位，钱包支付为 `null`   |
| `transactionId`  | string | 模拟交易流水号                                  |
| `paymentTime`    | string | 支付时间                                        |

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 7,
        "bookingId": 10,
        "userId": 5,
        "originalAmount": 100.00,
        "discountType": "STUDENT",
        "discountRate": 0.1000,
        "discountAmount": 10.00,
        "amount": 90.00,
        "status": "SUCCESS",
        "paymentMethod": "CARD",
        "cardLastFour": "1234",
        "transactionId": "TXN-1234567890ABCDEF",
        "paymentTime": "2026-05-07T16:20:00"
    }
}
```

常见失败信息：

1. `Booking id and payment method are required`
2. `Unauthorized`
3. `Booking not found`
4. `Not your booking`
5. `Return the scooter before payment`
6. `Booking is not awaiting payment`
7. `Already paid for this booking`
8. `Unsupported payment method`
9. `Insufficient wallet balance`
10. `Card id is required`
11. `Card password is incorrect`

### 6.2 还车后的支付状态变更

Sprint 4 起，还车接口不再自动创建成功支付记录：

| 请求路径                           | 请求方式 | Sprint 4 行为                                                |
| ---------------------------------- | -------- | ------------------------------------------------------------ |
| `/booking/{bookingId}/return`      | `POST`   | 计算门店订单费用，将订单置为 `AWAITING_PAYMENT`，返回 `BookingSettlementResult`，其中 `payment = null` |
| `/booking/scan/{bookingId}/return` | `POST`   | 计算扫码即骑费用，将订单置为 `AWAITING_PAYMENT`，返回 `BookingSettlementResult`，其中 `payment = null` |

前端或调用方需要在还车成功后继续调用 `/payment`。

## 7. 续租与修改周期接口

### 7.1 续租当前订单

> 请求路径：`/booking/renew`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：对当前用户进行中或逾期的门店取车订单追加一个租期。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称      | 类型   | 是否必需 | 说明                                                   |
| ------------- | ------ | -------- | ------------------------------------------------------ |
| `bookingId`   | number | 是       | 订单 ID                                                |
| `hiredPeriod` | string | 是       | 要追加的租期，如 `HOUR_1`、`HOUR_4`、`DAY_1`、`WEEK_1` |

请求样例：

```shell
bookingId=10&hiredPeriod=HOUR_4
```

成功响应：`Result<Booking>`

业务规则：

1. 只支持 `STORE_PICKUP` 订单。
2. 订单必须是 `IN_PROGRESS` 或 `OVERDUE`。
3. 订单必须已经绑定取走的 `scooterId`，且尚未还车。
4. 新结束时间必须晚于当前结束时间，并且晚于当前时间。
5. 门店必须启用，且库存必须能覆盖延长后的时间窗口。
6. `renew` 为追加续租：`newEnd = currentEnd + hiredPeriod`，`totalCost = currentBaseCost + selectedPrice`。
7. 如果原订单为 `OVERDUE`，续租成功后状态恢复为 `IN_PROGRESS`。

常见失败信息：

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can be extended`
4. `Only active or overdue bookings can be extended`
5. `Booking has no picked scooter`
6. `Returned bookings cannot be extended`
7. `Pricing plan not found`
8. `New hire period must extend the booking`
9. `Store inventory is fully booked for the selected time`

### 7.2 修改当前订单周期

> 请求路径：`/booking/modify-period`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：把当前门店取车订单改为一个更长的租期，按新租期重算总价。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称      | 类型   | 是否必需 | 说明                         |
| ------------- | ------ | -------- | ---------------------------- |
| `bookingId`   | number | 是       | 订单 ID                      |
| `hiredPeriod` | string | 是       | 新租期，如 `DAY_1`、`WEEK_1` |

请求样例：

```shell
bookingId=10&hiredPeriod=DAY_1
```

成功响应：`Result<Booking>`

业务规则：

1. 基础校验与 `/booking/renew` 一致。
2. `modify-period` 为重新选择更长周期：`newEnd = booking.startTime + hiredPeriod`。
3. 新结束时间仍必须晚于当前结束时间。
4. 价格重算为新租期价格：`totalCost = selectedPrice`。

## 8. 员工为未注册用户预约

### 8.1 创建未注册用户门店预约

> 请求路径：`/admin/bookings/unregistered`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：后台员工为未注册顾客创建门店预约。后端会创建一个 `guest_*` 用户，订单保存顾客姓名、邮箱和创建员工 ID，并发送预约确认邮件。

请求参数格式：`application/json`

| 字段               | 类型   | 是否必需 | 说明                    |
| ------------------ | ------ | -------- | ----------------------- |
| `customerName`     | string | 是       | 顾客姓名，最多 128 字符 |
| `customerEmail`    | string | 是       | 顾客邮箱，用于确认邮件  |
| `storeId`          | number | 是       | 门店 ID                 |
| `appointmentStart` | string | 是       | 预约开始时间，ISO-8601  |
| `hiredPeriod`      | string | 是       | 租期编码                |

请求样例：

```json
{
    "customerName": "Guest Customer",
    "customerEmail": "guest@example.com",
    "storeId": 1,
    "appointmentStart": "2026-05-08T10:00:00",
    "hiredPeriod": "DAY_1"
}
```

成功响应：`Result<Booking>`

常见失败信息：

1. `Forbidden: admin only`
2. `Booking request is missing`
3. `Customer name is required`
4. `Valid customer email is required`
5. `Store is required`
6. `Store inventory is fully booked for the selected time`
7. `Failed to create guest user`

## 9. 反馈与故障处理接口

### 9.1 用户提交反馈

> 请求路径：`/feedback/issues`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：用户对自己的订单提交短反馈或故障报告。

请求参数格式：`application/json`

| 字段        | 类型   | 是否必需 | 说明                                              |
| ----------- | ------ | -------- | ------------------------------------------------- |
| `bookingId` | number | 是       | 当前用户自己的订单 ID                             |
| `category`  | string | 是       | `SCOOTER_FAULT` / `BOOKING` / `PAYMENT` / `OTHER` |
| `content`   | string | 是       | 5 到 500 字符                                     |

请求样例：

```json
{
    "bookingId": 10,
    "category": "SCOOTER_FAULT",
    "content": "The brake feels unsafe and the lock is broken."
}
```

成功响应：`Result<FeedbackIssue>`

优先级规则：

1. 内容包含安全/故障关键词时，`priority = HIGH`，`status = OPEN`。
2. 其他反馈默认为 `priority = LOW`，`status = RESOLVED`。
3. 当前关键词包括英文 `brake`、`broken`、`crash`、`accident`、`danger`、`battery`、`lock` 等，以及中文 `刹车`、`事故`、`危险`、`电池`、`锁`、`失控` 等。

常见失败信息：

1. `Feedback request is missing`
2. `Unauthorized`
3. `Booking id is required`
4. `Booking not found`
5. `Not your booking`
6. `Invalid feedback category`
7. `Feedback content must be 5 to 500 characters`

### 9.2 用户查看自己的反馈

> 请求路径：`/feedback/issues/my`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：查看当前用户提交过的反馈，可按订单过滤。

请求参数格式：`QueryString`

| 参数名称    | 类型   | 是否必需 | 说明                 |
| ----------- | ------ | -------- | -------------------- |
| `bookingId` | number | 否       | 只查看某个订单的反馈 |

成功响应：`Result<List<FeedbackIssue>>`

### 9.3 管理员筛选反馈

> 请求路径：`/admin/feedback/issues`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：后台查看反馈列表，支持按优先级、状态和关键词过滤。

请求参数格式：`QueryString`

| 参数名称   | 类型   | 是否必需 | 说明                                        |
| ---------- | ------ | -------- | ------------------------------------------- |
| `priority` | string | 否       | `LOW` / `HIGH`                              |
| `status`   | string | 否       | `OPEN` / `IN_PROGRESS` / `RESOLVED`         |
| `keyword`  | string | 否       | 匹配 `content` 或 `category`，最多 100 字符 |

成功响应：`Result<List<FeedbackIssue>>`

### 9.4 管理员查看高优先级反馈

> 请求路径：`/admin/feedback/issues/high-priority`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：查看所有 `priority = HIGH` 的反馈。

请求参数：无

成功响应：`Result<List<FeedbackIssue>>`

### 9.5 管理员更新反馈

> 请求路径：`/admin/feedback/issues/{id}`
>
> 请求方式：`PUT`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：更新反馈优先级、处理状态和处理备注。

路径参数：

| 参数名称 | 类型   | 是否必需 | 说明    |
| -------- | ------ | -------- | ------- |
| `id`     | number | 是       | 反馈 ID |

请求参数格式：`application/json`

| 字段             | 类型   | 是否必需 | 说明                                |
| ---------------- | ------ | -------- | ----------------------------------- |
| `priority`       | string | 否       | `LOW` / `HIGH`                      |
| `status`         | string | 否       | `OPEN` / `IN_PROGRESS` / `RESOLVED` |
| `resolutionNote` | string | 否       | 处理备注，最多 500 字符             |

请求样例：

```json
{
    "priority": "HIGH",
    "status": "IN_PROGRESS",
    "resolutionNote": "Assigned to maintenance staff."
}
```

成功响应：`Result<FeedbackIssue>`

常见失败信息：

1. `Feedback issue id is required`
2. `Feedback update request is missing`
3. `Feedback issue not found`
4. `Invalid feedback priority`
5. `Invalid feedback status`
6. `Resolution note must be 500 characters or fewer`

## 10. 每日营收接口

### 10.1 获取最近 7 天每日营收

> 请求路径：`/admin/revenue/daily`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：按支付日期统计最近 7 个自然日的成功支付收入。该接口按 `DATE(payment_time)` 分组，不按 `hire_period` 分组。

请求参数：无

成功响应：`Result<AdminDailyRevenueSummary>`

`AdminDailyRevenueSummary` 字段：

| 字段                     | 类型   | 说明                                          |
| ------------------------ | ------ | --------------------------------------------- |
| `windowStartDate`        | string | 统计起始日期，包含当天                        |
| `windowEndDate`          | string | 统计结束日期，包含当天                        |
| `buckets`                | array  | 每日统计桶，固定 7 条，没有收入的日期也返回 0 |
| `totalRevenue`           | number | 7 天总收入                                    |
| `mostPopularRevenueDate` | string | 订单数最多的日期；无订单时为 `null`           |

`buckets` 元素字段：

| 字段           | 类型   | 说明               |
| -------------- | ------ | ------------------ |
| `revenueDate`  | string | 收入日期           |
| `orderCount`   | number | 当天成功支付订单数 |
| `totalRevenue` | number | 当天收入总额       |

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "windowStartDate": "2026-05-01",
        "windowEndDate": "2026-05-07",
        "totalRevenue": 230.00,
        "mostPopularRevenueDate": "2026-05-06",
        "buckets": [
            {
                "revenueDate": "2026-05-01",
                "orderCount": 0,
                "totalRevenue": 0
            },
            {
                "revenueDate": "2026-05-06",
                "orderCount": 5,
                "totalRevenue": 120.00
            }
        ]
    }
}
```

## 11. 健康检查接口

### 11.1 根路径健康检查

> 请求路径：`/`
>
> 请求方式：`GET`
>
> 鉴权要求：否

成功响应：

```json
{
    "status": "ok"
}
```

### 11.2 Healthz 健康检查

> 请求路径：`/healthz`
>
> 请求方式：`GET`
>
> 鉴权要求：否

成功响应：

```json
{
    "status": "ok"
}
```

## 12. 仍保留但禁用的旧接口

下列路由仍在 `BookingController` 中，但服务层直接返回旧接口禁用错误，不应接入新前端：

| 请求路径            | 请求方式 | 当前状态 | 替代接口                                                     |
| ------------------- | -------- | -------- | ------------------------------------------------------------ |
| `/booking/status`   | `POST`   | 禁用     | 使用门店/扫码具体流程接口                                    |
| `/booking/activate` | `POST`   | 禁用     | `/booking/{bookingId}/pickup` 或 `/booking/scan/start`       |
| `/booking/cancel`   | `POST`   | 禁用     | `/booking/{bookingId}/cancel`                                |
| `/booking/finish`   | `POST`   | 禁用     | `/booking/{bookingId}/return` 或 `/booking/scan/{bookingId}/return` |

禁用接口通常返回：

```json
{
    "code": 1,
    "message": "Legacy direct scooter booking is no longer supported",
    "data": null
}
```

注意：`/booking/renew` 和 `/booking/modify-period` 不再属于禁用列表，Sprint 4 已恢复可用。

## 13. 数据库迁移脚本使用方法

### 13.1 新建数据库

如果是全新数据库，直接执行最新版完整脚本即可：

| 文件路径                                   | 说明                                     |
| ------------------------------------------ | ---------------------------------------- |
| `backend/src/main/resources/db/schema.sql` | 当前最新版完整建表、索引、外键和种子数据 |

Windows PowerShell 示例：

```powershell
cd "C:\Users\a1741\Desktop\大三下\软件工程项目\XJCO2913\Green-go\backend"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\schema.sql"
```

如果数据库名、用户名或主机不同，替换命令中的 `xjco2913`、`root`，必要时增加 `-h 127.0.0.1 -P 3306`。

### 13.2 旧数据库升级前备份

旧库升级前先备份：

```powershell
cd "C:\Users\a1741\Desktop\大三下\软件工程项目\XJCO2913\Green-go\backend"
cmd /c "mysqldump -u root -p xjco2913 > xjco2913_backup_before_sprint4.sql"
```

### 13.3 旧数据库迁移顺序

这些脚本是给已有数据库做增量升级的，通常只执行一次。多数 `ALTER TABLE` 不是完全幂等的，重复执行前需要先检查表结构。

推荐顺序如下：

| 顺序 | 文件路径                                                     | 何时需要                                                     |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1    | `backend/src/main/resources/db/scooter_location_migration.sql` | 很老的库没有 `scooter.longitude` / `scooter.latitude` 时需要 |
| 2    | `backend/src/main/resources/db/store_rental_phase1_migration.sql` | 从旧的直接租车模型升级到门店预约取车模型                     |
| 3    | `backend/src/main/resources/db/scan_ride_phase2_migration.sql` | 在门店预约模型上加入扫码即骑、分钟计费、散车数据             |
| 4    | `backend/src/main/resources/db/unregistered_booking_migration.sql` | 加入员工为未注册用户预约所需字段                             |
| 5    | `backend/src/main/resources/db/feedback_issue_migration.sql` | 加入反馈/故障工单表                                          |
| 6    | `backend/src/main/resources/db/discount_phase_migration.sql` | 加入用户类型和支付折扣字段                                   |
| 7    | `backend/src/main/resources/db/concurrency_hardening_migration.sql` | 加入并发预约/支付相关索引                                    |
| 8    | `backend/src/main/resources/db/bank_card_security_migration.sql` | 加入银行卡指纹、扩大 BCrypt 哈希字段、限制重复绑定           |

可选脚本：

| 文件路径                                                     | 说明                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `backend/src/main/resources/db/scooter_xipu_location_migration.sql` | 仅用于刷新旧演示车辆的犀浦坐标；如果已经执行最新版 `schema.sql`，通常不需要 |

逐个执行示例：

```powershell
cd "C:\Users\a1741\Desktop\大三下\软件工程项目\XJCO2913\Green-go\backend"

cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\scooter_location_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\store_rental_phase1_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\scan_ride_phase2_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\unregistered_booking_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\feedback_issue_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\discount_phase_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\concurrency_hardening_migration.sql"
cmd /c "mysql -u root -p xjco2913 < src\main\resources\db\bank_card_security_migration.sql"
```

如果数据库已经停在某个 Sprint 的结构，不要从第 1 步无脑重跑。先确认缺哪些字段或表，再从对应脚本开始执行。

### 13.4 迁移后检查命令

迁移后可以检查关键字段是否存在：

```powershell
mysql -u root -p xjco2913 -e "DESC user;"
mysql -u root -p xjco2913 -e "DESC bank_card;"
mysql -u root -p xjco2913 -e "DESC payment;"
mysql -u root -p xjco2913 -e "DESC feedback_issue;"
```

关键点：

1. `user.password` 应为 `VARCHAR(128)`，并有 `customer_type` 和 `wallet_balance`。
2. `bank_card` 应有 `card_last_four`、`card_fingerprint`、`password_hash`。
3. `payment` 应有 `original_amount`、`discount_type`、`discount_rate`、`discount_amount`、`payment_method`。
4. `feedback_issue` 表应存在。

### 13.5 银行卡安全迁移注意事项

`bank_card_security_migration.sql` 只升级表结构。已有旧卡数据的安全升级分两步完成：

1. 脚本把 `password_hash` 扩到可存 BCrypt，并增加 `card_fingerprint`。
2. 用户下一次用旧卡密码充值或支付成功时，服务层会把旧 MD5 卡密码升级为 BCrypt，并把旧完整卡号转换为指纹和后四位，然后清空 `card_number`。

因此，执行迁移后仍可能短暂存在旧记录。只要用户验证卡密码成功，后端会逐条升级。