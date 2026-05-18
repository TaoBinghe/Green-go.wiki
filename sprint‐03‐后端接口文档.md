# 电单车租赁系统后端接口文档 sprint-3.0

> 说明：
>
> 1. 本文档描述当前 `backend/` 中实际可用的最新后端接口，以本文档为准。
> 2. 本文档同时覆盖用户端接口与后台管理接口，不再只记录 Sprint 3 的增量差异。
> 3. 仍然保留路由但服务层已禁用的旧接口，不放入正文，而是在文末单独说明。

## 1. 通用说明

### 1.1 鉴权规则

1. 下列接口默认免 JWT：
   - `/user/register`
   - `/user/login`
   - `/admin/login`
   - `/scooter/list`
   - `/store/list`
   - `/store/{storeId}`
2. 除上述接口外，其余接口默认需要在请求头中携带 `Authorization: <JWT>`。
3. `/admin/**` 接口除 JWT 外，还要求当前用户角色为 `MANAGER`，否则返回：

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```

### 1.2 通用响应结构

所有接口统一返回 `Result<T>`：

| 名称 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| code | number | 是 | `0` 表示成功，`1` 表示失败 |
| message | string | 是 | 成功默认 `Success`，失败时为错误信息 |
| data | any | 否 | 具体业务数据 |

响应样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

### 1.3 业务枚举

#### 1.3.1 订单租赁类型

| 值 | 说明 |
| --- | --- |
| `STORE_PICKUP` | 到店预约取车 |
| `SCAN_RIDE` | 地图散车扫码即骑 |

#### 1.3.2 订单状态

| 值 | 说明 |
| --- | --- |
| `RESERVED` | 已预约，等待到店取车 |
| `IN_PROGRESS` | 进行中 |
| `OVERDUE` | 已逾期但尚未还车 |
| `COMPLETED` | 已完成并支付 |
| `CANCELLED` | 已取消 |
| `NO_SHOW_CANCELLED` | 超过取车截止时间未到店，系统自动取消 |

#### 1.3.3 车辆状态

| 值 | 说明 |
| --- | --- |
| `AVAILABLE` | 可用 |
| `IN_USE` | 使用中 |
| `MAINTENANCE` | 维修中 |
| `DISABLED` | 已禁用 |

#### 1.3.4 车辆锁状态

| 值 | 说明 |
| --- | --- |
| `LOCKED` | 已锁车 |
| `UNLOCKED` | 已解锁 |

#### 1.3.5 门店状态

| 值 | 说明 |
| --- | --- |
| `ENABLED` | 启用 |
| `DISABLED` | 停用 |

### 1.4 核心对象字段

#### 1.4.1 Scooter 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| id | number | 车辆主键 ID |
| scooterCode | string | 车辆业务编号 |
| status | string | 车辆状态 |
| storeId | number | 所属门店 ID，扫码车可为 `null` |
| rentalMode | string | `STORE_PICKUP` / `SCAN_RIDE` |
| lockStatus | string | `LOCKED` / `UNLOCKED` |
| location | string | 当前位置或位置名称 |
| longitude | number | GCJ-02 经度 |
| latitude | number | GCJ-02 纬度 |
| createdAt | string | 创建时间 |
| updatedAt | string | 更新时间 |
| storeName | string | 所属门店名称，仅后台/门店车场景常见 |
| storeAddress | string | 所属门店地址，仅后台/门店车场景常见 |

说明：

1. `/scooter/list` 当前只返回地图散车，即 `rentalMode = SCAN_RIDE` 且 `status = AVAILABLE` 的车辆。
2. `/admin/scooter/list` 返回后台全量车辆，包含门店车与扫码车。

#### 1.4.2 Store 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| id | number | 门店 ID |
| name | string | 门店名称 |
| address | string | 门店地址 |
| longitude | number | GCJ-02 经度 |
| latitude | number | GCJ-02 纬度 |
| status | string | `ENABLED` / `DISABLED` |
| createdAt | string | 创建时间 |
| updatedAt | string | 更新时间 |
| totalInventory | number | 门店总可租库存，仅查询时返回 |
| currentAvailableInventory | number | 当前可直接取走的库存，仅查询时返回 |
| bookableInventory | number | 指定预约时间窗口下可预约库存，仅查询时返回 |
| appointmentStart | string | 预约开始时间，仅查询时返回 |
| appointmentEnd | string | 预约结束时间，仅查询时返回 |

#### 1.4.3 PricingPlan 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| id | number | 价格方案 ID |
| hirePeriod | string | 租期编码，如 `MINUTE_1`、`HOUR_1`、`DAY_1` |
| price | number | 价格 |
| updatedAt | string | 更新时间 |

说明：

1. 用户端 `GET /booking` 只返回预约租车可用的方案，不返回 `MINUTE_*`。
2. 后台价格方案接口返回全量方案，包含扫码即骑使用的 `MINUTE_*`。

#### 1.4.4 Booking 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| id | number | 订单 ID |
| userId | number | 用户 ID |
| scooterId | number | 车辆 ID |
| pricingPlanId | number | 价格方案 ID |
| storeId | number | 门店 ID，扫码单可为 `null` |
| rentalType | string | `STORE_PICKUP` / `SCAN_RIDE` |
| startTime | string | 预约开始时间或扫码开始时间 |
| endTime | string | 预约计划结束时间，或扫码实际结束时间 |
| pickupDeadline | string | 到店取车截止时间，扫码单通常为 `null` |
| pickupTime | string | 实际取车/开骑时间 |
| returnTime | string | 实际还车时间 |
| pickupLocation | string | 取车地点快照 |
| pickupLongitude | number | 取车经度 |
| pickupLatitude | number | 取车纬度 |
| returnLocation | string | 还车地点快照 |
| returnLongitude | number | 还车经度 |
| returnLatitude | number | 还车纬度 |
| totalCost | number | 最终总费用 |
| overdueCost | number | 逾期附加费用 |
| status | string | 订单状态 |
| createdAt | string | 创建时间 |
| updatedAt | string | 更新时间 |
| storeName | string | 门店名称 |
| storeAddress | string | 门店地址 |
| storeLongitude | number | 门店经度 |
| storeLatitude | number | 门店纬度 |
| scooterCode | string | 车辆编号 |
| scooterStatus | string | 车辆状态 |
| lockStatus | string | 当前锁状态 |
| hirePeriod | string | 对应价格方案租期编码 |

#### 1.4.5 Payment 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| id | number | 支付记录 ID |
| bookingId | number | 订单 ID |
| userId | number | 用户 ID |
| amount | number | 支付金额 |
| status | string | `SUCCESS` / `FAILED` |
| cardLastFour | string | 模拟卡号后四位，当前通常为 `null` |
| transactionId | string | 模拟交易流水号 |
| paymentTime | string | 支付时间 |

#### 1.4.6 BookingSettlementResult 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| booking | Booking | 结算后的订单对象 |
| payment | Payment | 同步生成的支付记录 |

#### 1.4.7 ScooterWalkingRoute 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| scooterId | number | 目标车辆 ID |
| scooterCode | string | 目标车辆编号 |
| fromLongitude | number | 用户当前位置经度 |
| fromLatitude | number | 用户当前位置纬度 |
| toLongitude | number | 车辆当前位置经度 |
| toLatitude | number | 车辆当前位置纬度 |
| distanceMeters | number | 步行距离，单位米 |
| durationSeconds | number | 步行时长，单位秒 |
| routeMode | string | 当前固定为 `WALKING` |
| points | array | 路径点列表 |

`points` 元素结构：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| latitude | number | 纬度 |
| longitude | number | 经度 |

#### 1.4.8 AdminWeeklyRevenueSummary 对象

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| windowStart | string | 统计窗口开始时间 |
| windowEnd | string | 统计窗口结束时间 |
| buckets | array | 分租期统计结果 |
| mostPopularHirePeriod | string | 最近 7 天最受欢迎租期 |

`buckets` 元素结构：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| hirePeriod | string | 租期编码 |
| orderCount | number | 订单数 |
| totalRevenue | number | 总收入 |

## 2. 用户与认证接口

### 2.1 用户注册

> 请求路径：`/user/register`
>
> 请求方式：`POST`
>
> 鉴权要求：否
>
> 接口描述：注册普通用户。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| username | string | 是 | 用户名 |
| password | string | 是 | 密码 |

请求样例：

```shell
username=testuser&password=123456
```

成功响应：`Result<null>`

常见失败信息：

1. `Username already exists`

### 2.2 用户登录

> 请求路径：`/user/login`
>
> 请求方式：`POST`
>
> 鉴权要求：否
>
> 接口描述：用户登录，返回 JWT。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| username | string | 是 | 用户名 |
| password | string | 是 | 密码 |

成功响应：`Result<String>`，`data` 为 JWT 字符串。

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiJ9..."
}
```

常见失败信息：

1. `Invalid username or password`
2. `User is disabled`

### 2.3 用户登出

> 请求路径：`/user/logout`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：注销当前用户会话。

请求参数：无

成功响应：`Result<null>`

常见失败信息：

1. `Unauthorized`

### 2.4 我的订单

> 请求路径：`/user/my-orders`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：获取当前用户订单列表，包含预约租车单与扫码即骑单，按创建时间倒序返回。

请求参数：无

成功响应：`Result<List<Booking>>`

## 3. 地图与门店接口

### 3.1 获取地图散车列表

> 请求路径：`/scooter/list`
>
> 请求方式：`GET`
>
> 鉴权要求：否
>
> 接口描述：获取地图上可扫码的散车列表。

请求参数：无

成功响应：`Result<List<Scooter>>`

说明：

1. 只返回 `SCAN_RIDE` 且 `AVAILABLE` 的车辆。
2. 前端可直接使用 `longitude`、`latitude` 绘制地图点位。

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 11,
            "scooterCode": "SC201",
            "status": "AVAILABLE",
            "rentalMode": "SCAN_RIDE",
            "lockStatus": "LOCKED",
            "location": "Xipu East Roadside",
            "longitude": 103.982120,
            "latitude": 30.767320,
            "createdAt": "2026-04-15T10:00:00",
            "updatedAt": "2026-04-15T10:00:00"
        }
    ]
}
```

### 3.2 获取到车步行路线

> 请求路径：`/scooter/route`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：规划用户当前位置到目标散车的步行路线。

请求参数格式：`QueryString`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| scooterId | number | 是 | 目标车辆 ID |
| fromLongitude | number | 是 | 用户当前位置经度 |
| fromLatitude | number | 是 | 用户当前位置纬度 |

成功响应：`Result<ScooterWalkingRoute>`

说明：

1. 仅支持 `SCAN_RIDE` 且 `AVAILABLE` 的车辆。
2. 若高德步行规划服务未配置，接口会返回业务错误。

常见失败信息：

1. `Scooter not found`
2. `Scooter is not available`
3. `Walking route is only available for scan ride scooters`
4. `Current location is invalid`
5. `AMap route service is not configured`

### 3.3 获取门店列表

> 请求路径：`/store/list`
>
> 请求方式：`GET`
>
> 鉴权要求：否
>
> 接口描述：获取启用中的门店列表，并返回库存信息。

请求参数格式：`QueryString`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| appointmentStart | string | 否 | 预约开始时间，ISO-8601，如 `2026-04-20T10:00:00` |
| hiredPeriod | string | 否 | 预约租期，如 `HOUR_4`、`DAY_1` |

说明：

1. `appointmentStart` 与 `hiredPeriod` 必须同时提供，或同时不提供。
2. 若不传预约窗口，则 `bookableInventory = currentAvailableInventory`。
3. 若传入预约窗口，则 `bookableInventory` 为该时间段内可预约库存。

成功响应：`Result<List<Store>>`

常见失败信息：

1. `appointmentStart and hiredPeriod must be provided together`
2. `Appointment start must be in the future`
3. `Appointment start cannot be more than 30 days ahead`

### 3.4 获取门店详情

> 请求路径：`/store/{storeId}`
>
> 请求方式：`GET`
>
> 鉴权要求：否
>
> 接口描述：获取单个门店详情与库存信息。

路径参数：

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| storeId | number | 是 | 门店 ID |

查询参数与 `/store/list` 一致。

成功响应：`Result<Store>`

常见失败信息：

1. `Store not found`
2. `appointmentStart and hiredPeriod must be provided together`

## 4. 到店预约租车接口

### 4.1 获取预约租车价格方案

> 请求路径：`/booking`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：获取预约租车可选价格方案。

请求参数：无

成功响应：`Result<List<PricingPlan>>`

说明：

1. 当前只返回预约方案，不返回 `MINUTE_*`。
2. 常见返回如 `HOUR_1`、`HOUR_4`、`DAY_1`、`WEEK_1`。

### 4.2 创建门店预约订单

> 请求路径：`/booking`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：创建到店预约租车订单。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| storeId | number | 是 | 门店 ID |
| appointmentStart | string | 是 | 预约开始时间 |
| hiredPeriod | string | 是 | 租期编码，仅支持预约型租期 |

请求样例：

```json
{
    "storeId": 1,
    "appointmentStart": "2026-04-20T10:00:00",
    "hiredPeriod": "DAY_1"
}
```

成功响应：`Result<Booking>`

常见失败信息：

1. `Store is required`
2. `Appointment start is required`
3. `Appointment start must be in the future`
4. `Appointment start cannot be more than 30 days ahead`
5. `Pricing plan not found`
6. `You already have an unfinished booking`
7. `Store is not available`
8. `Store has no available inventory`
9. `Store inventory is fully booked for the selected time`

### 4.3 取消预约订单

> 请求路径：`/booking/{bookingId}/cancel`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：取消当前用户尚未取车的预约订单。

路径参数：

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| bookingId | number | 是 | 订单 ID |

成功响应：`Result<Booking>`

常见失败信息：

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can be cancelled`
4. `Only reserved bookings can be cancelled`

### 4.4 获取门店可取车辆列表

> 请求路径：`/booking/{bookingId}/pickup-scooters`
>
> 请求方式：`GET`
>
> 鉴权要求：是
>
> 接口描述：在预约生效后查看当前门店可供取走的车辆。

路径参数：

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| bookingId | number | 是 | 订单 ID |

成功响应：`Result<List<Scooter>>`

常见失败信息：

1. `Booking not found`
2. `Not your booking`
3. `Only store pickup bookings can list pickup scooters`
4. `Only reserved bookings can list pickup scooters`

### 4.5 到店取车

> 请求路径：`/booking/{bookingId}/pickup`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：为预约订单绑定具体门店车辆并开始用车。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| scooterId | number | 是 | 取走的车辆 ID |

请求样例：

```json
{
    "scooterId": 3
}
```

成功响应：`Result<Booking>`

常见失败信息：

1. `Pickup scooter is required`
2. `Only store pickup bookings can be picked up`
3. `Only reserved bookings can be picked up`
4. `Pickup is not open yet`
5. `Pickup window has expired`
6. `Scooter does not belong to the booking store`
7. `Scooter is not available for pickup`

### 4.6 门店订单锁车

> 请求路径：`/booking/{bookingId}/lock`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：对进行中的预约订单执行锁车。

成功响应：`Result<Booking>`

常见失败信息：

1. `Booking has no picked scooter`
2. `Only active or overdue bookings can change scooter lock status`
3. `Scooter not found`

### 4.7 门店订单解锁

> 请求路径：`/booking/{bookingId}/unlock`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：对进行中的预约订单执行解锁。

成功响应：`Result<Booking>`

错误规则与锁车接口一致。

### 4.8 门店订单还车并结算

> 请求路径：`/booking/{bookingId}/return`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：归还门店订单车辆，并由后端同步创建支付记录。

请求参数：无

成功响应：`Result<BookingSettlementResult>`

说明：

1. 该接口内部会自动调用支付服务。
2. 若存在逾期，系统按 `HOUR_1` 方案按小时向上收取逾期费用。

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "booking": {
            "id": 10,
            "rentalType": "STORE_PICKUP",
            "status": "COMPLETED",
            "storeId": 1,
            "scooterId": 3,
            "pickupTime": "2026-04-20T10:03:00",
            "returnTime": "2026-04-20T14:12:00",
            "returnLocation": "Xipu Campus Library North Plaza",
            "totalCost": 15.00,
            "overdueCost": 0.00
        },
        "payment": {
            "id": 8,
            "bookingId": 10,
            "userId": 5,
            "amount": 15.00,
            "status": "SUCCESS",
            "transactionId": "TXN-1234567890ABCDEF",
            "paymentTime": "2026-04-20T14:12:00"
        }
    }
}
```

常见失败信息：

1. `This booking must be returned through the store pickup flow`
2. `Booking has no picked scooter`
3. `Only active or overdue bookings can be returned`
4. `Scooter not found`
5. `Store not found`
6. `Pricing plan HOUR_1 is required for overdue settlement`

## 5. 扫码即骑接口

### 5.1 扫码开始骑行

> 请求路径：`/booking/scan/start`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：根据车辆二维码中的 `scooterCode` 直接开始扫码即骑。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| scooterCode | string | 是 | 车辆业务编号 |

请求样例：

```json
{
    "scooterCode": "SC201"
}
```

成功响应：`Result<Booking>`

说明：

1. 创建后订单直接进入 `IN_PROGRESS`。
2. 当前按分钟计费，价格方案取 `MINUTE_1`。
3. 同一用户任一时刻只能有一个未完成订单。

常见失败信息：

1. `Scooter code is required`
2. `You already have an unfinished booking`
3. `Scooter not found`
4. `Scooter is not configured for scan ride`
5. `Scooter is not available`
6. `Pricing plan MINUTE_1 is required for scan ride`

### 5.2 扫码单锁车

> 请求路径：`/booking/scan/{bookingId}/lock`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：对扫码骑行中的订单执行临时锁车。

成功响应：`Result<Booking>`

说明：该接口与 `/booking/{bookingId}/lock` 共用同一套业务逻辑，只是提供扫码场景专用路由。

### 5.3 扫码单解锁

> 请求路径：`/booking/scan/{bookingId}/unlock`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：对扫码骑行中的订单执行解锁。

成功响应：`Result<Booking>`

### 5.4 扫码单还车并结算

> 请求路径：`/booking/scan/{bookingId}/return`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：在地图任意点还车，按分钟计费并同步完成支付。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| longitude | number | 是 | 还车经度 |
| latitude | number | 是 | 还车纬度 |

请求样例：

```json
{
    "longitude": 103.985000,
    "latitude": 30.769000
}
```

成功响应：`Result<BookingSettlementResult>`

说明：

1. 当前不限制还车区域，但必须上传合法坐标。
2. 计费规则为按分钟向上取整，例如 61 秒按 2 分钟收费。
3. 接口内部会自动创建支付记录并把车辆位置更新到还车点。

常见失败信息：

1. `Only scan ride bookings can use scan return`
2. `Booking has no scooter`
3. `Only active or overdue bookings can be returned`
4. `Return coordinates are required`
5. `Return coordinates are invalid`
6. `Pricing plan MINUTE_1 is required for scan ride settlement`

## 6. 独立支付接口

### 6.1 订单支付

> 请求路径：`/payment`
>
> 请求方式：`POST`
>
> 鉴权要求：是
>
> 接口描述：为已完成还车但尚未支付的订单执行支付。

请求参数格式：`QueryString`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| bookingId | number | 是 | 订单 ID |

说明：

1. 当前主流程中，`/booking/{bookingId}/return` 与 `/booking/scan/{bookingId}/return` 已经会自动触发支付。
2. 该接口更适合作为保留的独立支付入口。

成功响应：`Result<Payment>`

常见失败信息：

1. `Booking not found`
2. `Not your booking`
3. `Booking must be returned before payment`
4. `Return the scooter before payment`
5. `Already paid for this booking`

## 7. 后台管理接口

### 7.1 管理员登录

> 请求路径：`/admin/login`
>
> 请求方式：`POST`
>
> 鉴权要求：否
>
> 接口描述：管理员登录并返回 JWT。

请求参数格式：`QueryString` 或 `application/x-www-form-urlencoded`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| username | string | 是 | 管理员用户名 |
| password | string | 是 | 密码 |

成功响应：`Result<String>`

常见失败信息：

1. `Invalid username or password`
2. `Not an admin user`
3. `User is disabled`

### 7.2 管理员登出

> 请求路径：`/admin/logout`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：管理员注销当前会话。

成功响应：`Result<null>`

### 7.3 获取用户列表

> 请求路径：`/admin/user/list`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取后台用户列表。

成功响应：`Result<List<User>>`

说明：

1. 返回前已自动将每个用户的 `password` 置为 `null`。

### 7.4 获取后台车辆列表

> 请求路径：`/admin/scooter/list`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取后台全量车辆列表。

成功响应：`Result<List<Scooter>>`

### 7.5 坐标反查地址

> 请求路径：`/admin/scooter/resolve-location`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：根据经纬度反查文字地址，常用于后台录入扫码车位置。

查询参数：

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| longitude | number | 是 | 经度 |
| latitude | number | 是 | 纬度 |

成功响应：`Result<String>`

常见失败信息：

1. `Failed to resolve address from coordinates`

### 7.6 新增车辆

> 请求路径：`/admin/scooter/add`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：新增门店车或扫码车。

请求参数格式：`application/json`

常用字段：

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| scooterCode | string | 是 | 车辆编号，必须唯一 |
| rentalMode | string | 否 | 默认为 `STORE_PICKUP` |
| storeId | number | 条件必需 | `STORE_PICKUP` 时必需 |
| status | string | 否 | 默认 `AVAILABLE` |
| lockStatus | string | 否 | 默认 `LOCKED` |
| location | string | 否 | `SCAN_RIDE` 时可传 |
| longitude | number | 条件必需 | `SCAN_RIDE` 时必需 |
| latitude | number | 条件必需 | `SCAN_RIDE` 时必需 |

说明：

1. `STORE_PICKUP` 车辆必须绑定门店，坐标与位置会自动跟随门店快照。
2. `SCAN_RIDE` 车辆不需要门店，但必须提供合法经纬度。

门店车请求样例：

```json
{
    "scooterCode": "SC301",
    "rentalMode": "STORE_PICKUP",
    "storeId": 1,
    "status": "AVAILABLE",
    "lockStatus": "LOCKED"
}
```

扫码车请求样例：

```json
{
    "scooterCode": "SC401",
    "rentalMode": "SCAN_RIDE",
    "status": "AVAILABLE",
    "lockStatus": "LOCKED",
    "location": "Xipu East Roadside",
    "longitude": 103.982120,
    "latitude": 30.767320
}
```

成功响应：`Result<null>`

常见失败信息：

1. `Failed to add scooter, code may already exist or rental mode, store, coordinates, or status is invalid`

### 7.7 更新车辆

> 请求路径：`/admin/scooter/update`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：更新车辆信息。

请求参数格式：`application/json`

说明：

1. `id` 必须提供。
2. 骑行中的车辆不能被后台修改门店、租赁模式或坐标。
3. 若把车辆切换到 `STORE_PICKUP`，必须能找到有效门店。
4. 若把车辆切换到 `SCAN_RIDE`，必须有合法经纬度。

成功响应：`Result<null>`

常见失败信息：

1. `Failed to update scooter, record not found, code duplicated, or rental mode, store, coordinates, or status is invalid`

### 7.8 删除车辆

> 请求路径：`/admin/scooter/delete`
>
> 请求方式：`DELETE`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：删除车辆。

请求参数格式：`QueryString`

| 参数名称 | 类型 | 是否必需 | 说明 |
| -------- | ---- | -------- | ---- |
| id | number | 是 | 车辆 ID |

说明：

1. 使用中的车辆不能删除。
2. 仍有关联未结束订单的车辆不能删除。

### 7.9 获取门店列表

> 请求路径：`/admin/stores`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取后台门店列表。

成功响应：`Result<List<Store>>`

### 7.10 获取门店详情

> 请求路径：`/admin/stores/{id}`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取单个门店详情。

成功响应：`Result<Store>`

常见失败信息：

1. `Store not found`

### 7.11 新增门店

> 请求路径：`/admin/stores`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：新增门店。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| name | string | 是 | 门店名称 |
| address | string | 否 | 可不传，不传时后端尝试根据坐标反查 |
| longitude | number | 是 | 经度 |
| latitude | number | 是 | 纬度 |
| status | string | 否 | 默认 `ENABLED` |

成功响应：`Result<null>`

常见失败信息：

1. `Failed to resolve store address from coordinates`
2. `Failed to create store`

### 7.12 更新门店

> 请求路径：`/admin/stores/{id}`
>
> 请求方式：`PUT`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：更新门店信息，并同步刷新所有门店车的位置快照。

请求参数格式：`application/json`

成功响应：`Result<null>`

常见失败信息：

1. `Failed to resolve store address from coordinates`
2. `Failed to update store`

### 7.13 删除门店

> 请求路径：`/admin/stores/{id}`
>
> 请求方式：`DELETE`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：删除门店。

说明：

1. 若门店下仍有车辆，不能删除。
2. 若门店下仍有未结束订单，不能删除。

成功响应：`Result<null>`

常见失败信息：

1. `Failed to delete store`

### 7.14 获取价格方案列表

> 请求路径：`/admin/pricing-plans`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取后台全量价格方案。

成功响应：`Result<List<PricingPlan>>`

### 7.15 获取价格方案详情

> 请求路径：`/admin/pricing-plans/{id}`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取单个价格方案详情。

成功响应：`Result<PricingPlan>`

常见失败信息：

1. `Pricing plan not found`

### 7.16 新增价格方案

> 请求路径：`/admin/pricing-plans`
>
> 请求方式：`POST`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：新增价格方案。

请求参数格式：`application/json`

| 字段 | 类型 | 是否必需 | 说明 |
| ---- | ---- | -------- | ---- |
| hirePeriod | string | 是 | 支持 `MINUTE_*`、`HOUR_*`、`DAY_*`、`WEEK_*`、`MONTH_*` |
| price | number | 是 | 必须大于 0 |

请求样例：

```json
{
    "hirePeriod": "MINUTE_1",
    "price": 1.00
}
```

成功响应：`Result<null>`

常见失败信息：

1. `Hire period cannot be blank`
2. `Hire period must use UNIT_NUMBER format like MINUTE_1, HOUR_2, DAY_3, WEEK_2, or MONTH_1`
3. `Price must be greater than 0`
4. `Hire period already exists; use a different hire period code`

### 7.17 更新价格方案

> 请求路径：`/admin/pricing-plans/{id}`
>
> 请求方式：`PUT`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：更新价格方案。

请求参数格式：`application/json`

成功响应：`Result<null>`

常见失败信息：

1. `Pricing plan not found`
2. `Price must be greater than 0`
3. `Update failed; hire period may duplicate another pricing plan`

### 7.18 删除价格方案

> 请求路径：`/admin/pricing-plans/{id}`
>
> 请求方式：`DELETE`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：删除价格方案。

说明：

1. 已被订单使用的价格方案不能删除。

成功响应：`Result<null>`

常见失败信息：

1. `Pricing plan not found`
2. `Pricing plan is used by existing bookings and cannot be deleted`
3. `Delete failed`

### 7.19 获取最近 7 天营收统计

> 请求路径：`/admin/revenue/weekly`
>
> 请求方式：`GET`
>
> 鉴权要求：是，且需 `MANAGER`
>
> 接口描述：获取最近 7 天按租期聚合的营收统计。

成功响应：`Result<AdminWeeklyRevenueSummary>`

成功样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "windowStart": "2026-04-08T15:00:00",
        "windowEnd": "2026-04-15T15:00:00",
        "mostPopularHirePeriod": "MINUTE_1",
        "buckets": [
            {
                "hirePeriod": "MINUTE_1",
                "orderCount": 24,
                "totalRevenue": 86.00
            },
            {
                "hirePeriod": "DAY_1",
                "orderCount": 6,
                "totalRevenue": 180.00
            }
        ]
    }
}
```

## 8. 数据库脚本与升级说明

### 8.1 新建数据库

如果是新建数据库，直接执行：

| 文件路径 | 说明 |
| -------- | ---- |
| `backend/src/main/resources/db/schema.sql` | 当前最新版完整建表与初始化数据脚本 |

### 8.2 旧数据库升级

| 文件路径 | 说明 |
| -------- | ---- |
| `backend/src/main/resources/db/store_rental_phase1_migration.sql` | 将旧的“直接租车”数据库升级为“门店预约取车”模型 |
| `backend/src/main/resources/db/scan_ride_phase2_migration.sql` | 在门店预约模型基础上继续升级，加入扫码即骑与分钟计费能力 |
| `backend/src/main/resources/db/scooter_location_migration.sql` | 给更老的数据库补充车辆经纬度字段 |
| `backend/src/main/resources/db/scooter_xipu_location_migration.sql` | 将旧演示车辆坐标同步到犀浦校区附近 |

建议：

1. 若数据库已经是当前最新版结构，只需要维护 `schema.sql` 的种子数据即可。
2. 若数据库已经支持门店预约流，但还没有扫码即骑字段与数据，执行 `scan_ride_phase2_migration.sql`。
3. 若数据库仍停留在更老的直接租车模型，先执行 `store_rental_phase1_migration.sql`，再视情况执行 `scan_ride_phase2_migration.sql`。

## 9. 已禁用接口说明

以下接口路由仍然存在于控制器中，但服务层已经禁用，不应继续接入前端：

| 请求路径 | 请求方式 | 当前状态 | 说明 |
| -------- | -------- | -------- | ---- |
| `/booking/status` | `POST` | 已禁用 | 旧版直接租车状态切换接口 |
| `/booking/activate` | `POST` | 已禁用 | 旧版待激活订单启用接口 |
| `/booking/modify-period` | `POST` | 已禁用 | 旧版直接租车改租期接口 |
| `/booking/cancel` | `POST` | 已禁用 | 旧版直接租车取消接口 |
| `/booking/renew` | `POST` | 已禁用 | 旧版直接租车续租接口 |
| `/booking/finish` | `POST` | 已禁用 | 旧版直接租车结束接口 |

这些接口当前调用时，通常会返回：

```json
{
    "code": 1,
    "message": "Legacy direct scooter booking is no longer supported",
    "data": null
}
```
