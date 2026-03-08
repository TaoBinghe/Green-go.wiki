
# 电单车租赁系统接口文档-sprint-1.0

## 1. 用户相关接口

### 1.1 注册

#### 1.1.1 基本信息

> 请求路径：/user/register
>
> 请求方式：POST
>
> 接口描述：该接口用于注册新用户



#### 1.1.2 请求参数

请求参数格式：x-www-form-urlencoded

请求参数说明：

| 参数名称 | 说明   | 类型   | 是否必须 | 备注           |
| -------- | ------ | ------ | -------- | -------------- |
| username | 用户名 | string | 是       | 5~16位非空字符 |
| password | 密码   | string | 是       | 5~16位非空字符 |

请求数据样例：

```shell
username=zhangsan&password=123456
```



#### 1.1.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败，用户名已存在）：

```json
{
    "code": 1,
    "message": "Username already exists",
    "data": null
}
```



### 1.2 登录

#### 1.2.1 基本信息

> 请求路径：/user/login
>
> 请求方式：POST
>
> 接口描述：该接口用于用户登录，返回 JWT 令牌

#### 1.2.2 请求参数

请求参数格式：x-www-form-urlencoded

请求参数说明：

| 参数名称 | 说明   | 类型   | 是否必须 | 备注           |
| -------- | ------ | ------ | -------- | -------------- |
| username | 用户名 | string | 是       | 5~16位非空字符 |
| password | 密码   | string | 是       | 5~16位非空字符 |

请求数据样例：

```shell
username=zhangsan&password=123456
```



#### 1.2.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | string | 必须     |        | 返回的数据，JWT 令牌   |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

响应数据样例（失败）：

```json
{
    "code": 1,
    "message": "Invalid username or password",
    "data": null
}
```



#### 1.2.4 备注说明

> 用户登录成功后，系统会下发 JWT 令牌。在后续需要鉴权的请求中，请在请求头 header 中携带该令牌，请求头名称为 **Authorization**，值为登录时下发的 JWT 令牌。
>
> 若检测到用户未登录或令牌无效，可能返回 401 或 code 为 1 的响应。



### 1.3 获取当前用户订单列表

#### 1.3.1 基本信息

> 请求路径：/user/my-orders
>
> 请求方式：GET
>
> 接口描述：该接口用于获取当前已登录用户的预约/订单列表（需携带 JWT）

#### 1.3.2 请求参数

无（用户身份从 JWT 中解析）

#### 1.3.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称            | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| --------------- | ------ | -------- | ------ | --------------------- | -------- |
| code            | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message         | string | 非必须   |        | 提示信息              |          |
| data            | array  | 非必须   |        | 订单列表              |          |
| \|-id           | number | 非必须   |        | 订单主键ID            |          |
| \|-userId       | number | 非必须   |        | 用户ID                |          |
| \|-scooterId    | number | 非必须   |        | 电单车ID              |          |
| \|-pricingPlanId| number | 非必须   |        | 资费方案ID            |          |
| \|-startTime    | string | 非必须   |        | 开始时间              |          |
| \|-endTime      | string | 非必须   |        | 结束时间              |          |
| \|-totalCost    | number | 非必须   |        | 总费用                |          |
| \|-status       | string | 非必须   |        | 状态：PENDING/ACTIVE/COMPLETED/CANCELLED |          |
| \|-createdAt    | string | 非必须   |        | 创建时间              |          |
| \|-updatedAt    | string | 非必须   |        | 更新时间              |          |

响应数据样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "userId": 5,
            "scooterId": 2,
            "pricingPlanId": 1,
            "startTime": "2025-02-27T10:00:00",
            "endTime": "2025-02-27T11:00:00",
            "totalCost": 15.00,
            "status": "PENDING",
            "createdAt": "2025-02-27T09:30:00",
            "updatedAt": "2025-02-27T09:30:00"
        }
    ]
}
```



## 2. 预约/订单相关接口

### 2.1 获取资费方案列表

#### 2.1.1 基本信息

> 请求路径：/booking
>
> 请求方式：GET
>
> 接口描述：该接口用于获取所有可用的资费方案（租期与价格）



#### 2.1.2 请求参数

无

#### 2.1.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称         | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------------ | ------ | -------- | ------ | --------------------- | -------- |
| code         | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message      | string | 非必须   |        | 提示信息              |          |
| data         | array  | 非必须   |        | 资费方案列表          |          |
| \|-id        | number | 非必须   |        | 方案主键ID            |          |
| \|-hirePeriod| string | 非必须   |        | 租期：HOUR_1/HOUR_4/DAY_1/WEEK_1 |          |
| \|-price     | number | 非必须   |        | 价格                  |          |
| \|-updatedAt | string | 非必须   |        | 更新时间              |          |

响应数据样例：

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "hirePeriod": "HOUR_1",
            "price": 15.00,
            "updatedAt": "2025-02-01T00:00:00"
        },
        {
            "id": 2,
            "hirePeriod": "HOUR_4",
            "price": 45.00,
            "updatedAt": "2025-02-01T00:00:00"
        }
    ]
}
```



### 2.2 创建预约

#### 2.2.1 基本信息

> 请求路径：/booking
>
> 请求方式：POST
>
> 接口描述：该接口用于对指定电单车按租期创建预约（需登录，携带 JWT）

#### 2.2.2 请求参数

请求参数格式：queryString

请求参数说明：

| 参数名称    | 说明     | 类型   | 是否必须 | 备注                                   |
| ----------- | -------- | ------ | -------- | -------------------------------------- |
| scooterId   | 电单车ID | number | 是       |                                        |
| hiredPeriod | 租期     | string | 是       | 取值：HOUR_1 / HOUR_4 / DAY_1 / WEEK_1 |

请求数据样例：

```shell
scooterId=1&hiredPeriod=HOUR_1
```



#### 2.2.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败，电单车该时段不可用）：

```json
{
    "code": 1,
    "message": "Scooter is not available for the requested period",
    "data": null
}
```



### 2.3 激活预约

#### 2.3.1 基本信息

> 请求路径：/booking/activate
>
> 请求方式：POST
>
> 接口描述：该接口用于在用户确认后激活指定预约，使订单进入使用中状态

#### 2.3.2 请求参数

请求参数格式：queryString

请求参数说明：

| 参数名称  | 说明   | 类型   | 是否必须 | 备注 |
| --------- | ------ | ------ | -------- | ---- |
| bookingId | 订单ID | number | 是       |      |

请求数据样例：

```shell
bookingId=1
```



#### 2.3.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败）：

```json
{
    "code": 1,
    "message": "Cannot activate this booking",
    "data": null
}
```



## 3. 支付相关接口

### 3.1 支付（模拟）

#### 3.1.1 基本信息

> 请求路径：/payment
>
> 请求方式：POST
>
> 接口描述：该接口用于对指定订单进行模拟支付（需登录，携带 JWT）

#### 3.1.2 请求参数

请求参数格式：queryString

请求参数说明：

| 参数名称  | 说明   | 类型   | 是否必须 | 备注 |
| --------- | ------ | ------ | -------- | ---- |
| bookingId | 订单ID | number | 是       |      |

请求数据样例：

```shell
bookingId=1
```



#### 3.1.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称              | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ----------------- | ------ | -------- | ------ | --------------------- | -------- |
| code              | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message           | string | 非必须   |        | 提示信息              |          |
| data              | object | 非必须   |        | 支付记录              |          |
| \|-id             | number | 非必须   |        | 支付主键ID            |          |
| \|-bookingId      | number | 非必须   |        | 订单ID                |          |
| \|-userId         | number | 非必须   |        | 用户ID                |          |
| \|-amount         | number | 非必须   |        | 支付金额              |          |
| \|-status         | string | 非必须   |        | 状态：SUCCESS/FAILED  |          |
| \|-cardLastFour   | string | 非必须   |        | 模拟卡号后四位        |          |
| \|-transactionId  | string | 非必须   |        | 模拟交易号            |          |
| \|-paymentTime    | string | 非必须   |        | 支付时间              |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "id": 1,
        "bookingId": 1,
        "userId": 5,
        "amount": 15.00,
        "status": "SUCCESS",
        "cardLastFour": "1234",
        "transactionId": "TXN20250227001",
        "paymentTime": "2025-02-27T10:05:00"
    }
}
```



## 4. 管理员相关接口

### 4.1 管理员登录

#### 4.1.1 基本信息

> 请求路径：/admin/login
>
> 请求方式：POST
>
> 接口描述：该接口用于管理员（MANAGER）登录，校验角色与启用状态，返回 JWT 令牌

#### 4.1.2 请求参数

请求参数格式：x-www-form-urlencoded

请求参数说明：

| 参数名称 | 说明   | 类型   | 是否必须 | 备注 |
| -------- | ------ | ------ | -------- | ---- |
| username | 用户名 | string | 是       |      |
| password | 密码   | string | 是       |      |

请求数据样例：

```shell
username=admin&password=123456
```



#### 4.1.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | string | 非必须   |        | JWT 令牌               |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

响应数据样例（失败）：

```json
{
    "code": 1,
    "message": "Invalid username or password",
    "data": null
}
```

或 "Not an admin user"、"User is disabled" 等。

#### 4.1.4 备注说明

> 管理员后续操作电单车（新增/修改/删除）时，需在请求头 **Authorization** 中携带上述 JWT，且 JWT 内 role 为 MANAGER，否则返回 "Forbidden: admin only"。



### 4.2 新增电单车

#### 4.2.1 基本信息

> 请求路径：/admin/scooter/add
>
> 请求方式：POST
>
> 接口描述：该接口用于新增电单车（仅管理员，需携带管理员 JWT）

#### 4.2.2 请求参数

请求参数格式：application/json

请求参数说明：

| 参数名称    | 说明       | 类型   | 是否必须 | 备注                          |
| ----------- | ---------- | ------ | -------- | ----------------------------- |
| scooterCode | 电单车编号 | string | 是       | 业务唯一，如 SC001            |
| status      | 状态       | string | 否       | AVAILABLE / UNAVAILABLE       |
| location    | 位置描述   | string | 否       | 用于地图展示                  |

请求数据样例：

```json
{
    "scooterCode": "SC001",
    "status": "AVAILABLE",
    "location": "A区停车场"
}
```



#### 4.2.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败，编号已存在）：

```json
{
    "code": 1,
    "message": "Failed to add scooter, code may already exist",
    "data": null
}
```



### 4.3 更新电单车

#### 4.3.1 基本信息

> 请求路径：/admin/scooter/update
>
> 请求方式：POST
>
> 接口描述：该接口用于按主键更新电单车信息（仅管理员）

#### 4.3.2 请求参数

请求参数格式：application/json

请求参数说明：

| 参数名称    | 说明       | 类型   | 是否必须 | 备注                    |
| ----------- | ---------- | ------ | -------- | ----------------------- |
| id          | 主键ID     | number | 是       |                         |
| scooterCode | 电单车编号 | string | 否       | 业务唯一                |
| status      | 状态       | string | 否       | AVAILABLE / UNAVAILABLE |
| location    | 位置描述   | string | 否       |                         |

请求数据样例：

```json
{
    "id": 1,
    "scooterCode": "SC001",
    "status": "UNAVAILABLE",
    "location": "B区维修点"
}
```



#### 4.3.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败）：

```json
{
    "code": 1,
    "message": "Failed to update scooter, record not found or code duplicated",
    "data": null
}
```



### 4.4 删除电单车

#### 4.4.1 基本信息

> 请求路径：/admin/scooter/delete
>
> 请求方式：DELETE
>
> 接口描述：该接口用于按主键删除电单车（仅管理员）

#### 4.4.2 请求参数

请求参数格式：queryString

请求参数说明：

| 参数名称 | 说明   | 类型   | 是否必须 | 备注 |
| -------- | ------ | ------ | -------- | ---- |
| id       | 主键ID | number | 是       |      |

请求数据样例：

```shell
id=1
```



#### 4.4.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称    | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| ------- | ------ | -------- | ------ | --------------------- | -------- |
| code    | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message | string | 非必须   |        | 提示信息              |          |
| data    | object | 非必须   |        | 返回的数据            |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": null
}
```

响应数据样例（失败）：

```json
{
    "code": 1,
    "message": "Failed to delete scooter, record not found",
    "data": null
}
```

或 "Forbidden: admin only"（非管理员调用时）。



### 4.5 查询电单车列表

#### 4.5.1 基本信息

> 请求路径：/admin/scooter/list
>
> 请求方式：GET
>
> 接口描述：该接口用于查询所有电单车列表（仅管理员，需携带管理员 JWT）

#### 4.5.2 请求参数

无

#### 4.5.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称            | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| --------------- | ------ | -------- | ------ | --------------------- | -------- |
| code            | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message         | string | 非必须   |        | 提示信息              |          |
| data            | array  | 非必须   |        | 电单车列表            |          |
| \|-id           | number | 非必须   |        | 电单车主键ID          |          |
| \|-scooterCode  | string | 非必须   |        | 电单车编号            |          |
| \|-status       | string | 非必须   |        | 状态：AVAILABLE/UNAVAILABLE |          |
| \|-location     | string | 非必须   |        | 位置描述              |          |
| \|-createdAt    | string | 非必须   |        | 创建时间              |          |
| \|-updatedAt    | string | 非必须   |        | 更新时间              |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "scooterCode": "SC001",
            "status": "AVAILABLE",
            "location": "Campus North Gate",
            "createdAt": "2025-02-27T09:00:00",
            "updatedAt": "2025-02-27T09:00:00"
        },
        {
            "id": 2,
            "scooterCode": "SC002",
            "status": "UNAVAILABLE",
            "location": "Library Plaza",
            "createdAt": "2025-02-27T09:00:00",
            "updatedAt": "2025-02-27T10:30:00"
        }
    ]
}
```

响应数据样例（失败，非管理员）：

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```



### 4.6 查询用户列表

#### 4.6.1 基本信息

> 请求路径：/admin/user/list
>
> 请求方式：GET
>
> 接口描述：该接口用于查询所有已注册用户列表（仅管理员，需携带管理员 JWT）。返回的用户数据中密码字段已清除。

#### 4.6.2 请求参数

无

#### 4.6.3 响应数据

响应数据类型：application/json

响应参数说明：

| 名称            | 类型   | 是否必须 | 默认值 | 备注                  | 其他信息 |
| --------------- | ------ | -------- | ------ | --------------------- | -------- |
| code            | number | 必须     |        | 响应码, 0-成功, 1-失败 |          |
| message         | string | 非必须   |        | 提示信息              |          |
| data            | array  | 非必须   |        | 用户列表              |          |
| \|-id           | number | 非必须   |        | 用户主键ID            |          |
| \|-username     | string | 非必须   |        | 用户名                |          |
| \|-password     | string | 非必须   |        | 密码（已清除，值为null）|          |
| \|-email        | string | 非必须   |        | 邮箱                  |          |
| \|-role         | string | 非必须   |        | 角色：CUSTOMER/MANAGER |          |
| \|-status       | number | 非必须   |        | 状态：0-禁用, 1-启用   |          |
| \|-createdAt    | string | 非必须   |        | 创建时间              |          |
| \|-updatedAt    | string | 非必须   |        | 更新时间              |          |

响应数据样例（成功）：

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "id": 1,
            "username": "admin",
            "password": null,
            "email": null,
            "role": "MANAGER",
            "status": 1,
            "createdAt": "2025-02-27T08:00:00",
            "updatedAt": "2025-02-27T08:00:00"
        },
        {
            "id": 2,
            "username": "zhangsan",
            "password": null,
            "email": "zhangsan@example.com",
            "role": "CUSTOMER",
            "status": 1,
            "createdAt": "2025-02-27T09:15:00",
            "updatedAt": "2025-02-27T09:15:00"
        }
    ]
}
```

响应数据样例（失败，非管理员）：

```json
{
    "code": 1,
    "message": "Forbidden: admin only",
    "data": null
}
```
