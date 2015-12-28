## 说明
每一个API会以url+method的形式给出。然后__Resquest__为发起请求时需要传递给后端的数据，__Respond__为后端对该请求响应的数据。均使用json格式传递。每个数据会给出一个示例。  
**标有<blank>的表示该域可以为空，字段值本身如果带双引号说明是字符串，否则为布尔值或数字，但建议前端每次都按照自己所需要的类型用函数转一次以防止异常。**


## API设计内容

### 登陆/注册界面
- 登录验证 login/ __GET__  

__Resquest__
```json
{
    "user_email":"用户邮箱",
    "user_password":"用户密码"
}
```
__Respond__
```json
{
    "logined":true,
    "info":"success 或 password_error 或 no_such_user",
    "user_permissions":"normal 或 admin 表示用户类别"

}
```

- 注册 sign/ __GET__  

__Resquest__
```json
{
    "user_email":"用户邮箱",
    "user_password":"用户密码"
}
```
__Respond__
```json
{
    "signed":true,
    "info":"success 或 user_email_have_been_used"
}
```

- 登出 exit/ __GET__  
不需要传输数据，后台直接删除session即可。

### 用户界面
- 用户基本信息部分直接前端用模板渲染写。

- 用户购票历史记录 user_ticket_history/ __GET__
__Resquest__
```json
{
    "user_email":"用户邮箱"
}
```
__Respond__
```json
{
    "data":[
    {"cinema_name":"影院名1","movie_name":"电影名","room_no":"1","seatx":"2","seaty":"3"},
    {"cinema_name":"影院名2","movie_name":"电影名","room_no":"4","seatx":"3","seaty":"4"}
    ]
}
```




### 用户界面中的搜索页面
- 按关键字搜索电影院 search/cinema/by_str/ __GET__  

__Resquest__
```json
{
    "search_str":"搜索字符串"
}
```
__Respond__
```json
{
    "data":[
    {"cinema_name":"影院名1"},
    {"cinema_name":"影院名2"},
    {"..."}
    ]
}
```

- 按行政区域查找电影院 search/cinema/by_district/ __GET__  

__Resquest__
```json
{
    "district_no":"行政区编号,0表示全部，1~16为北京的16个行政区",
    "method": "排序方法，0为按综合排序（空座位+评分），1为按照空位，即 method为0时按综合排序给出普通搜索的结果，如果method为1  再根据abovemean是0还是1定",
    "abovemean":"在method为1的情况下，0返回空位最高的，1返回空位高于平均"
}
```
__Respond__
method为0时的返回  
```json
{
    "data":[
    {
        "cinema_name":"影院名1",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "estimate":1.5,
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00"

    },
    {
        "cinema_name":"影院名2",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "estimate":1.5,
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00"


    },
    {"..."}
    ]
}
```
method为1，abovemean为0时返回（如果district_no非0，则下面data数组长度为1）  
```json
{
    "data":[
    {
    
        "cinema_name":"影院名",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00",
        "seatsAvailTotal":"剩余座位总量"
    }
    
   
}
```
method为1，abovemean为1时返回
```json
{
    "data":[
       { 
        "cinema_name":"影院名1",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00",
        "seatsTotal":"座位总量"
    },
    { 
        "cinema_name":"影院名2",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00",
        "seatsTotal":"座位总量"
    },
    {"..."}
    ]
}
```

- 按电影名查找电影院 search/cinema/by_movie/ __GET__  

__Resquest__
```json
{
    "movie_name":"电影名"
}
```
__Respond__
```json
{
    "data":[
    {
        "cinema_name":"影院名1",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "estimate":1.5,
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00",
        "availableTotal":"余票总量"
    },
    {
        "cinema_name":"影院名2",
        "district":"行政区",
        "road":"所在路（作业要求中地址用路、公交站来表示位置）",
        "busStation":"所在公交站"，
        "estimate":1.5,
        "businessHoursBegin":"营业起始时间 如10:00",
        "businessHoursEnd":"营业终止时间 如12:00",
        "availableTotal":"余票总量"

    },
    {"..."}
    ]
}
```



- 找出今日所有电影院上映的不同电影，显示每部电影的上座率,影票的最高、最低价格。 search/movie/total/ __GET__  
__Respond__
```json
{
    "data":[
       { 
        "movie_name":"电影名1",
        "sold_rate":"上座率,用类似0.5的浮点数表示",
        "max_price":"最高价格",
        "min_price":"最低价格"
        
    },
    { 
        "movie_name":"电影名2",
        "sold_rate":"上座率",
        "max_price":"最高价格",
        "min_price":"最低价格"
        
    },
    {"..."}
    ]   
}
```

### 电影院主页

- 电影院xml数据 cinema_xml/ __GET__   
__Resquest__
```json
{
    "cinema_id":"电影院id"
    "cinema_name":"电影院名称",
}
```
__Respond__  
示例如下  

```xml
<?xml version="1.0" encoding="utf-8"?>  
    <Cinema>
        <CinemaName>美嘉</CinemaName>
        <Info>
            <BasicInfo>
                <Location>
                    <District>海淀区</District>
                    <Road>中关村</Road>
                    <BusStation>中关村南</BusStation>
                </Location>
                <Phone>010-555</Phone>
                <BusinessHours>10:00-24:00</BusinessHours>
            </BasicInfo>
            <OtherInfo>
                <Estimate>8.3</Estimate>
                <Movies>
                    <Movie>
                        <Name>Ant</Name>
                        <Date>2015-10-27 12:15:00</Date>
                        <Runtime>117min</Runtime>
                        <Director>PPP</Director>
                        <Actors>P,M,D</Actors>
                        <Type>Action</Type>
                        <Language>English</Language>
                        <Room>1</Room>
                        <Price>40</Price>
                    </Movie>
                    <Movie>
                        <Name>xxxx</Name>
                        <Date>2015-10-27 12:15:00</Date>
                        <Runtime>117min</Runtime>
                        <Director>PPP</Director>
                        <Actors>P,M,D</Actors>
                        <Type>Action</Type>
                        <Language>English</Language>
                        <Room>1</Room>
                        <Price>40</Price>
                    </Movie>
                </Movies>
            </OtherInfo>
        </Info>

    </Cinema>
```


### 放映厅页面
- 购票。 ticket/ __GET__  
__Resquest__
```json
{
    "ticket_id":"电影票编号",
}
```
__Respond__
```json
{
   "info":"success 或 sold 或 ban"
}
```
sold表示已出售，ban表示违反“不允许用户选座后，在座位两侧留下单个的空座，除非这个空座靠边”这个规则。

### 管理界面
直接使用django生成的管理界面  
账号:admin 密码:123456
[Django集成已有的数据库和应用](http://blog.csdn.net/kingmari/article/details/7908153)