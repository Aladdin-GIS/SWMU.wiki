**1、获得所有非全景类型的POI信息列表信息**  

请求地址:  api/Concat/PoiChild/P

请求方式:  get

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| page | int | 页码 |  |  
| pageSize | int | 每一页的数据大小 |  |  
| key | string | 搜索关键词，匹配 POI 名称 |  | 
| type | int | POI 的类型 |  |  

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |  

返回对象: object

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| Id | int | Key |  |  
| MVU_Name | string | POI 名称 |  |  
| MVU_Type | int | POI 类别 |  |  
| TypeText | string | POI 类别文本 |  | 


**2、根据ID获得对应的非全景类型的POI信息**  

请求地址:  api/Concat/PoiChild/{id}

请求方式:  get

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| id | int | 查询的ID |  |  

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |  

返回对象: object

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| Id | int | Key |  |  
| MVU_Name | string | POI 名称 |  |  
| MVU_Type | int | POI 类别 |  |  
| TypeText | string | POI 类别文本 |  |
| MVU_IsView | bool | 是否为全景类型 |  |
| MVU_X | double | POI 中心点X坐标 |  |
| MVU_Y | double | POI 中心点Y坐标 |  |


**3、添加一个非全景类型的POI信息对象** 

请求地址:  api/Concat/PoiChild

请求方式:  post

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| Name | string | POI 的名称 |  |  
| Type | int | POI 的类型 |  |  
| CenterX | double | POI 中心点X坐标 |  |
| CenterY | double | POI 中心点Y坐标 |  | 

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |  

**4、根据ID批量删除POI信息点的数据** 

请求地址:  api/Concat/PoiChild

请求方式:  delete

// 请求 ContentType 为 application/x-www-formurlencoded
// 参数为 {"":1,2,3,4,5}

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |  

**5、根据ID更新POI信息点的数据** 

请求地址:  api/Concat/PoiChild/{id}

请求方式:  put

输入：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| id | int | 要更新的主键 |  | 
| Id | int | 要更新的主键 |  |  
| Name | string | POI 的名称 |  |  
| Type | int | POI 的类型 |  |  
| CenterX | double | POI 中心点X坐标 |  |
| CenterY | double | POI 中心点Y坐标 |  | 

输出：  

| 名称 | 类型 | 注释 | 默认值 |  
| ----- | ----- | ----- | ---- |  
| total | int | 记录总数 |  |  
| status| bool| 表示本次请求是否成功 |  |  
| data | object[] | 返回数据 |  |
